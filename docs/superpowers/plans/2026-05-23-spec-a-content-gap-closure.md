# Spec A — Content Gap Closure Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close every known content gap in the `gossipper-skills` repo so v1.0 ships with no `[partial]` / `TBD` / schema-incomplete markers in user-facing skill files.

**Architecture:** Three workstreams executed in dependency order — first capture live ground-truth artifacts from Gossipper (server help text + real call records), then use those artifacts to (a) fill the `gossipper_call_record_v1` schema table, (b) resolve the five `[partial]` markers in `cli-reference.md`, and (c) encode the two design decisions (PCMU default + `concerns[]`) into `gossipper-analyze`. Repo is NOT yet a git repository — Spec B handles `git init` — so this plan uses verification commands, not commits, as checkpoints.

**Tech Stack:** Markdown editing, `xmllint`, `jq`, `grep`, live Gossipper 0.1.60-rtcpmuxpatch2 binary.

**Spec reference:** `docs/superpowers/specs/2026-05-23-content-gap-closure-design.md`

**Pre-git note:** Every task ends with a verification command, not a commit. When git is initialized in Spec B, the working-tree state at end of this plan becomes the initial commit content. Keep the workspace clean — no stray files outside the paths this plan creates.

---

## Task 0: Pre-flight checks

**Files:** none (verification only)

- [ ] **Step 1: Verify Gossipper binary is reachable**

Run: `gossipper --version`
Expected: prints `0.1.60-rtcpmuxpatch2` (or starts with that string). If a different version, **STOP** and surface to user — pin in `to-do.md` says `0.1.60-rtcpmuxpatch2` (Voicenter patch build).

- [ ] **Step 2: Verify required tools available**

Run: `which xmllint jq grep`
Expected: all three resolve to paths. If `xmllint` missing, install via `apt install libxml2-utils` (Debian/Ubuntu) before proceeding — Workstream 2's call-record capture validation needs none of these, but Spec C will need `xmllint`, so install once now.

- [ ] **Step 3: Verify repo state**

Run: `ls /root/gosipper-skills/gossipper-build/SKILL.md /root/gosipper-skills/gossipper-run/SKILL.md /root/gosipper-skills/gossipper-analyze/SKILL.md`
Expected: all three exist. If any missing, **STOP** — the plan assumes current repo layout (pre-Spec-B restructure).

- [ ] **Step 4: Create artifact directories**

Run:
```bash
mkdir -p /root/gosipper-skills/docs/_audit-artifacts
mkdir -p /root/gosipper-skills/gossipper-analyze/examples
```
Expected: directories exist (or already existed). Idempotent.

---

## Task 1: Capture audit artifacts (`gossipper -h`, `gossipper server -h`)

**Files:**
- Create: `docs/_audit-artifacts/cli-help.txt`
- Create: `docs/_audit-artifacts/server-help.txt`

- [ ] **Step 1: Capture top-level help**

Run:
```bash
gossipper -h > /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt 2>&1
```
Expected: file written, exit 0. Some versions emit help to stderr — the `2>&1` covers both.

- [ ] **Step 2: Capture server-subcommand help**

