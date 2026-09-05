# Roadmap

This page tracks the current direction and major planned improvements for the homelab environment.

Detailed implementation procedures, architecture, configuration, and runbooks remain in the repository. Individual work items may be tracked through GitHub issues where additional implementation detail is useful.

## Recently Completed

### Centralized Reverse Proxy and TLS

A dedicated Nginx reverse proxy now provides centralized HTTPS termination and hostname-based routing for selected private applications.

Completed work includes:

- Deployed the dedicated reverse-proxy container.
- Implemented wildcard TLS using ACME DNS challenge validation.
- Migrated monitoring through the centralized ingress path.
- Migrated Vaultwarden through the centralized ingress path.
- Removed the redundant application-local proxy from the Vaultwarden workload.
- Centralized certificate presentation and private-key responsibility on the reverse proxy.
- Added the reverse-proxy workload to scheduled core infrastructure backups.
- Updated networking documentation to use a maintainable Mermaid architecture diagram.

### Secure Remote Access

The initial Tailscale remote-access architecture is complete.

Completed work includes:

- Deployed a dedicated subnet-router workload.
- Implemented encrypted remote access without inbound WAN port forwarding.
- Kept administrative access separate from application ingress.
- Implemented explicit access controls using a deny-by-default model.
- Validated approved and denied paths from an external network.
- Integrated split DNS for private service names.
- Added monitoring and scheduled backup coverage for the remote-access gateway.

## In Progress

### Monitoring and Observability

Checkmk Community is the primary infrastructure and service-state monitoring platform, alongside Prometheus for time-series metrics and Grafana for visualization.

Current priorities:

- Onboard the personal knowledge and RAG backend fully at the application layer.
- Validate Linux, filesystem, PostgreSQL, and application-level service monitoring.
- Observe real notification volume and tune noisy or transient conditions where evidence justifies it.
- Validate recovery, acknowledgement, and scheduled-downtime notification behavior.
- Continue adding application-level checks where they provide meaningful operational evidence.
- Revisit the Proxmox special-agent integration after a compatible platform or Checkmk update.
- Use SNMP for future network devices where supported.
- Evaluate Alertmanager only for Prometheus-owned metric conditions that justify a separate notification path.

### Personal Knowledge and RAG Infrastructure

The private-first personal knowledge platform remains under active development.

Current priorities:

- Complete the vault ingestion workflow.
- Validate updates, deletions, and duplicate handling during ingestion.
- Continue development and documentation of the sanitized public implementation repository.
- Protect synchronized Markdown source data independently from rebuildable database and index data.
- Expand application-level monitoring as the API and ingestion services mature.

## Planned

### Certificate Lifecycle Monitoring

- Validate unattended wildcard certificate renewal.
- Confirm Nginx reloads only after successful renewal.
- Add certificate-expiration monitoring in Checkmk.
- Establish warning and critical thresholds that provide adequate remediation time.

### SSH Hardening

- Continue staged deployment of key-based administrative access across Linux infrastructure.
- Disable password-based SSH authentication only after independent key access is validated.
- Disable direct root password login where appropriate.
- Preserve virtualization-console access as the emergency recovery path.

### Backup Verification and Restore Testing

- Validate successful scheduled backups for recently added workloads.
- Document workload-specific restore procedures and recovery boundaries.
- Review backup mode and retention policy by workload.
- Identify bind mounts, external datasets, and other data excluded from guest-level backups.
- Confirm authoritative knowledge-vault source data has an independent recovery path.
- Perform controlled restore tests rather than treating successful backup creation as proof of recoverability.

### Power and Recovery

- Configure actionable UPS and infrastructure power-event notifications.
- Evaluate automatic host recovery following complete power restoration.
- Validate guest autostart ordering and service dependencies.

## Future Exploration

- Redundant Tailscale subnet routing after independent always-on infrastructure becomes available.
- Additional independent backup storage as hardware and budget permit.
- Additional private applications behind the centralized reverse proxy where the architecture provides a clear benefit.
- Additional network infrastructure monitoring through SNMP where supported.

## Continuous Improvement

The environment will continue to emphasize:

- reducing unnecessary service exposure
- separating administrative access from application ingress
- centralizing shared infrastructure responsibilities
- validating application health rather than only host availability
- testing denied paths as well as permitted paths
- documenting recovery boundaries explicitly
- keeping public documentation sanitized and synchronized with the live architecture