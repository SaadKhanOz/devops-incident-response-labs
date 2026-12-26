# DevOps Incident Response Labs

> Investigating failures, not just deploying infrastructure.

A collection of hands-on DevOps, Kubernetes, and Site Reliability Engineering (SRE) incident investigations.

This repository documents my approach to troubleshooting simulated production incidents, identifying root causes, implementing corrective actions, and validating service recovery.

The objective is to develop practical incident-response skills beyond infrastructure provisioning and application deployment.

## Investigation approach

Each incident follows a structured investigation process:

1. **Detection** — Identify symptoms and establish the initial impact.
2. **Triage** — Inspect workloads, logs, networking, and service health.
3. **Investigation** — Trace the failure path and eliminate potential causes.
4. **Root cause analysis** — Identify the primary cause and contributing factors.
5. **Remediation** — Implement targeted corrective actions.
6. **Validation** — Confirm recovery through application behavior and acceptance checks.
7. **Prevention** — Document long-term improvements and preventive measures.

## Incident investigations

| # | Incident | Environment | Status | Investigation |
|---|---|---|---|---|
| 01 | Silent Recovery Collapse | Kubernetes | Recovery validated | [View case study](incidents/01-silent-recovery-collapse/) |

## Reliability topics explored

- Kubernetes troubleshooting
- Service discovery and networking
- Application-level failures
- Client and downstream service interactions
- Timeout configuration
- Retry amplification
- Concurrency and traffic control
- Incident response
- Root cause analysis
- Post-incident documentation

## Repository structure

```text
incidents/
└── 01-silent-recovery-collapse/
    ├── README.md
    ├── rca/
    ├── evidence/
    └── commands/
```

Each investigation includes a technical case study, supporting evidence, investigation commands, and a formal RCA where available.

## About these investigations

These are hands-on, simulated incidents designed to develop production-oriented troubleshooting and reliability engineering skills.

Where applicable, investigations are inspired by real-world failure patterns. They are documented as simulations and are not represented as incidents personally handled in a live production environment.

---

**Author:** Saad Bin Abi Waqas  
**Focus:** Cloud DevOps, Backend Engineering & Site Reliability
