# Gossipper 0.1.60-rtcpmuxpatch2 — Operational Patterns

Operational and composition patterns for running Gossipper. Read
`SKILL.md` first; use this for the concrete how-to once you know what
you're doing.

Each section is self-contained — read only what you need.

## Run-profile JSON

Two shapes. Pick by launch form.

### When to use which

| Form | Launch | When |
|---|---|---|
| Direct CLI | `gossipper -sf … -rsa …` | One-shot or short scripted runs |
| Aliased JSON | `gossipper -config p.json -run-alias=<name>` | Multiple reproducible named runs from one file |
| Flat composite | `gossipper server -config flat.json` | Long-running management UAS + HTTP API, optionally with parallel client pools |

### Shape 1 — Aliased (root command)

```json
{
  "aliases": {
    "uac-local": {
      "scenario_file": "scenarios/basic_uac.xml",
      "remote_addr": "127.0.0.1:5060",
      "rate": 5,
      "max_concurrent": 50,
      "total_calls": 1000,
      "summary_json": "/var/log/gossipper/uac-local.summary.json",
      "extra_args": ["-trace_stat", "-fd", "5", "-trace_err", "-error_file", "/var/log/gossipper/uac-local.err"]
    },
    "uas-listen": {
      "scenario_name": "uas",
      "local_ip": "0.0.0.0",
      "local_port": 5060,
      "summary_json": "/var/log/gossipper/uas-listen.summary.json"
    },
    "hep-uas-correlated": {
      "scenario_file": "scenarios/uas_with_media.xml",
      "local_port": 5060,
      "hep_addr": "homer.internal:9060",
      "hep_capture_id": 9001,
      "hep_password": "secret",
      "log_otel_endpoint": "otel.internal:4317",
      "log_otel_proto": "grpc",
      "extra_args": ["-log_attr", "self_tag=gossipper-eu-prod-uas"]
    }
  }
}
```

Invoke: `gossipper -config file.json -run-alias=uac-local`.
List aliases: `gossipper -config file.json -list-aliases`.

### Shape 2 — Flat composite (`gossipper server`)

Single management profile **or** composite with `server` + `clients[]`.

```json
{
  "server": {
    "listeners": [
      {"transport": "udp", "local_ip": "0.0.0.0", "local_port": 5060},
      {"transport": "tcp", "local_ip": "0.0.0.0", "local_port": 5061}
    ],
    "scenario_name": "management",
    "api_addr": ":8080",
    "api_token": "<token>",
    "ui_data_dir": "/var/lib/gossipper/ui",
    "auth": {
      "type": "jwt",
      "sqlite_path": "/var/lib/gossipper/auth.db",
      "jwt_secret": "<secret>"
    },
    "hep_addr": "homer.internal:9060",
    "hep_capture_id": 9000,
    "summary_json": "/var/log/gossipper/server.summary.json"
  },
  "clients": [
    {
      "id": "uac-pool-a",
      "scenario_file": "scenarios/basic_uac.xml",
      "remote_addr": "10.0.0.10:5060",
      "rate": 10,
      "max_concurrent": 100,
      "total_calls": 0,
      "hep_capture_id": 9101,
      "summary_json": "/var/log/gossipper/uac-pool-a.summary.json"
    },
    {
      "id": "uac-pool-b",
      "scenario_file": "scenarios/basic_uac.xml",
      "remote_addr": "10.0.0.11:5060",
      "rate": 5,
      "total_calls": 0,
      "hep_capture_id": 9102
    }
  ]
}
```

`total_calls: 0` here IS unlimited (diverges from CLI `-m 0`, which is
literal zero). Each `clients[].id` is a label for HTTP-API operations.
Each client can carry its own `hep_capture_id` so analyze can split
traffic per pool.

### Merge order

1. `DefaultConfig()` baseline
2. JSON values (aliased or flat)
3. `extra_args[]` (prepended to argv)
4. Real CLI argv (latest token wins)

