# Incident 01 — Silent Recovery Collapse

> When infrastructure appears healthy, but the application is failing.

## Incident overview

| Attribute | Details |
|---|---|
| Environment | Kubernetes |
| Platform | InfraThrone |
| Incident type | Application timeout and retry amplification |
| Investigation type | Simulated production incident |
| Difficulty | Application and service-level troubleshooting |
| Recovery status | Successfully resolved |
| Primary root cause | Client-side timeout mismatch |
| Contributing factors | Aggressive retries, excessive concurrency and lack of request pacing |

## Real-world context — Cloudflare, 2019

This investigation is inspired by the July 2, 2019 Cloudflare outage and the broader Site Reliability Engineering concept of cascading failures.

During the original Cloudflare incident, a Web Application Firewall (WAF) rule caused excessive CPU consumption, disrupting HTTP-serving processes across its network. The incident demonstrated how a problem within one component, combined with insufficient safeguards, could lead to widespread service disruption.

The InfraThrone lab recreates a related reliability failure pattern in a Kubernetes environment. Instead of WAF-related CPU exhaustion, the simulation focuses on downstream response delays, client-side timeouts, aggressive retries, and excessive concurrency.

The objective of this investigation was to understand how application-level failures can remain hidden behind apparently healthy infrastructure, how retry behavior can amplify downstream pressure, and how targeted client-side configuration changes can improve service resilience.

This is a simulated investigation inspired by the real-world incident, rather than a reproduction of Cloudflare's exact production architecture or root cause.



## 1. The incident

The `traffic-worker` was repeatedly timing out while communicating with the `api-gateway` through the Kubernetes Service `api-service`.

The interesting part of this incident was that the infrastructure appeared healthy:

- All pods were in the `Running` state.
- No pod restarts were observed.
- DNS resolution was successful.
- The Kubernetes Service was correctly configured.
- The gateway was reachable.
- A direct request to the gateway returned HTTP 200.

Despite this, the traffic-worker was repeatedly logging:

```text
retry timed out
```

This meant that checking pod status alone was not enough to understand the failure.

## 2. Architecture and request flow

The affected communication path was:

```text
traffic-worker
      |
      | HTTP request
      v
api-service (ClusterIP)
      |
      | Service endpoint
      v
api-gateway
      |
      | Delayed response
      v
traffic-worker
```

The investigation focused on tracing the request across each layer rather than assuming that a running pod represented a healthy application.

## 3. Initial investigation

### Step 1 — Check workload health

I started by inspecting the pods and deployments in the `default` namespace.

```bash
kubectl get pods -n default -o wide
kubectl get deployments -n default
```

![Pods Running](evidence/podsRunning.png)

**Observation:**

The pods were running, and there were no restarts indicating a container crash.

**Conclusion:**

There was no immediate evidence of a pod lifecycle failure. The investigation needed to move beyond container health.

### Step 2 — Inspect application logs

```bash
kubectl logs -n default -l app=traffic-worker --tail=50 --timestamps
```

![Retry Timeout](evidence/retryTimeout.png)

The worker repeatedly reported timeout errors:

```text
retry timed out
```

This established that the application was failing to complete requests, even though its container remained running.

**Conclusion:**

The failure was occurring at the application request level rather than necessarily at the infrastructure level.

### Step 3 — Verify service discovery

I inspected the Kubernetes Service and its endpoints.

```bash
kubectl get svc api-service -n default -o wide
kubectl get endpoints api-service -n default
kubectl describe svc api-service -n default
```



The Service was resolving to a ClusterIP and had an endpoint pointing to the gateway pod.

**Conclusion:**

There was no evidence that the Service was missing or routing to an empty endpoint list.

### Step 4 — Test DNS resolution

I executed a DNS lookup from the traffic-worker.

```bash
kubectl exec -n default deployment/traffic-worker -- \
  nslookup api-service
```

The internal service name resolved successfully.

**Conclusion:**

Kubernetes DNS was functioning sufficiently for the worker to resolve the service name. DNS was unlikely to be the primary cause of the observed timeout.

### Step 5 — Test connectivity from the affected workload

Instead of testing connectivity from an unrelated machine, I tested it from the traffic-worker itself.

