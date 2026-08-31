# Incidents — GitHub issues as the system of record

One incident = one issue. The issue is the dedupe key, the audit trail,
and the place a human takes over when the sweep can't finish the job.

## Labels

Check what exists and create what's missing — GitHub's issue API rejects
labels that don't exist yet:

```bash
kortix connectors call github list_labels_for_a_repository '{"owner":"<owner>","repo":"<repo>"}'
kortix connectors call github create_a_label '{"owner":"<owner>","repo":"<repo>","name":"sre","color":"d93f0b","description":"Filed automatically by the SRE sweep"}'
```

Required set (names configurable in `.kortix/sre/config.yaml`):

| Label | Meaning |
| --- | --- |
| `sre` | On every issue this agent touches. The dedupe search filters on it |
| `sev1` … `sev4` | Severity, from the ranking phase |
| `kind/error`, `kind/latency`, `kind/throughput`, `kind/availability` | Signal kind |
| `auto-triaged` | Filed by the sweep, not a human |
| `needs-human` | Diagnosis only — the fix is a decision, not a patch |
| `fix-opened` | A remediation PR is linked |
| `regressed` | Was quiet, came back |

## Fingerprint marker

The last line of every issue body. It is the dedupe key — never reword it
and never let it drift:

```
<!-- sre-fingerprint: sentry:a1b2c3d4e5f6 -->
```

## Issue template

Title: `SEV<n> · <kind> · <service>: <one-line failure>` (≤ 80 chars)

Body:

````markdown
## What is breaking

<One or two sentences. What fails, for whom, and since when.>

## Impact

| Signal | Value | Window |
| --- | --- | --- |
| Events / occurrences | 1,284 | 2026-08-30T07:30Z → 2026-08-31T07:30Z |
| Affected users / sessions | 312 | same |
| Error rate | 4.2% (was 0.3% previous window) | same |
| First seen / last seen | 2026-08-30T22:11Z / 2026-08-31T06:58Z | |

Severity: **SEV2** — <why this severity, in one line: which journey is
degraded and how badly.>

## Evidence

- Source: <Sentry issue DASH-123 / Datadog monitor 456 / New Relic condition 789>
- <deep link into the source>
- Corroborating: <another source that saw the same thing, or "none">

### Sample

```
TypeError: Cannot read properties of undefined (reading 'id')
  at resolveTenant (src/api/tenant.ts:88:23)
  at GET /v1/invoices
```

<Redacted: tokens, emails, connection strings, customer ids.>

## Hypothesis

<The most likely cause, with the file/line/config you suspect. Name the
evidence that supports it and the evidence that would refute it. If you
have none, say so plainly — do not invent a cause.>

## Next steps

- [ ] <reproduce> / <verify hypothesis>
- [ ] <the fix, if safe and obvious>
- [ ] <a guard so it can't regress: test, assertion, alert>

## Scope

- Service / repo: `<owner>/<repo>`
- Environment: production
- Related: <links to earlier incidents or PRs, if any>

---
Filed automatically by the SRE sweep (`sre-triage`). Fingerprint
`<fp>`; do not edit the marker below.

<!-- sre-fingerprint: <fp> -->
````

## Update comments (existing incident)

Only when something materially changed — volume moved a lot, severity
changed, the signal stopped, or it came back:

```markdown
**SRE sweep — 2026-08-31T19:30Z**

Still firing. 3,910 events in the last 12h (was 1,284 in the previous
window) — volume up 3.0×. Last seen 2026-08-31T19:02Z.

Source: <link>
```

If it went quiet for the whole window and the fingerprint is stable,
comment once that it stopped and let a human close it. Do not close
issues yourself.

## Rules

- **One issue per fingerprint.** Never file the same failure as two
  issues because it arrived from two sources — cross-link instead.
- **Evidence or nothing.** No issue without a number, a window, and a
  link to the source.
- **Redact before posting.** Stack traces and logs routinely carry
  tokens, emails, tenant ids, and connection strings.
- **Cap per run.** `schedule.max_new_incidents_per_run`. Rank what you
  found, file the top N, and say in the report how much you left.
- **Never close, delete, or reassign** issues you did not open.
