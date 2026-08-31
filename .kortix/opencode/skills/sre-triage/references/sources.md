# Per-source collection recipes

Every recipe assumes the connector is declared in `kortix.yaml`, granted
to the `sre` agent, and authorized. Confirm the shape before a first call:

Sources with a verified recipe here:

| Connector | Gives you | Gotcha |
| --- | --- | --- |
| `sentry` | error groups, stack traces, releases, volume stats | best error signal; org/projects needed |
| `better_stack` | availability, latency, heartbeats, incidents | **no log or metric query action** |
| `datadog` | logs, metrics, monitors, synthetics, incidents | metrics want epoch **seconds** |
| `new_relic` | APM + arbitrary NRQL | needs `account_id` for NRQL |
| `bugsnag` | error groups, events, trends, releases | closest Sentry equivalent |
| `rollbar` | occurrence metrics, time-to-resolve | **metrics only — no error-group listing** |
| `elasticsearch` | logs you already ship to ES | 4 actions; check the index schema first |
| `pagerduty` | incidents, on-call, escalation | corroborating; writes off by default |

No recipe yet? See [A source with no recipe here](#a-source-with-no-recipe-here)
— the generic path works for any declared connector.

```bash
kortix connectors ls                                   # status per source
kortix connectors show <slug>.<action>                 # exact input schema
kortix connectors call <slug> <action> '<json>'        # the call
```

Timestamps: convert your window per API. ISO-8601 for Sentry/Better
Stack/Datadog logs, **epoch seconds** for Datadog metrics, whatever the
NRQL `SINCE … AGO` clause wants for New Relic.

---

## Sentry — `sentry` (errors, releases, throughput)

Discover first if the org slug isn't in the config:

```bash
kortix connectors call sentry list_organizations '{}'
kortix connectors call sentry retrieve_organization_projects '{"organization_id_or_slug":"<org>"}'
```

| Goal | Action | Minimum args |
| --- | --- | --- |
| Unresolved error groups | `list_an_organizations_issues` | `organization_id_or_slug`, `query:"is:unresolved level:error"`, `statsPeriod:"24h"`, `sort:"freq"`, `project`, `environment` |
| Event volume over time (throughput / error trend) | `retrieve_organization_stats_v2` | `organization_id_or_slug`, `field`, `groupBy`, `statsPeriod:"24h"`, `interval:"1h"`, `project`, `category:"error"` |
| Tags breakdown (which route/browser/release) | `list_a_tags_values_for_an_issue` | `organization_id_or_slug`, `issue_id`, `key` |
| One failing event in full (stack trace, breadcrumbs) | `retrieve_project_event_by_id` | `organization_id_or_slug`, `project_id_or_slug`, `event_id` |
| Regressions / new-in-release | `list_organization_releases`, `retrieve_organization_release_commits` | `organization_id_or_slug` |
| Cron / job misses | `retrieve_monitor_checkins`, `fetch_an_organizations_monitors` | `organization_id_or_slug` |

Notes:
- `statsPeriod` accepts `24h`, `7d`, etc. Use it instead of `start`/`end`
  when you just want "since last sweep".
- `sort:"freq"` surfaces the loudest groups; `sort:"new"` surfaces
  regressions. Pull both views when the window is long.
- The issue `id` (or `shortId`) is your **fingerprint key** — stable across
  every occurrence of that group.
- `start_seer_issue_fix` exists, but prefer doing the fix yourself in this
  sandbox so the patch goes through your tests and your PR.

---

## Better Stack — `better_stack` (uptime, response time, logs, on-call)

| Goal | Action | Args |
| --- | --- | --- |
| Open + recent uptime incidents | `list_incidents_uptime` | `from`, `to`, `resolved:false`, `per_page` |
| Availability per monitor (%) | `get_monitor_availability` | `monitor_id`, `from_date`, `to_date` |
| Latency per monitor | `get_monitor_response_times` | `monitor_id`, `from`, `to`, `limit` |
| All monitors (ids + names) | `list_monitors` | `page`, `per_page` |
| Incident narrative | `list_incidents_timeline` | `incident_id` |
| Heartbeats (cron/job liveness) | `list_heartbeats`, `get_heartbeat_availability` | — |
| Open an incident upstream | `create_incident` | `name`, `summary`, `description`, `policy_id`/`team_name` |

Notes:
- Uptime monitor ids are stable → `better_stack:monitor:<id>` fingerprints.
- **Coverage:** this toolkit covers availability, response times,
  heartbeats (job liveness) and incidents. It has **no log-query or metric
  action**, so "which errors, and how many" must come from another source
  (Sentry for error groups, Datadog/New Relic for logs and throughput) or
  from the alert webhook payload. Say so in the run report instead of
  guessing at endpoints — do not invent Better Stack API calls.
- Combine the three views per monitor: availability (is it up), response
  times (is it fast), incidents (what broke and when). That trio *is* the
  throughput/latency/availability picture from Better Stack.
- `get_heartbeat_availability` is the cron/job liveness equivalent — a
  missed heartbeat is an incident even when no monitor is red.
- Creating an upstream incident is a **write**. Only do it for SEV1/SEV2
  when `sources.better_stack.create_incidents: true` in the config.

---

## Datadog — `datadog` (logs, metrics, monitors, synthetics)

| Goal | Action | Minimum args |
| --- | --- | --- |
| Error log counts by shape | `aggregate_logs` | `filter{query,from,to}`, `compute`, `group_by` |
| Individual error log lines | `search_logs` | `query`, `time_from`, `time_to` (epoch seconds or ISO), `limit` |
| Throughput / latency / saturation | `query_metrics` | `query` (e.g. `avg:trace.http.request.duration.p99{service:api}`), `from_timestamp`, `to_timestamp` (epoch **seconds**) |
| Firing monitors | `list_monitors` | `group_states:"alert"`, `tags`, `page_size` |
| Synthetic check failures | `list_synthetics` | `tags`, `limit` |
| Declared incidents | `list_incidents` | `filter_query`, `sort` |
| Service map / dependencies | `get_service_dependencies` | — |
| Usage / cost drift | `get_usage_summary` | — |

Notes:
- Prefer `aggregate_logs` for counts and `search_logs` only for samples —
  it's much cheaper and it gives you the grouping you need for
  fingerprints.
- Monitor ids are stable → `datadog:monitor:<id>`. Log-derived signals use
  the normalized-message hash from the skill.
- Useful metrics for throughput: `sum:trace.http.request.hits{*}`,
  `avg:trace.http.request.duration.p95{*}`, `avg:docker.cpu.usage{service:x}`,
  `avg:mem.used{service:x}`. Scope with `service:` / `env:` tags.

---

## New Relic — `new_relic` (APM, alerts, arbitrary NRQL)

| Goal | Action | Minimum args |
| --- | --- | --- |
| Alert violations (open + recent) | `get_alerts_violations_json` | `only_open:true`, `start_date`, `end_date` |
| Anything queryable | `execute_nrql_query` | `account_id`, `query` |
| Entities / services | `search_entities`, `get_applications` | `query` / `name`, `page` |
| Error rate, throughput, apdex | `execute_nrql_query` | `SELECT count(*) FROM TransactionError WHERE appName = '<app>' SINCE 24 hours AGO TIMESERIES` |
| p95/p99 latency | `execute_nrql_query` | `SELECT percentile(duration, 95) FROM Transaction WHERE appName = '<app>' SINCE 24 hours AGO TIMESERIES` |
| Deploy correlation | `list_deployments` | `application_id` |
| Logs | `execute_nrql_query` | `SELECT count(*) FROM Log WHERE level = 'ERROR' SINCE 24 hours AGO FACET message` |

Notes:
- `account_id` is required for NRQL. Discover it once via
  `fetch_your_org_id` / `search_entities` and cache it in
  `.kortix/sre/config.yaml` (that value is not a secret).
- Alert condition/policy ids are stable → `new_relic:condition:<id>`.
- NRQL is the escape hatch: if you can phrase the question, you can answer
  it. Use `TIMESERIES` when you need a trend, `FACET` when you need a
  breakdown to fingerprint from.

---

## Bugsnag — `bugsnag` (error groups, events, trends, releases)

A full error-triage toolkit — the closest Sentry equivalent here.

| Goal | Action | Minimum args |
| --- | --- | --- |
| Orgs / projects | `list_organizations`, `list_projects` | — / `organization_id` |
| Error groups (sorted by volume) | `list_errors_on_project` | `project_id`, `sort`, `direction`, `per_page`, `filters` |
| Occurrences of one error | `list_events_for_error` | `project_id`, `error_id`, `full_reports:true` |
| Raw event stream | `list_events_on_project` | `project_id`, `filters`, `sort`, `full_reports` |
| Trend / bucketed counts | `list_trends_for_project_buckets` | `project_id`, `filters`, `buckets_count` |
| Breakdown by field (release, browser…) | `get_pivot_values_on_a_project` | `project_id`, `event_field_display_id` |
| Release correlation | `list_releases`, `list_release_groups` | `project_id` [, `release_stage_name`] |

Notes:
- Error ids are stable → `bugsnag:<error_id>` fingerprints.
- `filters` takes Bugsnag's filter syntax (`error.status`, `event.since`,
  `app.release_stage`, …). Scope to `release_stage:production`.
