# Kubernetes Investigation Commands

This document contains the commands used during the Silent Recovery Collapse investigation.

## 1. Inspect workloads

```bash
kubectl get pods -n default -o wide
kubectl get deployments -n default
```

Purpose: Check workload status, restarts, pod placement, and deployment availability.

## 2. Inspect application logs

```bash
kubectl logs -n default \
  -l app=traffic-worker \
  --tail=50 --timestamps
```

Purpose: Identify application-level failures that may not appear in pod status.

## 3. Inspect the Kubernetes Service

```bash
kubectl get svc api-service -n default -o wide
kubectl describe svc api-service -n default
```

Purpose: Check Service configuration, ports, selectors, and routing information.

## 4. Inspect endpoints

```bash
kubectl get endpoints api-service -n default
```

Purpose: Confirm that the Service has an endpoint pointing to a backend workload.

## 5. Test DNS resolution

```bash
kubectl exec -n default deployment/traffic-worker -- \
  nslookup api-service
```

Purpose: Verify internal service discovery from the affected workload.

## 6. Test application connectivity

```bash
kubectl exec -n default deployment/traffic-worker -- \
  curl -v --connect-timeout 5 --max-time 15 http://api-service
```

Purpose: Verify connection establishment, HTTP response status, and observable response delay from the affected workload.

## 7. Inspect deployment configuration

```bash
kubectl get deployment traffic-worker -n default \
  -o jsonpath='{.spec.template.spec.containers[0].env}'
```

Purpose: Identify application configuration that may explain the observed failures.

## 8. Apply corrective configuration

```bash
kubectl set env deployment/traffic-worker -n default \
  TIMEOUT=15 BACKOFF=2 RATE_CONTROL=1 THREADS=5
```

Purpose: Correct the timeout mismatch, reduce concurrency, introduce retry backoff, and pace requests.

## 9. Monitor the rollout

```bash
kubectl rollout status deployment/traffic-worker -n default
```

Purpose: Confirm that the updated pod template has been successfully rolled out.

## 10. Validate application recovery

```bash
kubectl logs -n default \
  -l app=traffic-worker \
  --tail=30 -f --timestamps
```

Purpose: Observe successful application responses after remediation.

## Investigation principle

Check the affected workload and trace the request path before changing infrastructure.

Healthy pods do not necessarily indicate healthy application behavior.