Run:
```bash
gossipper server -h > /root/gosipper-skills/docs/_audit-artifacts/server-help.txt 2>&1
```
Expected: file written, exit 0. If `gossipper server -h` exits non-zero (subcommand doesn't print help that way), try `gossipper server --help`; if still no help, capture whatever the binary emits when given the bare `server` subcommand and document the form used.

- [ ] **Step 3: Verify capture is non-trivial**

Run: `wc -l /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt /root/gosipper-skills/docs/_audit-artifacts/server-help.txt`
Expected: both files have at least 20 lines. If either is <20 lines, the help didn't fully print — investigate before proceeding (likely a Gossipper invocation issue, not a skill content issue).

- [ ] **Step 4: Try subcommand help forms for ui / worker**

Run, in this order, until one works:
```bash
gossipper server -h ui 2>&1 | head -5
gossipper server ui -h 2>&1 | head -5
gossipper server ui --help 2>&1 | head -5
```
Expected: one of these prints flag info for the `ui` subcommand. Note which form worked — it's needed in Task 9. Repeat the same probe for `worker` (replace `ui` with `worker`). Capture each successful invocation's full output to `docs/_audit-artifacts/server-ui-help.txt` and `docs/_audit-artifacts/server-worker-help.txt` respectively.

- [ ] **Step 5: Verification**

Run:
```bash
ls -la /root/gosipper-skills/docs/_audit-artifacts/
```
Expected: at minimum `cli-help.txt` and `server-help.txt` present. Ideally also `server-ui-help.txt` and `server-worker-help.txt`.

---

## Task 2: Capture real call-record fixtures (three shapes)

**Files:**
- Create: `gossipper-analyze/examples/call-record-success-with-media.jsonl`
- Create: `gossipper-analyze/examples/call-record-success-signaling-only.jsonl`
- Create: `gossipper-analyze/examples/call-record-failure.jsonl`
- Create: `gossipper-analyze/examples/summary-clean-pass.json` (used by Spec C later, captured opportunistically)

- [ ] **Step 1: Discover the JSONL-output flag name**

Run: `grep -i "call.*record\|jsonl" /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt`
Expected: one or more matching flag lines, e.g. `-call_records_jsonl <path>`. Note the exact flag name — use it everywhere below. If output-schema-reference.md mentions `-call_records_jsonl` (line 149 says so), confirm `cli-help.txt` agrees; if it doesn't, **live wins** — use whatever `cli-help.txt` shows.

- [ ] **Step 2: Start a loopback UAS in background**

Run:
```bash
gossipper -sn uas -p 5061 -call_records_jsonl /tmp/uas-calls.jsonl > /tmp/uas-stdout.log 2>&1 &
echo $! > /tmp/uas.pid
sleep 2
```
Expected: UAS listening on UDP 5061. If the flag name differs (Step 1), substitute the actual flag. If a different port is needed (5060 in use), use any free port and update Step 3.

- [ ] **Step 3: Run UAC against it — success-with-media shape**

Run:
```bash
gossipper -sn uac -p 5062 -d 127.0.0.1:5061 \
  -calls 1 -call_records_jsonl /tmp/uac-success-media.jsonl \
  -summary_json /tmp/summary-clean-pass.json \
  -rtp_send
```
Expected: exit 0, one record in `/tmp/uac-success-media.jsonl`. The `-rtp_send` flag is what makes this "with media". If `-rtp_send` isn't the flag name in 0.1.60-rtcpmuxpatch2, check `cli-help.txt` for the actual flag enabling RTP send-side; otherwise omit and document this fixture as signaling-only.

- [ ] **Step 4: Run UAC for signaling-only (no RTP)**

Run:
```bash
gossipper -sn uac -p 5063 -d 127.0.0.1:5061 \
  -calls 1 -call_records_jsonl /tmp/uac-success-signaling.jsonl
```
Expected: exit 0, one record in `/tmp/uac-success-signaling.jsonl`. Difference from Step 3: no `-rtp_send`.

- [ ] **Step 5: Provoke a failure case (UAS unreachable)**

Run:
```bash
gossipper -sn uac -p 5064 -d 127.0.0.1:5999 \
  -calls 1 -call_records_jsonl /tmp/uac-failure.jsonl \
  -recv_timeout_ms 2000
```
Expected: non-zero exit (timeout), but the JSONL should still contain one record with `result: "timeout"` or similar. Port 5999 is intentionally not listening.

- [ ] **Step 6: Tear down UAS**

Run:
```bash
kill $(cat /tmp/uas.pid) 2>/dev/null; rm -f /tmp/uas.pid
```
Expected: UAS process gone. `pgrep gossipper` should return no PIDs (or only ones we care about).

- [ ] **Step 7: Validate each capture has exactly one record**

Run:
```bash
for f in /tmp/uac-success-media.jsonl /tmp/uac-success-signaling.jsonl /tmp/uac-failure.jsonl; do
  echo "$f: $(wc -l < "$f") line(s)"
done
```
Expected: each prints `<file>: 1 line(s)`. If any file is empty or has zero lines, the run failed before record write — investigate. If >1 line, only the first record is used; that's still fine.

- [ ] **Step 8: Inspect a record (sanity)**

Run:
```bash
head -1 /tmp/uac-success-media.jsonl | jq 'keys_unsorted'
```
Expected: prints an array of field names, including at minimum `schema_version`, `call_id`, `result`. If `jq` parse fails, the file isn't valid JSONL — investigate.

- [ ] **Step 9: Redact and copy fixtures into repo**

For each of the three JSONL files, redact PII / environment-specific values before committing:

Run:
```bash
for src in /tmp/uac-success-media.jsonl:call-record-success-with-media.jsonl \
          /tmp/uac-success-signaling.jsonl:call-record-success-signaling-only.jsonl \
          /tmp/uac-failure.jsonl:call-record-failure.jsonl; do
  in="${src%:*}"
  out="${src#*:}"
  head -1 "$in" | jq '
    .call_id = "redacted-call-id-0001" |
    (if .from then .from = "<sip:redacted@example.test>" else . end) |
    (if .to then .to = "<sip:redacted@example.test>" else . end) |
    (if .request_uri then .request_uri = "sip:redacted@example.test" else . end) |
    (if .start_time then .start_time = "2026-05-25T00:00:00Z" else . end) |
    (if .end_time then .end_time = "2026-05-25T00:00:01Z" else . end)
  ' > "/root/gosipper-skills/gossipper-analyze/examples/$out"
done
```
Expected: three files written under `gossipper-analyze/examples/`. The `jq` filter handles missing-field gracefully via `if … then … else . end`. Add additional redactions if the actual record contains IPs or other identifiers not covered above — inspect each output and re-redact as needed.

- [ ] **Step 10: Copy the summary JSON as Spec-C-fodder (opportunistic)**

Run:
```bash
cp /tmp/summary-clean-pass.json /root/gosipper-skills/gossipper-analyze/examples/summary-clean-pass.json
```
Expected: file copied. If `/tmp/summary-clean-pass.json` doesn't exist (Step 3's `-summary_json` flag had a different name), discover the correct flag via `grep -i summary /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt`, re-run Step 3 with the right flag, then retry this step. The summary is not strictly required by Spec A — it's a head-start for Spec C — so if it's truly unobtainable here, skip and note in the Task verification step.

- [ ] **Step 11: Verification**

Run:
```bash
ls /root/gosipper-skills/gossipper-analyze/examples/
xmllint --noout --version >/dev/null && echo "xmllint OK"
for f in /root/gosipper-skills/gossipper-analyze/examples/call-record-*.jsonl; do
  echo "--- $f ---"
  jq -e '.schema_version == "gossipper_call_record_v1"' "$f" >/dev/null \
    && echo "  schema_version OK" \
    || echo "  schema_version MISSING — investigate"
done
```
Expected: three `call-record-*.jsonl` files, each with `schema_version: gossipper_call_record_v1`. If a fixture lacks `schema_version`, the record may have failed to write completely — re-capture from Step 2.

---

## Task 3: Populate `gossipper_call_record_v1` schema table

**Files:**
- Modify: `gossipper-analyze/references/output-schema-reference.md:147-179`

Currently the section says "Field list is NOT enumerated in upstream docs at audit time" and shows a partial inferred shape. We replace the speculative list with an enumerated table sourced from the real fixture.

- [ ] **Step 1: Inventory fields from the richest fixture**

Run:
```bash
jq -r 'paths(scalars) | join(".")' \
  /root/gosipper-skills/gossipper-analyze/examples/call-record-success-with-media.jsonl \
  | sort -u
```
Expected: prints flattened field paths (e.g. `call_id`, `media.rtcp_max_jitter_ts`). Save the output — it's the source for the table.

