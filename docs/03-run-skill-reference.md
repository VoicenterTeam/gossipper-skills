# gossipper-run — Scenario Execution Reference

Read `01-gossipper-foundations.md` first. This document covers everything
needed to invoke and operate gossipper, audited against `internal/cli/config.go`
and `docs/cli.md` / `docs/run-profile.md` on Gossipper 0.1.60-rtcpmuxpatch2.

## Subcommand routing

`gossipper` routes on the first argv token:

| Token | Purpose |
|---|---|
| *(none)* | Run scenario via root flags (default `-sn uac`) |
| `sipp` | Same as none; uses SIPp-oriented `-h` text |
| `shell` / `cli` | Line-oriented interactive shell (`set`, `wizard`, `hint`, `run`) |
| `tui` | Full-screen terminal launcher/runtime UI |
| `-interactive` (root flag) | Same as `tui` |
| `server` | Management mode (SIP UAS + HTTP API). Systemd form: `server -config <flat.json>` |
| `auth user-add -config … -username … -password …` | Create Control-UI user in SQLite DB referenced by JSON `auth.sqlite_path` |
| `pcap2scenario` | Convert PCAP → paired UAC/UAS scenarios |
| `report-html -in summary.json -out report.html` | Rebuild HTML from a summary JSON |
| `summary-to-pdf -in report.html -out report.pdf` | HTML → PDF via embedded chromedp (`-tags pdf`) or Chromium in `$PATH` |
| `profile` / `-h` | Print run-profile flag summary |
| `-version` | Print build version (handled before subcommand routing) |
| `ui …` / `worker …` | Admin-console entry (per 0.1.41 CHANGELOG `ui_data_dir`) |

`gossipper -h` lists subcommands only. `gossipper sipp -h` lists the
SIPp-compatible flag set. `gossipper server -h` lists management/API flag
groups.

## CLI flags by group

Source of truth: `internal/cli/config.go`. All flags take single-dash form
(e.g. `-sf`, not `--sf`).

### Scenario / engine

| Flag | Default | Purpose |
|---|---|---|
| `-sf <path>` | — | Path to scenario XML |
| `-sn <name>` | `uac` | Built-in: `uac`/`uas`/`management`/`invite_media`/`invite_media_early`/`invite_media_early_180` |
| `-s <service>` | `service` | Value of `[service]` keyword |
| `-t <mode>` | `u1` | Transport mode (see below) |
| `-i <ip>` | `0.0.0.0` | Local bind IP |
| `-p <port>` | `0` | Local bind port (auto-5060 in server mode) |
| `-rsa <host:port>` | — | Remote SIP address (UAC only) |
| `-users <n>` | `1` | Logical users (with User-scoped variables) |
| `-base_cseq <n>` | `1` | Starting CSeq number |

### Transport modes (`-t`)

| Mode | Role |
|---|---|
| `u1` | UAC/UAS UDP shared socket |
| `un` | UAC UDP per-call (use `-max_socket`) |
| `ui` | UDP multi-IP (partial M3); needs `-inf`, optional `-ip_field` |
| `s1` / `sn` | UAS UDP aliases (map to u1/un — **DO NOT enable TLS**) |
| `t1` / `tn` | TCP shared / per-call (reconnect only on t1) |
| `l1` / `ln` | TLS shared / per-call |
| `cl` / `cln` | Client TLS aliases (→ l1 / ln) |
| `sl` | Server TLS alias (→ l1; needs cert/key) |

Case-insensitive; invalid values rejected at parse.

### Rate / volume / soak

| Flag | Default | Purpose |
|---|---|---|
| `-r <cps>` | `1` | Call rate |
| `-rp <ms>` | `1000` | Rate period — actual CPS = `r × 1000/rp` |
| `-l <max>` | `1` | Max concurrent calls |
| `-m <total>` | `1` | Total calls. **`-m 0` (soak) must be explicit** |
| `-rate_scale <f>` | `1.0` | Runtime multiplier (TUI `*`/`/`) |
| `-rate_increase <f>` | `0` | Ramp step |
| `-rate_interval <ms>` | `1000` | Ramp cadence |
| `-rate_max <f>` | `0` | Cap on ramped rate (0 = no cap) |
| `-timeout_global <sec>` | `0` | Wallclock kill (0 = off) |
| `-pause_ms <ms>` | `1000` | Default for `<pause>` without `milliseconds=` |
| `-recv_timeout_ms <ms>` | `5000` | Per-recv default timeout |
| `-recv_bye_timeout_ms <ms>` | `90000` | Recv-after-BYE timeout (0 = use only `-recv_timeout_ms`) |

