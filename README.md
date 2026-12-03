# anro_ktranslate

`anro_ktranslate` manages a stack of independent `ktranslate` Podman containers
as systemd services. The role intentionally manages **container lifecycle and
configuration delivery**, not ktranslate's application schema.

That boundary keeps the role small while allowing each instance to use any
ktranslate-supported input mode, format, sink, network mode, command-line option,
or configuration file layout.

Podman installation is handled by this role. Podman is daemonless; do not
start or enable `podman.service` or `podman.socket` for these systemd units.

**Production:** rootful Podman, supervised by systemd. **Molecule driver:** Docker.
The role installs Podman from the managed host distribution packages before configuring systemd units.
Docker is not a supported application runtime. Rocky Linux 9 is the primary target.

Podman requires fully qualified image names; the default is
`docker.io/kentik/ktranslate:latest`. Fully qualify per-instance images too.

Image precedence (highest first): instance `image`, selected profile `image`,
`anro_ktranslate_instance_defaults.image`, then `anro_ktranslate_image`.
Enabled instances check local image availability before changing service files.
Missing images are pulled unless `pull_policy: never`, which requires a local
image. The existing runtime pull policy remains unchanged, including `always`.
Changing an image reference changes only the affected instance's service or
launcher; the existing lifecycle handles activation. Unchanged references do
not independently request a restart.

For Molecule, set `ANRO_KTRANSLATE_TEST_OVERRIDE_IMAGE` to a second compatible
polling image to exercise different image identities alongside
`ANRO_KTRANSLATE_TEST_IMAGE`. Both must support the existing polling fixtures.

## Podman package dependencies

The role installs `anro_ktranslate_podman_packages` using
`ansible.builtin.package` before creating directories or systemd units. The
standard Rocky Linux 9 package list is `[podman]`; DNF resolves `conmon`, the
OCI runtime, network helpers, and storage dependencies automatically. On
supported Debian/Ubuntu systems the distribution package manager likewise
resolves the required dependencies. Package repositories must be configured
and reachable; this role does not add third-party repositories.

The package-install task uses privilege escalation and is idempotent. Other
host changes still follow the role's existing privilege model. Podman does not
require an enabled daemon or socket for rootful systemd-managed containers.
The configured `anro_ktranslate_podman_binary` is checked *after* installation.

Molecule continues using Docker solely as its host driver. Podman installation
is tested by the role itself, not by a Molecule `prepare.yml` package task.

## Fresh-install Podman deployment

This beta targets new deployments. There is no Docker-to-Podman migration guard,
compatibility mode, or automatic cleanup of Docker-managed containers. Docker
is used only by the Molecule test driver; it is not an application runtime.

Configure `anro_ktranslate_instances` and converge the role; Podman is
installed automatically. The role manages ktranslate services using Podman and systemd.

## SELinux and nested testing

Keep SELinux enforcing in production. Bind-mount labels must be provisioned
appropriately on the host; `:z`/`:Z` semantics differ for shared vs private
mounts. Docker-driver Molecule containers cannot establish full SELinux parity
with a real Rocky Linux 9 host. Test production mount labels separately.

`molecule test -s default` uses a Docker-provisioned Rocky Linux 9 host with
Podman installed inside it. `molecule test -s ubuntu2404` retains the older
full integration fixture as a separate scenario; its cross-engine network
assumptions must be validated before treating it as a release gate.


## Design principles

The role has one desired-state interface:

```yaml
anro_ktranslate_instances: []
```

Every container follows the same lifecycle. `type` is optional configuration metadata.
When `type` is non-empty, it selects the same-named entry from
`anro_ktranslate_profiles`; unknown non-empty types fail validation. Omitted, null,
or empty `type` values skip profile defaults and use global plus instance
configuration. Profiles remain independent and never inherit from one another.

Normalization precedence is:

```text
internal runtime defaults
        <
anro_ktranslate_instance_defaults
        <
same-named type profile (when type is non-empty)
        <
instance configuration
```

