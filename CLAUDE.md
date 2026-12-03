# CLAUDE.md — kiro-i3

**This is kiro-i3-nemesis, the testing twin of `~/KIRO/kiro-i3`** (cloned with full history from production `5f1ef0e`,
2026-12-03). Package `kiro-i3-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-i3-nemesis`, flow `flow-kiro-i3-nemesis`,
nemesis_repo) provides/conflicts `kiro-i3`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-i3`). **Differs from production:** its own session entry "Kiro i3" (`usr/share/xsessions/kiro-i3.desktop` → `usr/bin/kiro-i3-session`)
  seeds `.config/i3` with `kiro-seed-config`, exports `DESKTOP_SESSION=i3` and runs `i3`; the upstream
  entry is hidden (`kiro-i3-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides
  on removal). The recipe depends on what the session needs to start, instead of leaving it to ATT's install list. Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`; test plan `Kirotux/TWM-TWINS-TESTPLAN.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-i3-nemesis`.

## Project overview

See [README.md](./README.md) for the user-facing description of this repo.

## Current state

Standard EDU scaffold (`setup.sh`, `up.sh`, optional `cleanup.sh`) plus the five required markdown files. Content lives where the repo actually ships files (typically `etc/skel/` or `usr/share/`).

## Patterns & decisions

- Bash scripts follow the canonical template from Kiro-HQ — see [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md) and the canonical [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh) / [cleanup.sh](/home/erik/Insync/Kiro/Kiro-HQ/cleanup.sh).
- README + CHANGELOG + IDEAS + TODO are the four other required scaffold files per the ecosystem MD-scaffold rule.

## Next steps

See [TODO.md](./TODO.md) for active work.
