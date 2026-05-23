# Gossipper 0.1.60-rtcpmuxpatch2 — CLI Reference

Authoritative source for the `gossipper -h` surface and subcommand
routing. Read `SKILL.md` first; come here for flag-level detail.

All flags are single-dash form (`-sf`, not `--sf`). Source of truth:
`internal/cli/config.go` (the long `Parse` function).

## Subcommand routing

`gossipper` routes on the first argv token.

| Token | Purpose | Help text |
|---|---|---|
| *(none)* | Run scenario via root flags (default `-sn uac`) | `gossipper -h` (subcommands only) |
| `sipp` | Same as none; SIPp-oriented help | `gossipper sipp -h` (full flag set) |
| `shell` / `cli` | Line-oriented shell (`set`, `wizard`, `hint`, `run`) | `gossipper shell -h` |
| `tui` | Full-screen terminal launcher/runtime UI | — |
| `-interactive` (root flag) | Same as `tui` on the root path | — |
| `server` | Management mode (SIP UAS + HTTP API). Systemd form: `server -config <flat.json>` | `gossipper server -h` |
| `auth user-add` | Create Control-UI user in SQLite DB (`auth.sqlite_path` in JSON) | `gossipper auth -h` |
| `pcap2scenario` | PCAP → paired UAC/UAS XML scenarios | `gossipper pcap2scenario -h` |
| `report-html` | Rebuild HTML from a `-summary_json` | — |
| `summary-to-pdf` | HTML → PDF via embedded chromedp (`-tags pdf`) or Chromium in `$PATH` | — |
| `profile` / `-h` | Print run-profile flag summary | — |
| `-version` | Print build version (handled before subcommand routing) | — |
| `ui …` / `worker …` | **Not CLI subcommands in 0.1.60.** The 0.1.41 CHANGELOG referenced these as forward-looking concepts; they did not materialise as subcommands. UI is served at `/` from `gossipper server` when `-ui_data_dir` is set; there is no `worker` subcommand in the binary. | — |

`gossipper -h` lists subcommands only. `gossipper sipp -h` enumerates
the SIPp-compatible flag set (omits `-api_addr` / `-api_token` /
`-rtp_*`). `gossipper server -h` lists management/API-oriented groups.

## Flag groups

### Scenario / engine

| Flag | Default | Purpose |
|---|---|---|
| `-sf <path>` | — | Path to scenario XML |
| `-sn <name>` | `uac` | Built-in: `uac` / `uas` / `management` / `invite_media` / `invite_media_early` / `invite_media_early_180` |
| `-s <service>` | `service` | Value of `[service]` template keyword |
| `-t <mode>` | `u1` | Transport mode (see matrix below) |
| `-i <ip>` | `0.0.0.0` | Local bind IP |
| `-p <port>` | `0` | Local bind port (auto-5060 in server mode) |
| `-rsa <host:port>` | — | Remote SIP address (UAC only; UAS uses `-i`/`-p`) |
| `-users <n>` | `1` | Logical users (with User-scoped variables) |
| `-base_cseq <n>` | `1` | Starting CSeq number |

### Rate / volume / soak

| Flag | Default | Purpose |
|---|---|---|
| `-r <cps>` | `1` | Call rate |
| `-rp <ms>` | `1000` | Rate period — actual CPS = `r × 1000/rp` |
| `-l <max>` | `1` | Max concurrent calls |
| `-m <total>` | `1` | Total calls. **`-m 0` is literal zero, not unlimited.** Use a large integer, or run-profile JSON `total_calls: 0` (which IS unlimited). |
| `-trans_dur <ms>` | — | Max per-call duration before timeout classification |

### Auth (SIP digest)

| Flag | Default | Purpose |
|---|---|---|
| `-au <username>` | — | Auth username (often same as `-s`) |
| `-ap <password>` | — | Auth password |

Used by scenarios that handle 401/407 challenges with the
`[authentication]` keyword. MD5 / SHA-256 with `qop=auth`.

### TLS

