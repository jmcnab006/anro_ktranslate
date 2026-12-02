# Changelog

## Unreleased

- Add optional controller-side Nautobot device lookup with per-instance filters.
- Generate deterministic primary IPv4 device identities and merge existing SNMP configuration over them.
- Reject duplicate eligible device names and malformed identities; report skipped devices.
- Preserve existing managed-file lifecycle and disable raw URL device-block preservation when Nautobot is selected.
- Document optional collection and controller Python dependencies.
- Add Molecule verification for inventory normalization, static overrides and instance isolation.
