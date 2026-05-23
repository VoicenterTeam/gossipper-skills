# Gossipper Foundations — Shared Baseline

This document is the shared context for every Gossipper skill conversation.
Load this first; then load the per-skill reference doc for the skill being
built. Anything specific to authoring scenarios, executing them, or
interpreting outputs lives in its respective per-skill reference doc — not here.

## What Gossipper is

A Go-native SIP load generator and scenario runner from the SIPCAPTURE
organization. README positioning: "a Go rewrite of SIPp focused on SIP
signaling load generation, incremental XML scenario compatibility, and a
cleaner engine architecture." Drives SIPp-compatible XML scenarios at
controlled rates against SIP endpoints. Ships native HEP3 mirroring so
synthetic traffic lands in the same HOMER/qryn pipeline as production HEP
from heplify.

## Version

- Audited release: **0.1.41**, cut 2026-05-17 (latest at audit time, 2026-05-18).
- Branch: `main`. 120 commits, 12 releases, roughly one release every 1–2 weeks.
- License: **AGPL-3.0**.
- Maturity: pre-1.0. README explicitly says compatibility with SIPp XML is
  "intentionally incremental." Expect minor releases to add features and
  tighten parsing; breaking changes to the contractually stable surfaces
  below are not expected.
- GitHub Issues tab is empty at audit time. Bug reports flow through
  SIPCAPTURE community channels (Lorenzo Mangani / QXIP) rather than GitHub
  Issues — operational note for ops teams used to using public Issues as
  a signal.

## Contractually stable surfaces

These are the only schemas the project commits to keeping stable across minor
versions. Every skill in this family produces against or consumes against them:

- **Summary JSON** — top-level `schema_version: "gossipper_summary_v1"`.
- **Per-call records JSONL** — top-level `schema_version: "gossipper_call_record_v1"`.
- **Trace CSV headers** — exact column lists for `*_stats.log`, `*_rtt.log`,
  `*_screen.log`. Verbatim headers documented in `docs/trace-schema-contract.md`.

Everything else (CLI flag names and defaults, scenario XML coverage matrix,
HTTP API paths, OTLP event Kinds) may evolve. Skills must pin to a known
version and refresh against a new version before adopting.

## Project layout (where to verify claims)

```
cmd/gossip/                 CLI entrypoint
internal/cli/               argv parsing (config.go ~1074 lines is the source of truth)
internal/scenario/          XML parser + built-in scenarios
internal/template/          SIPp keyword rendering
internal/sip/               message parsing
internal/transport/         UDP / TCP / TLS
internal/api/               HTTP management API + embedded Control UI
internal/media/             Pion-based RTP/RTCP/SRTP/DTLS
internal/scheduler/         rate, ramp, soak
internal/stats/             counters
internal/launcher/          server-mode + LoadCoordinator
hepcodec/                   public HEP3 encode/decode
mediasink/                  public MediaExporter
web/control-ui/             Vite/React panel (embedded via go:embed)
docs/                       authoritative behavior docs
testdata/scenarios/         bundled XML scenario library
testdata/run-profiles/      bundled run-profile JSONs
examples/                   installed config templates + systemd units
scripts/                    package build, postinstall, benchmark, hep helpers
```

Key docs to cross-check when uncertain:
`docs/compatibility.md`, `docs/cli.md`, `docs/run-profile.md`,
`docs/rtp-in-scenarios.md`, `docs/srtp.md`, `docs/event-logging.md`,
`docs/summary-json.md`, `docs/trace-schema-contract.md`,
`docs/sipstress-style-load-testing.md`, `docs/gossipper-vs-sipp.md`,
`docs/architecture.md`, `docs/media-roadmap.md`.

## Installation footprint

- Single static Go binary, `cmd/gossip`. `make build` produces `dist/gossipper`
  with the embedded Control UI; `go build -o gossipper ./cmd/gossip` produces
  a binary without the `/` UI.
- Linux `.deb` / `.rpm` packages via `goreleaser/nfpm` v2.41.1 (`make package`).
- **No published Docker image.** GitHub Packages tab is empty. Build your own
  if container delivery is required.