Mappings recursively merge. Scalars and lists supplied at a later layer replace
the inherited value. `ktranslate_args` is a mapping and therefore merges by CLI
argument name; this avoids copying a complete command list just to change one
option. A `null` argument removes the inherited option.

`command` remains a raw escape hatch and is mutually exclusive with
`ktranslate_args`. There is deliberately no profile inheritance, command-list
position merging, or profile-to-profile inheritance.

For every instance, `name` is the canonical systemd unit, Podman container, and
configuration basename. Names must begin with `anro_ktranslate_service_prefix`
(default `ktranslate-`) so reconciliation remains safely scoped.

## What the role owns

The role owns systemd/Podman lifecycle, container runtime options, static managed
files, HTTP/HTTPS-downloaded files, external file mounts, dynamic file reload
signaling, and reconciliation of
removed role-managed instances. Grafana Alloy remains out of scope.

The role intentionally does not reproduce ktranslate's full application schema.
Complex application data belongs in mounted files; the small `ktranslate_args`
mapping exists only to make common CLI overrides composable.

## Built-in profiles

Polling and traps are the primary persistent workloads. Discovery remains an
experimental addon; `anro_ktranslate_discovery_enabled: false` prevents automatic
activation even when a typed discovery instance declares `enabled: true`.
Existing discovery definitions are rendered and stopped, not deleted. They still
require runtime ownership settings when writable discovery output is configured.

Host networking is the default. Polling exposes Prometheus on `127.0.0.1:8082`;
traps bind `0.0.0.0:162` and export flat JSON to stdout (the service journal).
Assign distinct listener ports to multiple instances. The role conservatively
rejects duplicate declared host ports for typed polling and trap instances;
raw commands, URL-provided listeners and other applications must be checked by
operators. Prometheus is not a raw trap-event sink.

### Polling instance

A normal poller needs only to select its type and provide its device/config
file and any deployment-specific listener:

```yaml
anro_ktranslate_instances:
  - name: ktranslate-poll-router-001
    type: polling
    ktranslate_args:
      prom_listen: "127.0.0.1:18082"
    config: "{{ router_001_snmp_config }}"
    reload: signal
    reload_signal: USR2
```

### Discovery override without command duplication

Discovery is deferred during primary collector testing. To experiment with the retained addon, explicitly opt in. Only the changed CLI argument is declared on the instance:

```yaml
anro_ktranslate_instances:
  - name: ktranslate-discovery-mn-001
    type: discovery
    ktranslate_args:
      snmp_discovery_min: 30
```

The effective command includes all discovery type-profile arguments plus
`-snmp_discovery_min=30`. The built-in discovery type profile has no sink or
Prometheus listener: its only purpose is to discover inventory and write raw
`/etc/ktranslate/runtime/discovery.yaml`.

When `discovery_output` is enabled, the role creates a dedicated runtime directory and bind-mounts only that directory writable
at the parent of the configured `snmp_out_file` path.
Ansible-managed configuration such as `snmp.yaml` remains on its existing
read-only file mounts, while ktranslate owns the isolated runtime directory and `discovery.yaml`. Reconciliation
preserves that runtime file but never renders it or promotes it into a polling
instance. Sanitization, approval, and publication of discovered inventory are
intentionally outside this role.

### Trap instance with JSON stdout output

```yaml
anro_ktranslate_instances:
  - name: ktranslate-traps-site-001
    type: traps
    enabled: true
```

The host UDP port 162 must be free. Restrict ingress using the host firewall.
SNMPv2c community matching is not a reliable access-control boundary; use
SNMPv3 where appropriate. The default capabilities retain NET_BIND_SERVICE
for privileged binding and NET_RAW for the upstream executable.

```bash
sudo journalctl -u ktranslate-traps-site-001.service -f
snmptrap -v 2c -c public 127.0.0.1:162 '' \
  .1.3.6.1.6.3.1.1.5.3 .1.3.6.1.2.1.1.5.0 s manual-trap-test
```