| Flag | Default | Purpose |
|---|---|---|
| `-tls_cert <path>` | — | Server cert (PEM). Required for `-t l1` / `sl` as server. |
| `-tls_key <path>` | — | Server private key (PEM). |
| `-tls_ca <path>` | — | Trusted CA bundle for client verify. |
| `-tls_skip_verify` | `true` | **Lab default is true** — strict verify needs `-tls_skip_verify=false` and a `-tls_ca`. |

The live binary exposes no TLS cipher-selection or TLS-version flags beyond the four above. Verified against `gossipper sipp -h` (0.1.60-rtcpmuxpatch2, 2026-05-25).

### Media / RTP

| Flag | Default | Purpose |
|---|---|---|
| `-mi <ip>` | `-i` value | Media bind IP |
| `-mp <port>` | — | Media base port |
| `-rtp_send` | off | Enable RTP send-side from scenario `rtp_stream` actions |
| `-rtp_streams <n>` | `1` | Parallel RTP streams for `-rtp_send` with `-media_scale` (local ports increment by 2) |
| `-media_scale` | off | High-scale cleartext synthetic RTP: central scheduler + batched UDP send; no per-stream tickers/RTCP; use with `rtp_stream synthetic` or `-rtp_send` |
| `-media_iouring` | off | With `-media_scale`: send RTP batches from scheduler thread via Linux `sendmmsg`; lowers userspace overhead |
| `-media_srtp` | off | When remote SDP offers SRTP: negotiate SDES (`a=crypto`) and/or DTLS-SRTP client (`a=fingerprint sha-256`); encrypt outbound RTP/SRTCP, decrypt inbound |
| `-media_reject_srtp` | off | Fail `rtp_stream start`/`mic` when remote SDP suggests SRTP (`RTP/SAVP`, `a=crypto`, `a=fingerprint`) |
| `-turn_server <host:port>` | — | TURN/STUN server for ICE relay RTP/RTCP |
| `-turn_user <u>` | — | TURN long-term credential username |
| `-turn_pass <pw>` | — | TURN long-term credential password |
| `-turn_realm <realm>` | — | TURN realm (optional; empty uses server default) |
| `-record_wav_dir <dir>` | — | Per-call 16-bit PCM mono 8 kHz WAV capture (Call-ID keyed) |
| `-record_wav_duplex` | off | Stereo WAV (L=sent, R=received) |

Verified against `gossipper sipp -h` (0.1.60-rtcpmuxpatch2, 2026-05-25). `-mi`/`-mp` are not present in the live sipp-help output — they may be undocumented internal flags or removed; the four `-tls_*` flags also cover media-path SRTP negotiation via `-media_srtp`.

CGO `-tags audio` build adds PortAudio for `rtp_stream="mic"`. Default
builds use `arecord` (Linux) or `ffmpeg` (mac/win).

### 3PCC coordination

| Flag | Default | Purpose |
|---|---|---|
| `-cmd_peers <path>` | — | Peer list CSV (`name;host:port` per row) |
| `-cmd_name <name>` | — | This instance's name in the peer file |
| `-cmd_listen_port <port>` | — | TCP port for incoming peer commands |

Slave must be running before master starts. Peer file authoring →
`patterns.md`.

### Multi-IP UDP (`-t ui`)

| Flag | Default | Purpose |
|---|---|---|
| `-inf <path>` | — | Injection file with rotating values per call |
| `-ip_field <n>` | — | Column index in injection file holding source IP |

Partial M3 SIPp compatibility — single source field rotation only.

### Output / trace

