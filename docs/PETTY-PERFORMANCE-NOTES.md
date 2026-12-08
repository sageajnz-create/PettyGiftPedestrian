# Petty Gift Pedestrian — performance notes (fork working notes)

Fork of `iceboerg00/larp-amd`. This branch (`petty/native-1080p`) is based on
tag `v2026.12.06-amd-4.5.1` — the exact build measured below — so findings
reproduce against the shipped binary. `main` tracks upstream.

Hardware used for all measurements: Ryzen 5 5600X (6c/12t), Radeon RX 6650 XT
8 GB (RDNA2), 16 GB RAM, 2560x1440@155 Hz primary display. Game: Xbox Series S
files (`game_scarlett_master.exe`, build 1.0.2.1), `-skipToIIS`.
Frame metric: the layer's own title-bar readout (`N fps / M ms/frame / D draws`),
sampled every 2–3 s, plus the F9 panel. Gameplay excludes pause menus
(~130 draws) and fade transitions (2 draws).

## Baseline and the road to 30

| Run | Config | Result |
|---|---|---|
| 1 | Series S, 720p out, FSR ultra perf (432x240), XeSS FG on, stream default (3977) | **13.1 fps** avg, 79 ms, 1% low 12. VRAM full + 3.85 GB shared spill, RAM 756 MB free, 51–76 MB/s re-reads |
| 2 | + stream 2000, FG off, `pipeline_wait=8`, `cpu_cores=free`, cap 30, High Performance plan | **30 fps locked** (81% of gameplay at cap) at 720p/FSR-ultra |
| 4 | 1080p out, FSR Performance (960x544) | 26.6 fps avg; boat 27–29, busy (6.4k draws) 23.1 |
| 5/6 | "native" (upscaler off in file) | **Confounded** — see Mystery 1. Almost certainly secret FSR Performance again |
| 7 | + LOD cuts (lod_scale/grass/tex_lod 0.5, small_cull 2), quality lows | ~22.9 fps overall (still secretly 544p); draws capped 6.2k |
| 8 | env `LARP_UPSCALER=off` (title's own upscaler) | Renders at 30 fps in places but **presents pure black** everywhere |
| 9 | FSR Native AA (1920x1072 internal), cold pipelines | Device-removed (`0x887A0006`) on world entry during pipeline storm |
| 10 | FSR Native AA, warm cache | **True native: boat 19.5 fps / 51.5 ms, post-boat 18.7 / 54.7**, GPU 100%, ~0% at cap |
| 11 | + texture 2-down, stream 1500, more quality lows | 22.9 fps avg, but NPCs/textures starved ("potato" peds, frozen LODs) |
| 12 | + `wave_lanes=32` | **Catastrophic: 1–3 fps** sustained in cutscene (vs ~20 wave64). Abandoned |
| 13 | wave32 reverted (`wave_lanes=default`) | Baseline restored (~17–21 fps entry cutscene), fast relaunch from cache |

Key structural findings:

- Run 1's killer was memory thrash on every tier (VRAM → shared → RAM
  compression → pagefile, evict/re-read loop at 50–76 MB/s). Stream budget
  3977→2000 + FG off broke it.
- XeSS frame generation **failed on every single frame** in run 1
  (19,938x `XeFG: Invalid argument. hudless and backbuffer resolutions must
  match`) — pure overhead, zero generated frames.
- Host-side frame preparation is only 5–13 ms of an 80–100 ms frame
  (`larp_gpu::host` log lines); the rest is GPU drain. At true 1080p the
  floor is ~47 ms regardless of draw count (GPU 100%); at 544p internal the
  floor was draw-count-driven (CPU translation ~2–3 µs/draw).
- LOD cuts (run 7+) capped route draws at ~6.2k (was 11k) and dropped CPU
  from ~76% to ~50% of 12 threads.

## Mystery 1: settings `upscaler = off` secretly dispatches FSR Performance

Observed (runs 5–7, no F10 presses in 6/7, settings file untouched):
startup log loads `upscaler=off`, yet the F9 panel shows
`FSR 4 / performance 2.00x / 960x544 > 1920x1080`.

Code trail (tag v2026.12.06-amd-4.5.1):

- `crates/larp-gpu/src/dlss.rs:57` `wanted()` — true unless **env**
  `LARP_UPSCALER=off`. The settings file is not consulted here.
  `apps/larp/src/run.rs:281` early-returns when not wanted (no hooks at all).
- `dlss.rs:125` `asked_upscaler()` — `DEFAULT` resolves to DLSS if ready,
  else FSR, else OWN. Initial `ASKED_SCALE` (`dlss.rs:72`) is `0x3F000000`
  = **0.5** (Performance).
- `crates/larp-hle/src/settings.rs:309-310` `ours()`:
  `ask_upscaler(value.map(...))`, `ask_scale(value.unwrap_or(0.5))`.
  Called for every option at load (`settings.rs:471-475`) via `written()`.