```bash
kubectl exec -n default deployment/traffic-worker -- \
  curl -v --connect-timeout 5 --max-time 15 http://api-service
```
![Test Connectivity of worker](evidence/dnslookup.png)

The request successfully established a connection and eventually returned:

```text
HTTP/1.0 200 OK
```

However, the response took approximately 9 seconds.

**Key finding:**

The gateway was reachable and capable of responding successfully, but its response time was much longer than the client's configured timeout.

### Step 6 — Inspect the application configuration

I examined the worker deployment configuration:

```bash
kubectl get deployment traffic-worker -n default \
  -o jsonpath='{.spec.template.spec.containers[0].env}'
```

![Worker Configuration](evidence/workerdep.png)
![Worker Configuration](evidence/workerdep1.png)
![Worker Configuration](evidence/workerdep2.png)
Initial configuration:

| Environment variable | Initial value |
|---|---:|
| `TIMEOUT` | `1` |
| `THREADS` | `10` |
| `BACKOFF` | `0` |
| `RATE_CONTROL` | `0` |

I also inspected the gateway's behavior and observed that it introduced an approximately 9-second response delay.

This revealed a clear mismatch between the client's timeout and the downstream service's response behavior.

## 4. Root cause analysis

### Primary root cause

The traffic-worker's client-side timeout was configured to 1 second, while the gateway took approximately 9 seconds to respond.

As a result, the worker abandoned requests before the gateway could return a successful response.

The gateway could return HTTP 200 when tested with a sufficiently long timeout, but the worker's own timeout prevented normal completion.

### Contributing factors

The worker was configured with:

- 10 concurrent threads.
- No retry backoff.
- No request pacing.

These settings allowed repeated requests to be generated without meaningful delay when failures occurred.

The resulting behavior created the risk of retry amplification:

```text
Slow downstream response
          |
          v
Client-side timeout
          |
          v
Immediate repeated requests
          |
          v
Additional downstream traffic
          |
          v
Potential service degradation
```

The investigation established the timeout mismatch and aggressive retry configuration. It did not independently establish that the gateway's underlying latency was caused by a retry storm or resource exhaustion.

## 5. Corrective actions

I updated the traffic-worker deployment environment variables.

### Fix 1 — Increase client timeout

```bash
kubectl set env deployment/traffic-worker \
  -n default TIMEOUT=15
```

The worker was given enough time to receive the gateway's delayed response.

### Fix 2 — Introduce retry backoff

```bash
kubectl set env deployment/traffic-worker \
  -n default BACKOFF=2
```

A two-second delay was introduced after unsuccessful requests to reduce immediate retry pressure.

### Fix 3 — Introduce request pacing

```bash
kubectl set env deployment/traffic-worker \
  -n default RATE_CONTROL=1
```

A one-second pacing interval was introduced to reduce the frequency of successive requests from each worker thread.

![Fix](evidence/fix1.png)

### Fix 4 — Reduce concurrency

```bash
kubectl set env deployment/traffic-worker \
  -n default THREADS=5
```
![Reduced Number Of Threads](evidence/reducecon.png)

The number of concurrent threads was reduced from 10 to 5.

### Configuration comparison

| Configuration | Before | After | Purpose |
|---|---:|---:|---|
| `TIMEOUT` | 1s | 15s | Allow delayed responses to complete |
| `THREADS` | 10 | 5 | Reduce concurrent request pressure |
| `BACKOFF` | 0s | 2s | Avoid immediate retries after failures |
| `RATE_CONTROL` | 0s | 1s | Pace successive requests |

## 6. Recovery validation

After applying the configuration changes, I monitored the deployment rollout:

```bash
kubectl rollout status deployment/traffic-worker -n default
```
![Worker Deployment Rollout](evidence/rollout.png)

I then verified the updated environment variables:

```bash
kubectl get deployment traffic-worker -n default \
  -o jsonpath='{.spec.template.spec.containers[0].env}'
```
![Worker Env Varibale In Json](evidence/json.png)
Final configuration:

```text
TIMEOUT=15
THREADS=10 (before Reduicng Number of Threads )
BACKOFF=2
RATE_CONTROL=1
```

