---
name: "murmur-benchmark"
description: "Run and report the Murmur standard benchmark (windowed, 8 towns, 8x, all overlays) and refresh the README table. Use for perf measurement or before releases."
---

# Murmur benchmark

Standard (the only number quoted publicly): real windowed run, 8 towns, 8x speed, every overlay on, spectator mode, fixed seed. Fast-forward ~30 s, 15 s warm-up, 30 s sample. Report fps avg, p99 frame ms, slow-frame count, draw calls, RAM, VRAM, total pop, and the hardware. Headless numbers are secondary.

How (godot-ai MCP on the user's device, project E:\Projects\Personal\game\murmur\client):
1. Sync changed files to the device (SendUserFile for a uuid, then device_commit_files with force=true); the device repo is not a git mirror.
2. project_run, then editor_manage game_eval to start: `m.setup = Setup.new(); m.start_game({'spectate':true,'towns':2})` if stuck on the setup menu; or press F9 / launch with `-- --benchmark`.
3. Fast-forward blocks ~2 min; poll with `game_manage get_node_info /root/Main/Benchmark` (result_json) or read user://benchmark.json.
4. project_manage stop afterwards. If the game helper breaks (null error), stop and rerun.
5. Headless profile for hotspots: `godot --headless --path client -s tests/stageprof.gd` (stage totals, p99, max).
6. Update the README table + notes ("Standard benchmark" section) with measured numbers, window size and hardware; expect ~15% run-to-run variance, so quote a single run honestly. Run `python3 scripts/check_repo.py`.

Never claim a perf improvement without before/after numbers on hardware.