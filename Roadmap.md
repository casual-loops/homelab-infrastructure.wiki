# Roadmap

This page tracks the current direction and major planned improvements for the homelab environment.

Detailed implementation procedures, architecture, configuration, and runbooks remain in the repository. Completed work is recorded in the Wiki Change Log. Individual work items may be tracked through GitHub issues where additional implementation detail is useful.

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
- Keep development access LAN-only until a remote-access or publication requirement exists.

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

### Power and Recovery

- Configure actionable UPS and infrastructure power-event notifications.
- Evaluate automatic host recovery following complete power restoration.
- Validate guest autostart ordering and service dependencies.

## Future Exploration

- Redundant Tailscale subnet routing after independent always-on infrastructure becomes available.
- Additional independent backup storage as hardware and budget permit.
- Publish development applications through centralized ingress only when they are ready for user-facing access.
- Additional network infrastructure monitoring through SNMP where supported.

## Continuous Improvement

The environment will continue to emphasize:

- reducing unnecessary service exposure
- separating administrative access from application ingress
- centralizing shared infrastructure responsibilities
- keeping development workloads private until there is a real access requirement
- validating application health rather than only host availability
- testing denied paths as well as permitted paths
- documenting recovery boundaries explicitly
- keeping public documentation sanitized and synchronized with the live architecture