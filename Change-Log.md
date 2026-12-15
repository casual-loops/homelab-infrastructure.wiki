# Change Log

This page records sanitized operational and infrastructure changes for the homelab environment.

Entries focus on what changed, why it changed, and how the result was validated. Sensitive details such as credentials, private addressing, tokens, and unnecessary internal identifiers are intentionally excluded.

## 2026

### December 14, 2026

**Completed full homelab maintenance, storage optimization, and infrastructure reliability improvements**

Maintained the Proxmox environment across one hypervisor, six active Linux containers, and four virtual machines. Extended the maintenance scope to include physical network equipment and externally hosted production infrastructure. Reviewed backup coverage, storage consumption, package transactions, and recovery options before performing disruptive maintenance.

**Platform and service updates**

* Updated Proxmox VE Manager to 9.3.1 and booted into the updated 7.0.14-34 kernel.
* Applied supported Debian and Ubuntu OS updates across applicable infrastructure workloads.
* Updated Docker Engine to 29.10.2 on applicable systems and verified container persistence and application recovery.
* Upgraded Checkmk Community to 2.5.0p24 following a site backup and successful site migration.
* Updated all ten internal Linux Checkmk agents from 2.5.0p11 to 2.5.0p24 through a staged deployment, preserving existing TLS registrations.
* Updated Grafana to 13.0.15 and Prometheus to 3.13.7.
* Updated Vaultwarden to 1.37.5 and validated application health and client synchronization.
* Updated Certbot to 5.11.0 and completed a successful certificate renewal dry run.
* Updated the remote-access gateway software and validated connectivity and access policies.
* Updated development tooling, including Node.js, npm, and Azure CLI.
* Completed Home Assistant maintenance and validated integrations, entities, and automations.
* Confirmed router and network switch firmware compliance.
* Applied operating system and Docker updates to externally hosted production infrastructure and confirmed application recovery following reboot.

**Storage optimization**

* Identified excessive ZFS storage consumption caused by redundant filesystem snapshots of backup archives.
* Disabled automatic snapshot creation for the affected backup dataset and removed redundant snapshots after reviewing backup availability.
* Reclaimed approximately 2.44 TiB of storage, reducing ZFS pool utilization from 48% to 14%.
* Confirmed the backup archive inventory remained unchanged following snapshot removal.
* Removed six unused virtual disk allocations.
* Reclaimed approximately 8 GiB through Docker build cache cleanup across applicable workloads.
* Retained existing ZFS pool feature flags to preserve recovery compatibility.

**Recovery and validation**

* Confirmed all ten guests were running following the coordinated Proxmox reboot.
* Confirmed the ZFS mirror was ONLINE, with zero read, write, checksum, or known data errors.
* Confirmed recent backup archives for all ten guests.
* Verified that all configured Proxmox storage repositories remained active.
* Confirmed no failed systemd units on the hypervisor or external production server.
* Validated Checkmk agent communication, DNS resolution, reverse proxy operation, remote access, file services, password management, monitoring dashboards, database services, and Home Assistant functionality.
* Confirmed external production application health through local and public HTTPS endpoints.

**Operational findings and improvements**

* Corrected a UPS monitoring communication and authentication issue by reviewing local service connectivity and establishing a dedicated monitoring identity.
* Confirmed UPS telemetry and monitoring remained operational following the hypervisor reboot.
* Reviewed snapshot retention policies and backup boundaries before making storage reclamation decisions.
* Established a staged Checkmk agent maintenance approach using a representative pilot system before wider deployment.
* Prepared updates to the hypervisor maintenance runbook and full environment maintenance playbook to incorporate storage optimization safeguards, UPS validation, monitoring agent deployment, and external infrastructure maintenance.
* Retained appropriate application and kernel rollback options.
* Preserved existing network configurations, access policies, and application publication boundaries.

**Outcome:** Planned maintenance and post-maintenance functional validation succeeded without rollback or identified service regressions. Previously documented infrastructure improvement initiatives remain on the existing roadmap. Checkmk scheduled downtime clearance, independent backup restore testing, and controlled UPS shutdown testing were not separately verified.

### November 20, 2026

**Completed full homelab operating-system, application, and hypervisor maintenance**

