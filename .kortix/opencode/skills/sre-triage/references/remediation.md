# Remediation — from incident to pull request

Attempt a fix only when you understand the failure. A sharp diagnosis in
the issue beats a speculative patch in a PR — and a wrong patch burns a
human's trust in the whole sweep.

## Gate: should you fix this?

Fix it when **all** of these hold:

1. You can point at the failing code path (file + line, or a specific
   config value) — not "probably".
2. The failure is deterministic or clearly bounded (null guard, unhandled
   rejection, bad retry, wrong env var, missing index on a hot query).
3. The change is small and local. If it touches a schema, a contract, a
   retry/capacity policy, or product behavior → **don't**. Label
   `needs-human` and write the options into the issue.
4. Paths are allowed: nothing under `remediation.forbidden_paths`
   (CI workflows, infra/terraform, migrations) unless the config says so.

Cap attempts at `schedule.max_fix_attempts_per_run`. Fresh sweep, fresh
budget.

## Getting the code

```bash
git clone --depth 50 https://github.com/<owner>/<repo>.git /workspace/target 2>/dev/null
```

- Works for public repos, and for private ones when the sandbox has git
  credentials (`gh auth status`, `git ls-remote` to test).
- If the clone fails, **fall back to the connector** — don't stall:
  `github.get_repository_content` to read files,
  `github.search_code` (`q = "<symbol> repo:<owner>/<repo>"`) to locate
  them, and `github.create_or_update_file_contents` to patch. This is the
  default path for repos the sandbox can't clone.

Work on a branch. Locally:

```bash
git switch -c sre/<fingerprint>
```

Via connector:

```bash
kortix connectors call github get_a_branch '{"owner":"<owner>","repo":"<repo>","branch":"<default_branch>"}'
# take commit.sha from the response, then:
kortix connectors call github create_branch '{"owner":"<owner>","repo":"<repo>","branch_name":"sre/<fingerprint>","sha":"<sha>"}'
```

## Reproduce and verify

1. Reproduce the failure — a test, a script, or a failing request. A fix
   you can't reproduce is a guess.
2. Write or extend a test that fails for the reason in the incident. This
   is the artifact that stops the regression.
3. Run the project's suite (or the narrowest meaningful subset):
   `pnpm test`, `python3 -m pytest`, `go test ./...`, whatever the repo
   uses. Install deps with `pnpm install` / `uv run` as needed.
4. **A PR does not get opened if the suite is red** — including failures
   you didn't cause. Say so in the issue instead.

## Patch rules

- Minimal diff: fix the failure, nothing else. No formatting sweeps, no
  renames, no dependency bumps, no "while I'm here".
- Add the guard (null check, validation, timeout, typed error) *and* the
  test that proves it.
- Update the error message or log line if it would have made this incident
  obvious in five seconds instead of five hours.
- Never add a `try/catch` that swallows the error and returns a default —
  that converts a loud incident into a silent wrong answer.
- Commit message says why: `fix(invoices): guard null tenant before id lookup (SRE DASH-123)`.

## Open the PR

```bash
git push origin sre/<fingerprint>
kortix connectors call github create_a_pull_request \
  '{"owner":"<owner>","repo":"<repo>","head":"sre/<fingerprint>","base":"main","title":"fix: <what> (<incident ref>)","body":"…","draft":true}'
```

Connector-only path (no clone): commit with
`create_or_update_file_contents` passing `branch: "sre/<fingerprint>"`,
then `create_a_pull_request` with the same `head`.

PR body:

```markdown
## Incident

Closes #<issue number>. Filed by the SRE sweep: <fingerprint>.

## What was failing

<The failure, in the terms of the incident: which route/job, what the user
saw, how often.>

## Root cause

<The actual mechanism, with file:line. Not "an error occurred" — why the
value was null / the promise rejected / the query scanned.>

## Fix

<What changed and why this is the right layer to fix it at.>

## Verification

- [ ] Reproduced before the fix: <how>
- [ ] Test added: `<path>:<name>` — fails before, passes after
- [ ] Full suite: <command> — green
- [ ] <Manual check against the affected surface, if applicable>

## Risk

<Blast radius, rollback (revert this PR), and anything a reviewer should
look at twice. This PR is intentionally small; if it grew, flag why.>
```

Then link it back:

```bash
kortix connectors call github create_an_issue_comment \
  '{"owner":"<owner>","repo":"<repo>","issue_number":<n>,"body":"Fix proposed in #<pr>. <one line: what the patch changes and what the test covers.>"}'
kortix connectors call github add_labels_to_an_issue \
  '{"owner":"<owner>","repo":"<repo>","issue_number":<n>,"labels":["fix-opened"]}'
```

## After the PR

- **Never merge, never approve your own PR, never force-push.** A human
  merges. The sweep's job ends at a reviewable diff.
- If a later sweep sees the incident still firing *and* an open PR, don't
  open a second PR — comment the new evidence on the existing one.
- If the PR is merged and the signal persists, comment on the issue and
  re-diagnose; it was either the wrong cause or a partial fix.
