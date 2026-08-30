# Operations Notes

This page contains concise operational notes for recurring maintenance, troubleshooting patterns, and administrative behaviors that are useful to retain but do not require dedicated repository documentation.

## Monitoring

### Checkmk

Checkmk is the primary infrastructure monitoring platform.

Operational guidance:

- Treat recurring CRIT states as configuration or service problems until proven otherwise.
- Avoid suppressing alerts solely because a service usually recovers on its own.
- Prefer fixing false positives at the service discovery, rule, or notification layer.
- Validate changes by rescheduling the affected service check and confirming the host returns to OK.
- Use notification periods only for known and intentional maintenance windows.

### Systemd Service Alerts

When Checkmk reports a failed systemd unit:

1. Review the current unit state with `systemctl status`.
2. Determine whether the failure is current or historical.
3. Inspect the relevant journal output.
4. Correct the underlying configuration where appropriate.
5. Use `systemctl reset-failed` only after understanding the cause.
6. Reschedule the Checkmk service check to validate recovery.

A failed systemd state does not always mean the underlying service is currently unavailable. Some units may have failed during startup while the resulting interface or application later became functional.

## Networking

### Static Hosts

Infrastructure hosts should use documented static addressing where appropriate.

When troubleshooting interface startup failures:

- Review `/etc/network/interfaces` or the host's active network configuration.
- Confirm only required protocol families are configured.
- Check IPv4 and IPv6 routes independently.
- Avoid restarting a working remote interface unless necessary.
- Prefer validating configuration changes during the next planned reboot when the current connection is healthy.

### IPv6

Link-local IPv6 addresses alone do not indicate that routed IPv6 is in use.

Before enabling DHCPv6 or other routed IPv6 configuration, confirm the network actually provides:

- A usable global or unique-local IPv6 address
- Appropriate IPv6 routing
- A valid default route where required

Unused DHCPv6 configuration may delay or fail interface initialization.

## Backups

Scheduled backup activity may create short and expected service interruptions.

Monitoring should distinguish between:

- Expected maintenance-window behavior
- Failure to recover after the expected window
- Backup job failure
- Host or service availability problems unrelated to the backup

Suppress notifications only for the known maintenance interval while continuing to monitor recovery.

## Proxmox

### System Mail

Proxmox infrastructure notifications should use the configured authenticated SMTP relay rather than relying on deferred local mail delivery.

When troubleshooting mail:

- Check the local mail queue.
- Review deferred-message reasons.
- Validate relay authentication.
- Confirm sender verification and destination routing.
- Send a controlled test notification after changes.

## Vaultwarden

Vaultwarden maintenance includes more than container OS updates.

During maintenance:

- Update the Vaultwarden container image.
- Recreate the Docker Compose service as required.
- Verify the running Vaultwarden version afterward.
- Confirm client connectivity.
- If browser extension behavior is abnormal after an update, perform a full logout and login before deeper troubleshooting.

## Home Assistant

Configuration changes affecting reverse proxy behavior should be validated after a controlled Home Assistant restart.

Dashboard configuration should prioritize useful operational information without duplicating data unnecessarily.

## Change Documentation

Create a sanitized public change log entry when a change materially affects infrastructure behavior, monitoring, security, networking, backup, or operational procedures.

Do not publish:

- Credentials
- Tokens
- Sensitive authentication details
- Unnecessary private addresses
- Personally identifying information

Routine maintenance does not require a public entry unless it produces a meaningful operational change or lesson.