Maintained the Proxmox environment across one hypervisor, six active Linux containers, and four virtual machines. Reviewed backup availability, package transactions, guest startup configuration, and kernel rollback options before the coordinated host reboot. All ten expected guests recovered.

**Platform and service updates**

* Updated Proxmox VE Manager to 9.2.32 and booted into the updated 7.0.14-30 kernel.
* Applied supported Debian and Ubuntu OS updates, including updated kernels for applicable virtual machines.
* Updated Docker on applicable guests and verified container persistence and application recovery.
* Upgraded Checkmk Community from 2.5.0p11 to 2.5.0p20 following a verified site backup and site migration.
* Updated Pi-hole Core to 6.6 and FTL to 6.9; confirmed DNS resolution.
* Updated the remote-access gateway software and checked the running service and connected peers.
* Updated development tooling, including Node.js and Azure CLI, and verified the supporting application and database containers.
* Validated Vaultwarden health, the metrics stack, PostgreSQL services, reverse proxy operation, and Home Assistant functionality after maintenance.

**Recovery and validation**

* Confirmed all ten guests were running after the Proxmox reboot.
* Observed all twelve monitored hosts UP in Checkmk, with zero WARN, UNKNOWN, or CRIT services in the monitoring overview.
* Confirmed the ZFS mirror was ONLINE, with zero read, write, checksum, or known data errors.
* Removed five obsolete kernel packages across the hypervisor and three virtual machines while preserving working fallback kernels.
* Confirmed recent backup archives for all ten guests; no independent restore test was completed as part of this record.

**Operational findings and improvements**

* Home Assistant required an extended but graceful shutdown. Its interface, update status, repairs, integrations, and entities passed the post-reboot checks.
* A development database container required manual startup. Adjusted its Docker restart policy to `unless-stopped` to support future guest restarts.
* Investigated recurring Pi-hole logrotate contention caused by overlapping scheduled rotations. Changed the systemd timer to 02:00 UTC and confirmed a successful scheduled run on November 21 (`status=0/SUCCESS`).
* Identified two systemd mount-unit errors in the knowledge-backend container. PostgreSQL remained operational, but the mount issue was left for separate investigation rather than suppressed.
* Confirmed the knowledge backend's database service, while the application API was not found deployed as an active service.
* Retained a previous Checkmk application installation and appropriate kernel fallbacks for recovery.

**Outcome:** Planned maintenance and the observed post-reboot validations succeeded without rollback. Checkmk scheduled downtime clearance and independent backup restore testing were not separately verified and remain administrative follow-up items.

### October 29, 2026

**Completed full homelab patching and application recovery checks**

Patched the Proxmox hypervisor, six active Linux containers, and four virtual machines during a Checkmk scheduled maintenance window. Confirmed healthy storage, validated guest autostart, verified backups, and rebooted the hypervisor into its updated kernel. All intended guests recovered.

**Application and operating-system updates**

* Updated Pi-hole Core, Web and FTL and verified filtering and DNS resolution.
* Updated the reverse proxy and secure remote-access gateway, including Tailscale; verified private remote connectivity.
* Updated Vaultwarden and its Docker runtime, confirming backup integrity, login, and vault synchronization.
* Patched Samba file services and the PostgreSQL-based knowledge backend, then validated client workflows.
* Updated the monitoring VM, pinned Prometheus and Grafana patch versions, and migrated Grafana to its supported Docker image repository. Dashboards and targets remained functional.
* Patched the development VM, Docker, Node.js and Azure CLI; verified database backup and local applications.
* Updated Home Assistant and verified Core, dashboard, integrations and automations.
* Patched Checkmk's supporting Debian packages and kernel, then verified its monitoring site after reboot.

**Operational findings and lessons learned**

* Home Assistant briefly produced Nginx 502 responses while Core restarted. Direct backend access and proxy logs confirmed temporary unavailability, and the HTTPS route recovered without configuration changes.
* Cleared known stale LXC mount-unit failures only after validating the underlying paths and services.
* Confirmed persistent volumes and restart policies before Docker updates; retained targeted application backups and rollback images.
* Reconciled outdated workload inventory information through current guest inspection.
* Deferred NUT exporter image modernization, Vaultwarden proxy-header review, and Samba cryptography hardening for separate review.

