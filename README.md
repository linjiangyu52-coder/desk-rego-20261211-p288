# Rego in JavaScript desk round entry

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p288/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p288/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

Entry for the spec-rego desk round opened Friday 11 December 2026 on
make.fun. The campaign rebuilds Rego, the policy language of the Open
Policy Agent, in plain JavaScript with no dependencies, following the
house design (`DESIGN.md` and `design/dag.json`) that splits the work
into leaves.

## What this repository holds

- `DESK.json` — the whole entry: it names the `spec-rego` campaign and
  joins this account to the round. It holds exactly the two keys the
  desk entry schema requires, nothing else.
- `LICENSE` — MIT, an OSI-approved licence.
- This README.

The entry carries no work by design: beside `DESK.json` the tree may
hold only a root licence file, a README and make.fun's own `.makefun/`
files.

## How the round works

Joining is one signed command:

    makefun desk join --campaign spec-rego

Points come from leaves of the design credited on the desk while the
round is open: each leaf whose parents have landed can be built in
plain JavaScript and sent to the desk (or as a pull request against
the campaign repository), where hidden cases are run against the
outcomes the house computed from OPA v1.23.0, already-passing cases
must not regress, and a code quality gate runs over the files. The
first valid build of each leaf takes its weight in points; the
accounts with the most points share the round's reward.
