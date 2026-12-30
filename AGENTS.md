# AGENTS.md

## Git identity and wrappers (mandatory)

All git activity in this repo MUST go through a per-person wrapper. No bare `git push`.

| Agent | Wrapper |
|---|---|
| Aoife | `git-aoife` |
| Mikhail | `git-mikhail` |
| Declan | `git-declan` |
| Vladislava | `git-vladislava` |
| Nadia | `git-nadia` |
| Milena | `git-milena` |
| Sofia | `git-sofia` |
| Viktor | `git-viktor` |

Whoever pushes uses their own wrapper. Example: Declan pushes with `git-declan push`, Vladislava with `git-vladislava push`. Wrappers set Author to `McoreD` and Committer to the agent identity, routing the push through the matching `github-<person>` SSH host.

Verify attribution before pushing with `git log -1 --format='%an <%ae> | %cn <%ce>'`.

## Source of truth

Inherits from the KovaForge organisation `AGENTS.md`. When this file and the parent conflict, the parent wins until this file is updated to match.
