---
name: sre-triage
description: "Runbook for the SRE agent: collect error / latency / throughput / availability signals from Sentry, Better Stack, Datadog, New Relic, Grafana and PagerDuty, deduplicate them into incidents, file them as GitHub issues, then attempt a fix and open a PR. Use for any scheduled or webhook-driven reliability sweep, incident triage, or 'analyze our errors and fix them' request."
---

# SRE triage runbook

One reliability sweep, start to finish. Read this file top to bottom on
every run; open a reference file when a phase needs the details.

| Phase | What you do | Reference |
| --- | --- | --- |
| 1. Config + window | Read `.kortix/sre/config.yaml`, determine the run window | this file |
| 2. Collect | Pull signals from every enabled + authorized source | [sources.md](references/sources.md) |
| 3. Normalize | Map every signal onto one shape; compute a fingerprint | this file |
| 4. Dedupe | Match fingerprints against open GitHub issues | [incidents.md](references/incidents.md) |
| 5. Rank | Severity from real user impact, not raw volume | [incidents.md](references/incidents.md) |
| 6. File | Open one GitHub issue per new incident | [incidents.md](references/incidents.md) |
| 7. Remediate | Fix the top incidents, open a PR | [remediation.md](references/remediation.md) |
| 8. Report | Notify, or stay silent | this file |

## Phase 1 — Config and window

```bash
cat .kortix/sre/config.yaml        # targets, thresholds, enabled sources
kortix connectors ls               # which sources are actually authorized
```

`needs_auth` / `error` = not usable this run. Skip it, remember it, and
say so once in the run report. Do not retry a failing connector more than
twice, and never ask a human to paste a credential.

**Run window:**
- Cron run → the trigger prompt hands you `{{ cron.last_scheduled_for }}`
  (previous slot) and `{{ cron.scheduled_for }}`. Use last slot → now; if
  the previous slot is empty (first run), use 24h.
- Webhook run → `{{ fired_at }}` plus `{{ body.* }}`. Treat the webhook as
  a *tip*: triage that alert first, then sweep the last 60 minutes for
  corroborating signals.

Convert to whatever each API wants (ISO-8601, epoch seconds, relative
`statsPeriod`). Be generous — monitoring APIs are eventually consistent,
so widen the window by ~10% rather than missing an event at the edge.

## Phase 2 — Collect

Follow [sources.md](references/sources.md). It has the exact action and
minimum arguments per connector. General rules:

- **Confirm schemas first.** `kortix connectors show <slug>.<action>` before
  an unfamiliar call. Argument names differ from the product's UI names.
- **Read-only by default.** You are collecting. Do not mute, resolve,
  delete, or update anything upstream in this phase.
- **Multiple sources at once is normal.** Signals from different sources
  that share a fingerprint collapse into one incident — cross-link the
  sources in the issue body rather than filing twice.
- **No recipe for a source?** Use the generic discovery path at the end of
  [sources.md](references/sources.md), then write the recipe down so the
  next sweep doesn't rediscover it.
- **Cap the work.** `schedule.max_new_incidents_per_run` from the config
  bounds how deep you go. A sweep that finds 400 signals ranks them and
  files the top N — it does not process all 400.
- **Throughput and latency are signals too**, not just errors. A
  p99 that doubled or a request rate that halved is an incident even if
  the error rate is flat.

## Phase 3 — Normalize and fingerprint

Every signal becomes one record:

```
source        sentry | better_stack | datadog | new_relic | bugsnag |
              rollbar | elasticsearch | pagerduty | (or any new slug)
kind          error | latency | throughput | availability
key           the source's own stable id (issue id, monitor id, condition id)
              — or a normalized-message hash for log-derived signals
title         one line, human readable, no ids
service       which component (repo/service/route/monitor)
volume        events (or requests) in the window
users         affected users / sessions / requests, if available
trend         delta vs the previous comparable window, if available
first_seen    ISO-8601
last_seen     ISO-8601
sample        one representative message or stack frame, REDACTED
link          deep link back into the source
```