I monitored the worker logs again:

```bash
kubectl logs -n default \
  -l app=traffic-worker \
  --tail=30 -f --timestamps
```
![Monitoring the worker logs](evidence/json.png)
![Monitoring the worker logs](evidence/monitor.png)

Successful responses were observed:

```text
ok 200
ok 200
ok 200
```

The incident was subsequently submitted for validation, and all lab recovery checks passed.

### Recovery criteria

| Check | Result |
|---|---|
| Worker deployment updated | Passed |
| Deployment rollout completed | Passed |
| HTTP requests completing successfully | Passed |
| Client timeout corrected | Passed |
| Retry backoff configured | Passed |
| Request pacing configured | Passed |
| Concurrency reduced | Passed |
| Lab recovery checks | Passed |

## 7. Preventive actions

The following improvements are recommended for a production implementation:

- Establish client timeouts based on measured downstream latency.
- Introduce bounded retries.
- Use exponential backoff with jitter.
- Enforce concurrency limits.
- Monitor application latency and timeout rates.
- Alert on unusual retry frequency.
- Test downstream latency and temporary service unavailability.
- Version-control reliability-related configuration.
- Consider circuit breakers where appropriate.
- Validate recovery under both normal and degraded conditions.

These are proposed long-term improvements, not features implemented during this simulated incident.

## 8. Lessons learned

### Running does not mean healthy

A Kubernetes pod can remain in the Running state while its application is failing to complete requests.

### HTTP connectivity does not guarantee application success

A service can resolve through DNS, establish a TCP connection, and return a valid HTTP response while still failing to meet the client's timeout requirements.

### Retries can amplify failures

Retry behavior must be controlled. Immediate repeated requests can increase pressure on a slow downstream service.

### Recovery is more than returning HTTP 200

Successful requests demonstrated functional recovery, but concurrency and traffic-control settings also needed to satisfy the lab's reliability requirements.

### Evidence-driven troubleshooting is more effective than blind remediation

Instead of restarting pods or modifying Kubernetes networking, I traced the request path and used application-level evidence to isolate the failure.

## Understanding the cascading failure pattern

One of the key reliability concepts behind this incident is cascading failure.

According to Google's Site Reliability Engineering guidance, a cascading failure occurs when an initial failure creates conditions that increase the probability of further failures, allowing the problem to grow through a positive feedback loop.

In this investigation, the worker was configured with a timeout significantly shorter than the gateway's response time. When requests exceeded the timeout, the worker treated them as failed and continued generating requests.

Because the worker had no retry backoff, no request pacing, and 10 concurrent threads, this behavior created unnecessary request pressure on the downstream service.

```text
Delayed gateway response
          |
          v
Client-side timeout
          |
          v
Repeated request attempts
          |
          v
Additional downstream pressure
          |
          v
Potential increase in response latency
          |
          v
Further timeouts and retries
```

This illustrates how a local configuration problem can contribute to a larger reliability incident.

The investigation confirmed the timeout mismatch and aggressive request behavior. Although an actual multi-service cascade was not independently measured, the configuration exposed a failure-amplification risk.

### Breaking the feedback loop

The corrective actions were intended to interrupt different parts of this potential feedback loop:

| Corrective action | Reliability objective |
|---|---|
| Increase client timeout | Prevent premature request abandonment |
| Introduce retry backoff | Reduce immediate repeated attempts after failures |
| Reduce worker concurrency | Limit simultaneous downstream requests |
| Introduce request pacing | Control successive request frequency |

The objective was not simply to make individual requests succeed, but also to reduce unnecessary pressure during degraded downstream conditions.

## 9. Supporting evidence

- [Investigation commands](commands/investigation.md)
- [Formal Root Cause Analysis — PDF](rca/silent-recovery-collapse-rca.pdf)
- [Investigation and recovery screenshots](evidence/)



## 10. References

### Real-world incident

- [Cloudflare — Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)

### Site Reliability Engineering

- [Google SRE — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)

### Hands-on simulation

- InfraThrone — Silent Recovery Collapse

This investigation was completed independently in a simulated environment. It is not a reproduction of the exact architecture or root cause of any specific historical production outage.
