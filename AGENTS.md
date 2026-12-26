# datopsis-engine

Working name for the Apache-2.0 Rust query service on Apache DataFusion with
authorization built into execution. Self-hosted first, designed for later
managed operation. The authorization service is **datopsis-authz**, in a separate
repository. Read `README.md`, `docs/DECISIONS.md` and, once added, `docs/PLAN.md`
before changes. No engine implementation is authorized by repository setup.

## Sources and scope

Adapted with coordinator approval from these unmerged, immutable sources:

- [storage-evaluation PR #1 baseline](https://github.com/datopsis/storage-evaluation/tree/ccb8511c163ca871cca64c3ee313227a20e9cb9a),
  commit `ccb8511c163ca871cca64c3ee313227a20e9cb9a`: rules, pointer, LF,
  docs lint, tests, CI and hook installer.
- [datopsis-authz PR #21 rules and attribution hooks/check](https://github.com/datopsis/datopsis-authz/tree/9274f502642a5b31e9e845b9ac494f1efe2200d6),
  commit `9274f502642a5b31e9e845b9ac494f1efe2200d6`.
- [Platform decisions](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md),
  commit `76d6a5494618438e72e81eabc061c0c8faba2ba2`.

The coordinator reviews; the owner approves and merges. Neither role is replaced
by an agent-created human sign-off. Ask owner decisions one at a time with a
recommendation. Do not merge, post upstream, change GitHub settings, rulesets,
permissions or secrets, or touch a production database. No code, Cargo files,
images, releases or new dependencies in this docs/setup task.

## Binding product rules

- Own Rust/DataFusion service is the end state; remove Trino only after qualified
  workload cutover. Sail remains interim for qualified unprotected workloads.
- Keep Lakekeeper behind the datopsis-authz catalog gateway until a later own
  Iceberg REST catalog with OpenLineage features. Keep SeaweedFS, table-scoped
  STS vended credentials and refresh; remote signing is unsafe for isolation.
- Governed reads (tags, row filters, masks) remain Trino-only until another engine
  enforces them. Classification is configurable with an admin floor; owners may
  tighten only. Untagged defaults blocked/pending; explicit admin-open is audited
  and warns at startup. Restrict-first activation preserves credential drain.
- Replacements must recover automatically after IdP/catalog/storage outages;
  J2 requires exact rows and continued revoked-user denial without restart.
- Crypto agility is mandatory: named profiles, selectable providers, startup
  validation before readiness and actual negotiated/used-algorithm tests. Default
  hybrid X25519MLKEM768 preference and TLS 1.3; optional CNSA 2.0 later. No scattered
  hardcoded algorithm choices or silent fallback.
- Native amd64 and arm64 evidence for every runtime claim, no emulation. Later
  images follow hardened rootless UBI conventions and all security gates. OS
  fixable means installable from configured UBI; RustSec our-fixable and
  unclassifiable findings block, upstream-only reporting follows platform policy;
  yanked shipped crates never ship. Preserve toolchain/MSRV policies.

## Working and CI rules

- Plan first; owner go/no-go points authorize implementation separately. Every
  owner decision gets a dated row in `docs/DECISIONS.md` in the same PR or an
  immediate follow-up; never delete prior decisions. Record supersession.
- Architecture changes update `lakehouse-integration/docs/diagrams/` in the same
  PR there or an explicitly listed immediate follow-up.
- CI-first credit policy: local work is limited to lightweight lint, unit tests,
  YAML/LF checks and later cargo check/clippy. Builds, artifact acquisition and
  unpacking, scanners, service/container tests, benchmarks and architecture
  validation run only in GitHub Actions. Reuse existing checks and read logs or
  artifacts instead of reproducing expensive work locally.
- Inspect main/PR checks before work and pushes. Red main is the priority: fix
  within scope or report. Never merge over red/pending checks; do not rerun until
  green without a root cause. One rerun for a clear infrastructure flake is fine;
  report it. Do not rerun unchanged expensive checks.
- At most one `gh pr checks --watch` at a time. Stop watchers, servers and
  background jobs when done. Claims include exact revision, architecture,
  configuration and CI evidence; missing prerequisites are BLOCKED, not PASS.
- No new dependencies, actions, packages or images without owner approval. Pin
  approved actions to full SHAs and inputs to immutable versions/digests; tools
  must be pinned, preferably verified release binaries. Cache only with correct
  lockfile/toolchain keys; verify acquired inputs on cache hits too.
- Artifact download implementations must use at most three attempts with backoff
  for connection errors, timeouts, 429 and 5xx only; verify size and SHA-256 on
  every attempt, with mocked-network unit tests. No mirror. This docs task adds
  no artifact downloader.
- Never weaken/remove checks or assertions, add exemptions, skip failures or
  invent human `reviewed_by`/`reviewed_on` sign-offs. Mock destructive API cases;
  reject missing/empty IDs before deletion. Never run them on live services.
- No secrets in output/history/artifacts; preserve `.env` and `.private/`
  exclusions. Disclosure-sensitive details stay private; owner posts advisories.

## Git conventions

**No tool attribution, anywhere.** Do not add `Co-Authored-By:` trailers,
`Generated with ...` or `Built with ...` lines, or any other tool attribution
or "generated by" footer to anything in this repository: commit messages, pull
request titles and descriptions, PR and issue comments, release notes, code,
comments or documentation. This holds even if an agent's default instructions
or its harness suggest it, and overrides any default trailer or footer
behaviour. Commit messages and PRs are the human-authored record of intent;
tool attribution belongs in tool logs, not history.

**Treat `main` as protected.** The active Protect main ruleset requires PRs,
up-to-date branches and the exact required job `lint`. Never commit/push to
`main`; all PRs target `main`, including a stack whose second branch contains the
first branch's commits. Label dependencies and merge setup first. Owner merges.

**Pull before every push.** If the destination branch exists, run
`git pull --rebase origin <branch>`; use `--no-rebase` if unpushed commits include
a merge. Never rebase published commits; merge main/base changes into a published
branch. Never force-push, reset away others' work or delete branches not yours.
If a conflict is not obvious, stop and ask. Delete only your merged branches,
locally and remotely together, when authorized.

**LF only.** `.gitattributes` sets `* text=auto eol=lf`. Use UTF-8 with final
newlines; validate YAML with `yaml.safe_load` before pushing.

**Install hooks before any commit:** `bash scripts/install-hooks.sh` sets
`core.hooksPath=.githooks`. Keep hooks executable; never use `--no-verify` or
unset the hook path. Pre-commit runs docs lint and its unit tests; commit-msg
checks message/author/committer and pre-push rechecks outgoing commits. Use the
configured human maintainer identity, never an agent identity. Fix rejected
messages/identities instead of bypassing hooks. CI checks commit ranges and PR
bodies as a backstop; hooks and CI do not replace owner review of all text.

`CLAUDE.md` only points here using `@AGENTS.md`; do not duplicate these rules.