Verify the event payload in the journal, not merely the listener startup message.
For bridge networking, explicitly select `network: bridge`, set the trap
listener to `0.0.0.0:1620` and publish `0.0.0.0:162:1620/udp`.

### Trap instance with file output

Existing file-sink deployments must explicitly retain their sink settings after
upgrading. Set runtime UID/GID to the actual image identity before using this
configuration. File output needs a retention policy.

```yaml
anro_ktranslate_instances:
  - name: ktranslate-traps-file
    type: traps
    config:
      trap:
        listen: "127.0.0.1:11621"
    runtime_output: true
    ktranslate_args:
      format: flat_json
      sinks: file
      prom_listen: null
      file_out: /etc/ktranslate/runtime
      file_on: true
      file_flush_sec: 1
```

Inspect `/etc/ktranslate/ktranslate-traps-file/runtime/` for exported events.
Alternatively use `format: flat_json`, `sinks: stdout`, `prom_listen: null`
and inspect the service journal. OTLP (`format: otel`, `sinks: otel`,
`otel.protocol: grpc`, `otel.endpoint: http://alloy:4317/`, `prom_listen: null`)
is an event-oriented alternative; validate the image and configure trusted TLS
for remote production receivers. Alloy configuration is outside this role.

### Override or remove inherited arguments

```yaml
anro_ktranslate_instances:
  - name: ktranslate-poll-special-001
    type: polling
    ktranslate_args:
      prom_listen: ":9090"  # Overrides the profile value.
      sinks: null            # Removes -sinks entirely.
```

Boolean values render as lowercase `true`/`false`, matching normal CLI syntax.
CLI values are limited to strings, numbers, booleans, and null; structured data
should be placed in a managed/external file instead.

### Instance without a type profile

`type` may be omitted, null, or empty when an instance should use only global
defaults plus its own configuration. A non-empty unknown type is rejected:

```yaml
anro_ktranslate_instances:
  - name: ktranslate-custom-001
    command:
      - "-format=prometheus"
      - "-sinks=prometheus"
      - "-prom_listen=:8082"
```

This keeps custom instances available without creating placeholder profiles while
ensuring every non-empty type has a defined configuration contract.

## Main variables

```yaml
anro_ktranslate_image: "kentik/ktranslate:latest"
anro_ktranslate_podman_packages:
  - podman
anro_ktranslate_podman_binary: "/usr/bin/podman"
anro_ktranslate_systemd_dir: "/etc/systemd/system"
anro_ktranslate_config_dir: "/etc/ktranslate"
anro_ktranslate_environment_dir: "/etc/ktranslate/environment"
anro_ktranslate_service_prefix: "ktranslate"

anro_ktranslate_default_network: host
anro_ktranslate_discovery_enabled: false
anro_ktranslate_default_pull_policy: missing
anro_ktranslate_default_restart_sec: 5
anro_ktranslate_default_stop_timeout: 30
anro_ktranslate_default_start_limit_interval_sec: 60
anro_ktranslate_default_start_limit_burst: 5

anro_ktranslate_instance_defaults: {}
anro_ktranslate_reconcile: true
anro_ktranslate_instances: []
```

Production deployments should pin `anro_ktranslate_image` to an explicit version
or digest rather than `latest`.

## Instance schema

```yaml
anro_ktranslate_instances:
  - name: ktranslate-polling-site-a
    type: polling
    enabled: true

    image: "kentik/ktranslate:<pinned-version>"
    network: host
    pull_policy: missing
    restart_sec: 5
    stop_timeout: 30
    start_limit_interval_sec: 60
    start_limit_burst: 5

    environment: {}
    ports: []
    files: []
    volumes: []
    # Optional additional capabilities; NET_RAW is always included for ktranslate.
    cap_add: []

    # Mergeable normal CLI override surface.
    ktranslate_args: {}

    # Raw escape hatch; do not use together with ktranslate_args.
    # command: []

    extra_podman_args: []
```