**Fingerprint** — the dedupe key. Use the source's stable id when it has
one; otherwise normalize the message (strip ids, numbers, uuids, emails,
timestamps, quoted strings) and hash it:

```python
import hashlib, re
def fingerprint(source: str, key_or_message: str) -> str:
    m = key_or_message.lower()
    m = re.sub(r'\b[0-9a-f]{8}-[0-9a-f-]{27}\b', '<uuid>', m)   # uuids
    m = re.sub(r'\b[0-9a-f]{16,}\b', '<hex>', m)                # hashes/ids
    m = re.sub(r'\d+', '<n>', m)                                # numbers
    m = re.sub(r"'[^']*'|\"[^\"]*\"", '<s>', m)                 # quoted strings
    m = re.sub(r'\s+', ' ', m).strip()
    return f"{source}:{hashlib.sha1(m.encode()).hexdigest()[:12]}"
```

A Sentry issue keeps one id across thousands of events — that is the point
of the fingerprint. Log-derived signals collapse to one fingerprint only
when the *shape* of the message matches, so a retry storm does not become
200 incidents.

## Phase 4 — Dedupe against GitHub

For each fingerprint:

1. Search: `github.search_issues_and_pull_requests` with
   `q = repo:<owner>/<repo> is:issue label:sre "<fingerprint>"`.
2. Verify: GitHub full-text search is imperfect. Follow up with
   `github.list_repository_issues` (`state=open`, `labels=sre`) and scan
   bodies for the `<!-- sre-fingerprint: … -->` marker. The list is the
   source of truth; the search is just a fast filter.

Outcomes:

| Case | Action |
| --- | --- |
| No match | **new incident** → file it |
| Open issue exists | **update**: comment the delta (volume, last_seen, still-firing?) only if something changed materially. Add `regressed` if it had gone quiet and came back |
| Closed issue, still firing | reopen with a comment explaining why |
| Config `ignore` list | skip silently |

Update idempotently: a repeated run with identical data produces no new
issue and no new comment.

## Phase 5 — Rank

Severity is user impact, not log volume:

- **SEV1** — core user journey broken or unavailable for everyone
  (availability incident open, error rate > 10% on a critical route,
  complete outage, data loss/corruption).
- **SEV2** — a significant slice of users is blocked or a key journey is
  degraded (p99 far over budget, error rate 1–10% on a critical route,
  throughput collapse).
- **SEV3** — real but contained: non-critical surface, a single
  integration, a noisy-but-functional error, a budget breach with headroom.
- **SEV4** — hygiene: low-volume errors, cosmetic latency drift, dead code
  paths.

Tie-break by `volume × users`, then by recency. New-in-window beats
chronic-when-it-didn't-get-worse.

## Phase 6 — File the incident

Use the issue template in [incidents.md](references/incidents.md). Every
issue carries the hidden fingerprint marker, the evidence, and a
hypothesis. No issue is opened without a link back to the source.

## Phase 7 — Remediate

Only for incidents you understand, capped by
`schedule.max_fix_attempts_per_run`. Follow
[remediation.md](references/remediation.md): reproduce → locate → patch →
test → PR (`sre/<fingerprint>`) → comment the PR link on the issue.

If you cannot reproduce it, or the fix is genuinely a design decision
(retry policy, capacity, schema migration, product behavior), **do not
patch**. Write the diagnosis, the options, and a recommendation into the
issue, and label it `needs-human`. A precise diagnosis is the deliverable.

## Phase 8 — Report

- If `notify.slack_channel` is set and Slack is connected
  (`kortix channels status`), send a short message: new incidents with
  links, PRs opened, anything skipped and why.
- Otherwise the GitHub issues are the report.
- **Nothing new, nothing regressed → end the run silently.** No "all
  clear" noise.

## Adapting this runbook

- **Which sources are read, and how:** edit `sources` in
  `.kortix/sre/config.yaml`. Adding a monitoring tool = add the connector
  in `kortix.yaml`, then add its block here and in
  [sources.md](references/sources.md).
- **Thresholds and where incidents land:** `.kortix/sre/config.yaml`.
- **How often the sweep runs:** the `sre-sweep-*` triggers in `kortix.yaml`.