- Packaged layout (when installed via deb/rpm):
  - Binary: `/usr/local/gossipper/bin/gossipper` with `/usr/local/bin/gossipper` symlink.
  - Configs: `/usr/local/gossipper/etc/gossipper-{server,client,hybrid}.json`
    and `gossipper-management-auth.sample.json`.
  - Data: `/usr/local/gossipper/data/` (empty; for SQLite users DB).
  - Logs: `/usr/local/gossipper/logs/`.
  - Control UI static files: `/usr/local/gossipper/dist/`.
  - systemd units in `/lib/systemd/system/`:
    `gossipper-{server,client,hybrid}.service`.

## Runtime privileges & ports

- No raw sockets, no `CAP_NET_RAW`.
- Default SIP bind in management mode: UDP `0.0.0.0:5060`. Non-root binding
  to 5060 needs `CAP_NET_BIND_SERVICE`. Use `-p 0` for ephemeral.
- Default HTTP management API: `:8080` (auto when `gossipper server`).
- TLS UAS needs `-tls_cert` + `-tls_key`. Strict UAC verify needs `-tls_ca` +
  `-tls_skip_verify=false` (default is `true` — lab only).
- Optional CGO build with `-tags audio` for PortAudio mic input.
- Optional `-tags pdf` (or Chromium in `$PATH`) for `summary-to-pdf`.

## Cross-cutting limitations every skill must know

- **No Prometheus exporter.** Stats are JSON only: poll `/api/v1/stats`,
  or subscribe to `/api/v1/live` WebSocket frames (~750ms cadence). Build a
  sidecar exporter if Prom is required.
- **HEP exports SIP signaling by default; RTCP only as 5-second aggregates**
  (`-hep_raw_rtcp` for binary SR, `-hep_homer_lake_rtcp` for JSON). No
  packet-level RTP/RTCP mirroring — deferred per the media roadmap.
- **`[tdmmap]` is a stub** that renders `0.0.0/0`; `-tdmmap` CLI is not parsed.
- **`-m 0` (soak) must be explicit.** Implicit zero is rejected by the parser.
- **`setdest` action is partial** — supported only for `u1`/`ui`/server-UDP.
- **`-t s1`/`sn` aliases do NOT enable TLS** despite the "s" prefix — they
  map to `u1`/`un` UDP. TLS server modes are `l1`/`sl`.
- **TLS UAS defaults `-tls_skip_verify=true`** — flip for production.
- **Mode switch (client vs server) requires process restart.** Live scenario
  reload via `PUT /api/v1/scenario?apply=true` works for content changes
  but not role changes.
- **Built-in `-sn` scenarios cannot be PUT** (no file path). Use
  `POST /api/v1/scenario/apply` with XML body instead.
- **Hybrid composite stats**: `POST /api/v1/control` applies to all engines,
  but scenario PUT and listener toggles target the primary management engine
  only. `GET /api/v1/stats` returns `{"multi":true,"engines":[…]}`.
- **rtpcheck is pragmatic activity counting**, not full SIPp jitter/loss
  parity.
- **No cross-host coordinator beyond 3PCC.** For multi-region, use 3PCC peer
  map or one composite `gossipper server` process per region.

## Stack positioning

Within the SIPCAPTURE family, Gossipper is the **traffic generator** (the
former SIPp role). Companion projects in the same org:

- **HOMER** / **homer-app** — capture/storage UI for HEP traffic.
- **heplify** / **heplify-server** — passive HEP agents and collector.
- **captagent** — passive packet capture agent.
- **qryn** (in-house at Voicenter as GigaPipe) — ClickHouse-backed
  multi-protocol store.

Gossipper does **not** itself produce PCAP. For wire capture, pair with
heplify on the same host, or rely on the HEP3 mirror to HOMER.

## Maintainership context

SIPCAPTURE org was founded by **Lorenzo Mangani**, Co-Founder and CEO of QXIP
B.V. (Amsterdam-based open-source voice R&D, founded 2007). Three contributors
on the gossipper contributor graph at audit time. Pre-1.0, but already
shipping packaged Linux releases with systemd units — operational intent
is real.

## What this document does NOT cover

- CLI flags and run profiles → `03-run-skill-reference.md`.
- XML scenario schema, actions, keywords, examples inventory → `02-build-skill-reference.md`.
- Output schemas (summary JSON, trace CSVs, call records, OTLP events,
  HEP semantics) → `04-analyze-skill-reference.md`.

Load one of those alongside this document depending on which skill is being
built.
