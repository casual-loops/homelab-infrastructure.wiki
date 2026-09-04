# Roadmap

This page tracks the current direction and major planned improvements for the homelab environment.

Detailed implementation procedures, architecture, configuration, and runbooks remain in the repository. Individual work items may be tracked through GitHub issues where additional implementation detail is useful.

## In Progress

### Monitoring and Observability

Checkmk Community is the primary infrastructure and service-state monitoring platform, alongside Prometheus for time-series metrics and Grafana for visualization.

Current priorities:

- Observe real notification volume and tune noisy or transient conditions where evidence justifies it.
- Validate recovery, acknowledgement, and scheduled-downtime notification behavior.
- Continue adding application-level checks where they provide meaningful operational evidence.
- Add application-level monitoring for the personal knowledge and RAG services as ingestion and API components enter operation.
- Add certificate expiration monitoring for centrally managed TLS certificates.
- Revisit the Proxmox special-agent integration after a compatible platform or Checkmk update.
- Use SNMP for future network devices where supported.
- Evaluate Alertmanager only for Prometheus-owned metric conditions that justify a separate notification path.

### Backup Verification and Restore Testing

Backup coverage is organized by workload rather than treating every guest as equivalent.

Current priorities:

- Periodically verify that backups remain recoverable.
- Document restore procedures for critical workloads.
- Distinguish VM, container, application, database, and dataset recovery.
- Review workload-specific backup modes and retention as services change.
- Identify externally mounted datasets requiring separate protection.
- Add the personal knowledge and RAG environment to appropriate scheduled backup coverage.
- Validate recovery of the RAG environment.
- Add the dedicated reverse-proxy container to scheduled backup coverage.
- Validate successful backup creation for the reverse-proxy container.
- Keep source Markdown protection independent from rebuildable database and index data.

### Personal Knowledge and RAG Infrastructure

Continue development of the self-hosted personal knowledge platform.

Current priorities:

- Complete vault ingestion workflows.
- Implement scheduled backup coverage.
- Validate restore procedures.
- Add application-level monitoring as API and ingestion services enter operation.
- Continue development of the sanitized public implementation repository.
- Maintain separation between synchronized source content and rebuildable derived data.

### Reverse Proxy and Centralized TLS

Continue rollout of the dedicated Nginx reverse-proxy and centralized TLS architecture.

Completed foundation:

- Dedicated unprivileged reverse-proxy container deployed.
- Nginx configured for hostname-based routing.
- Wildcard TLS certificate issued using ACME DNS validation.
- Reverse-proxy host onboarded into Checkmk using TLS agent registration.
- Administrative SSH hardened with key-based authentication.
- Checkmk migrated successfully behind the reverse proxy.

Current priorities:

- Add the reverse-proxy container to scheduled backup coverage.
- Configure and validate automated wildcard certificate renewal.
- Configure automatic Nginx reload after successful certificate renewal.
- Add certificate expiration monitoring.
- Migrate Pi-hole administration access through the reverse proxy.
- Migrate Proxmox management access after additional soak time.
- Continue validating DNS, backend routing, and monitoring behavior after each migration.

## Planned

### Secure Remote Access

Deploy encrypted remote access to internal homelab services without unnecessary inbound WAN exposure.

Goals:

- Avoid router port forwarding where practical.
- Preserve predictable internal DNS behavior.
- Document administrative access paths.
- Maintain a straightforward local-only fallback.

### Certificate Expiration Monitoring

Add certificate expiration monitoring through the existing monitoring stack.

Goals:

- Detect approaching expiration before service impact.
- Establish useful alert thresholds.
- Document notification and escalation behavior.
- Include centralized wildcard certificates and remaining service-specific certificates during migration.

### SSH Hardening

Continue hardening administrative SSH access across supported Linux systems.

Goals:

- Prefer key-based authentication.
- Reduce unnecessary password-based administrative access.
- Reduce direct root access where practical.
- Preserve documented recovery access before enforcing stricter controls.
- Apply the validated reverse-proxy SSH pattern to additional supported Linux hosts.

### UPS and Power Event Notifications

Expand monitoring of infrastructure power conditions.

Goals:

- Notify on utility power loss.
- Detect degraded UPS conditions.
- Notify when automated shutdown behavior is triggered.
- Validate the complete notification path.

### Automatic Recovery After Power Restoration

Evaluate unattended infrastructure recovery following a complete power outage.

Goals:

- Confirm host firmware power-restore behavior.
- Define service startup dependencies.
- Ensure foundational services become available before dependent workloads.
- Validate recovery through controlled testing.

### Expanded Backup Coverage

Improve protection for large, unique, or externally mounted datasets that are not adequately covered by normal guest backups.

Goals:

- Prioritize data that is expensive or impossible to recreate.
- Identify bind mounts and external datasets excluded from guest backups.
- Review storage capacity implications.
- Add an independent recovery destination where practical.
- Avoid treating replaceable application data as equivalent to unique user data.

### Thin-Pool Capacity Protection

Improve resilience against LVM thin-pool exhaustion as additional workloads are provisioned.

Goals:

- Review current thin-pool utilization and logical over-provisioning.
- Configure appropriate auto-extension protection where supported.
- Establish useful capacity thresholds in monitoring.
- Validate that snapshot and backup activity do not create unsafe storage pressure.

## Future Exploration

Potential future work includes:

- Additional infrastructure automation
- Centralized logging
- Configuration management
- Additional network segmentation
- Deeper Prometheus and Grafana integration
- High availability where workload requirements justify the added complexity

## Continuous Improvement

The following practices are ongoing:

- Reconcile live infrastructure inventory before maintenance.
- Maintain application-specific runbooks.
- Validate applications after operating-system and application updates.
- Remove temporary rollback artifacts after successful validation.
- Review storage utilization and thin-provisioning risk.
- Test restoration of critical workloads periodically.
- Review alert quality and eliminate noisy or redundant notification paths.
- Sanitize configuration examples before publication.
- Keep public documentation synchronized with material architecture changes.
- Validate DNS, TLS, reverse-proxy routing, and backend health independently after ingress changes.

## Completed Work

Completed infrastructure milestones and operational changes are recorded in the [[Change Log]].

Recent completed milestones include:

- Dedicated Nginx reverse-proxy deployment.
- Centralized wildcard TLS certificate issuance.
- Checkmk migration through the reverse proxy.
- Checkmk onboarding for the personal knowledge and RAG backend.
- PostgreSQL-specific monitoring for the RAG environment.
- Trusted HTTPS implementation for key management interfaces.

Detailed technical documentation remains in the main repository.

## Roadmap Principles

Priorities generally favor:

1. Reliability
2. Recoverability
3. Security
4. Observability
5. Documentation
6. Automation
7. New functionality

New services should provide a clear operational or learning benefit relative to the complexity they introduce.