Podman always adds `NET_RAW` (`anro_ktranslate_required_capabilities`) because the
upstream ktranslate executable has `cap_net_raw=ep`. Without this capability,
Podman may fail to start the container with `operation not permitted`.
Instance `cap_add` supplies additional capabilities; duplicates are removed.
Strict security continues to allow only explicitly approved *additional*
capabilities through `anro_ktranslate_security_allowed_capabilities`.

## Managed files

Managed files are static configuration maintained in inventory/Git and rendered
by this role. A managed file supports raw text, YAML serialization, or JSON
serialization.

### Raw file

```yaml
anro_ktranslate_instances:
  - name: ktranslate-polling-site-a
    type: polling
    config: "{{ site_a_snmp_config }}"
    files:
      - name: auxiliary.conf
        source: managed
        destination: /etc/ktranslate/auxiliary.conf
        format: raw
        mode: "0640"
        read_only: true
        content: |
          # Additional non-SNMP application configuration.
          ...
```

### YAML file

The role can serialize arbitrary mappings/lists without understanding their
application semantics:

```yaml
files:
  - name: application.yaml
    source: managed
    destination: /etc/ktranslate/application.yaml
    format: yaml
    content:
      example_key: example_value
      nested:
        - one
        - two
```

For sensitive managed files, set `no_log: true` and use an appropriately
restrictive mode such as `"0600"`.

## URL device files

Use `source: url` when a device configuration is published as raw ktranslate
YAML over HTTP or HTTPS. The managed host downloads the file with
`ansible.builtin.get_url`, stores it in the instance configuration directory,
and mounts it like a managed file. TLS certificate validation is enabled by
default.

```yaml
anro_ktranslate_instances:
  - name: ktranslate-polling
    type: polling
    files:
      - name: auxiliary.yaml
        source: url
        url: https://config.example.com/ktranslate/auxiliary.yaml
        destination: /etc/ktranslate/auxiliary.yaml
        mode: "0644"
        read_only: true
```

URL downloads are fail-closed and staged before replacing active configuration.
If any configured download fails, the role fails before promoting downloaded
files, service reconciliation, or restart/signal processing. The running
container therefore keeps its complete last-known-good configuration. An
unchanged remote file is idempotent; changed content follows the file's `reload`
policy. Set `validate_certs: false` only for controlled test environments
where TLS certificate validation is intentionally unavailable.

## Instance SNMP configuration precedence

The role always owns `/etc/ktranslate/snmp.yaml` for every instance. Configuration
is assembled from three layers with deterministic precedence:

```text
instance config > URL configuration > anro_ktranslate_baseline_config
```

No source selector is required. Omitting both `url` and `config` produces the
role baseline, `config` alone overlays local values, `url` alone overlays remote
YAML, and defining both applies the local configuration last. Mappings merge
recursively and lists are replaced.

```yaml
anro_ktranslate_instances:
  - name: ktranslate-polling-url
    type: polling
    enabled: true
    url: https://config.example.com/site-a/snmp.yaml
    config:
      global:
        poll_time_sec: 30
    reload: signal
    reload_signal: USR2
```

The URL is downloaded to a hidden staging file and parsed before the active
configuration is rendered. A download or parse failure leaves the active
`snmp.yaml` unchanged. The role currently performs the merge through Ansible YAML
deserialization/serialization; preserving all ktranslate discovery-generated YAML
representations is tracked separately.

`/etc/ktranslate/snmp.yaml` is reserved by the role and must not also be declared
under `files`. Generic `files` remain available for additional application files.

## Nautobot device inventory (optional)

Uses the built-in Ansible REST client; no additional collection or Python
package is required. API pagination is handled on the controller.

```yaml
anro_ktranslate_nautobot_url: https://nautobot.example.com
anro_ktranslate_nautobot_token: "{{ vault_nautobot_token }}"
anro_ktranslate_instances:
  - name: ktranslate-traps-all
    type: traps
    nautobot_filter: ""
  - name: ktranslate-traps-site-a
    type: traps
    nautobot_filter: "location=site-a status=Active"
    config:
      trap:
        listen: "0.0.0.0:1162"
  - name: ktranslate-polling-site-b
    type: polling
    nautobot_filter: "location=site-b status=Active"
```