- `apps/larp/src/hooks.rs:1522` `upscaler_mode_picked()` — replaces the
  title's pick (mode 6) with FidelityFX (7) iff `dlss::answers()`.
- `dlss.rs:217` `taken()` caches `asked_for()` on first question via
  compare-exchange; corrected only at frame resets (`resetting()`,
  `dlss.rs:269`).

Working hypothesis: at the title's first pick, `taken()` caches
DEFAULT→FSR@0.5 before/without the file's `off` being applied as
`Some(OWN)`, and no later reset re-asks because what is asked never
changes (`render_frame_begins` only raises a reset when taken != asked).
Env `LARP_UPSCALER=off` bypasses everything via `wanted()` — but then
the title's own upscaler path presents **black** (run 8), a second bug
(mode 6 path through the layer's hooked FidelityFX imports,
`amd_fidelityfx_upscaler_xbox.dll`: 79 host functions bound).

Fix directions: make `taken()` re-derive from asked until settings are
applied, or apply the file's upscaler choice before hooks can be picked,
and debug the title's-own black present (scaling_mode 1/1 put into the
title's settings manager vs its FSR2 context at 1920x1072).

## Mystery 2: wave32 translation is catastrophic on RDNA2 here

`wave_lanes=32` (env `LARP_HOST_MAX_WAVE=32`, `crates/larp-gpu/src/host.rs:1949`)
lowers every shader with 32-lane forms (`host_uses_wave32()`,
`crates/larp-shader/src/emit/lower.rs:2485`; per-program
`with_forced_wave32` at `:2519` exists for programs that fail at 64).
Result: 1–3 fps sustained, GPU 100%, CPU blocked — 10x slower than wave64
in the same cutscene. Suspects: a hot compute/mesh shader lowered into a
form amdxc64 compiles pathologically (divergent loops, ballot rewrites),
or `LANE_PAIRS` interaction (`lower.rs:2487`). Bisect by forcing wave32
per-program (`LARP_DUMP_WAVE` path, `crates/larp-gpu/src/pipeline/created.rs:866`)
and timing individual pipelines; the run-9 device-removed breadcrumbs
name candidate hashes (compute `565cc0b38920b229`, `3e7c51f5a390d0f0`;
pixel `43fc2af1f70920f1`, `59b1ba494f18c894`).

## Mystery 3: RX 6000 device-removed on world entry (cold native pipelines)

`0x887A0006` after a pipeline-creation storm at first entry with new
settings (run 9). Warm cache (run 10) entered cleanly. Documented in
`options.ini` (`heap_first_lane`, `heap_nonuniform`, `no_live_quads`
hashes above). If it recurs warm, try
`heap_nonuniform = default,3e7c51f5a390d0f0` (full retranslate).

## Open questions / TODO

- F10 menu: is there a ray-tracing on/off toggle not exposed in
  `settings.ini`? Panel always shows RT on (150–368 MB); settings keys
  only go low→ultra. RT at 1080p is a prime suspect for the ~47 ms floor.
- Why does the title's-own upscaler present black at scaling 1/1 (run 8)?
- Pedestrian streaming starvation at stream 1500 / texture 2-down
  (run 11 potato NPCs): streamer upgrade budget (`max_tex_upgrades_per_frame`
  defaults to 1?) vs ped texture bands (`ped_max_texture_quality`).
- Profile a native-AA frame with RenderDoc/PIX to split the 47 ms:
  RT passes vs GI vs water vs post.

## Mystery 1 update: instrumented fork build (2026-12-08)

Fork binary built from this branch (`cargo build --release -p larp`, ~2.6 min)
with temporary `PETTY-DIAG` printlns in `ask_upscaler`, `taken` (first
cache) and `resetting` (`crates/larp-gpu/src/dlss.rs`). Swapped into the
installed package (upstream binary backed up) with settings
`upscaler = off`, `upscaler_mode = default` (the run-7 config):

```
PETTY-DIAG ask_upscaler(0 as 0) -> asked=0
PETTY-DIAG taken-first-cached upscaler=the title's own scale=0.5
```

So load + first pick are correct; the flip to FSR Performance seen in
runs 5–7 must happen later (a second `ask_upscaler` call, or a frame-reset
swap). Diags stay in until the flipping call is caught with a stack hint.

Live repro (2026-12-08, fork binary, `upscaler = off`, mode `default`):
panel at world entry again showed `FSR 4 / performance 2.00x /
960x544 > 1920x1080` while the flushed diag log contained only the two
load-time lines above — stdout is block-buffered through the launcher's
redirect, so the flipping call's line stays in-process until exit/buffer
full. Harvest = quit and read the flushed `play.log`.

