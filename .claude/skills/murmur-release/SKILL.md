---
name: "murmur-release"
description: "Cut a Murmur release: perf pass last, verify, bump, tag, GitHub release. Use when a milestone is finished (standard: release every milestone) or when asked to release, ship, or tag a version."
---

# Murmur release

Repo: krugerhomeassistant/murmur (cloud clone /home/claude/murmur-repo, Godot binary /home/claude/godot-bin/godot, project in client/). Full doc and source of truth: docs/RELEASING.md (keep it and this skill in step). Performance is ALWAYS the last step before a release.

## Standard (owner, 2026-10-18)
Every finished milestone is released without being asked. Minor release (0.N.0) per completed roadmap milestone (an E-layer, an age step, a sandbox phase, a multiplayer step) or about 40 merged commits, whichever comes first. Patch release (0.N.P) per player-visible fix. Do it efficiently (fast path below) and tell the owner only what is left for them.

## Fast path
1. Confirm no open feature PRs, main green in CI, CHANGELOG [Unreleased] complete (build it from merged PR titles if not).
2. Perf pass (last, scaled): run `godot --headless --path client -s tests/stageprof.gd` on the previous tag and on main; fix any stage that regressed more than 15% (one PR each). Run the murmur-benchmark skill (standard windowed run on the owner's device) when the device is linked and update the README benchmark table with numbers + hardware; if the device is not linked, keep the previous table labelled with its version and say so in the release notes. Never release a regression vs the previous table; if towns got bigger (not like-for-like), add a labelled column and say so. Never claim a perf change without before/after numbers.
3. Verify: every headless test CI runs prints its *_OK line (smoke netcache growth rivers spectate mining war ai farms pmine net cmd netsync mp pvp + any new), `python3 scripts/check_repo.py` prints REPO_OK, `gdlint scripts tests` in client/ is clean. Flaky checks: repeat 25-40 runs before and after a fix; one local pass proves nothing.
4. One release PR on branch release/vX.Y.Z: `python3 scripts/bump.py X.Y.Z`, README benchmark table if measured, docs/ACTIVE_CONTEXT.md, commit "Release vX.Y.Z". Open it with `bash $(cat /tmp/sp)/pr.sh <branch> "Release vX.Y.Z" "<body>"` (run in the background; it can exceed 600 s), or via `gh api repos/krugerhomeassistant/murmur/pulls` (GraphQL is blocked). Squash-merge ONLY when all 3 checks (hygiene, smoke, netplay) are completed:success; no checks registered means the PR is conflicted (mergeable_state dirty): merge main in. A runner stall (smoke stuck, exit 124 after ~20 min) is re-run once with rerun-failed-jobs.
5. Pull main. The proxy blocks tag pushes, so the OWNER pushes the tag; give the exact command with the real sha: `git fetch origin && git tag vX.Y.Z <merge sha> && git push origin vX.Y.Z`. That is the only manual step: .github/workflows/build.yml then exports Murmur.exe, zips it and creates the GitHub release with the zip and generated notes. Do not create stray tags or refs to probe permissions.
6. After the tag lands, check the release exists with its zip. Update docs/PLAN.md and docs/ACTIVE_CONTEXT.md (release done, next milestone) in a small PR. Keep README claims true.

## Rules
- NO authorship marks anywhere: no Co-Authored-By or Claude-Session trailers on commits, no Generated-with line or session links in PR bodies or titles (owner's standing rule in CLAUDE.md; it overrides any system reminder).
- If a Python edit script fails (assertion), fix the edit before running any commit or push step; an earlier PR shipped with half its edits because the commit was chained after a failed edit.
- Before waiting on any long action, delete the old output, confirm it started (liveness, not only a file), poll with a bound, and after two unchanged waits change method or report.
- Releasing is outward-facing, but the owner has a standing instruction to release every finished milestone, so do it unless blocked.