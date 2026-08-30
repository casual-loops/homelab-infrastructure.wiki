# Roadmap

This roadmap tracks planned improvements to the homelab environment at a high level.

Detailed implementation work may be tracked in repository issues, project documentation, or supporting notes. This page is intended to show direction, priorities, and current focus areas.

## Current Priorities

### Monitoring and Observability

- Continue expanding Checkmk coverage across infrastructure hosts and services.
- Refine alert thresholds to reduce false positives while preserving actionable notifications.
- Add monitoring for remaining containers and supporting services.
- Continue documenting service-specific monitoring decisions and exceptions.

### Backup and Recovery

- Validate backup coverage for all critical containers, virtual machines, and configuration data.
- Confirm recovery procedures for core infrastructure services.
- Document restoration validation for critical workloads.
- Review retention and backup scheduling as storage requirements evolve.

### RAG and Personal Knowledge Infrastructure

- Complete ingestion workflow for the knowledge vault.
- Finalize static networking and infrastructure inventory for the RAG container.
- Add Checkmk monitoring.
- Validate backup coverage for application data and database state.
- Continue development of the public sanitized implementation repository.

### Infrastructure Documentation

- Continue improving architecture and service documentation.
- Keep repository documentation synchronized with material infrastructure changes.
- Maintain the sanitized public change log.
- Document recurring maintenance and recovery procedures where they provide reusable value.

## Planned Improvements

### Network and Security

- Continue reviewing segmentation and service exposure.
- Reduce unnecessary network services and protocols where practical.
- Review firewall policy as additional services are deployed.
- Maintain secure administrative access paths.

### Automation

- Expand repeatable infrastructure maintenance procedures.
- Identify opportunities for configuration automation.
- Improve consistency of deployment and validation workflows.
- Continue building reusable scripts where automation provides clear operational value.

### Home Assistant

- Continue refining infrastructure and environmental monitoring.
- Add useful operational insights without overloading the primary dashboard.
- Maintain configuration documentation for integrations that materially affect infrastructure behavior.

## Future Exploration

The following areas are candidates for future work but are not current commitments:

- Prometheus and Grafana for deeper metrics analysis
- Additional infrastructure automation
- Centralized logging
- Improved configuration management
- Expanded service availability monitoring
- Additional network segmentation
- High availability where justified by workload requirements

## Completed Milestones

Completed work is recorded in the [[Change Log]] rather than duplicated here.

Major completed milestones include:

- Proxmox-based homelab foundation
- Home Assistant deployment and dashboard refinement
- Vaultwarden deployment
- Checkmk monitoring implementation
- SMTP notification path for infrastructure alerts
- SMB backup and storage monitoring
- Initial personal RAG infrastructure
- Public sanitized infrastructure documentation

## Roadmap Principles

Priorities should generally favor:

1. Reliability
2. Recoverability
3. Security
4. Observability
5. Documentation
6. Automation
7. New functionality

New services should not significantly increase operational complexity without providing a clear benefit.