Relative paths in `scenario_file` / `injection_file` resolve against
the JSON file's directory, not the cwd.

### Role inference

| Signal | Inferred role |
|---|---|
| `listeners[]` present, or top-level `server`, or `api_addr`, or `scenario_name=management\|uas` | management / server |
| `scenario_name=uac` + `remote_addr` | load / client |

Force explicitly with `"role": "management" \| "server" \| "load" \| "client" \| "uac"` (flat form only).

### Supported JSON keys

Use these directly. Flags **not** in this list go via `extra_args[]`.

```
scenario_file        scenario_name        service              transport
local_ip             local_port           listeners[]          remote_addr
auth_username        auth_password        rate                 max_concurrent
total_calls          users                hep_addr             hep_capture_id
hep_password         hep_raw_rtcp         hep_homer_lake_rtcp  send_media_report
summary_json         trace_msg            stat_period          injection_file
ip_field             log_otel_endpoint    log_otel_proto       log_otel_insecure
api_addr             api_token            auth.type            auth.sqlite_path
auth.jwt_secret      server               id                   ui_data_dir
extra_args[]         role (flat only)
```

Anything else — `-tls_*`, `-cmd_*`, `-health_*`, `-record_wav_dir`,
`-log_attr`, etc. — goes in `extra_args[]`.

## 3PCC peer file

Format: CSV, one peer per line, semicolon-delimited.

```
master;192.168.1.10:6000
slave;192.168.1.11:6000
```

### Wiring

Each gossipper instance is launched with:

```bash
# master
gossipper -sf 3pcc_master.xml \
  -cmd_peers peers.txt \
  -cmd_name master \
  -cmd_listen_port 6000 \
  -rsa <party_a_host:5060>

# slave
gossipper -sf 3pcc_slave.xml \
  -cmd_peers peers.txt \
  -cmd_name slave \
  -cmd_listen_port 6000 \
  -rsa <party_b_host:5060>
```

`-cmd_name` must match a row's first field. `-cmd_listen_port` must
match the port in that row.

### Startup order

**Slaves first.** Master begins connecting immediately on start; if no
peer is listening, it fails the run with `scenario_error` or sits in a
retry loop depending on scenario semantics. Orchestrate slaves to
listen, then start master.

### Multi-slave

```
master;192.168.1.10:6000
slave-a;192.168.1.11:6000
slave-b;192.168.1.12:6000
```

Each slave instance uses its own `-cmd_name`. The master scenario's
`sendCmd dest="<name>"` and `recvCmd from="<name>"` reference by name.

### Peer file location

Same file deployed to every host (rsync, configmap, or NFS). Easier
than per-host divergence — gossipper picks the matching row by
`-cmd_name`.

## `pcap2scenario` workflow

Convert a captured SIP flow to paired UAC/UAS XML:

```bash
gossipper pcap2scenario \
  -in capture.pcap \
  -out-uac uac.xml \
  -out-uas uas.xml
```

### Output characteristics

- Two XML files: one UAC-perspective, one UAS-perspective
- Timing extracted from PCAP timestamps as `<pause milliseconds="..."/>`
- Generated headers may be verbose or include capture-specific values
  that don't generalize
- Partial-support features may be emitted that gossipper rejects at
  load time

### Loop

Don't run produced XML directly. Hand off to gossipper-build for
cleanup:

1. `gossipper pcap2scenario` → raw `uac.xml` / `uas.xml`
2. gossipper-build cleans up: CDATA, timing tuning, header
   generalization, partial-support feature trimming, top-of-file
   comment block
3. Back to this skill to run the cleaned scenario

This skill invokes the conversion. Build owns the cleanup. The user
or orchestrating agent stitches the loop.

## Loopback smoke run

Catches gossipper-specific XML loader complaints that build's
well-formedness check doesn't surface (e.g., unsupported keyword
combinations, attribute value validation, scenario-graph reachability).

```bash
gossipper -sf scenario.xml -sn uas
```

