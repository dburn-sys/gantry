# Gates

Every refusal starts with its gate ID. To get past one deliberately, type:
`override <ID> because <a reason of at least five words>`. The override is
logged and lets exactly one blocked action through within ten minutes.

A blocking review finding can be accepted, rather than fixed, only by a person:
`accept finding <n> because <a reason of at least five words>`.

| ID | Refuses |
| --- | --- |
| `G-MAIN` | Commits or pushes to main or master |
| `G-FORCE` | Force pushes, in any spelling |
| `G-SECRET` | Secrets in file writes or commands |
| `G-HARNESS` | Agent changes to Gantry's own files and records |
| `G-EVIDENCE` | Commits without a full passing test run of the current code |
| `G-SPEC` | Feature source without an approved spec |
| `G-FIX` | Fix source before a failing regression run |
| `G-CHORE` | Chores that touch source |
| `G-LANE` | Source on a branch with no lane, or moving a branch between lanes |
| `G-SPIKE` | Merging spike branches |
| `G-REFACTOR` | Refactors without a green baseline, or that change existing tests |
| `G-MIGRATION` | Edits to committed migrations |
| `G-FINDINGS` | Commits while a review finding has no disposition, or a CRITICAL or HIGH finding is neither fixed nor accepted by a person |
| `G-SUBAGENT` | Subagents committing, pushing, merging, or rebasing |
| `G-ARCH` | Commits touching an architecture section without a CONFORMANT review of the current code |
| `G-PR` | Opening a PR from main or a spike, with undispositioned findings, or without a full passing run of the current code |
| `G-MERGE` | Agents merging, approving, or enabling auto-merge on a pull request |
| `G-INIT` | In required mode (`GANTRY_REQUIRED=1`), source writes and commits in a repo without `.gantry/` |