- [ ] **Step 2: Inventory field types per field**

Run a small `jq` filter to discover types:
```bash
jq -r '
  to_entries[] |
  if (.value | type) == "object" then
    [.key, "object"] | @tsv
  elif (.value | type) == "array" then
    [.key, "array"] | @tsv
  else
    [.key, (.value | type), (.value | tostring | .[0:60])] | @tsv
  end
' /root/gosipper-skills/gossipper-analyze/examples/call-record-success-with-media.jsonl
```
Expected: tab-separated `field<TAB>type<TAB>example`. For nested objects (`media`, `rtds`, `counters`), drill in separately with `jq '.media | keys_unsorted'` etc. Use the failure fixture (`call-record-failure.jsonl`) to confirm which fields are absent in failure mode — those fields get an "optional" marker in the `notes` column.

- [ ] **Step 3: Read current section to be replaced**

Read `gossipper-analyze/references/output-schema-reference.md` lines 147–179. Confirm the section starts with `## gossipper_call_record_v1` and ends just before `## Trace CSVs — contracted headers (locked)`.

- [ ] **Step 4: Replace the section with an enumerated table**

Edit `gossipper-analyze/references/output-schema-reference.md`. Replace lines 147–179 with a structure like:

```markdown
## `gossipper_call_record_v1` — per-call records JSONL

Enabled via `-call_records_jsonl <path>`. One JSON object per finished call, one per line.

**Field list enumerated 2026-05-25 against Gossipper 0.1.60-rtcpmuxpatch2 fixtures in `examples/call-record-*.jsonl`.** If `schema_version` shifts upstream, re-inventory via the recipe in the "Schema-drift detection" subsection below.

### Field table

| Field | Type | Unit | Example | Notes |
|---|---|---|---|---|
| `schema_version` | string | — | `gossipper_call_record_v1` | Stable identifier |
| `call_id` | string | — | `<call-id>` | SIP Call-ID; key for HEP/qryn correlation |
| `call_number` | int | — | `42` | Per-run sequence number |
| `result` | string (enum) | — | `success` | One of: `success`, `timeout`, `unexpected_sip`, `transport_error`, `parse_error`, `scenario_error`, `cancelled` |
| `start_time` | string | RFC3339 | `2026-05-25T00:00:00Z` | Call start (UAC INVITE send / UAS first 1xx) |
| `end_time` | string | RFC3339 | `2026-05-25T00:00:01Z` | Call end (BYE ack / failure classification) |
| `duration_ms` | int | ms | `1234` | end - start |
| `rtds.<name>` | int | ms | `45` | Per-call RTD timer; name from scenario XML `rtd="..."` |
| `counters.<name>` | int | count | `1` | Custom counters; name from scenario XML |
| `media.rtp_packets_sent` | int | packets | `2500` | Optional — present only if RTP active |
| `media.rtp_packets_received` | int | packets | `2498` | Optional — present only if RTP active |
| `media.rtcp_max_jitter_ts` | int | RTP TS units | `120` | Optional. Convert to ms via codec clock (see Codec→ms section in SKILL.md) |
| `media.rtcp_max_fraction_lost` | float | 0..1 | `0.001` | Optional — fraction of packets lost |
| `media.per_call_min_rtp_packets_received` | int | packets | `2498` | Optional |
| `from` | string | SIP header | `<sip:redacted@example.test>` | Optional in some scenarios |
| `to` | string | SIP header | `<sip:redacted@example.test>` | Optional |
| `request_uri` | string | SIP URI | `sip:redacted@example.test` | Optional |

The rows above are the expected baseline. After writing the file, run the verification commands in Step 5 plus this one to reconcile against the actual fixture:

```bash
diff <(jq -r 'paths(scalars) | join(".")' /root/gosipper-skills/gossipper-analyze/examples/call-record-success-with-media.jsonl | sort -u) \
     <(grep -oE '^\| `[a-z_.<>]+`' /root/gosipper-skills/gossipper-analyze/references/output-schema-reference.md | sed -E 's/^\| `//; s/`$//' | sort -u)
```

Add a row for any field in the fixture but not the table; remove or annotate any row not present in any fixture.

### Field presence by call outcome

- **Success with media:** all fields above present.
- **Success, signaling-only:** `media.*` fields absent (or all-zero — confirm from `call-record-success-signaling-only.jsonl`).
- **Failure (e.g. `timeout`):** `media.*` absent; `duration_ms` may equal `recv_timeout_ms`; `end_time` may equal `start_time + timeout`.

Be defensive about field presence — if a field your analysis needs is missing, surface as a data-quality concern (see SKILL.md `concerns[]` schema).

### Schema-drift detection

If a future Gossipper version produces records whose key set differs from the table above, re-inventory:

```bash
head -1 calls.jsonl | jq 'keys_unsorted'
diff <(jq 'keys_unsorted' calls.jsonl | head -1) <(echo '<expected keys from table>')
```

The recipe is the canonical staleness check — used to be the inventory step, now the regression detector.
```

The "Fill the actual fields..." note in the template above is a reminder during implementation, not part of the final committed text — remove it before completing the step.

- [ ] **Step 5: Verification**

Run:
```bash
grep -c "Field list is NOT enumerated" /root/gosipper-skills/gossipper-analyze/references/output-schema-reference.md
```
Expected: `0`. The pre-existing "NOT enumerated" sentence is gone.

Run:
```bash
grep -c "^| " /root/gosipper-skills/gossipper-analyze/references/output-schema-reference.md | head -1
```
Expected: matches at least 15+ table rows (your field count from Step 2). Sanity check that the table has substance.

---

## Task 4: Update analyze SKILL.md to reference the enumerated schema