Binds locally and starts the UAS listener; the scenario goes through
gossipper's stricter XML loader during startup. Send `SIGINT` (Ctrl-C)
to exit cleanly once you see it bound. Load-time errors surface
immediately as stderr output with exit code 1.

### When to use

- After every fresh authoring by build (first-use check)
- After every `pcap2scenario` output cleanup
- After non-trivial scenario edits

Not needed on subsequent runs of an unchanged scenario.

### Failure signals

Exit 1 + a `scenario_error` or `parse_error` in stderr → hand back to
build. Successful bind (no immediate exit, listener active) → scenario
passes the loader, safe to run for real. Ctrl-C to release the port.

## HEP / OTEL correlation wiring

Two channels Gossipper emits that join with downstream systems. For
autonomous use (Cowork, scheduled runs), wire both with shared
identifiers.

### HEP3 → HOMER / heplify-server / qryn

```bash
gossipper -sf scenario.xml -rsa ... \
  -hep_addr homer.internal:9060 \
  -hep_capture_id 9001 \
  -hep_password <pw>
```

- `-hep_capture_id` is the filter key in HOMER/qryn. **Use a distinct
  integer per run.**
- Default port `9060`.
- Default behavior: SIP signaling mirrored; RTCP aggregated every 5s.
  No packet-level RTP unless `-hep_raw_rtcp` (high volume — careful).
- `-hep_homer_lake_rtcp` switches RTCP encapsulation for HOMER lake
  mode.

### OTEL → OTLP receiver

```bash
gossipper -sf scenario.xml -rsa ... \
  -log_otel_endpoint otel.internal:4317 \
  -log_otel_proto grpc \
  -log_attr self_tag=gossipper-eu-prod-run-20260520
```

- `-log_attr` is repeatable. `self_tag=<id>` becomes a resource attr
  on every event.
- For TLS-free receivers add `-log_otel_insecure`.
- Use `http` protocol if your receiver doesn't speak gRPC.

### Autonomous-run identifier pattern

For Cowork-scheduled or batch runs, bake a single run ID into both
channels:

```
RUN_ID=gossipper-${region}-$(date -u +%Y%m%dT%H%M%SZ)
CAPTURE_ID=$(( 9000 + RUN_INDEX ))   # numeric for HEP

gossipper -sf ... \
  -hep_capture_id ${CAPTURE_ID} \
  -log_attr self_tag=${RUN_ID} \
  -log_attr capture_id=${CAPTURE_ID}
```

Analyze can then pivot across HEP traffic in HOMER, OTEL events in
the OTLP backend, and the local summary JSON / call-records JSONL —
all keyed by the same `RUN_ID` + `CAPTURE_ID`.

### Joining downstream

| Channel | Join key | Where |
|---|---|---|
| Summary JSON ↔ HEP in HOMER/qryn | `hep_capture_id` + time window | ClickHouse `hep_proto_1_default` rows by `capture_id` |
| Summary JSON ↔ OTEL events | `self_tag` resource attr | OTLP backend filter |
| Call records ↔ HEP | Call-ID (extracted from `gossipper_call_record_v1`) | HOMER session-by-callid |

## Health thresholds

When the user or analyze provides threshold values, wire `-health_*`
flags. On clean shutdown gossipper compares final summary metrics
against thresholds; breach → exit code 2.

### Common threshold sets

For a SOC/NOC synthetic monitor:

```bash
gossipper -sf ... \
  -health_min_success_ratio 0.99 \
  -health_max_p99_invite_rtt_ms 500 \
  -health_min_calls_completed 100
```

For a soak / capacity check:

```bash
gossipper -sf ... \
  -health_min_success_ratio 0.95 \
  -health_max_failure_ratio 0.05
```

### Important boundaries

- This skill **sets** the flags. It does not decide threshold values —
  those come from analyze or the user.
- Breach is computed at summary finalization (clean shutdown only).
- Exit 2 is the orchestrator signal: "completed, but unhealthy."
- For run-profile JSON, put threshold flags in `extra_args[]` —
  they're not first-class JSON keys.