- Discovery order: `list_organizations` → `list_projects{organization_id}`
  → `list_errors_on_project{project_id}`.

## Rollbar — `rollbar` (occurrence metrics + time-to-resolve)

**Metrics, not item browsing** — this toolkit has no "list error groups"
action. It tells you *how much* and *how fast*, not *which stack trace*.

| Goal | Action | Minimum args |
| --- | --- | --- |
| Occurrence counts over time | `get_occurrences_metrics` | `start_time`, `end_time` (epoch seconds), `group_by`, `aggregates`, `filters`, `granularity`-ish `sort`/`limit` |
| Time-to-resolve | `get_ttr_metrics` | `start_time` (epoch), `project_ids`, `levels`, `function`, `granularity` |
| Project inventory | `list_all_projects` | — |
| RQL jobs | `list_rql_jobs` | `page` |

Notes:
- `get_occurrences_metrics` needs **epoch seconds** for `start_time` /
  `end_time`. Use `group_by: ["item"]` (or `environment`, `level`,
  `framework`) + `aggregates` to get per-error volume — that grouping is
  your fingerprint key: `rollbar:item:<id>`.
- For the actual stack trace, pair Rollbar with Sentry/Bugsnag or rely on
  the alert webhook payload. Say so in the report rather than guessing.