Root cause (found by reading `create_context` + dispatch): no second
`ask_upscaler` call ever happens. The chain is — settings load stores
OWN (`ask_upscaler(0)`, correct) but `asked_for()` combines it with
`ASKED_SCALE`, whose default from an unset `upscaler_mode` is
`unwrap_or(0.5)` (`crates/larp-hle/src/settings.rs:310`). The layer's
hooked title `render_size()` then sizes the title's render at 0.5x, the
title requests an FSR context with `max_render` 960x544, and
`create_context`'s OWN arm (`crates/larp-gpu/src/dlss.rs:959`) substitutes
the first ready PC upscaler (FSR here) for the title's FidelityFX path —
by design for mode 6, but at the wrong scale. Panel reports the
substituted dispatch (FSR Performance), hiding that `taken` was OWN.

Fork fix v1 (`dlss.rs::asked_for`): when the asked upscaler is OWN,
force scale bits to 1.0. Verified live: diag now prints
`taken-first-cached upscaler=the title's own scale=1`. Awaiting in-world
panel confirmation (expect no 0.5 shrink; FSR context at full 1920).
Diag lines moved to stderr (`eprintln!`) so they survive in
`play.log.err` live; remove them once the fix is accepted upstream-style.

Verified live (2026-12-08, fork binary): diag
`taken-first-cached upscaler=the title's own scale=1`; FSR context
`max_render=1920x1072`; panel `native 1.00x / 1920x1072 > 1920x1080`
with picture presenting correctly (~19 fps in the opening cutscene,
GPU-bound as in run 10). Note the panel still labels the substituted
dispatch "FSR 4" — pixels are full-res; the label comes from the
dispatch kind in `create_context`'s OWN arm, not from `taken`.
Route so far on the fixed build (settings `upscaler = off`): gameplay
avg ~20.9 fps, boat steady segment ~22 fps / 45 ms at ~3.4k draws
(run 10 boat: 19.5 / 51.5) — honest native baseline with LOD/quality
cuts and textures restored. Diag prints still in the installed binary;
strip before merging the fix.

## Run 16: LARP_CARD_TIMES names the wedge; base rebased onto 4.6 (2026-12-08)

- The fork is now based on upstream **4.6** (`upstream/main`, 98 commits):
  branch `petty/native-1080p`, the 4.5.1 state kept on
  `petty/native-1080p-4.5.1`. Our `asked_for` fix rebased cleanly (`dlss.rs`
  is unchanged upstream).
- `LARP_CARD_TIMES=1` works in a **plain release build** (`cardzones.rs`;
  report follows the 5 s frame line, flush at exit). The periodic wedge of
  runs 14/15 is **compute, not draws**:
  - `CS_GenerateShadowMasks_HairOnly` `0a5ecfee6b79e13b`: 150-281 ms/frame
  - `GatherRaymarchedLocalLightsClassified16` `6697dff15287e544`: up to 223 ms
  - `GatherRaymarchedLocalLightsClassified0` `9c15f00bc28065f6`: up to 102 ms
  - every draw in those frames is under 2.2 ms; CPU blocked, GPU 100%.
  The three run in bursts (~1.5-2 min apart) matching the wedge cycles. The
  player confirms the hard dips are the objective-pickup animation (a
  character close-up).
- `39f0e9aeb156a61c` (no name in any list) runs **every frame**: 10-20 ms at
  the title screen, 15-43 ms in world on 4.5.1; on 4.6 avg 2.3 ms, max
  4.1 ms. A large part of the fixed GPU cost.
- First 4.6 session (40 min, same save): the three wedge shaders max
  2.2 / 6.8 / 2.7 ms. No pickup happened in that window, so scene
  difference is not excluded; the constant pass's low reading there was
  later shown to be scene-dependent (it still reaches 45 ms).
  The worst 4.6 stalls were CPU submission gaps on load (GPU idle for up
  to 3.7 s in one frame), not GPU compute.
- 4.6 does **not** fix the gather. A later 4.6 session in a real dip
  (20:05-20:10) averaged 155 ms / 6.5 fps over 96 gameplay samples at
  ~3,050 draws (worst 348 ms); a representative 210 ms frame had
  `GatherRaymarchedLocalLightsClassified16` at **147.9 ms**, `39f0e9` at
  21.7 ms, ray-tracing builds 4.3 ms and every draw under 2 ms, with
  shared VRAM at 1.68 GB (not maxed).
- Steady 4.6 boat driving: 14-17 fps at 3.9-5.5k draws. The ~65 ms frame
  is a long tail (1,264 pipeline/program kinds; biggest item 2.9 ms), not
  one pass.
- The title's shaders are **native GFX10 programs**: the `DXIL` part says
  `NOBC` (no LLVM bitcode, no HLSL names). The names above are from the
  fork's own lists (`larp-gpu/src/indirect.rs`,
  `larp-shader/src/emit/by_hash/`).

## Build

Toolchain present on the dev machine: Rust 1.98.0 (rustup, MSVC),
VS Community 18 (MSVC 14.52). `cargo build --release -p larp` expected;
shader cache in the installed package is keyed by host wave/settings
(`crates/larp-gpu/src/shader_cache.rs:97`), so a fork binary with default
settings should reuse it.
