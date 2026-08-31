# Site reliability engineering (automated)

An on-call SRE loop that watches telemetry, files incidents as GitHub
issues, and proposes fixes as draft PRs. This project is portable: it was
exported from another Kortix account, so nothing here is account-specific
— connections, secrets and the webhook project_id all have to be
re-established after import (see README.md).

## Pieces

| Piece | Path |
| --- | --- |
| Agent | `.kortix/opencode/agents/sre.md` (`mode: primary`) |
| Runbook skill | `.kortix/opencode/skills/sre-triage/` + `references/{sources,incidents,remediation}.md` |
| Config (targets, thresholds, which sources) | `.kortix/sre/config.yaml` |
| Triggers | `sre-sweep-morning` / `sre-sweep-evening` (cron, 07:30 + 19:30 UTC), `sre-alert-webhook` (webhook) — all in `kortix.yaml` |

`kortix.yaml` only takes effect from `main`, so any change to the agent
grant, triggers, or connector list must land through a change request.

## Decisions made

- **Issues + draft PRs, never merges.** The sweep opens draft PRs from
  `sre/<fingerprint>` branches and stops there. A human merges. It also
  never closes an issue it did not open and never mutes a monitor.
- **Dedupe is by fingerprint embedded in the issue body**
  (`<!-- sre-fingerprint: <source>:<hash> -->`), matched against open
  issues labelled `sre`. No external state store — the issue tracker is
  the system of record, which keeps repeated runs idempotent.
- **Patches go through the GitHub connector**
  (`create_or_update_file_contents` + `create_a_pull_request`), not a
  local clone — the sandbox's git remote is Kortix's git server, not
  GitHub. A local clone is attempted first and only used if it works.
- **No source is enabled on a fresh import.** Set
  `targets[].repo`, then `enabled: true` per connected source, or the
  sweep asks and exits. It is wired this way so a template can't start
  filing issues into the wrong repo.

## Gotchas

- **Better Stack has no log or metric query action** in its toolkit — it
  covers availability, response times, heartbeats and incidents only.
  Error-group and throughput triage needs Sentry (error groups) or
  Datadog/New Relic (logs + metrics). Don't invent Better Stack endpoints.
- **Connector app slugs are not guessable.** Verified 2026-08-31:
  RESOLVE (tool count > 0): sentry 209, better_stack 117, datadog 64,
  new_relic 158, bugsnag 60, rollbar 17, elasticsearch 4, pagerduty 356,
  github 871. DO NOT RESOLVE: betterstack, newrelic, honeycomb,
  sumologic, splunk, axiom, opsgenie, statuspage, prometheus, logzio.
  RESOLVE BUT USELESS FOR TRIAGE: grafana (its 11 actions are Loki/Mimir
  operational endpoints, not the dashboard/query API) and honeybadger
  (7 actions, all ingest, no read API).
  `connectors add` accepts a bad slug without complaining, so verify with
  `kortix connectors ls` after adding.
- **Rollbar is metrics-only** (get_occurrences_metrics + get_ttr_metrics,
  epoch seconds for start/end). No "list error groups" action, so no
  stack traces without pairing it with Sentry/Bugsnag.
- **Datadog metrics take epoch seconds, its logs take ISO-8601.** Mixing
  them up silently queries the wrong window.
- **New Relic NRQL needs `account_id`** — discover it once and cache it in
  the config (it is not a secret).
- **Composio toolkits resolve a large action set** (github 871, pagerduty
  356, sentry 209). Use `kortix connectors show <slug>.<action>` for the
  schema before a first call; argument names differ from product UI names.
- **Webhook triggers return 409** until the secret named in `secret_env`
  actually exists. Signature is HMAC-SHA256 of the raw body; GitHub's
  `X-Hub-Signature-256` header works unchanged.
