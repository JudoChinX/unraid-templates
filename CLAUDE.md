# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

The JudoChinX Unraid XML container templates (rangarr, GitLab Runner).

## Close every substantial session with a time-saved estimate

**The fleet keeps one log of what agent sessions are worth: `docs/agent-time-savings.md` in the
`JudoChinX/fleet` repo.** It is fleet-wide, not per-repo — work done here counts the same as work
done on a node, and a session that never writes a row is invisible in the total. So at the end of any
session that did real work — a feature, a fix, a deploy, a migration, a decommission, an
investigation, a docs restructure — tell the user roughly how long the same work would have taken by
hand versus what the session took, **and append a row yourself, unasked**.

Skip the row, don't pad it, when a session was genuinely trivial: a one-line edit, a single lookup,
no risk and no multi-step investigation.

The estimate is **a defensible range, not a measurement** — say so rather than inventing precision.
`docs/agent-time-savings.md`'s own *How the backfilled rows were derived* section states the rules
the historical rows were built by; match their shape rather than inventing a new one.

```bash
# 1. Get the fleet repo. On the admin node (`admin`) it is already there.
[ -d ~/Development/fleet ] && git -C ~/Development/fleet pull --ff-only \
  || git clone https://github.com/JudoChinX/fleet.git ~/Development/fleet

# 2. Append ONE row at the end of the table in docs/agent-time-savings.md, seven columns (leave API cost `—`):
#    | Date | Where | Work | Manual estimate | Session time | Saved | API cost |
#    Where = the node or repo the work targeted (this repo's name), not where the session ran.
#    | 2026-09-09 | killarr | <what was done, and what was found doing it> | 3–5 h | ~1 h | 2–4 h | — |

# 3. Land it. Never leave the row local.
git -C ~/Development/fleet add docs/agent-time-savings.md
git -C ~/Development/fleet commit -m "chg: Log the <short description> session in time savings."
git -C ~/Development/fleet push origin HEAD:main
```

**A rejected push is expected, not an error.** Several sessions append to this file concurrently, so
`push` may come back `non-fast-forward`. Run `git -C ~/Development/fleet pull --rebase origin main`
and push again — both rows belong, so resolve any conflict by **keeping both lines**, in date order.
Repeat until the push succeeds; never resolve it by dropping someone else's row.

Write the row about **what the work was and what it turned up**, not just its title — a defect found
on the way, a wrong assumption corrected, a trap that would have cost the user an evening. That is
the part which justifies the estimate to someone reading it months later.