| Flag | Produces | Cadence |
|---|---|---|
| `-summary_json <path>` | Top-level summary (schema `gossipper_summary_v1`) | On clean shutdown only |
| `-summary_html <path>` | Standalone offline HTML report (no CDN) | On clean shutdown |
| `-trace_stat` | `*_stats.log` CSV | `-fd <n>` interval |
| `-fd <n>` | (auto-enables `-trace_stat`) | Flush interval seconds |
| `-trace_rtt` | `*_rtt.log` CSV (per completed call) | `-rtt_freq` |
| `-trace_screen` | `*_screen.log` CSV | `-fd` interval + `SIGUSR1` snapshot |
| `-trace_counts` | `*_counts.log` CSV (sent/recv/unexp per-scenario) | `-fd` interval |
| `-trace_shortmsg` | `*_short.log` CSV (ts/direction/proto/summary/Call-ID) | Streaming |
| `-trace_error_codes` | `*_error_codes.log` CSV | Streaming |
| `-trace_msg -message_file <path>` | Full SIP send/recv (human-readable) | Streaming |
| `-trace_err -error_file <path>` | Unexpected SIP + runtime errors | Streaming |
| `-trace_logs -log_file <path>` | XML `<log>` action output | Streaming |
| `-call_records_jsonl <path>` | Per-call JSON records (schema `gossipper_call_record_v1`) | On call completion |
| `-stat_period <ms>` | Override `-fd` for `-trace_stat` only | — |
| `-rtt_freq <n>` | RTT trace flush cadence (completed calls) | — |

CSV headers for `-trace_stat` / `-trace_rtt` / `-trace_screen` are
contracted (`docs/trace-schema-contract.md`); other CSVs are not.
Header consumption is the analyze skill's job — this skill just picks
the flags.

### HEP3 mirror

| Flag | Default | Purpose |
|---|---|---|
| `-hep_addr <host:port>` | — | HEP3 destination (HOMER / heplify-server). Default port `9060`. |
| `-hep_capture_id <n>` | `0` | Distinguishes this run's traffic in HEP storage. **Set distinctively per run.** |
| `-hep_password <pw>` | — | HEP3 auth password |
| `-hep_raw_rtcp` | off | Mirror raw RTCP packets (not just aggregates) |
| `-hep_homer_lake_rtcp` | off | RTCP encapsulation variant for HOMER lake mode |

Default behavior: SIP signaling mirrored; RTCP aggregated every 5s;
**no packet-level RTP mirror**.

### OTEL logging

| Flag | Default | Purpose |
|---|---|---|
| `-log_otel_endpoint <host:port>` | — | OTLP receiver |
| `-log_otel_proto <grpc\|http>` | `grpc` | Wire protocol |
| `-log_otel_insecure` | off | Disable TLS for OTLP |
| `-log_attr key=val` | — | Add OTEL resource attribute (repeatable). Use `self_tag=<id>` for run correlation. |

### Health thresholds

When set, summary finalization compares metrics against thresholds;
breach → exit code 2.

Complete flag set verified against `gossipper sipp -h` (0.1.60-rtcpmuxpatch2, 2026-05-25). For threshold-value guidance and semantic detail, see `skills/gossipper-analyze/SKILL.md` § "Health threshold authoring".

| Flag | Default | Purpose |
|---|---|---|
| `-health_min_success_ratio <ratio>` | — | When >0: fail if `success_ratio` is below this (e.g. `0.95`); exit 2 |
| `-health_max_failed_calls <n>` | `-1` | When ≥0: fail if `failed_calls` exceed this (0 = any failure fails); exit 2 |
| `-health_max_timeouts <n>` | `-1` | When ≥0: fail if `timeouts` exceed this; exit 2 |
| `-health_max_rtcp_fraction_lost <ratio>` | — | When >0: fail if `rtcp_max_fraction_lost` exceeds this (0..1); exit 2 |
| `-health_max_rtcp_jitter_ts <ts>` | — | When >0: fail if `rtcp_max_jitter_ts` exceeds this; exit 2 |
| `-health_min_rtp_packets_recv <n>` | — | When >0: fail if aggregated `rtp_packets_received` is below this; exit 2 |
| `-health_min_rtp_packets_recv_per_call <n>` | — | When >0: fail if any call had fewer inbound RTP packets than this; exit 2 |

