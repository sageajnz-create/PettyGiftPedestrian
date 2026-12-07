# AGENTS.md — GTA VI / larp-AMD performance project

Read this first. Update it (append run results, correct stale facts) whenever
you learn something durable. This file is the project's memory across agents.

## What this is

GTA VI (Xbox Series build 1.0.2.1, leaked files) running on PC through the
**larp** compatibility layer (Rust, translates Xbox D3D12/DXIL to PC D3D12).
Goal: **stable 30 fps at native 1080p** on the dev machine. User is patient
and enjoys the dig — long investigations are welcome. User grants
close/relaunch permission freely ("go", "quit", "you have permission to
close or relaunch whenever"); still prefer asking before killing a session
that is merely slow, not wedged.

## Key paths

| What | Where |
|---|---|
| Game (Xbox files) | `C:\Games\Grand Theft Auto VI\game\game_scarlett_master.exe` |
| Installed runner package (larp-AMD 4.5.1) | `C:\Users\sagea\AppData\Local\CNF-Larp-AMD\` (`bin\larp.exe`, `bin\launch.ps1`, `options.ini`, `series-s.cmd`, `logs\play.log`, `cache\`, `data\7952987A\settings.ini`) |
| Fork repo (local) | `C:\Users\sagea\Projects\PettyGiftPedestrian\` — GitHub: `sageajnz-create/PettyGiftPedestrian` (fork of `iceboerg00/larp-amd`, GPL-3.0) |
| Fork branch | `petty/native-1080p` from tag `v2026.12.06-amd-4.5.1` (exact source of shipped binary) |
| Docs/findings in fork | `docs/PETTY-PERFORMANCE-NOTES.md` (commit with findings there too) |
| Agent scratch (traces, backups, screenshots) | `C:\Users\sagea\AppData\Local\Temp\opencode\` — watcher script `watch-larp.ps1`, `larp-findings.md`, per-run CSVs/backups |
| Upstream binary backup | `Temp\opencode\larp.exe.upstream-4.5.1.bak` |

## Hardware / toolchain (dev machine)

- Ryzen 5 5600X (6c/12t), Radeon RX 6650 XT 8 GB (RDNA2), 16 GB RAM,
  2560x1440@155 primary. Power scheme currently **High Performance**.
- Rust 1.98.0 lives in `C:\Users\sagea\.rustup\toolchains\stable-x86_64-pc-windows-msvc\bin`
  (**not on PATH** — prefix `$env:PATH` in every shell call). VS Community 18
  + MSVC 14.52 present. `cargo build --release -p larp` ≈ 1–3 min incremental.
- `gh` logged in as `sageajnz-create` (repo scope). Git identity set in fork clone.

## How to run / watch

- Launch: `series-s.cmd` in the package dir (Series S profile, skips intro).
  Pipeline-compile screen at every launch (~1–2 min cached; ~13 min when
  shaders retranslated). Then pick **PLAYER** at account picker.
- **Live fps source of truth: the window title** —
  `Americas | larp N fps M ms/frame D draws/frame` (read via `Get-Process`).
  Watcher: `powershell -File Temp\opencode\watch-larp.ps1 -PidTarget <pid> -Seconds <n>`
  logs title fps/ms/draws + CPU/RAM/VRAM to `larp-watch.csv` every ~2–3 s.
  (CSV may append; back up per-run CSVs before relaunching.)
- **F9 panel** shows session lows, GPU%, VRAM pools, upscaler mode/resolution,
  RT state, pipelines. **Always verify config claims on the panel** — settings
  files can lie (see Mystery 1). Panel screenshots: `PrintWindow` capture of
  the game window works well (see prior scripts in scratch dir).
- `play.log` is heavily buffered: mid-session it may only contain startup
  lines; full trace flushes on exit (stdout) / via `.err` merge (tracing).
  Startup lines appear ~20 s after launch. Don't trust absence of lines.
- During measurement probes: **no F10 toggles** (rebuilds renderer, poisons
  traces). F9 panel is fine.

## Current verified config (run 13–15 baseline)

`CNF-Larp-AMD\options.ini`: `frame_rate=30`, `stream_budget=2000`,
`pipeline_wait=8`, `cpu_cores=free`, `xess_fg=off`, `wave_lanes=default`.
`data\7952987A\settings.ini`: `resolution=default` (title 1920x1080),
`upscaler=off`, `upscaler_mode=default`, `scaling_mode=default`,
`texture_detail=1 level down`, `frame_generation=off`, LOD cuts
(`lod_scale/grass_lod/tex_lod_scale_global=0.5`, `small_cull_threshold=2`),
quality lows (GI/shadows/reflections/volumetrics/particles/tessellation/
lighting/water_*/POM/tree/alpha_transmission = low, `ssro_sample_count=1`),
RT lows (`bvh_quality=low`, `rt_*_shadows=low`, dynamic/lod RT off).
Installed binary = **fork build with the `asked_for` fix** (see below),
diag prints stripped. Upstream exe backup in scratch dir.

## Findings that must not be relearned the hard way

1. **Memory thrash was run-1's killer** (13 fps): stream budget 3977 left
   VRAM full + 3.85 GB shared spill + RAM exhausted + 50–76 MB/s re-reads.
   Stream 2000 + FG off → locked 30 at 720p/FSR-ultra. XeSS FG also failed
   on *every* frame (19,938x `hudless/backbuffer resolutions must match`).
2. **Mystery 1 — secret FSR (FIXED in fork `e52771b`):** settings
   `upscaler = off` secretly dispatched FSR Performance 960x544.
   Chain: `dlss::wanted()` is env-only (`crates/larp-gpu/src/dlss.rs:57`);
   `asked_for()` paired OWN with asked scale defaulting to 0.5
   (`unwrap_or(0.5)` in `crates/larp-hle/src/settings.rs:310`); hooked
   `render_size()` shrank the title; `create_context` OWN arm
   (`dlss.rs:959`) substitutes first-ready PC upscaler (FSR) at that size.
   Fix: in `asked_for()`, force scale 1.0 when asked upscaler is OWN.
   Env `LARP_UPSCALER=off` bypasses hooks entirely (`wanted()=false`) but
   then title's-own path **presents pure black** (run 8) — separate open bug.
   Panel may still label the substituted dispatch "FSR 4 native" — pixels
   are full-res; label comes from dispatch kind, not `taken`.
3. **Wave32 is catastrophic here:** `wave_lanes=32` → 1–3 fps sustained
   (vs ~20 wave64), GPU 100%, CPU blocked. Abandoned; reverted (cache made
   revert ~90 s). Per-program bisect via `with_forced_wave32`
   (`crates/larp-shader/src/emit/lower.rs:2519`) / `LARP_DUMP_WAVE`
   (`crates/larp-gpu/src/pipeline/created.rs:866`) remains open.
4. **RX 6000 device-removed (`0x887A0006`)** can hit on world entry during
   pipeline storms (run 9, cold native pipelines); warm cache entered fine
   (runs 10/13/14). Options in the log: `heap_nonuniform =
   default,3e7c51f5a390d0f0`, named hashes `43fc2af1f70920f1`,
   `59b1ba494f18c894`. Breadcrumbs in `play.log` name candidate pipelines.
5. **Periodic wedge at native** (runs 14/15): fps decays 21→4 over minutes
   post-boat, CPU blocked ~20-25%, GPU 100%, pipelines stable — a periodic
   pass (BVH refit? water tile generator? streamer batch?) ballooning.
   Next dig: Tracy profile build (`cargo build --profile tracy -p larp
   --features tracy`) captured across a collapse cycle.
6. **Texture starvation:** texture_detail 2-down + stream 1500 +
   tex_lod 0.5 → potato NPCs / frozen LOD people (run 11). 1-down/2000 is
   the visual floor so far.
7. Host prep is only 5–13 ms/frame (`larp_gpu::host` log); at true 1080p
   the floor is GPU ~47 ms regardless of draws (GPU 100%). At 544p internal
   it was draw-driven (~2–3 µs/draw CPU translation).

## Performance history (gameplay-filtered, title-bar metric)

| Run | Config | Result |
|---|---|---|
| 1 | 720p, FSR ultra (432x240), XeSS FG, stream 3977 | 13.1 fps, thrash |
| 2 | + stream 2000, FG off, pipeline_wait 8, cap 30 | **30 locked** (720p) |
| 4 | 1080p out, FSR Perf (960x544) | 26.6 avg; busy 23.1 |
| 5–7 | "native" file-off (secret FSR), LOD cuts added run 7 | confounded; ~22.9 secret-544p |
| 8 | env-off title's own | black screen |
| 9 | FSR Native AA cold | device-removed on entry |
| 10 | FSR Native AA warm | boat 19.5, post-boat 18.7 |
| 11 | + texture 2-down/stream 1500/quality lows | 22.9 but potato NPCs |
| 12 | + wave_lanes=32 | 1–3 fps disaster |
| 13 | wave64 restore | baseline back (~20) |
| 14 | fork fix v1 (`off`=full-res) | ~21–22 boat, late wedge collapse |
| 15 | clean fork binary | entry storm then periodic wedge cycles 17→4 fps |

## Fork workflow

- Work on branch `petty/native-1080p`; `origin` = fork, `upstream` =
  iceboerg00/larp-amd. Push only to origin. Sync from upstream/main
  deliberately (main is at 4.6, ahead of our 4.5.1-tag base — rebase/cherry-pick
  intentionally, don't blindly merge).
- Strip temporary `PETTY-DIAG` prints before committing fixes.
- Validate builds with `cargo build --release -p larp`; swap binaries only
  with the game closed; back up `bin\larp.exe` and `settings.ini`/
  `options.ini` to scratch dir before every config/binary change.
- Shader cache is keyed by translation settings (wave, heap fixes):
  changing those = full retranslate at next launch (minutes to ~25 min).
  Config-only changes (stream, LOD, quality, texture) relaunch in ~2 min.
- Commit findings to `docs/PETTY-PERFORMANCE-NOTES.md` in the fork.

## Open TODOs (priority order)

1. Tracy capture of the periodic wedge (boat/post-boat cycles).
2. F10 menu hunt: ray-tracing on/off toggle not exposed in settings.ini
   (panel always RT on; RT mem 130–370 MB). Screenshot menu if found.
3. Wave32 per-program bisect (find pathological shader(s)).
4. Title's-own black present (env-off path) — scaling/grid mismatch?
5. FSR Quality fallback measurement (1280x720 internal) if native stays <30.

## Hygiene

- Scratch/traces/backups/screenshots only under
  `C:\Users\sagea\AppData\Local\Temp\opencode\` (or package `logs\`).
  Never leave test files in the game/package/repo roots (except this
  AGENTS.md). Check `git status` in the fork before finishing.
- Long-running watchers/builds: background them and report; don't poll.