Omit `nautobot_filter` or set it to `null` to disable lookup. An empty string
queries all devices. Filter strings use whitespace-separated `key=value` pairs with Nautobot
version-specific filter names/values. Repeated keys are supported. Values are
URL-encoded automatically; literal whitespace in values is not supported. Filters inherit through instance
defaults and profiles; a scalar instance filter replaces the inherited filter.
Use a read-only API token stored in Vault. HTTPS is recommended and certificates are verified. HTTP is supported for
trusted test environments but transmits the token without encryption. No token is mounted into the container.

Nautobot supplies `devices.<name>.device_name` and `device_ip` (primary IPv4
without prefix length). Devices without primary IPv4 are skipped and counted;
duplicate eligible names fail. An empty successful result is allowed. Lookup
failures stop configuration before the active SNMP file is replaced.

Precedence is instance config > URL > baseline > Nautobot. Static device entries
outside the filter remain included; matching static fields override generated
fields. Polling still requires appropriate SNMP credentials and profiles. This
is inventory generation, not SNMP discovery. When Nautobot is enabled, the
normal YAML serializer is used instead of preserving the raw URL device block.
Changes are applied on role convergence using existing restart/reload behavior.

## External files and future configuration renderers

An external file is **not created or modified by this role**. It is an explicit
ownership seam for a future API, URL, Git, NetBox, or other renderer.

```yaml
anro_ktranslate_instances:
  - name: ktranslate-polling-site-a
    type: polling
    files:
      - name: auxiliary.yaml
        source: external
        host_path: /var/lib/ktranslate-config/site-a/auxiliary.yaml
        destination: /etc/ktranslate/auxiliary.yaml
        read_only: true
```

The external host file must exist when this role converges. Failing early is
intentional: otherwise Podman would fail later with an invalid bind mount.

The role records checksums for managed, URL, external, environment and unit
files in `.applied-checksums.yml` (root-only). State is committed only after
successful service activation and signal delivery. Failed actions are retried
on the next converge even when the files already match the desired content.
The first enabled converge after upgrading restarts the service once to establish
applied state and removes the legacy external checksum file.

For dynamic device inventory, `reload: signal` sends the configured signal for
in-place content changes. Atomic replacement of a bind-mounted file changes its
inode, so the role restarts the container instead to mount the new file.

A renderer that updates an external file between Ansible runs may also send the
same signal immediately; otherwise the role detects and reloads it on the next
Ansible converge.

This model supports a future architecture without adding API/authentication logic
to this role:

```text
Git / API / NetBox / URL
          |
          v
  config renderer
          |
          v
 external host file
          |
          v
 anro_ktranslate bind mount
          |
          v
 ktranslate container
```

## Dynamic device files and live reload

ktranslate can reload SNMP device inventory in a running container when it
receives `SIGUSR2`. Use `reload: signal` for files whose contents can change
without changing container topology or static runtime configuration.

### Ansible-managed dynamic device file

```yaml
anro_ktranslate_instances:
  - name: ktranslate-poll-router-001
    type: polling
    config: "{{ router_001_devices }}"
    reload: signal
    reload_signal: USR2
```

When the rendered content changes, the role keeps the existing container and
runs the equivalent of:

```text
docker kill --signal USR2 ktranslate-poll-router-001
```

### URL-published dynamic device configuration

Use this when Git/CI, a discovery classifier, NetBox integration, or another
renderer owns the device file:

```yaml
anro_ktranslate_instances:
  - name: ktranslate-poll-router-001
    type: polling
    url: https://config.example.com/ktranslate/router-001.yaml
    reload: signal
    reload_signal: USR2
```

The remote publisher owns the URL document; the role stages, parses, merges, and
renders the effective `snmp.yaml`, then reloads it according to instance policy.

Use `reload: restart` (the default) for configuration changes that require a new
process, mount topology changes, type-profile/MIB changes whose live-reload behavior
is not documented, or any file where signal safety is uncertain.

