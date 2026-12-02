# Changelog

## Unreleased

- Add optional controller-side Nautobot device lookup with per-instance filters.
- Generate deterministic primary IPv4 device identities and merge existing SNMP configuration over them.
- Reject duplicate eligible device names and malformed identities; report skipped devices.
- Preserve existing managed-file lifecycle and disable raw URL device-block preservation when Nautobot is selected.
- Use native Ansible REST requests with pagination and remove Nautobot collection and Python dependencies.
- Support HTTP and HTTPS base URLs; retain TLS verification for HTTPS.
- Add Molecule verification for inventory normalization, static overrides and instance isolation.