### Socket / TLS

| Flag | Notes |
|---|---|
| `-max_socket <n>` | Valid only for `un/tn/ln/cln` |
| `-max_reconnect <n>` + `-reconnect_sleep <ms>` + `-reconnect_close` | Valid only for `t1/l1/cl/sl` |
| `-tls_cert <path>` / `-tls_key <path>` | Required for TLS UAS |
| `-tls_ca <path>` | UAC peer verification |
| `-tls_skip_verify` | Default **`true`** — flip to `false` for prod |

### Multi-IP / injection

| Flag | Notes |
|---|---|
| `-inf <csv>` | Required with `-t ui` |
| `-ip_field <idx>` / `-ipfield <idx>` | -1 = use `-i`; rejected for `t1/tn/u1/un/s1/sn/sl` |
| `-infindex <file> <field>` | Builds `<file>.gossipper.idx.<field>.json` for `lookup` action |

### SIP identity / auth

| Flag | Default | Notes |
|---|---|---|
| `-au <user>` | = `-s` | Auth username |
| `-ap <pass>` | `password` | Auth password |
| `-sip_from` | — | Custom From for `[trunk_from]` keyword |
| `-sip_pai` | — | P-Asserted-Identity for `[trunk_pai]` |
| `-sip_provider` | — | For `[trunk_provider]` |
| `-sip_extra_header "Name: value"` | repeatable | Adds headers; `[trunk_extra]` |

### 3PCC

| Flag | Notes |
|---|---|
| `-cmd_name <id>` | This peer's name in peer map |
| `-cmd_peers <file>` | CSV `name;host:port` per line |
| `-master <id>` | Shorthand: master peer name |
| `-slave <id>` | Shorthand: slave peer name |
| `-slave_cfg <file>` | Slave config bundle |

Slave's first scenario step must be `recvCmd`.

### Trace files (siblings of `-message_file`)

| Flag | Companion | Suffix | Cadence |
|---|---|---|---|
| `-trace_msg` | `-message_file <path>` | `_msg.log` (set by `-message_file`) | per-message |
| `-trace_shortmsg` | derived | `_short.log` | per-message |
| `-trace_counts` | derived | `_counts.log` | `-fd` seconds |
| `-trace_stat` | derived (auto-on with `-fd`) | `_stats.log` | `-fd` seconds |
| `-fd <sec>` | — | (cadence for stats/screen) | — |
| `-trace_rtt` | derived (auto-on with `-rtt_freq`) | `_rtt.log` | every `-rtt_freq` calls |
| `-rtt_freq <calls>` | default `200` | — | — |
| `-trace_screen` | `-screen_file <path>` | `_screen.log` | `-fd`; `SIGUSR1` forces snapshot |
| `-trace_err` | `-error_file <path>` (auto-enables) | `_err.log` | on error |
| `-trace_error_codes` | derived | `_error_codes.log` | on unexpected codes |
| `-trace_logs` | `-log_file <path>` (auto-enables) | `_logs.log` | per `<log>` action |
| `-stat_period <Go-duration>` | — | stderr | every interval (e.g. `5s`); 0 = off |

Auto-enable rules: `-fd` enables `-trace_stat`; `-rtt_freq` enables
`-trace_rtt`; `-message_file` enables `-trace_msg`; `-error_file` enables
`-trace_err`; `-log_file` enables `-trace_logs`.

### Structured event logging (OTLP / JSONL / stdout)

| Flag | Default | Notes |
|---|---|---|
| `-log_stdout` | off | Mirror events to stdout |
| `-log_file_jsonl <path>` | — | JSON Lines per event |
| `-log_otel_endpoint <host:port\|URL>` | — | OTLP target |
| `-log_otel_proto grpc\|http` | `grpc` | Protocol |
| `-log_otel_insecure` | false | TLS off |
| `-log_otel_header k=v` | repeatable | Custom OTLP headers |
| `-log_attr k=v` | repeatable | Resource attribute (e.g. `self_tag=NYC02`) |
| `-log_buffer_size <n>` | `16384` | Ring buffer; drop-oldest on overflow |
| `-log_level debug\|info\|warn\|error` | `info` | |

Resource defaults: `service.name=gossipper`, `service.version=<build>`,
`gossipper.role=client|server`.

### HEP / Homer mirror