**Note:** Prior-audit flags `-health_max_failure_ratio` and `-health_max_p99_invite_rtt_ms` and `-health_min_calls_completed` are **not present** in the 0.1.60 binary. The live equivalents are `-health_max_failed_calls` (absolute count), `-health_max_rtcp_jitter_ts`, and `-health_min_rtp_packets_recv` respectively.

This skill sets the flags; threshold *values* come from analyze or
the user.

### HTTP management API + UI

| Flag | Default | Purpose |
|---|---|---|
| `-api_addr <host:port>` | `:8080` in `server` mode | HTTP API bind |
| `-api_token <token>` | — | API auth token. **Omitted = OPEN API.** |
| `-ui_data_dir <path>` | — | Enables `/api/v2/*` and WebSocket; persistent UI data |

`-api_token` and internal auth are both absent unless explicitly
wired → **management API is OPEN by default**. Don't expose beyond
VPN/trusted network without auth via run-profile JSON
(`auth.{type,sqlite_path,jwt_secret}`).

### Profiling / debug

| Flag | Default | Purpose |
|---|---|---|
| `-pprof_addr <host:port>` | `:6060` | pprof endpoint when set |
| `-cpuprofile <path>` | — | Write CPU profile to file |
| `-memprofile <path>` | — | Write memory profile to file |

### Run-profile bootstrap

| Flag | Where | Purpose |
|---|---|---|
| `-config <path>` | Root | Aliased run-profile JSON |
| `-run-alias <name>` | Root | Pick alias from `-config` |
| `-list-aliases` | Root | Print aliases and exit 0 |
| `-config <path>` | `gossipper server` form | Flat run-profile JSON (different shape) |

Mutually exclusive paths are enforced in `Parse`. Full JSON shapes →
`patterns.md`.

## Transport mode matrix (`-t`)

| Mode | Role | Notes |
|---|---|---|
| `u1` | UAC/UAS UDP shared socket | Default. Supports `setdest`. |
| `un` | UAC UDP per-call | Use `-max_socket`. Supports `setdest`. |
| `ui` | UDP multi-IP (partial M3) | Needs `-inf`, optional `-ip_field`. Supports `setdest`. |
| `t1` | TCP shared | Reconnect on failure. **No `setdest`.** |
| `tn` | TCP per-call | **No `setdest`.** |
| `l1` | TLS shared | Client or server; needs cert/key as server. **No `setdest`.** |
| `ln` | TLS per-call | **No `setdest`.** |
| `s1` / `sn` | **UAS UDP aliases (map to `u1`/`un`)** | DO NOT use to "enable TLS server" — they're UDP. |
| `cl` / `cln` | Client TLS aliases (→ `l1` / `ln`) | — |
| `sl` | Server TLS alias (→ `l1`) | Needs `-tls_cert` + `-tls_key`. |

Case-insensitive. Invalid values rejected at parse.

## Output channel matrix (flag → file → downstream consumer)

| Flag | File pattern | Schema | Consumer |
|---|---|---|---|
| `-summary_json` | as given | `gossipper_summary_v1` | analyze (primary) |
| `-summary_html` | as given | standalone HTML | human reader |
| `-trace_stat` | `<prefix>_stats.log` | contracted CSV | analyze |
| `-trace_rtt` | `<prefix>_rtt.log` | contracted CSV | analyze |
| `-trace_screen` | `<prefix>_screen.log` | contracted CSV | analyze |
| `-trace_counts` | `<prefix>_counts.log` | non-contracted CSV | analyze (defensive parse) |
| `-trace_shortmsg` | `<prefix>_short.log` | non-contracted CSV | analyze (defensive parse) |
| `-trace_error_codes` | `<prefix>_error_codes.log` | non-contracted CSV | analyze (defensive parse) |
| `-trace_msg` | from `-message_file` | human-readable | debug |
| `-trace_err` | from `-error_file` | human-readable | debug + analyze (text scan) |
| `-trace_logs` | from `-log_file` | XML `<log>` output | debug |
| `-call_records_jsonl` | as given | `gossipper_call_record_v1` | analyze |
| `-record_wav_dir` | dir of WAV per Call-ID | 16-bit PCM mono 8 kHz | human / external QoS tools |
| `-hep_addr` | UDP HEP3 stream | HEP3 | HOMER / heplify-server / qryn |
| `-log_otel_endpoint` | OTLP stream | OTEL events (`Kind` enum) | OTEL backend |