## Elasticsearch — `elasticsearch` (logs you already ship there)

Tiny but genuinely useful if your logs live in ES/OpenSearch.

| Goal | Action | Minimum args |
| --- | --- | --- |
| Which indices exist | `list_indices` | `index`, `health` |
| Field mapping (to build a query) | `get_index_schema` | `index_name` |
| Query logs | `query_index` | `index_name`, `query`, `time_filter`, `size`, `sort`, `fields`, `highlight` |
| Health | `ping_cluster` | — |

Notes:
- `query` is a JSON query DSL object; `time_filter` scopes the window.
  Start with `list_indices` → `get_index_schema` so your DSL matches real
  field names, then `query_index` with `size` small.
- Log-derived signals → normalized-message fingerprints (see SKILL.md).

## PagerDuty — `pagerduty` (incidents, on-call, escalation)

Best used as a **corroborating** source: an open PagerDuty incident means
a human already got paged, which raises severity.

| Goal | Action | Minimum args |
| --- | --- | --- |
| Open / recent incidents | `fetch_incident_list` | `statuses` (`triggered`,`acknowledged`), `since`, `until`, `team__ids`, `sort_by`, `limit` |
| One incident | `retrieve_incident_by_incident_id` | `id` |
| Timeline of one incident | `get_incident_log_entries_by_id` | `id`, `since`, `until`, `include` |
| Alerts inside an incident | `get_alerts_by_incident_id` | `id`, `statuses`, `sort_by`, `limit` |
| Account-wide log entries | `get_log_entries` | `since`, `until`, `team__ids`, `is_overview` |
| Services | `retrieve_list_of_services` | `query`, `team__ids`, `limit` |
| Incident volume analytics | `get_analytics_metrics_incidents_all` / `post_incidents_analytics_with_filters` | `filters__*`, `aggregate_unit`, `time_zone` |

Notes:
- `since` / `until` are ISO-8601. `statuses` is repeated/CSV-ish — check
  the schema with `show` before your first call.
- Incident ids are stable → `pagerduty:<incident_id>`.
- **Writes are off by default.** `create_incident_record`,
  `update_incident_by_id`, `snooze_incident_by_duration` and friends only
  run when `sources.pagerduty.create_incidents: true`. Paging a human is
  not something an unattended sweep does unasked.

---

## A source with no recipe here

Any declared connector can be swept without touching this skill — use the
generic path and then **write the recipe down** for next time:

```bash
kortix connectors discover "list recent errors"        # find candidate actions
kortix connectors show <slug>.<action>                 # read the real schema
kortix connectors call <slug> <action> '<json>'        # pull the window
```

Rules for the generic path:

1. **Read-only.** Only `list_*`, `get_*`, `search_*`, `query_*`,
   `fetch_*`, `retrieve_*`, `aggregate_*`. Never anything that resolves,
   mutes, deletes, or pages.
2. **Find a stable id** (issue id, monitor id, group id) → that's the
   fingerprint key. If the API only returns free-text messages, fall back
   to the normalized-message hash in SKILL.md.
3. **Confirm the window argument** — epoch seconds vs ISO-8601 vs relative.
   Get it wrong and you'll silently triage the wrong 24 hours.
4. **Add the recipe to this file** and the flag to
   `.kortix/sre/config.yaml`, then land it via a change request. The next
   sweep should not have to rediscover it.

## Adding a brand-new monitoring tool

1. `kortix connectors add <slug> --provider composio --app <app> --apply`
   then `kortix connectors connect <slug>` (Composio for managed SaaS;
   MCP/OpenAPI/GraphQL/HTTP for anything else).
2. **Verify it resolves:** `kortix connectors ls` — a toolkit showing
   `0` tools means the app slug is wrong (`connectors add` accepts bad
   slugs silently). Known-resolving slugs: `sentry`, `better_stack`,
   `datadog`, `new_relic`, `bugsnag`, `rollbar`, `elasticsearch`,
   `pagerduty`, `github`. Known NOT to resolve: `betterstack`, `newrelic`,
   `grafana`-*as-a-dashboard-API*, `honeycomb`, `sumologic`, `splunk`,
   `axiom`, `opsgenie`, `statuspage`, `prometheus`, `logzio`,
   `honeybadger` (ingest-only, no read API).
3. Add the slug to `sources` in `.kortix/sre/config.yaml` **and** to
   `agents.sre.connectors` in `kortix.yaml` — a connector the agent isn't
   granted is invisible to it.
4. Follow "A source with no recipe here" once, then write the recipe.
5. Land it through a change request — `kortix.yaml` only takes effect from
   `main`.