| Flag | Notes |
|---|---|
| `-hep_addr <host:port>` | UDP HEP3 target (HOMER default 9060) |
| `-hep_capture_id <uint>` | Synthetic-traffic node ID — use to filter synthetic vs production in HOMER/qryn |
| `-hep_password <str>` | Shared collector password |
| `-hep_raw_rtcp` | Binary RTCP SR on HEP type 5 every 5s |
| `-hep_homer_lake_rtcp` | JSON RTCP body on HEP type 5 every 5s (takes precedence) |
| `-send_media_report` | Requires one of the two RTCP flags unless `mediasink` extension registered |

Current HEP MVP exports SIP signaling + aggregate RTCP only. Packet-level
RTP/RTCP mirror is deferred per `docs/media-roadmap.md`.

### Media (RTP/SRTP/TURN)

| Flag | Notes |
|---|---|
| `-media_srtp` | Enable SDES + DTLS-SRTP |
| `-media_reject_srtp` | Reject peer SRTP offers |
| `-turn_server <host:port>` + `-turn_user`/`-turn_pass`/`-turn_realm` | UDP TURN for ICE `typ relay` |
| `-pcap-link auto\|ethernet\|linux_sll\|linux_sll2\|raw\|null\|loop\|ipv4\|ipv6\|<DLT-num>` | PCAP link layer for `play_pcap_*` |
| `-record_wav_dir <dir>` | Run-wide call recording |
| `-record_wav_duplex` | Stereo L=sent / R=received |
| `-call_records_jsonl <path>` | Per-call JSON records (`gossipper_call_record_v1`) |

### Standalone RTP (no SIP engine)

| Flag | Default | Notes |
|---|---|---|
| `-rtp_send` | off | Standalone RTP sender — no SIP |
| `-rtp_addr <host:port>` | — | Required with `-rtp_send` |
| `-rtp_pt <int>` | `0` | PCMU |
| `-rtp_codec` | `PCMU/8000` | Codec descriptor |
| `-rtp_freq <ms>` | `20` | Packet interval |
| `-rtp_dur <ms>` | `0` | Run-until-interrupted with 0 |
| `-rtp_ch <n>` | `1` | Channels |

### Output / summary / health

| Flag | Notes |
|---|---|
| `-summary_json <path>` | Summary JSON file (`gossipper_summary_v1`) |
| `-summary_html <path>` | Standalone offline HTML (no CDN) |
| `-health_min_success_ratio <0..1>` | Threshold; breach → exit 2 |
| `-health_max_failed_calls <n>` | 0 = any failure fails health |
| `-health_max_timeouts <n>` | |
| `-health_max_rtcp_fraction_lost <0..1>` | |
| `-health_max_rtcp_jitter_ts <int>` | **RTP timestamp units, not ms** |
| `-health_min_rtp_packets_recv <n>` | Total floor |
| `-health_min_rtp_packets_recv_per_call <n>` | Per-call floor |

Threshold *values* are owned by gossipper-analyze or directly by the user.
This skill knows how to wire them, not what they should be.

### HTTP management API / admin console

| Flag | Notes |
|---|---|
| `-api_addr <addr>` | Auto `:8080` in `gossipper server` |
| `-api_token <str>` | Legacy Bearer auth |
| `-ui_data_dir <dir>` | Enables `/api/v2/*`; auto-disables `/api/v1/*` unless `-legacy_api_v1=true` |
| `-legacy_api_v1` | Force-keep v1 alongside v2 |

### Profiling

| Flag | Notes |
|---|---|
| `-pprof <addr>` | Go pprof HTTP server (e.g. `:6060`) |
| `-cpuprofile <path>` | Write CPU profile to file |
| `-memprofile <path>` | Write memory profile to file |

### Run-profile bootstrap

| Flag | Where |
|---|---|
| `-config <path>` | Root-only: aliased run-profile JSON |
| `-run-alias <name>` | Root-only: pick alias from `-config` |
| `-list-aliases` | Root-only: print aliases and exit 0 |
| `-config <path>` (server form) | `gossipper server -config <flat.json>` — different JSON shape |

Mutually exclusive paths enforced in `Parse`.

## Run-profile JSON

Two shapes exist; pick based on launch form.

### Form 1: Aliased — for root command

```json
{
  "aliases": {
    "uac-local": {
      "scenario_file": "scenarios/basic_uac.xml",
      "remote_addr": "127.0.0.1:5060",
      "rate": 5,
      "max_concurrent": 50,
      "total_calls": 1000,
      "summary_json": "/var/log/gossipper/summary.json",
      "extra_args": ["-trace_stat", "-fd", "5"]
    },
    "hep-uas-listen": { ... }
  }
}
```

Use: `gossipper -config file.json -run-alias=uac-local`. List with
`-list-aliases`.

### Form 2: Flat — for `gossipper server -config`