## Signals

| Signal | Effect |
|---|---|
| `SIGINT` | Graceful drain — stop accepting new calls, finalize in-flight, write `-summary_json`, exit |
| `SIGUSR1` | Force a `*_screen.log` snapshot row immediately (does not affect run state) |
| `SIGTERM` | Same as `SIGINT` (drain) |
| `SIGKILL` | Hard kill — **`-summary_json` is NOT written**, no graceful finalization |

Use `SIGINT` from orchestrators to ensure clean shutdown and summary
JSON production.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Clean run, no health threshold breach (or no thresholds set) |
| `1` | Engine error, scenario parse error, fatal runtime error, config error |
| `2` | Run completed cleanly but at least one `-health_*` threshold breached |

Exit 2 is the autonomous-orchestration hook — Cowork or systemd can
distinguish "ran but unhealthy" from "didn't run."

## HTTP management API endpoints

Available when `-api_addr` set (auto in `gossipper server`). `v2/*` and
WebSocket added when `-ui_data_dir` is set.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/stats` | GET | Live counters (use for ad-hoc Prometheus scrape) |
| `/api/v1/scenario` | PUT | Hot-reload scenario XML (custom scenarios only; built-ins reject) |
| `/api/v1/rate` | POST | Change call rate at runtime |
| `/api/v1/pause` | POST | Pause / resume call generation |
| `/api/v1/clients` | POST/GET/DELETE | Dynamic UAC client lifecycle (management mode) |
| `/api/v2/*` | various | UI-backing endpoints (when `-ui_data_dir` set) |
| `/api/v2/ws` | WebSocket | Live event stream for UI |

Endpoint probe results (live, 0.1.60-rtcpmuxpatch2, 2026-05-25, server mode without `-ui_data_dir`):

| Method | Path | HTTP status (probed) | Response shape / Notes |
|---|---|---|---|
| GET | `/` | 200 | Embedded Control UI HTML (title: "Gossipper — Control") |
| GET | `/api/v1/health` | 200 | `{"status":"ok"}` |
| GET | `/api/v1/stats` | 200 | JSON: `started_at`, `total_calls`, `success_calls`, `failed_calls`, `active_calls`, `success_ratio`, `calls_per_second`, `retransmits`, `timeouts`, `average_call_latency`, `average_invite_rtt`, `media{rtp_packets_sent/received, rtcp_*}` |
| GET | `/api/v1/scenario` | 200 | `{"scenario_file":"","scenario_name":"...","xml":"","builtin":true}` |
| PUT | `/api/v1/scenario` | 400 (bad body) | Hot-reload scenario XML; built-in scenarios reject |
| GET | `/api/v1/clients` | 200 | `{"dynamic":[],"dynamic_client_api":{"can_delete":true,"can_post":true},"engines":[]}` |
| POST | `/api/v1/clients` | 400 (bad body) | Dynamic UAC client lifecycle |
| DELETE | `/api/v1/clients` | — | Dynamic UAC client lifecycle |
| GET/POST | `/api/v1/rate` | 404 | **Not present** without active run (audit doc says POST — confirmed mount-conditional) |
| GET/POST | `/api/v1/pause` | 404 | **Not present** without active run |
| GET | `/api/v2/*` | 404 | **Not mounted** without `-ui_data_dir`; v2 surface requires the flag |

`/api/v1/rate` and `/api/v1/pause` returned 404 in the baseline server-mode probe (no active SIPp session). These may only be registered when a call session is active. Marked "audit doc only — not verified live 2026-05-25" for the runtime-conditional variants. The server startup log confirms: `/api/v2/*` is explicitly not mounted without `-ui_data_dir`.

**Auth:** none by default. Set `-api_token` or wire `auth.{...}` in
run-profile JSON before exposing.

## Parser quirks

These bite. Remember them.

1. **`-m 0` is literal zero**, not unlimited. Run-profile JSON's
   `total_calls: 0` IS unlimited — the two forms diverge here.
2. **`-fd <n>` auto-enables `-trace_stat`.** Don't set both; one is
   enough.
3. **`-t s1` / `sn` are UDP aliases**, not TLS. TLS server modes are
   `l1` / `sl`. Affects what the scenario can rely on (e.g., `setdest`
   doesn't work on TCP/TLS).
4. **Subcommand routing is on argv[1] only.** `-version` is special-cased
   before routing. `-interactive` is the only root flag that re-routes
   (to `tui`).
5. **`gossipper sipp -h` omits API and RTP-detail flags.** Use
   `gossipper server -h` or read source for those.
6. **Mutually exclusive paths** between `-config`/`-run-alias`/`-list-aliases`
   and direct CLI flags are enforced at parse time — error early, not
   at runtime.
7. **Built-in scenarios cannot be hot-reloaded** via `/api/v1/scenario`.
   They're hard-coded. Override by writing a custom XML.

## Subcommand details

### `gossipper server -config <flat.json>`

Long-running management mode. Reads flat run-profile JSON (different
shape from root-mode aliased JSON). Adds SIP UAS listeners + HTTP API.
Composite mode runs `server` + `clients[]` in one process. Full JSON
shapes → `patterns.md`.

### `gossipper auth user-add -config <flat.json> -username <u> -password <p>`

Creates a Control-UI user in the SQLite DB referenced by JSON
`auth.sqlite_path`. Required before users can log into the Control UI
when `ui_data_dir` is set.

### `gossipper pcap2scenario -in <capture.pcap> -out-uac <uac.xml> -out-uas <uas.xml>`

Converts a captured SIP flow into paired UAC/UAS XML scenarios. Output
typically needs build-skill cleanup before reliable runs (CDATA fixes,
timing tuning, partial-support feature trimming).

### `gossipper report-html -in <summary.json> -out <report.html>`

Rebuilds HTML from a `-summary_json` after the fact. Useful when the
original run didn't set `-summary_html` and you need a shareable report.

### `gossipper summary-to-pdf -in <report.html> -out <report.pdf>`

HTML → PDF via embedded chromedp (`-tags pdf` build) or Chromium in
`$PATH`. No fallback if neither is present.

### `gossipper shell` / `cli` / `tui`

Interactive forms. Shell is line-oriented (`set`, `wizard`, `hint`,
`run`); TUI is full-screen ncurses-style. Both are for humans; this
skill doesn't drive them.

### `gossipper ui …` / `worker …`

**Neither `ui` nor `worker` is a CLI subcommand in 0.1.60-rtcpmuxpatch2.** The 0.1.41 CHANGELOG introduced the term `ui_data_dir` as a forward-looking concept that did not crystallise into a subcommand. The actual configuration surface in 0.1.60 is:

- Admin UI is served at `/` from `gossipper server` when `-ui_data_dir <path>` is passed (or set in the flat JSON config). No separate `gossipper ui` invocation exists.
- `/api/v2/*` REST endpoints and the `/api/v2/ws` WebSocket are activated by `-ui_data_dir`. The server startup log explicitly states "admin console NOT mounted" when the flag is absent.
- `worker` has no presence in `gossipper server -h`, `gossipper sipp -h`, or `gossipper -h` output. There is no `worker` subcommand or flag in the binary.

To enable the admin UI: pass `-ui_data_dir /path/to/ui-data` to `gossipper server`. Create users with `gossipper auth user-add` if auth is configured.

### `gossipper profile` / `-h` / `-version`

`profile` and bare `-h` print the run-profile flag summary.
`-version` prints the build version and exits 0 — handled before
subcommand routing, so it works in any position.

## Audit drift discovered 2026-05-25

Cross-checking `gossipper sipp -h` / `gossipper server -h` (live, Gossipper 0.1.60-rtcpmuxpatch2) against the audit docs (originally written for 0.1.41, audited 2026-05-18). Live output is canonical; entries below recorded for audit-doc maintenance.

### Architecture-level drift

- Gossipper 0.1.60 is **subcommand-based**: `gossipper sipp`, `gossipper server`, `gossipper profile`, `gossipper pcap2scenario`, `gossipper report-html`, `gossipper summary-to-pdf`, `gossipper cli` / `shell` / `tui`. The audit doc treated `gossipper` as flat-CLI. Most SIPp-style flags (`-tls_*`, `-rtp_*`, `-health_*`, `-summary_json`, `-call_records_jsonl`) require the `gossipper sipp` prefix.
- `ui` and `worker` are NOT CLI subcommands of `server`. They appear in the 0.1.41 CHANGELOG as forward-looking concepts but did not materialise as subcommands.

### TLS

No drift. The live binary exposes exactly four TLS flags (`-tls_cert`, `-tls_key`, `-tls_ca`, `-tls_skip_verify`). No TLS cipher-selection or TLS-version flags exist. The audit doc speculation about additional cipher/version flags was unfounded.

### -rtp_* / media

Significant drift. The following flags are present in 0.1.60 but were absent from the audit doc's media section:

- `-rtp_streams <n>` — parallel stream count for `-rtp_send` with `-media_scale`
- `-media_scale` — high-scale cleartext synthetic RTP (central scheduler, batched UDP send)
- `-media_iouring` — Linux `sendmmsg` optimisation for `-media_scale`
- `-media_srtp` — SDES/DTLS-SRTP negotiation and encryption
- `-media_reject_srtp` — gate to fail when remote offers SRTP
- `-turn_server`, `-turn_user`, `-turn_pass`, `-turn_realm` — ICE relay support

The audit doc did not mention `-mi` (media bind IP) or `-mp` (media base port); these are also absent from the `gossipper sipp -h` output in 0.1.60 — they may have been removed or were never present.

### -health_*

Significant drift. The audit doc listed:

- `-health_max_failure_ratio` — **not present** in 0.1.60; replaced by `-health_max_failed_calls` (absolute count)
- `-health_max_p99_invite_rtt_ms` — **not present** in 0.1.60; no per-call INVITE-RTT gate exists; RTCP-based jitter gate (`-health_max_rtcp_jitter_ts`) is the closest equivalent
- `-health_min_calls_completed` — **not present** in 0.1.60; closest equivalent is `-health_min_rtp_packets_recv`

New flags in 0.1.60 not in audit doc: `-health_max_rtcp_fraction_lost`, `-health_max_rtcp_jitter_ts`, `-health_min_rtp_packets_recv`, `-health_min_rtp_packets_recv_per_call`.

### HTTP management API

Partial drift. Live probe (2026-05-25, server mode, no `-ui_data_dir`) confirmed:

- `/api/v1/health` (GET 200), `/api/v1/stats` (GET 200), `/api/v1/scenario` (GET 200 / PUT 400), `/api/v1/clients` (GET 200 / POST 400) are present.
- `/api/v1/rate` and `/api/v1/pause` returned 404 in the probe (no active call session) — these may be mount-conditional (only registered when a run is active) and are marked unverified live.
- `/api/v2/*` is explicitly not mounted without `-ui_data_dir`; server startup log confirms this.
- `/` serves embedded Control UI HTML even without `-ui_data_dir` (the UI app itself is embedded in the binary; only the v2 data-backed API requires the flag).

### ui / worker sub-flags

`ui` and `worker` do not exist as CLI subcommands in 0.1.60-rtcpmuxpatch2. The audit doc claimed these as "admin-console entries per 0.1.41 CHANGELOG" — confirmed to be forward-looking terminology that did not become CLI surface. Configuration is entirely via the `-ui_data_dir` flag on `gossipper server`.