**Outcome:** The planned maintenance and application-level checks passed, with no rollback required. Complete normal monitoring downtime and retained-backup housekeeping as applicable.

[Detailed sanitized maintenance record](https://github.com/casual-loops/homelab-infrastructure/blob/main/change-management/examples/full-homelab-maintenance-2026-10-29.md)


### October 3, 2026

**Completed full Proxmox environment maintenance and guest recovery validation**

Completed a full maintenance cycle across the Proxmox host and active infrastructure workloads.

Validation:

- Updated the Proxmox host and rebooted into the newly installed kernel.
- Confirmed Proxmox storage returned active and healthy after reboot.
- Confirmed all intended VMs and containers were running after maintenance.
- Reviewed guest autostart behavior and corrected missing autostart settings for core infrastructure workloads.
- Updated active Linux guests, including DNS, password management, file services, knowledge and retrieval, monitoring, development, and Checkmk.
- Confirmed the reverse proxy, secure remote access gateway, and Home Assistant had no pending updates.
- Confirmed no unexplained failed systemd units remained on the Proxmox host after maintenance.
- Validated DNS, file services, PostgreSQL, Docker workloads, Home Assistant, and Checkmk after guest recovery.

**Updated Proxmox maintenance guidance after disruptive service restart behavior**

Identified a runbook gap after package-triggered Proxmox service restarts interrupted management access and stopped Linux containers before the planned hypervisor reboot.

Validation:

- Confirmed loss of management access did not indicate that the Proxmox host had actually rebooted.
- Verified the running kernel remained on the previous version until the planned reboot was completed.
- Added explicit `uptime -s` and `uname -r` checks to distinguish service interruption from a completed host reboot.
- Updated the hypervisor runbook to treat broad PVE, LXC, networking, and related service restarts as potentially disruptive.
- Added guidance to retain a management path that does not depend on local DNS or the reverse proxy during hypervisor or DNS maintenance.

**Corrected Vaultwarden Compose token handling and container network configuration**

Resolved two maintenance findings affecting the Vaultwarden container.

Validation:

- Identified Docker Compose interpolation warnings caused by literal `$` characters in the Argon2 PHC-formatted administrative token.
- Corrected the Compose representation so the intended hashed token value is passed to Vaultwarden without environment-variable interpolation.
- Confirmed Vaultwarden no longer reported the administrative token as plain text.
- Identified repeated DHCPv6 solicitations as the cause of `networking.service` startup timeouts.
- Confirmed the container retained healthy static IPv4 connectivity while the IPv6 DHCP request remained unresolved.
- Removed the unnecessary DHCPv6 configuration from the Proxmox guest network definition.
- Rebooted the container and confirmed `systemctl --failed` returned clean.
- Confirmed the Vaultwarden container returned healthy after recreation.

**Simplified workstation access to Fileshare while preserving service-account ownership**

Updated Samba access so one interactive credential can be used from the workstation across approved shares without replacing dedicated service identities.

Validation:

- Retained existing `force user` and `force group` behavior for share-level filesystem ownership.
- Preserved dedicated service identities for backup and machine-to-machine workflows.
- Added a separate interactive Samba identity for workstation access.
- Confirmed the workstation could map the approved shares using one SMB credential context.
- Confirmed all mapped shares remained readable after Fileshare maintenance.
- Verified Samba service health after package updates.

**Validated knowledge backend and remote access containers after LXC mount-unit warnings**

Reviewed recurring failed systemd mount units reported by Linux containers after reboot.

Validation:

- Confirmed `/dev/mqueue`, `/run/lock`, and `/tmp` existed with expected permissions despite the failed mount-unit state.
- Confirmed application services remained healthy before clearing any failed state.
- Cleared stale `dev-mqueue.mount`, `run-lock.mount`, and `tmp.mount` failures only after validating the underlying paths.
- Confirmed the knowledge backend PostgreSQL cluster remained online and accepted a direct validation query.
- Confirmed the secure remote access gateway remained operational after clearing stale failed-state entries.
- Added dedicated maintenance runbooks for the knowledge and retrieval backend and secure remote access gateway.

**Updated Checkmk maintenance and recovery procedures**

Improved scheduled downtime and post-maintenance recovery guidance based on the full environment maintenance window.

Validation:

- Used scheduled Checkmk downtime to suppress expected alerts during maintenance.
- Added bulk downtime guidance for maintenance affecting multiple monitored hosts.
- Identified a transient `No route to host` condition that caused one host to temporarily display existing services as vanished.
- Verified host reachability and Checkmk agent port access before changing discovery state.
- Forced a fresh Checkmk host check and confirmed the expected services repopulated.
- Confirmed no discovery cleanup was required.
- Added guidance to verify connectivity and rerun the host check before removing vanished services after a transient communication failure.
- Confirmed the Checkmk site and monitored hosts returned to their expected state before ending maintenance downtime.

**Refreshed homelab maintenance documentation and security sanitization**

Updated the public homelab repository to reflect the maintenance findings and new operating guidance.

Validation:

- Updated the Proxmox full-maintenance playbook and workload-specific runbooks.
- Added sanitized maintenance procedures for the knowledge and retrieval backend and secure remote access gateway.
- Added a sanitized maintenance record for the October 3, 2026 maintenance window.
- Corrected stale Wiki links following the repository ownership change.
- Confirmed documentation updates do not include live credentials, tokens, private keys, private IP addresses, internal hostnames, usernames, guest identifiers, share names, or live remote-access policy details.
- Opened PR #18 for review before merging the documentation changes to `main`.

### September 12, 2026

**Resolved Fileshare snapshot backup failure caused by rclone FUSE mount**

Diagnosed repeated Proxmox backup failures for CT 101 (`fileshare`) that stalled during the guest filesystem freeze phase.

Validation:

- Confirmed the backup hung at `freeze guest filesystem` while the Google Drive `rclone` FUSE mount was active.
- Verified snapshot backups completed successfully when `rclone-gdrive.service` was stopped.
- Added a scoped vzdump hook to the Fileshare backup job.
- The hook stops `rclone-gdrive.service` before backup, verifies `/mnt/google-drive` is unmounted, and restores the service and mount after backup completion or abort.
- Completed an end-to-end test using the scheduled Fileshare backup job.
- Confirmed CT 101 remained operational and the Google Drive mount returned successfully after backup.

### September 11, 2026

**Corrected remote access drift and improved infrastructure backup availability**

Reviewed a network-wide connectivity failure, validated the intended private remote-access architecture, and corrected legacy configuration that no longer matched the current homelab design.

Validation:

- Isolated a client connectivity failure to a malfunctioning router traffic-inspection feature while confirming normal WAN, DNS, routing, and monitoring health.
- Disabled the affected inspection feature and validated recovery of normal client HTTP and HTTPS connectivity.
- Confirmed all monitored infrastructure returned to a healthy state after network connectivity was restored.
- Reviewed legacy inbound WAN forwarding associated with the previous Home Assistant ingress design.
- Validated Home Assistant remote access through the existing Tailscale subnet router and centralized Nginx HTTPS ingress path.
- Confirmed Tailscale subnet routing, forwarding, source NAT, route approval, and least-privilege access controls were operating as designed.
- Standardized Home Assistant local and remote application access on the canonical HTTPS endpoint rather than using a direct backend connection.
- Removed legacy public HTTP and HTTPS port-forwarding rules and disabled unused WAN port-forwarding functionality.
- Confirmed Home Assistant remained accessible both locally and remotely through the intended private access path after removal of public ingress.
- Changed a supported file-services container backup from stop mode to snapshot mode to reduce scheduled service interruption while retaining existing backup scope and exclusions.

### September 6, 2026

**Completed centralized service access and exposure hardening**

Completed the service-by-service review of private application ingress, backend exposure, remote access, and LAN-only services.

Validation:

- Confirmed selected private web applications operate through centralized Nginx HTTPS ingress and split DNS.
- Validated Home Assistant trusted-proxy handling and normal application access after migration.
- Migrated Grafana to centralized HTTPS and disabled public self-registration.
- Restricted direct Grafana backend access to the intended ingress path.
- Removed unnecessary host-level Prometheus exposure while preserving Grafana access through the internal container network.
- Classified development applications as LAN-only until a publication or remote-access requirement exists.
- Retained Pi-hole administration on a restricted private management path.
- Removed unnecessary Samba printer-sharing configuration.
- Enabled host-level firewall enforcement for the file-services workload.
- Restricted file-service access to required LAN management, SMB, and monitoring paths.
- Confirmed authenticated SMB access succeeds from the LAN while non-approved remote access is denied.
- Disabled unnecessary Pi-hole application-level NTP synchronization in the containerized deployment.
- Reconciled related GitHub issues and closed the service access-hardening milestone.

### September 4, 2026

**Completed centralized Nginx ingress migration for Vaultwarden**

Completed the migration of Vaultwarden to the dedicated Nginx reverse proxy and removed the redundant application-local proxy layer.

Validation:

- Confirmed the service hostname resolves through the centralized reverse proxy.
- Confirmed Nginx is the sole client-facing HTTPS termination point.
- Confirmed the centrally managed wildcard certificate is presented correctly.
- Confirmed Vaultwarden serves only its intended private backend listener.
- Removed the obsolete application-local proxy from the Docker Compose workload.
- Confirmed Vaultwarden browser access, authentication, and synchronization remain functional.
- Updated the public maintenance documentation to reflect the final architecture.

**Completed secure remote access deployment through Tailscale**

Completed the dedicated Tailscale subnet-router implementation for encrypted remote access to approved homelab services without inbound WAN port forwarding.

Validation:

- Confirmed trusted remote clients can reach approved private administrative services.
- Confirmed private application access works through the existing split-DNS and Nginx HTTPS path.
- Confirmed Proxmox administration remains separate from the reverse-proxy ingress model.
- Confirmed explicit access controls prevent access to selected non-approved paths.
- Confirmed remote DNS behavior supports the same private service names used on the local network.
- Confirmed the subnet-router workload is monitored and included in scheduled backup coverage.

**Expanded scheduled backup coverage for infrastructure and development workloads**

Added newer infrastructure and application workloads to the existing workload-specific Proxmox backup schedule.

Validation:

- Added the dedicated reverse-proxy workload to the core infrastructure backup policy.
- Added the personal knowledge and RAG workload to the development backup policy.
- Preserved the existing staggered backup schedule and retention configuration.
- Confirmed both workloads are now included in scheduled backup coverage.
- Controlled restore testing remains separate follow-up work.

### September 3, 2026

**Deployed dedicated Nginx reverse proxy with centralized wildcard TLS**

Created a dedicated unprivileged Debian container to provide centralized reverse-proxy routing and TLS termination for internal homelab web services.

Implementation:

- Deployed a lightweight Nginx reverse-proxy container with dedicated static addressing.
- Configured a non-root administrative account using Ed25519 key-based SSH authentication.
- Disabled password-based SSH authentication and remote root password login after validating key-based access.
- Removed an unnecessary local mail service to reduce the container's listening services.
- Installed and registered the Checkmk Linux agent using TLS.
- Issued a wildcard certificate covering the primary domain and first-level subdomains using ACME DNS challenge validation.
- Stored DNS provider credentials and certificate private-key material outside source control.
- Configured Nginx for hostname-based routing and centralized TLS termination.
- Migrated the Checkmk web interface as the first production service behind the reverse proxy.
- Updated local DNS so the Checkmk service name resolves to the reverse proxy rather than directly to the backend.
- Removed a stale host-level DNS entry that caused duplicate A records during post-migration validation.

Validation:

- Confirmed Nginx configuration passed syntax validation.
- Confirmed Nginx listens on HTTP and HTTPS.
- Confirmed the wildcard certificate is trusted and contains the expected domain coverage.
- Validated reverse-proxy routing before DNS cutover by forcing a client request to the proxy while preserving the production hostname.
- Confirmed normal Checkmk web access after DNS cutover.
- Confirmed Pi-hole returns only the reverse-proxy destination for the migrated hostname.
- Confirmed the Checkmk DNS active check returned to OK after removal of the stale DNS entry.
- Confirmed the reverse-proxy host and discovered services report healthy state in Checkmk.

Remaining work:

- Add the reverse-proxy container to scheduled Proxmox backup coverage and validate a successful backup.
- Configure and test automated wildcard certificate renewal.
- Configure automatic Nginx reload after successful certificate renewal.
- Add certificate-expiration monitoring in Checkmk.
- Migrate the Pi-hole administration interface through the reverse proxy.
- Migrate the Proxmox management interface after additional soak time.
- Review LVM thin-pool auto-extension protection separately.

Rollback:

- Restore affected local DNS records to the original backend destinations.
- Disable the corresponding Nginx site configuration.
- Return clients to the previously validated direct backend access path.

### August 30, 2026

**Enabled trusted HTTPS for Pi-hole administration**

Configured the Pi-hole administrative interface to use a trusted ACME-issued certificate with DNS-based validation, without exposing the management interface to the public Internet.

Validation:

- Confirmed the internal Pi-hole management hostname resolves to the correct private address.
- Confirmed the browser trusts the HTTPS certificate with no certificate warning.
- Configured automated certificate renewal through ACME DNS validation.
- Confirmed renewed certificates are automatically deployed and `pihole-FTL` reloads successfully.
- Verified the certificate served on port 443 matches the configured management hostname.
- Configured HTTP requests to redirect automatically to HTTPS.
- Confirmed Pi-hole remained healthy after certificate renewal and service reload.

**Corrected recurring networking service failure on authentication host**

Removed an unused DHCPv6 interface configuration that caused `networking.service` to time out during startup even though the host uses static IPv4 connectivity.

Validation:

- Confirmed the host had no routed IPv6 configuration.
- Removed the unnecessary DHCPv6 stanza.
- Cleared the stale systemd failure state.
- Confirmed `networking.service` returned `Result=success`.
- Confirmed Checkmk returned the host to OK status.
- Final validation will occur during the next normal reboot.

### August 25, 2026

**Adjusted Checkmk notification behavior for scheduled SMB backup activity**

Configured notification timing so expected service interruptions during the scheduled SMB backup window do not generate unnecessary notifications.

Validation:

- Confirmed the applicable notification period rule.
- Activated Checkmk changes.
- Verified expected monitoring behavior remained intact outside the maintenance window.

### August 23, 2026

**Configured SMTP relay for Proxmox notifications**

Configured authenticated SMTP relay for Proxmox system mail so infrastructure notifications can be delivered through the designated homelab monitoring mail path.

Validation:

- Confirmed SMTP relay authentication.
- Verified successful outbound delivery.
- Cleared previously deferred local mail queue items.
- Confirmed infrastructure mail routing behavior.

**Refined Checkmk monitoring for Proxmox host services**

Adjusted Checkmk service discovery and monitoring rules for Proxmox host interfaces, SMART health, time synchronization, and related host services.

Validation:

- Removed or disabled irrelevant discovered services.
- Confirmed SMART checks report healthy physical disks.
- Confirmed NTP monitoring remains OK.
- Verified affected hosts returned to healthy monitoring state.

### August 20, 2026

**Expanded Checkmk host monitoring configuration**

Continued refinement of Checkmk service discovery and rule configuration for the primary Proxmox host and associated services.

Validation:

- Resolved false-positive CRIT services.
- Confirmed intended services remain monitored.
- Verified affected service checks returned to OK.

### August 19, 2026

**Selected Checkmk as the primary infrastructure monitoring platform**

Documented the plan to use Checkmk for infrastructure monitoring while retaining Prometheus as a possible complementary platform for metrics-focused workloads.

Initial scope includes:

- Proxmox host monitoring
- Linux service monitoring
- Storage and SMART health
- Network service checks
- Home Assistant monitoring
- RAG infrastructure monitoring

### August 16, 2026

**Updated Home Assistant operational dashboard**

Refined the Home Assistant dashboard layout and monitoring presentation, including climate, energy, battery, sensor, and infrastructure-related information.

Validation:

- Confirmed dashboard rendering.
- Verified configured entities and cards.
- Retained the resulting dashboard configuration as the current preferred layout.

### August 12, 2026

**Configured reverse proxy trust for Home Assistant**

Updated Home Assistant HTTP configuration to trust the reverse proxy network and proxy host.

Validation:

- Restarted Home Assistant.
- Confirmed successful operation through the reverse proxy.

## Change Log Guidance

Add entries when a change materially affects:

- Infrastructure architecture
- Monitoring
- Networking
- Identity or authentication
- Security
- Backup or recovery
- Host or container configuration
- Core service deployment
- Operational procedures

Routine package updates do not need individual entries unless they resolve an issue, introduce a meaningful change, or affect the documented architecture.