### Restart versus signal behavior

| Change | Result |
| --- | --- |
| Managed file with `reload: restart` changes | Container restart |
| External file with `reload: restart` checksum changes | Container restart |
| Managed file with `reload: signal` changes | Signal running container if inode unchanged; otherwise restart |
| External file with `reload: signal` checksum changes | Signal running container if inode unchanged; otherwise restart |
| Managed file is removed from desired state | Container restart |
| Environment or systemd runtime changes | Container restart |
| First deployment | Container starts with current files; no redundant signal |

If a restart and signal-bound file change occur in the same converge, the
restart wins and the signal is suppressed because the new process already reads
the current files.

## Network modes

Bridge is an explicit override. Bind the application to a reachable container address:

```yaml
network: bridge
ports:
  - "127.0.0.1:18082:8082/tcp"
ktranslate_args:
  prom_listen: "0.0.0.0:8082"
```

Host networking is the default:

```yaml
network: host
ports: []
```

The role rejects `ports` with `network: host`. Podman port publishing is not
applicable when the container shares the host network namespace. Multiple
host-network containers must also be configured so they do not bind the same
listener ports.

## Non-Prometheus example

The role does not need code changes when an instance uses a different ktranslate
format or sink. The instance supplies the authoritative command:

```yaml
anro_ktranslate_instances:
  - name: ktranslate-flow-site-a
    type: flow
    network: host
    ktranslate_args:
      prom_listen: null  # nulls out the prom_listen
      sinks: "kafka"     # sets the sink to kafka
      format: "flat_json"  # sets our output format to flat_json
      # Add the remaining flags/environment required by the pinned ktranslate
      # version and your Kafka deployment.
    environment: {}
    files: []
```

## Additional bind mounts

Use `files` for individual configuration files. Use `volumes` for generic bind
mounts such as profile directories:

```yaml
volumes:
  - source: /srv/ktranslate/profiles
    target: /etc/ktranslate/profiles
    read_only: true
```

## Reconciliation

With `anro_ktranslate_reconcile: true`, the role identifies stale systemd units
only when both conditions are true:

1. the unit name matches `anro_ktranslate_service_prefix-*.service`;
2. the unit contains the role-managed marker.

Stale units are stopped and disabled, stale containers are removed, and their
role-managed unit/config/environment artifacts are deleted. External files are
never deleted by this role.

## Recommended production workflow

A scalable deployment should keep discovery, approval/classification, and
polling assignment separate from this role's container lifecycle:

```text
Discovery shards
      |
      v
Candidate devices
      |
      v
Classification / approval / Git PR
      |
      v
Approved device inventory
      |
      v
Shard renderer
      |
      +--> router-001.yaml --> ktranslate-poll-router-001 --USR2-->
      +--> router-002.yaml --> ktranslate-poll-router-002 --USR2-->
      +--> switch-001.yaml --> ktranslate-poll-switch-001 --USR2-->
```

Use stable poller names rather than CIDRs in service names. Device assignments
can then move between shard files without renaming systemd services or Podman
containers. CPU, memory, restart/OOM, poll duration, and device-count metrics can
inform when inventory automation should split a shard; the role should continue
to deploy declared desired state rather than making autonomous scaling decisions.

## Security

- `anro_ktranslate_debug` defaults to `false`. Enabling it disables task-level
  secret masking for debug-controlled tasks and can expose credentials in logs.
  Enable it only in trusted test environments. Explicit managed-file `no_log`
  settings and argument-spec token masking remain independent.

- Podman environment files are mode `0600` under a root-only directory.
- Managed file modes are explicit and default to `0640`.
- Use `no_log: true` for managed file content that contains secrets.
- `command` and `extra_podman_args` are stored in the systemd unit and can be
  visible through process inspection; do not put credentials there.
- External files remain owned by their producing system or role.
- Bind-mount paths and instance names are validated before service changes.
- Podman is installed through the distribution package manager. The role does
  not enable Podman API sockets or manage system-wide container policy.