## systemd unit pattern

For `gossipper server` as a long-running service:

```ini
[Unit]
Description=Gossipper SIP load generator / management server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=gossipper
Group=gossipper
WorkingDirectory=/usr/local/gossipper
ExecStart=/usr/local/bin/gossipper server -config /etc/gossipper/server.json
Restart=on-failure
RestartSec=5s

# Port 5060 as non-root
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE

# Hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/log/gossipper /var/lib/gossipper

# Graceful drain on stop
KillSignal=SIGINT
TimeoutStopSec=60s

[Install]
WantedBy=multi-user.target
```

### Key choices

- `KillSignal=SIGINT` + `TimeoutStopSec=60s` → graceful drain on
  `systemctl stop`. Without these, systemd's default `SIGTERM` → wait
  → `SIGKILL` will lose summary JSON on the hard kill.
- `CAP_NET_BIND_SERVICE` allows port 5060 as non-root user.
- `ReadWritePaths` constrains writable directories.

## Docker (no published image)

Gossipper publishes no Docker image. Recipe stub:

```dockerfile
FROM golang:1.22-alpine AS build
RUN apk add --no-cache git build-base
WORKDIR /src
RUN git clone --depth 1 --branch 0.1.41 https://github.com/sipcapture/gossipper.git .
RUN CGO_ENABLED=0 go build -o /out/gossipper ./cmd/gossipper

FROM alpine:3.20
RUN apk add --no-cache ca-certificates libcap && \
    setcap 'cap_net_bind_service=+ep' /usr/local/bin/gossipper || true
COPY --from=build /out/gossipper /usr/local/bin/gossipper
WORKDIR /work
EXPOSE 5060/udp 5060/tcp 8080/tcp
ENTRYPOINT ["/usr/local/bin/gossipper"]
```

Stop signal: `STOPSIGNAL SIGINT` if running as `gossipper server` so
container stop drains gracefully.

For builds with `audio` or `pdf` tags, switch base to a Debian variant
with `portaudio-dev` / Chromium installed; alpine doesn't carry these
cleanly.

## Deployment notes

### Package layout

Upstream convention installs to `/usr/local/gossipper/` with binary
in `/usr/local/bin/gossipper`. Config at `/etc/gossipper/`. Outputs
typically `/var/log/gossipper/`. UI data at `/var/lib/gossipper/ui/`.

### Port 5060 non-root

`CAP_NET_BIND_SERVICE` is enough — gossipper uses normal sockets, not
raw. `CAP_NET_RAW` is **not** required.

### Disk footprint for long soaks

| Output | Growth rate (rough) |
|---|---|
| `-summary_json` | Fixed (one final write) |
| `-trace_stat` `*_stats.log` | ~1 KB per `-fd` interval row |
| `-trace_screen` `*_screen.log` | ~200 B per interval row |
| `-trace_rtt` `*_rtt.log` | ~80 B per completed call |
| `-call_records_jsonl` | ~500 B – 2 KB per completed call |
| `-trace_msg` `*_message.log` | High — full SIP send/recv |
| `-record_wav_dir` | ~64 KB / sec of call audio per call (mono PCM) |

For multi-day soaks, omit `-trace_msg` and `-record_wav_dir` unless
specifically needed. Rotate the others externally (logrotate).

### Output directory layout (recommended)

```
/var/log/gossipper/
├── <run_id>/
│   ├── summary.json
│   ├── trace_stats.log
│   ├── trace_screen.log
│   ├── trace_rtt.log
│   ├── call_records.jsonl
│   └── error.log
```

Pass `<run_id>` as the directory portion of each `-*` path flag.
Analyze consumes the whole directory.

### Concurrency / multi-instance

Single-host multiple gossipper instances: each needs its own
`-local_port` (or a different bind IP) and its own output paths. The
HTTP API at `-api_addr :8080` conflicts across instances — give each
a unique port if all need API access.
