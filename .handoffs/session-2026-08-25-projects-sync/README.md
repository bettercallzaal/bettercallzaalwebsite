# Handoff - session 2026-08-25 - lane: projects-sync

**Repos touched:** `bettercallzaalwebsite` (this one) and `~/Documents/bczstrat` (bcz-strategies).
**Nothing pushed. Nothing deleted. No credentials touched.**

## State

### 1. bcz-strategies - history sync (DONE, committed, unpushed)

Branch `ws/history-sync`, commit `d0dc68d`.

Made `strategy/zaal-history-source.md` the real source of truth, ported the live
`/history/` rewrite back into it, regenerated `showcase/history.html` from it, and
archived two dead showcase drafts.

Facts reconciled during the port:
- The ZAO founding: **2023**, not Jan 2024. Zaal's published copy says 2023 in four
  places (/history hero, its timeline, its Organization JSON-LD, /zao x3) plus the
  homepage narrative. Jan 2024 kept in the timeline as the earlier record's date.
- Repo count: **110+**, measured 2026-08-25 via `gh repo list` - 106 public under
  `bettercallzaal` + 20 under `ZAODEVZ` = 126. Replaced the stale "85+".
- `ZABAL Games` -> `ZABAL Gamez` (glossary locked on the z).
- Retired-partner reference dropped from the Feb 2026 ZABAL Connector row.

`showcase/index.html` and `repos.html` moved (git mv, history intact) to
`showcase/archive/` with a README explaining why. Not deleted, not shipped.

### 2. bettercallzaalwebsite - /projects sync hardening (DONE, committed, unpushed)

Branch `ws/projects-sync-fix` (branched off `main`), commit `5a5fd23`.

Prep for the zabalgamez rework that moves 7 dead repos out of Working into a new
`seeking-maintainer` bucket. Four changes, all requested by Zaal:
- `project-overrides.json` re-keyed from upstream two-digit `id` to repo path.
  The id is a maturity-ordered **position**, not an identity - it renumbers whenever
  a project changes maturity and silently re-points chips at the wrong project.
  Entry `07` was already orphaned that way; dropped. 38 of 39 carried over.
- Orphan-override warning in `sync-projects.js`.
- Maturity-not-in-order check - throws before writing rather than dropping projects.
- `GROUP_META['seeking-maintainer']`: name "Seeking maintainer", note "Real code,
  still deployed, nobody on it." Label "up for adoption" is mine, easy to change.

Verified offline against the upstream branch: 5 groups (21/10/11/11/7), 33 chips
preserved (same as today), rebuild of current upstream main byte-identical to the
committed `projects.json`, renumbering all ids moves nothing, sabotage throws.

`projects/projects.json` untouched. `--check` run, exit 0, up to date.

## THE SYNC IS BLOCKED - do not run it yet

The upstream change is **not on main**. Last commit to
`ZAODEVZ/zabalgames:data/adoptable-projects.json` on main is `a08ddd5`, 2026-08-01.
The rework sits on branch **`ws/adoptable-seeking-maintainer`** (blob `90ea749`),
unmerged, no open PR found. `sync-projects.js` pulls the main raw URL, so a sync
today is a no-op.

**Exact resume point:** when that branch lands on main, run
`node scripts/sync-projects.js --check` from the repo root. Expect exit 1 and
"WOULD change". Then run without `--check`, expect 5 groups (21/10/11/11/7) and
33 stack chips. Then commit `projects/projects.json`. Nothing else should change.

## Open Zaal-taps

1. **`/history/` repo count was changed to "80+" by another lane** while this
   session was winding down (it was 110+, which I had measured). Measured truth is
   126 public across both accounts. 80+ understates it and contradicts
   `bcz-strategies/strategy/zaal-history-source.md`. Left alone - not my lane, but
   somebody should reconcile.
2. **The ZAO founding year** - 2023 vs Jan 2024. Confirm whether Jan 2024 marks a
   distinct milestone (incorporation, token, on-chain launch) or was simply wrong.
3. **`last_active`** - upstream added it, populated on exactly the 7 seeking-maintainer
   entries (2025-03-09 to 2026-02-21). Not surfaced on the cards; it is the whole
   justification for the group. Wants a decision.
4. **`build_repos.py` in bcz-strategies** still writes to `showcase/repos.html`, the
   path the archive moved away from. Running it recreates an unarchived file. Left
   deliberately - decide alongside the /projects rework.
5. **Merge/PR calls** on both `ws/` branches are Zaal's.

## Notes for whoever resumes

- Standing rule saved to memory this session: no deleting, no pushing to main, no
  credential changes - flag them instead.
- This repo's working branch flipped from `main` to `ws/cleanup-brands-catalog`
  mid-session (another lane). My branch was cut from `main`, not from that one.
- `.vercel/` is untracked noise in the working tree; left alone.