## Molecule
### Installation
Set up a Python virtual environment and install Ansible and Molecule by running python3 -m venv molecule-venv followed by source molecule-venv/bin/activate and pip install ansible-core molecule.
Create and Activate the Virtual Environment
- Open your terminal and create a dedicated folder for your project or go to your existing Ansible role directory.
- Create the virtual environment: 
```bash
python3 -m venv molecule-venv
```
- Activate the environment:
	- On Linux / macOS: source molecule-venv/bin/activate
	- On Windows (CMD/PowerShell): molecule-venv\Scripts\activate
Install Molecule and Dependencies
- Upgrade pip and setuptools inside the environment to ensure smooth installation:bash
```bash
python3 -m pip install --upgrade pip setuptools
```
- Install Molecule Documentation along with Ansible and optional linters or drivers (like Podman or Podman):
```bash
pip install ansible-core molecule "molecule-plugins[docker]" ansible-lint
````
Verify Installation
- Check that both Ansible and Molecule point to the virtual environment binaries:
```bash
molecule --version
ansible --version
````

### Molecule scenario responsibilities

- `default`: Rocky Linux 9, full functional integration and strict security.
- `ubuntu2404`: Ubuntu 24.04 installation, security and rendered lifecycle compatibility; no simulator or trap workloads.
- `security`: existing Ubuntu 22.04 strict-security scenario.

The former `rocky9` scenario is consolidated into `default`. Destroy any old
`rocky9` environment before applying this change to avoid conflicting names.

```bash
ansible-lint
molecule converge
molecule verify
molecule test
molecule test -s ubuntu2404
molecule test -s security
```

The Docker driver creates `ktranslate-rocky9`. Preparation delegates Docker
fixture creation to the controller from the managed inventory host, so a
Molecule host limit does not skip fixture creation. The sibling containers
`snmp-router01`, `snmp-router02`, and `ktranslate-fixture-http` join the dedicated
Docker network `ktranslate-molecule` (172.29.0.0/24). The Rocky host joins that
network too. Convergence rechecks fixture readiness in case preparation was skipped.
Only systemd-managed KTranslate workloads run in nested Podman,
sharing the Rocky host network namespace. Preparation checks real SNMP and HTTP responses.
The controller needs a local Docker daemon and the `community.docker` collection
(`ansible-galaxy collection install community.docker`).
The network name, subnet and ports must be free. Cleanup removes the peers and
network; do not run concurrent scenarios using the same container names.

Convergence deploys two pollers (local and URL-backed), a stdout trap receiver,
and a file trap receiver. Verification checks actual device-labelled metrics,
real SNMPv2c event payloads, host networking and file export after restart.
Idempotence runs before verification. Ubuntu retains disabled discovery lifecycle
rendering and transition checks without contacting SNMP devices.

After `molecule converge`, inspect the sibling Docker containers and the nested
Podman services:

```bash
docker ps
docker exec ktranslate-rocky9 podman ps
curl -fsS http://127.0.0.1:18082/metrics
curl -fsS http://127.0.0.1:18083/metrics
molecule login
```

Inside Rocky, traps use UDP 162 and the file receiver uses UDP 11621.
No discovery jobs execute in the default scenario. Recreate the scenario with
`molecule destroy` and `molecule converge` after changing outer Docker mappings.
Set `ANRO_KTRANSLATE_TEST_IMAGE` to a validated image digest for reproducibility.
Supporting images remain test-only mutable tags. SNMPv3 and OTLP coverage remain
follow-up work.

## Runtime ownership and guarded SNMP activation

Set `anro_ktranslate_runtime_uid` and `anro_ktranslate_runtime_gid` to the
actual effective UID/GID inside the pinned ktranslate image when discovery or
file output is enabled. Runtime directories use `0750`, not world-writable
permissions. Ensure the image process can traverse the parent directories.

