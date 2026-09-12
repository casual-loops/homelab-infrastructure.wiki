# Change Log

This page records sanitized operational and infrastructure changes for the homelab environment.

Entries focus on what changed, why it changed, and how the result was validated. Sensitive details such as credentials, private addressing, tokens, and unnecessary internal identifiers are intentionally excluded.

## 2026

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