**Files:**
- Modify: `gossipper-analyze/SKILL.md:90` (workflow step 4)
- Modify: `gossipper-analyze/SKILL.md:162` (gotcha #6)

- [ ] **Step 1: Read current text at the two anchors**

Read `gossipper-analyze/SKILL.md:90` — should say "**Inventory the schema on first encounter** since field list isn't enumerated upstream: `head -1 calls.jsonl | jq 'keys_unsorted'`."

Read `gossipper-analyze/SKILL.md:162` — should say "**`gossipper_call_record_v1` field list isn't enumerated upstream.** Inventory on first encounter via `head -1 calls.jsonl | jq 'keys_unsorted'`. Be defensive about field presence."

- [ ] **Step 2: Edit line 90**

Replace:
```
4. **Per-call records JSONL** for individual failed-call diagnostics — find failed calls by `result != "success"` and pull their Call-IDs. **Inventory the schema on first encounter** since field list isn't enumerated upstream: `head -1 calls.jsonl | jq 'keys_unsorted'`.
```

With:
```
4. **Per-call records JSONL** for individual failed-call diagnostics — find failed calls by `result != "success"` and pull their Call-IDs. **Field list enumerated** in `references/output-schema-reference.md`; if `schema_version` differs from `gossipper_call_record_v1`, re-inventory via the drift-detection recipe in that doc.
```

- [ ] **Step 3: Edit line 162 (gotcha #6)**

Replace:
```
6. **`gossipper_call_record_v1` field list isn't enumerated upstream.** Inventory on first encounter via `head -1 calls.jsonl | jq 'keys_unsorted'`. Be defensive about field presence.
```

With:
```
6. **`gossipper_call_record_v1` field list is now enumerated** in `references/output-schema-reference.md`. Be defensive about field presence — failure-mode records omit `media.*` and some signaling fields. If `schema_version` differs from `gossipper_call_record_v1`, follow the drift-detection recipe.
```

- [ ] **Step 4: Verification**

Run:
```bash
grep -c "field list isn't enumerated\|isn't enumerated upstream" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `0`. Both stale phrases are gone.

Run:
```bash
grep -c "enumerated in.*references/output-schema-reference" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: ≥ 1. The new cross-reference is in place.

---

## Task 5: Resolve `[partial]` marker #1 — TLS flags

**Files:**
- Modify: `gossipper-run/references/cli-reference.md:78-79`
- Reference: `docs/_audit-artifacts/cli-help.txt`
- Reference: `docs/03-run-skill-reference.md`

- [ ] **Step 1: Extract the live TLS flag block from `cli-help.txt`**

Run:
```bash
grep -E "^[[:space:]]+-tls_" /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt
```
Expected: a list of `-tls_*` flags with their inline descriptions. If the help text uses a different prefix (e.g., `-tls-` with dash), adjust. If grep returns nothing, scan the file manually for the TLS section: `grep -n -i "tls" /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt`.

- [ ] **Step 2: Cross-reference the audit doc**

Run:
```bash
grep -n "tls\|TLS" /root/gosipper-skills/docs/03-run-skill-reference.md | head -30
```
Expected: the audit-doc TLS section. Note any wording or examples worth preserving.

- [ ] **Step 3: Identify drift between live and audit**

Compare the flag list from Step 1 with the table in `cli-reference.md:73-76` plus the audit doc. Drift cases:
- Flag exists in `cli-help.txt` but not in `cli-reference.md` → **add** to the table (live source of truth).
- Flag in `cli-reference.md` but not in `cli-help.txt` → **remove** (live wins, may have been deprecated).
- Different defaults or descriptions → **rewrite** from live; note the original in a comment if the wording carried context.

Write a one-line drift entry for each delta — format: `- TLS: <flag> <added|removed|changed>: <why>`. Set these aside for Task 10.

- [ ] **Step 4: Replace the `[partial]` marker with the resolved block**

Edit `gossipper-run/references/cli-reference.md` to:
- Expand the table at lines 73-76 with any new TLS flags discovered.
- Remove lines 78-79 (the `[partial — full TLS cipher / version flag list to verify against audit doc]` marker).
- If TLS version/cipher flags exist (e.g., `-tls_min_version`, `-tls_ciphers`), add them to the table with their actual defaults from `cli-help.txt`.

The final block should have:
- A complete TLS flag table (no marker).
- No `[partial]` text in this section.

- [ ] **Step 5: Verification**

Run:
```bash
grep -n "\[partial.*tls\|\[partial.*TLS" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: no matches. Marker #1 resolved.

---

## Task 6: Resolve `[partial]` marker #2 — `-rtp_*` flags

**Files:**
- Modify: `gossipper-run/references/cli-reference.md:91-92`
- Reference: `docs/_audit-artifacts/cli-help.txt`
- Reference: `docs/03-run-skill-reference.md`

- [ ] **Step 1: Extract the live `-rtp_*` flag block**

Run:
```bash
grep -E "^[[:space:]]+-rtp_" /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt
```
Expected: enumeration of `-rtp_*` flags. Note any not already in the table at `cli-reference.md:83-89`.

- [ ] **Step 2: Cross-reference audit doc**

Run:
```bash
grep -n "\-rtp_\|rtp send\|rtp_send" /root/gosipper-skills/docs/03-run-skill-reference.md | head -20
```
Expected: the audit doc's RTP coverage.

- [ ] **Step 3: Compute drift, write entries for Task 10**

Same procedure as Task 5 Step 3. Format: `- RTP: <flag> <added|removed|changed>: <why>`.

- [ ] **Step 4: Replace the `[partial]` marker**

Edit `cli-reference.md`:
- Extend the table at lines 83-89 with any new flags from Step 1.
- Remove lines 91-92 (the `[partial — `-rtp_*` flag enumeration to verify against audit doc]` marker).
- Keep the surrounding context (CGO `-tags audio` note at lines 93-94) intact.

- [ ] **Step 5: Verification**

Run:
```bash
grep -n "\[partial.*-rtp_\|\[partial.*rtp" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: no matches. Marker #2 resolved.

---

## Task 7: Resolve `[partial]` marker #3 — `-health_*` flags

**Files:**
- Modify: `gossipper-run/references/cli-reference.md:168-170` (approximate — verify exact lines)
- Reference: `docs/_audit-artifacts/cli-help.txt`
- Reference: `docs/04-analyze-skill-reference.md`
- Reference: `gossipper-analyze/SKILL.md:131-142` (the `-health_*` table already there)

- [ ] **Step 1: Extract the live `-health_*` flag block**

Run:
```bash
grep -E "^[[:space:]]+-health_" /root/gosipper-skills/docs/_audit-artifacts/cli-help.txt
```
Expected: enumeration of `-health_*` flags. The analyze SKILL.md table at lines 131-142 already enumerates seven flags — confirm they all appear in `cli-help.txt`.

- [ ] **Step 2: Find the marker's current location**

Run:
```bash
grep -n "\[partial.*health_\|\[partial.*health" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: one match, around line 168. Verify the marker is for the `-health_*` enumeration specifically (the Step 0 grep showed line 168 referencing health flags).

- [ ] **Step 3: Cross-reference audit doc**

Run:
```bash
grep -n "health_" /root/gosipper-skills/docs/04-analyze-skill-reference.md | head -20
```
Expected: the analyze audit-doc's health coverage.

- [ ] **Step 4: Compute drift, write entries**

Same procedure. Format: `- Health: <flag> <added|removed|changed>: <why>`. Compare three sources: live, analyze audit doc, analyze SKILL.md table at line 131.

- [ ] **Step 5: Replace the `[partial]` marker**

Edit `cli-reference.md`:
- Either inline the full `-health_*` table here (duplicating the analyze SKILL.md content), OR replace the marker with a cross-reference: "Full `-health_*` enumeration → `gossipper-analyze/SKILL.md` `## Health threshold authoring`."
- The cross-reference approach is preferred (DRY) — `cli-reference.md` is a flag reference, but the `-health_*` semantic detail (Pass condition, codec conversion) lives naturally in analyze.
- Remove the `[partial]` marker line(s) entirely.

- [ ] **Step 6: Verification**

Run:
```bash
grep -n "\[partial.*health" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: no matches. Marker #3 resolved.

---

## Task 8: Resolve `[partial]` marker #4 — HTTP management API endpoints

**Files:**
- Modify: `gossipper-run/references/cli-reference.md:289` (and surrounding)
- Reference: `docs/_audit-artifacts/server-help.txt`
- Reference: `docs/03-run-skill-reference.md`

This is the highest-drift-risk marker per spec — `server -h` may not enumerate REST endpoints, so we likely need `curl` against a running server.

- [ ] **Step 1: Read the current marker context**

Read `gossipper-run/references/cli-reference.md:280-295` to see what the section already documents about HTTP management.

- [ ] **Step 2: Check server-help for endpoint hints**

Run:
```bash
grep -E "api/v|endpoint|GET|POST|/api" /root/gosipper-skills/docs/_audit-artifacts/server-help.txt | head -20
```
Expected: maybe nothing — most flag-style help doesn't enumerate REST routes. If empty, proceed to Step 3.

- [ ] **Step 3: Start a server, probe endpoints**

Run:
```bash
gossipper server -listen :18080 > /tmp/server-stdout.log 2>&1 &
echo $! > /tmp/server.pid
sleep 2
```
Expected: server listening on port 18080. If the flag for listen-port is named differently, discover via `grep -iE "listen|port" /root/gosipper-skills/docs/_audit-artifacts/server-help.txt`. Pick a port unlikely to collide (18080 chosen for that reason).

- [ ] **Step 4: Probe candidate endpoints**

Run:
```bash
for ep in /api/v1/runs /api/v1/run /api/v2/runs /api/v2/jobs /api/v1/status /api/v1/health /api/healthz; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://127.0.0.1:18080$ep")
  echo "$ep -> $code"
done
```
Expected: a mix of 200 / 404 / 405 / 401. Any non-404 is a real endpoint to document. For 200s, capture the response shape with `curl -s "http://127.0.0.1:18080$ep" | head -20`.

- [ ] **Step 5: Discover endpoints via OPTIONS / introspection**

Run:
```bash
curl -s -X OPTIONS http://127.0.0.1:18080/ -i | head -20
curl -s http://127.0.0.1:18080/ -i | head -20
curl -s http://127.0.0.1:18080/api -i | head -20
```
Expected: hopefully a 405 with `Allow:` header listing methods, or a 404 with an error body hinting at routes, or — if we're lucky — a route index at `/api`. Document anything informative.

- [ ] **Step 6: Cross-reference the audit doc**

Run:
```bash
grep -nE "/api/v|/api/run|/api/job|HTTP API" /root/gosipper-skills/docs/03-run-skill-reference.md | head -20
```
Expected: the audit doc's HTTP API enumeration. Use this as the canonical list — confirm which endpoints actually exist via Step 4's probing.

- [ ] **Step 7: Tear down server**

Run:
```bash
kill $(cat /tmp/server.pid) 2>/dev/null; rm -f /tmp/server.pid
```

- [ ] **Step 8: Replace the `[partial]` marker**

Edit `cli-reference.md`:
- Replace the `[partial — full endpoint enumeration to verify against audit doc]` with a table sourced from (a) live probing in Steps 4–5 and (b) the audit doc. Schema columns: `Method | Path | Purpose | Response shape (key fields)`.
- For endpoints that returned 200 in Step 4, the response key fields come from the actual response body. For audit-doc-only endpoints (not confirmed live), add a `notes` column entry: "audit doc only, not verified live 2026-05-25".
- Remove the `[partial]` marker.

- [ ] **Step 9: Compute drift entries**

Format: `- HTTP API: <method> <path> <added|removed|changed>: <why>`. Highest drift surface — capture every audit-vs-live discrepancy.

- [ ] **Step 10: Verification**

Run:
```bash
grep -n "\[partial.*endpoint\|\[partial.*API" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: no matches. Marker #4 resolved.

---

## Task 9: Resolve `[partial]` marker #5 — `ui` / `worker` sub-flags

**Files:**
- Modify: `gossipper-run/references/cli-reference.md:355` (and surrounding)
- Reference: `docs/_audit-artifacts/server-ui-help.txt` (from Task 1 Step 4)
- Reference: `docs/_audit-artifacts/server-worker-help.txt` (from Task 1 Step 4)
- Reference: `docs/03-run-skill-reference.md`

- [ ] **Step 1: Read the current section**

Read `gossipper-run/references/cli-reference.md:350-362` to see what's already documented about `ui` and `worker`.

- [ ] **Step 2: Confirm the captured sub-flag help exists**

Run:
```bash
ls -la /root/gosipper-skills/docs/_audit-artifacts/server-ui-help.txt \
       /root/gosipper-skills/docs/_audit-artifacts/server-worker-help.txt 2>&1
```
Expected: both files exist (captured in Task 1 Step 4). If either is missing, return to Task 1 Step 4 with the form that actually works for that subcommand.

- [ ] **Step 3: Cross-reference audit doc**

Run:
```bash
grep -nE "ui_data_dir|worker|ui sub" /root/gosipper-skills/docs/03-run-skill-reference.md | head -20
```
Expected: the audit doc's `ui` / `worker` content.

- [ ] **Step 4: Replace the `[partial]` marker**

Edit `cli-reference.md`:
- Add a `ui` sub-flags table sourced from `server-ui-help.txt`. Include the `ui_data_dir` flag the current text already mentions (line 355 references it).
- Add a `worker` sub-flags table sourced from `server-worker-help.txt`.
- Remove the `[partial — ...]` marker.

- [ ] **Step 5: Compute drift entries**

Format: `- UI subflags: <flag> <added|removed|changed>: <why>` and `- Worker subflags: <flag> <added|removed|changed>: <why>`.

- [ ] **Step 6: Verification**

Run:
```bash
grep -n "\[partial" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: no matches anywhere in the file. **All five markers resolved.**

---

## Task 10: Add audit-drift section to `cli-reference.md`

**Files:**
- Modify: `gossipper-run/references/cli-reference.md` (append at end)

- [ ] **Step 1: Collect drift entries from Tasks 5–9**

Gather every drift entry written during Tasks 5–9 (Step 3 in 5/6/7, Step 9 in 8, Step 5 in 9). If there were zero drift entries (live and audit perfectly agreed), this task is still needed but produces a "No drift discovered" entry.

- [ ] **Step 2: Append the drift section**

Append to `cli-reference.md`. For each subsection, paste the drift entries gathered in Step 1. If a subsection had zero entries, write a single line `No drift.` instead of leaving it blank.

Template:

```markdown

## Audit drift discovered 2026-05-25

Cross-checking `gossipper -h` and `gossipper server -h` (live, Gossipper 0.1.60-rtcpmuxpatch2) against the audit docs in `docs/0[34]-*-skill-reference.md` during Spec A's `[partial]` marker resolution surfaced the following deltas. Live output is canonical; entries below are recorded for future audit-doc maintenance.

### TLS

<paste TLS drift entries from Task 5 Step 3, one per bullet; or `No drift.`>

### -rtp_*

<paste -rtp_* drift entries from Task 6 Step 3, one per bullet; or `No drift.`>

### -health_*

<paste -health_* drift entries from Task 7 Step 4, one per bullet; or `No drift.`>

### HTTP management API

<paste HTTP API drift entries from Task 8 Step 9, one per bullet; or `No drift.`>

### ui / worker sub-flags

<paste ui/worker drift entries from Task 9 Step 5, one per bullet; or `No drift.`>
```

Replace each `<paste ...>` line with the actual collected entries before saving.

- [ ] **Step 3: Verification**

Run:
```bash
grep -c "## Audit drift discovered" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: `1`. Section added.

Run:
```bash
grep -c "\[partial" /root/gosipper-skills/gossipper-run/references/cli-reference.md
```
Expected: `0`. **No `[partial]` markers remain anywhere in the file.**

---

## Task 11: Encode PCMU/8kHz default in `gossipper-analyze/SKILL.md`

**Files:**
- Modify: `gossipper-analyze/SKILL.md:123` (the "always ask the user" line)
- Modify: `gossipper-analyze/SKILL.md:113-123` (Codec → ms conversion section)

- [ ] **Step 1: Read current text**

Read `gossipper-analyze/SKILL.md:113-123` — confirm the section header and the closing line ("Always report jitter in ms. Always state the codec assumption. If the codec isn't inferable from the scenario or call record, flag it as a data-quality note and ask the user.").

- [ ] **Step 2: Edit the closing line (around line 123)**

Replace:
```
Always report jitter in ms. Always state the codec assumption. If the codec isn't inferable from the scenario or call record, flag it as a data-quality note and ask the user.
```

With:
```
Always report jitter in ms. Always state the codec assumption.

**Codec inference rules:**

1. **Built-in scenarios (`-sn uac`, `-sn uas`):** assume PCMU at 8000 Hz, 20 ms ptime. Record `codec_assumed` in the findings report's `concerns[]` (see Concerns schema below). Do **not** prompt the user.
2. **Custom scenarios (`-sf <file>`):** if the SDP / scenario doesn't declare a codec, ask the user. Built-in defaults do NOT apply.
3. **Override:** user may supply `codec=<g711a|g722|opus|...>` as an analyze-time hint, or annotate the run-profile JSON with a `codec_assumption` field. Override always wins; record the user's value in findings `inputs.codec_assumption`.
```

- [ ] **Step 3: Update the findings-report template (lines 207, 228)**

Look at line 207 — it says `Media (if applicable; codec: <>):` — already accommodates codec disclosure. Leave that line unchanged.

Look at line 228 — it lists data-quality notes including `codec assumption`. Replace:
```
  <dropped_logs > 0 / missing summary / codec assumption / etc.>
```

With:
```
  <see concerns[] section above for structured notes>
```

(The `concerns[]` schema is added in Task 12 — make sure Task 12 lands the schema before this cross-reference confuses a reader.)

- [ ] **Step 4: Verification**

Run:
```bash
grep -c "ask the user" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: at most 1 (the line in custom-scenario rule #2). If higher, additional stale references to "ask the user" exist — review and update.

Run:
```bash
grep -c "Codec inference rules" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `1`. The new section is in place.

---

## Task 12: Encode `concerns[]` schema in `gossipper-analyze/SKILL.md`

**Files:**
- Modify: `gossipper-analyze/SKILL.md:193-196` (verdict vocabulary in template)
- Modify: `gossipper-analyze/SKILL.md` (append new "Concerns reference" subsection)

- [ ] **Step 1: Fix verdict vocabulary in findings template (line 196)**

Read `gossipper-analyze/SKILL.md:193-196`. Line 196 currently shows:
```
Verdict:           pass | degraded | breach | hard_error
```

Replace with:
```
Verdict:           pass | breach | hard_error
Concerns:          <see concerns[] section below; may be empty>
```

This removes the `degraded` tier (per spec decision) and introduces the `concerns[]` line in the template.

- [ ] **Step 2: Search for any other `degraded` references**

Run:
```bash
grep -n "degraded" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: zero matches after Step 1's edit. If non-zero, review each occurrence and remove or rewrite. The vocabulary is now strictly three-tier.

- [ ] **Step 3: Add the Concerns reference subsection**

Append to `gossipper-analyze/SKILL.md`, after the "Always-remember gotchas" section (which ends around line 167) and before "## Going deeper" (line 168):

```markdown
## Concerns schema

Verdict is binary-ish — `pass | breach | hard_error`. **Concerns** carry soft signal that doesn't change the verdict but a reviewer should see. Always emit as a top-level `concerns[]` array in the findings JSON; empty array is fine.

### Shape

```json
{
  "verdict": "pass",
  "inputs": {
    "self_tag": "...",
    "codec_assumption": "PCMU/8000"
  },
  "concerns": [
    {
      "code": "jitter_variance_high",
      "severity": "info",
      "message": "Jitter mean 8ms (within 30ms budget) but stddev 12ms — high variance",
      "metric": { "name": "jitter_stddev_ms", "value": 12, "threshold": null }
    }
  ]
}
```

`severity` is one of `info | notice`. Anything that should fail a run goes into `verdict: breach`, not `concerns[]`.

### Trigger codes

| Code | Trigger condition | Severity | Example metric |
|---|---|---|---|
| `jitter_variance_high` | Jitter mean within budget, but stddev > 50% of mean | `info` | `jitter_stddev_ms` |
| `retransmit_present` | Any signaling retransmits, even if call completed | `info` | `retransmits` |
| `codec_assumed` | Codec inferred via the PCMU default rule for `-sn uac/uas` runs | `info` | n/a |
| `partial_data` | Summary JSON missing fields the schema expects (`dropped_logs > 0` qualifies) | `notice` | depends |

Add new codes only when a recurring case warrants one — don't proliferate single-use codes.

### When to emit which

- `pass` + non-empty `concerns[]` → "passed, but reviewer should see X." Common case.
- `breach` + `concerns[]` → "failed on threshold Y, also worth noting Z." Concerns are additive, not redundant with breach detail.
- `hard_error` + `concerns[]` → rare but valid; concerns might note "summary missing — `dropped_logs > 0` makes verdict provisional."
```

- [ ] **Step 4: Verification**

Run:
```bash
grep -c "## Concerns schema" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `1`.

Run:
```bash
grep -c "degraded" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `0`. Verdict vocabulary now strictly three-tier.

Run:
```bash
grep -nE "jitter_variance_high|retransmit_present|codec_assumed|partial_data" \
  /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: each of the four codes appears at least once.

---

## Task 13: Update `docs/to-do.md` to reflect resolved items

**Files:**
- Modify: `docs/to-do.md`

- [ ] **Step 1: Read current to-do.md**

Read `/root/gosipper-skills/docs/to-do.md` start-to-end. Identify the three sections to update:
- "Known unresolved items in reference docs" → all 5 `[partial]` markers + schema gap closed.
- "Open design questions" → both questions answered.
- "Last updated:" → bump to 2026-05-25.

- [ ] **Step 2: Replace "Known unresolved items in reference docs" section**

Replace the existing section (from the `## Known unresolved items in reference docs` heading down to but not including the next `## ` heading) with:

```markdown
## Known unresolved items in reference docs

### `[partial — verify against audit doc]` markers — RESOLVED 2026-05-25

All 5 markers in `gossipper-run/references/cli-reference.md` resolved against live `gossipper -h` / `gossipper server -h` output. Live capture preserved under `docs/_audit-artifacts/`. Drift discovered during resolution recorded in `cli-reference.md` "Audit drift discovered 2026-05-25" section.

### Schema gap — RESOLVED 2026-05-25

`gossipper_call_record_v1` field list enumerated in `gossipper-analyze/references/output-schema-reference.md` from real fixtures committed under `gossipper-analyze/examples/call-record-*.jsonl`. Drift-detection recipe (`head -1 calls.jsonl | jq 'keys_unsorted'`) preserved as the canonical staleness check.
```

- [ ] **Step 3: Replace "Open design questions" section**

Replace with:

```markdown
## Open design questions — RESOLVED 2026-05-25

- **Codec default for `-sn uac/uas` runs:** PCMU/8000 Hz/20ms ptime, applied silently to built-in scenarios. Override via `codec=<name>` hint. Custom scenarios still prompt. See `gossipper-analyze/SKILL.md` "Codec inference rules".

- **Findings-report severity vocabulary:** kept three-tier (`pass | breach | hard_error`); added structured `concerns[]` field for soft signals. See `gossipper-analyze/SKILL.md` "Concerns schema".
```

- [ ] **Step 4: Bump the "Last updated" date**

Find the `Last updated:` line near the top and change to `2026-05-25`.

- [ ] **Step 5: Verification**

Run:
```bash
grep -c "RESOLVED 2026-05-25" /root/gosipper-skills/docs/to-do.md
```
Expected: at least `3` (one for markers, one for schema, one for design questions).

---

## Task 14: Final verification — Spec A done-when checks

**Files:** none (verification only)

This is the "all hard checks pass" gate before declaring Spec A complete.

- [ ] **Step 1: Zero `[partial]` markers**

Run:
```bash
grep -rn "\[partial" /root/gosipper-skills/gossipper-run/ \
                     /root/gosipper-skills/gossipper-analyze/ \
                     /root/gosipper-skills/gossipper-build/
```
Expected: no matches.

- [ ] **Step 2: No `TBD` / `TODO` in user-facing skill files**

Run:
```bash
grep -rn "TBD\|TODO" /root/gosipper-skills/gossipper-run/ \
                     /root/gosipper-skills/gossipper-analyze/ \
                     /root/gosipper-skills/gossipper-build/
```
Expected: no matches in any of the three skill directories. Audit-artifact files under `docs/_audit-artifacts/` may contain `TODO` strings from Gossipper's own help text — those are tool-output content, not gaps in our skills.

- [ ] **Step 3: Schema table populated**

Run:
```bash
grep -A 1 "Field list enumerated 2026-05-25" \
  /root/gosipper-skills/gossipper-analyze/references/output-schema-reference.md
```
Expected: the "enumerated 2026-05-25" marker present. No `keys_unsorted` placeholder remains as the primary description.

Run:
```bash
grep -c "Field list is NOT enumerated" \
  /root/gosipper-skills/gossipper-analyze/references/output-schema-reference.md
```
Expected: `0`. Old "NOT enumerated" phrasing gone.

- [ ] **Step 4: Call-record fixtures committed**

Run:
```bash
ls /root/gosipper-skills/gossipper-analyze/examples/
```
Expected: at least one `call-record-*.jsonl` file present. Ideally three (`success-with-media`, `success-signaling-only`, `failure`).

Run:
```bash
for f in /root/gosipper-skills/gossipper-analyze/examples/call-record-*.jsonl; do
  jq -e '.schema_version == "gossipper_call_record_v1"' "$f" >/dev/null \
    && echo "OK: $f" \
    || echo "FAIL: $f"
done
```
Expected: every line says `OK`. No fixture lacks `schema_version`.

- [ ] **Step 5: PCMU default + concerns[] schema documented**

Run:
```bash
grep -c "Codec inference rules\|## Concerns schema" \
  /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `2` (one for each heading).

Run:
```bash
grep -c "degraded" /root/gosipper-skills/gossipper-analyze/SKILL.md
```
Expected: `0`. Three-tier vocabulary locked.

- [ ] **Step 6: Audit artifacts committed**

Run:
```bash
ls -la /root/gosipper-skills/docs/_audit-artifacts/
```
Expected: at minimum `cli-help.txt` and `server-help.txt`. Ideally also `server-ui-help.txt` and `server-worker-help.txt`.

- [ ] **Step 7: to-do.md reconciled**

Run:
```bash
grep -c "RESOLVED 2026-05-25" /root/gosipper-skills/docs/to-do.md
```
Expected: ≥ `3`. Both design questions and the schema/markers section marked resolved.

- [ ] **Step 8: Final smoke — read each file modified by this plan**

Cat each modified file end-to-end and skim for visual problems (broken markdown tables, orphaned headings, stale references). Files to skim:

- `gossipper-run/references/cli-reference.md`
- `gossipper-analyze/SKILL.md`
- `gossipper-analyze/references/output-schema-reference.md`
- `docs/to-do.md`

This is a judgment check — no exact failure criterion. If something looks broken (e.g., a table missing a header row, a heading at the wrong level), fix in place.

- [ ] **Step 9: Spec A is complete**

If Steps 1–8 all pass, Spec A's done-when criteria are satisfied. The repo is ready for Spec B (plugin packaging + git init).

Surface to user: "Spec A complete. All hard checks pass. Ready to proceed to Spec B."

---

## Out-of-band scenarios

These aren't part of the happy path but should be handled if they come up.

### If Gossipper isn't reachable mid-plan

Task 0 catches this up front. If Gossipper becomes unavailable later (e.g., after Task 1 succeeded but before Task 2), Tasks 2 and 8 are blocked. Tasks 3, 5–7, 9, 11–13 can proceed if Tasks 1 and 2 already completed — fall back to the audit docs for Tasks 5–7, 9, and document the schema table from whatever fixture data was already captured.

### If a `[partial]` block actually has no audit-doc entry

Spec sets live as the source of truth. If the audit doc is silent, that's fine — write the block from live alone and add a drift entry "audit doc didn't cover X — live used as sole source."

### If a `[partial]` block has audit-doc content but live shows the flag/endpoint doesn't exist

Most likely cause: audit doc was written against a different version. Live wins — remove the audit-doc-only content and note as removed in the drift section.

### Re-running an individual task

Every task is idempotent given the same fixture inputs. Re-running Tasks 5–9 (marker resolution) on an already-resolved marker is a no-op. Re-running Task 2 (capture) overwrites fixtures with fresh ones — only do this intentionally.