Single profile (management OR load) or composite:

```json
{
  "server": {
    "listeners": [
      {"transport": "udp", "local_ip": "0.0.0.0", "local_port": 5060},
      {"transport": "tcp", "local_ip": "0.0.0.0", "local_port": 5061}
    ],
    "scenario_name": "management",
    "api_addr": ":8080",
    "ui_data_dir": "/var/lib/gossipper/ui"
  },
  "clients": [
    {
      "id": "uac-pool-a",
      "scenario_file": "scenarios/basic_uac.xml",
      "remote_addr": "10.0.0.10:5060",
      "rate": 10,
      "total_calls": 0
    }
  ]
}
```

**Role inference**: `listeners[]` present, top-level `server`, `api_addr`,
or `scenario_name=management|uas` → management role. Otherwise
`scenario_name=uac` + `remote_addr` → load role. Force with
`"role":"management"|"server"|"load"|"client"|"uac"`.

### Merge order

`DefaultConfig()` → JSON → `extra_args` (prepended) → real CLI argv
(latest token wins). Relative `scenario_file`/`injection_file` resolved
against JSON dir.

### Supported JSON keys (snake_case)

`scenario_file`, `scenario_name`, `service`, `transport`, `local_ip`,
`local_port`, `listeners[]` (management only), `remote_addr`,
`auth_username`, `auth_password`, `rate`, `max_concurrent`, `total_calls`,
`users`, `hep_addr`, `hep_capture_id`, `hep_password`, `hep_raw_rtcp`,
`hep_homer_lake_rtcp`, `send_media_report`, `summary_json`, `trace_msg`,
`stat_period`, `injection_file`, `ip_field`, `log_otel_endpoint`,
`log_otel_proto`, `log_otel_insecure`, `api_addr`, `api_token`,
`auth.{type,sqlite_path,jwt_secret}`, `server` (bool or composite object),
`id`, `ui_data_dir`, `extra_args[]`, `role` (flat only).

Flags not in this list go via `extra_args`.

### Bundled run-profiles

| File | Aliases |
|---|---|
| `testdata/run-profiles/example.json` | `hep-uas-listen`, `uac-local` |
| `testdata/run-profiles/hep-scripts.json` | Homer-Lake / raw-RTCP / short-JSON UAC variants |

`examples/gossipper-management.json` → installed as `etc/gossipper-server.json`.
`examples/gossipper-uac.json` → installed as `etc/gossipper-client.json`.
`examples/gossipper-hybrid.json` → composite (3 listeners + 3 clients).

## Execution model

- **One-shot** by default (`-m N`); **soak** via explicit `-m 0`.
- `-timeout_global <sec>` is a wallclock kill on the whole process.
- Concurrency: Go goroutines per call inside `engine.Engine`. Hybrid
  composite: multiple engines in parallel goroutines.
- **Graceful shutdown**: TUI `q` or `SIGINT` drains active calls.
- **`SIGUSR1`** forces an immediate `-trace_screen` snapshot.
- **Live scenario reload**: `PUT /api/v1/scenario?apply=true` or
  `POST /api/v1/scenario/apply`. In-flight calls keep their snapshot;
  new dialogs use the updated scenario. Allowed while `active_calls > 0`.
  Mode (client/server) cannot change without process restart. Built-in
  `-sn` scenarios cannot be PUT — use `POST /apply` with XML body.
- **Pause**: `POST /api/v1/control {"paused":true}`; per-engine via
  `clients[]`.
- **Dynamic clients**: `POST /api/v1/clients` adds UAC engines at runtime —
  only in management mode + `-api_addr`.

## HTTP management API

Same listener as `/`. JSON; errors `{"error":"..."}`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Liveness |
| GET | `/api/v1/stats` | Engine stats; `{"multi":true,"engines":[…]}` in hybrid |
| GET / PUT | `/api/v1/scenario` | Read/write scenario XML (primary engine); `PUT ?apply=true` hot-reloads |
| POST | `/api/v1/scenario/apply` | Apply XML body or file-backed; allowed during `active_calls > 0` |
| GET / POST | `/api/v1/control` | Rate + paused; POST applies to all engines in multi |
| GET / POST | `/api/v1/transports` | Listener toggles + UAC client rows |
| GET / POST / DELETE | `/api/v1/clients` | List + start/stop dynamic UAC engines |
| GET | `/api/v1/auth/status` | `{"auth":"none"\|"internal"}` |
| POST | `/api/v1/auth/login` | username/password → JWT (when internal auth on) |
| GET (WS) | `/api/v1/live` | Periodic JSON frames (~750ms): `stats`/`control`/`transports`/`ts` |
| `/api/v2/*` | — | Admin console; mounted with `-ui_data_dir`; `/api/v1` auto-disabled unless `-legacy_api_v1=true` |