Set `anro_ktranslate_snmp_validator_argv` to a **host-installed** validator
command (list of arguments) that accepts the candidate YAML filename as its
last argument and returns nonzero for invalid application configuration. The
role validates before promoting the candidate. An empty list disables this
optional application-level check; structural YAML checks still run.

After systemd activation the role checks Podman running state, retrying with
`anro_ktranslate_activation_retries` and
`anro_ktranslate_activation_delay`. On activation failure it restores the
previous `snmp.yaml` and attempts a restart, then fails the play. This is a
**limited rollback**, not a transaction across every managed file, unit, or
subsequent signal-based reload. For strict production health verification,
add a workload-specific readiness probe; Podman running does not imply healthy.

## Security hardening (opt-in)

Set `anro_ktranslate_security_strict: true` to reject mutable image tags,
write-enabled bind mounts, Podman socket mounts, arbitrary `extra_podman_args`,
and capabilities not present in `anro_ktranslate_security_allowed_capabilities`.
Use an image reference of the form `kentik/ktranslate@sha256:<digest>`.
This policy is disabled by default to avoid changing existing deployments.
For writable discovery/trap output, the dedicated runtime mount is still managed
by the role; set `anro_ktranslate_runtime_uid` and `_gid` appropriately.
The legacy `anro_ktranslate_default_volumes` mount is writable; override it
with an appropriate read-only mount or an empty list before enabling strict mode.
Do not put secrets in `extra_podman_args` or other systemd command arguments.

## Supported operating systems and testing

The role expects a running Podman Engine and systemd, provisioned separately.
Ubuntu 22.04 and 24.04 and Rocky Linux 9 are the intended deployment targets.
Active trap integration testing targets the default Rocky 9 scenario.
Rocky deployments must verify bind-mount SELinux labels on an enforcing host;
never disable SELinux to make a mount work. Nested Podman Molecule containers
are not a substitute for a real SELinux-enforcing host or VM.

Run `molecule test` for trap integration coverage.

## Discovery lifecycle (Podman + systemd)

Discovery is experimental and disabled for automatic activation by default.
Set `anro_ktranslate_discovery_enabled: true` only when testing discovery.
Disabled units remain manually startable by an administrator; this is not a security boundary.

Profiles and instances may declare `lifecycle.mode`: `persistent` (continuous,
`Restart=always`), `oneshot` (manually started service), or `timer` (systemd
scheduled one-shot). Polling and traps remain persistent; discovery defaults to
`oneshot` with `run_on_deploy: false`. Instance lifecycle mappings merge recursively over profile defaults.

```yaml
anro_ktranslate_instances:
  - name: ktranslate-discovery-site01
    type: discovery
    enabled: true
    lifecycle:
      mode: timer
      timeout_start_sec: 1800
      timer:
        on_boot_sec: "2min"
        on_unit_inactive_sec: "1h"
```

For manual discovery set `lifecycle.run_on_deploy: false` and use `systemctl start ktranslate-discovery-site01.service`
with `mode: oneshot`. With `run_on_deploy: true`, enabled one-shot
instances execute on first deployment and when restart-bound inputs change,
then record successful completion; unchanged converges do not rerun discovery.
The role fails if the generated launcher does not pass `bash -n`. In timer mode use `systemctl list-timers` to check the
schedule. `OnUnitInactiveSec` measures the interval after the prior run ends.
A timer never overlaps another active invocation of the same service.

**Completion contract:** upstream `-snmp_discovery_on_start=true` does not exit.
The role's finite launcher waits for `Discovery SNMP reloading:` in container
logs and a newly written, nonempty `snmp_out_file`, then stops Podman. Failure
or timeout fails the unit. This log/output contract must be verified against
pinned ktranslate images before production use. The runtime output remains
separate from the Git-managed SNMP configuration. Do not use
`snmp_discovery_min` with finite lifecycle modes.

The `default` Molecule scenario remains Rocky Linux 9. Run the additional
Ubuntu 24.04 Docker-driver/Podman-runtime scenario using
`molecule test -s ubuntu2404`. The `security` scenario uses Ubuntu 22.04.
