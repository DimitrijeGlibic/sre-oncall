# SRE On-Call

A standalone Kortix project that runs an automated site reliability
engineer. It sweeps your monitoring tools on a schedule and on inbound
alerts, files deduplicated incidents as GitHub issues, and opens **draft**
pull requests for the fixes it can justify. It never merges.

Import this into any Kortix account — nothing here is account-specific.

## What runs

| Trigger | Type | When |
| --- | --- | --- |
| `sre-sweep-morning` | cron | 07:30 UTC daily |
| `sre-sweep-evening` | cron | 19:30 UTC daily |
| `sre-alert-webhook` | webhook | on any signed monitor alert |

Each fire spawns a fresh session, so a run judges "what's new" from the
data and the issue tracker — not from chat memory.

## What one sweep does

1. Reads `.kortix/sre/config.yaml` and skips sources that are off or not
   authorized.
2. Collects error, latency, throughput and availability signals.
3. Fingerprints each signal and dedupes it against open GitHub issues
   labelled `sre`. The issue tracker *is* the state store, so repeated
   runs are idempotent.
4. Files one issue per new incident, with counts, a time window, a deep
   link to the source, and a redacted sample.
5. For incidents it genuinely understands: reproduces, adds a test, opens
   a draft PR from `sre/<fingerprint>`.
6. Notifies (Slack if configured) — or stays silent when nothing changed.

Guardrails are in the agent file and the runbook: no merging, no
force-push, no closing issues it didn't open, no muting monitors, no
secrets in issues, no PR without a green test run.

## Import it

You need the [Kortix CLI](https://kortix.com/install) and to be logged in
on the destination account (`kortix login`).

### A. Into a new Kortix-managed project (simplest)

```sh
cd sre-oncall
git init -b main && git add -A && git commit -m "SRE on-call project"
kortix ship                     # creates the cloud project + pushes
```

`kortix ship` asks which account to create it under on first run
(`--account <id>` to skip the prompt). It validates `kortix.yaml`, then
gives you a managed Kortix git repo.

### B. Into your own GitHub repo

```sh
cd sre-oncall
git init -b main && git add -A && git commit -m "SRE on-call project"
git remote add origin git@github.com:<you>/sre-oncall.git
kortix ship --origin git@github.com:<you>/sre-oncall.git
```

The GitHub App flow is one click; without the App, pass
`--github-token <pat>` (needs repo Contents R/W).

### C. Into an existing Kortix project

Copy the pieces rather than the whole repo: `kortix.yaml`'s `agents.sre`,
`triggers` and `connectors` blocks, plus `.kortix/opencode/agents/sre.md`,
`.kortix/opencode/skills/sre-triage/`, and `.kortix/sre/config.yaml`.
Add `sre-triage` to that project's `agents.<name>.skills` grant.

## Set it up after import

Everything below happens **in the new project**, not here.

1. **Connect the issue tracker** (required — nothing can be filed without
   it):
   ```sh
   kortix connectors connect github
   ```
2. **Connect the monitoring tools you actually use** — one command each,
   only for the ones you have:
   ```sh
   kortix connectors connect sentry
   kortix connectors connect better_stack     # note the underscore
   kortix connectors connect datadog
   kortix connectors connect new_relic        # note the underscore
   kortix connectors connect bugsnag
   kortix connectors connect rollbar
   kortix connectors connect elasticsearch
   kortix connectors connect pagerduty
   kortix connectors ls                       # all should say "active"
   ```
3. **Point it at a repo** — edit `targets[].repo` in
   `.kortix/sre/config.yaml` to the GitHub `owner/repo` that should
   receive issues and PRs.
4. **Enable your sources** — in the same file, set `enabled: true` on
   each connected source. Signals from several sources that share a
   fingerprint collapse into one incident, so enabling more than one is
   fine.
5. **(Optional) inbound alerts** — set the `SRE_ALERT_WEBHOOK_SECRET`
   secret (`kortix secrets request SRE_ALERT_WEBHOOK_SECRET`), then point
   a monitor's webhook at:
   ```
   POST /v1/webhooks/projects/<project_id>/sre-alert-webhook
   X-Kortix-Signature: sha256=<hmac-sha256 of the raw body>
   ```
   `<project_id>` comes from `kortix projects info` **on the new
   project**. GitHub's `X-Hub-Signature-256` header works unchanged.

Then land steps 3–4 (`git commit` + `kortix cr open`) — `kortix.yaml` and
`.kortix/` only take effect from the default branch.

### First run

```sh
kortix triggers fire sre-sweep-morning      # run one now
kortix sessions ls                          # find the session it spawned
```

If the config is still empty, the sweep won't guess — it asks (via a
pending question) which repo and which tools, and it will show up in the
dashboard for you to answer.

## Customizing

| You want | Change |
| --- | --- |
| Different times / timezone | `triggers[].cron` + `timezone` in `kortix.yaml` |
| Different severity thresholds or sweep budget | `triage` and `schedule` in `.kortix/sre/config.yaml` |
| Issues only, no PRs | `remediation.enabled: false` |
| Notify on Slack | `notify.slack_channel`, then `kortix channels connect` |
| Ignore a noisy signal | add its fingerprint to `triage.ignore` with a reason |
| Add another monitoring tool | see "Adding a brand-new monitoring tool" in `skills/sre-triage/references/sources.md` |

## What does NOT carry over

Credentials and connections are server-side and per project: importing
this gives you the *configuration*, not the authorizations. Sessions,
change requests, and secrets stay with the original project. `<project_id>`
is unique per project, so webhook URLs must be rebuilt after import.

## Layout

```
kortix.yaml                                  schedule, agent grants, connectors
.kortix/opencode/agents/sre.md               the agent + its guardrails
.kortix/opencode/skills/sre-triage/          the runbook
  references/sources.md                      verified per-source recipes
  references/incidents.md                    issue template + severity rubric
  references/remediation.md                  reproduce → patch → PR
.kortix/sre/config.yaml                      targets, thresholds, source switches
.kortix/memory/                              project brain (read it first, add to it)
```