**Auth options**:
- Internal JWT: configure `auth.type=internal`, `auth.sqlite_path`,
  `auth.jwt_secret` (≥16 chars) in JSON; create users via
  `gossipper auth user-add`. Token via `Authorization: Bearer …` or
  WS `?token=…`.
- Legacy `-api_token` Bearer (accepts same header).
- **Neither configured = wrapped routes are OPEN.** Trusted networks only.

## Deployment patterns

### Local one-shot via Claude Code

```
gossipper -sf my.xml -rsa 10.0.0.1:5060 -r 5 -l 50 -m 100 \
  -summary_json /tmp/run.json -trace_stat -fd 5
```

Exit code = pass/fail. Single binary, no daemon, no state.

### Long-running management mode (systemd)

Install package, edit `/usr/local/gossipper/etc/gossipper-server.json`,
enable + start `gossipper-server.service`. API at `:8080`. Reload scenarios
without restart via API.

### Hybrid composite (one process, multiple engines)

Use `examples/gossipper-hybrid.json` as template. Composite stats:
`GET /api/v1/stats` returns `{"multi":true,"engines":[…]}`. Listener
toggles and scenario PUT target primary management engine only; rate/pause
control applies to all engines.

### Scheduled autonomous (Cowork)

Cowork runs `gossipper -sf … -summary_json … -call_records_jsonl …`
on a schedule. Outputs are picked up by the gossipper-analyze skill.
Use `-log_attr self_tag=<region-id>` for cross-run correlation.

### Multi-region synthetic mesh

Either 3PCC peer map across regions, OR one composite `gossipper server`
per region with its own systemd unit. No native cross-host coordinator
beyond 3PCC.

## Exit codes

- `0` — success or `-list-aliases` printed.
- `1` — generic error: parse, runtime, transport, scenario.
- `2` — `-health_*` threshold breach when summary finalizes.

## Signals

- `SIGINT` — graceful drain of active calls, then exit.
- `SIGUSR1` — force immediate `-trace_screen` snapshot.
- TUI `q` (client mode) — same as `SIGINT`.

## Runtime gotchas

- **`-m 0` MUST be explicit** for soak. Parser rejects implicit zero.
- **`-fd`, `-rtt_freq`, `-message_file`, `-error_file`, `-log_file`
  auto-enable their respective `-trace_*` flag.** Don't set both.
- **`-t s1`/`sn` are UAS UDP aliases, NOT TLS.** Use `l1`/`sl` for TLS UAS.
- **`-tls_skip_verify` defaults to `true`.** Lab default — flip for prod.
- **Built-in `-sn` scenarios can't be PUT** via `/api/v1/scenario`. Use
  `POST /api/v1/scenario/apply` with XML body to override.
- **Mode switch (client↔server) requires process restart.** Live reload
  works for content changes only.
- **Hybrid composite stats are per-engine.** `POST /api/v1/control` is
  fan-out; scenario PUT and listener toggles target primary engine only.
- **Dynamic-clients API requires management mode + `-api_addr`.**
  Load-only flat JSON doesn't expose it.
- **No native Prometheus endpoint.** Scrape `/api/v1/stats` or run a
  sidecar exporter.
- **`-api_token` and internal auth both absent → API is OPEN.** Don't
  expose beyond VPN/trusted network without auth configured.
- **Build a Docker image yourself.** No published image.
- **No CAP_NET_RAW needed, but port 5060 needs CAP_NET_BIND_SERVICE**
  for non-root.

## Operational workflow recommendation

1. Decide invocation form: local one-shot CLI, management server with API,
   or hybrid composite.
2. For local CLI: stitch scenario path + `-rsa` + rate/volume + output flags.
   Use `-summary_json` always — analyze skill needs it.
3. For management/hybrid: start from `examples/gossipper-*.json`, edit for
   environment, install via systemd unit.
4. Set `-log_attr self_tag=<id>` for cross-region runs so analyze can
   correlate OTLP events.
5. Set `-hep_addr` if integration with HOMER/qryn is needed, plus a
   distinctive `-hep_capture_id` so synthetic is filterable from
   production HEP.
6. Wire `-health_*` thresholds when the analyze skill or user provides
   values — exit code 2 then signals breach for orchestrators.
7. Validate scenario by running `-m 1` first; iterate.
8. Hand off output paths + correlation IDs to gossipper-analyze.
