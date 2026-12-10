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

## Offline RGA `gfx1032` & DXIL CFG attribution (2026-12-08 night)

Parsed all `LARP_CARD_TIMES=1` windows in `CNF-Larp-AMD\logs\play.log` (4.6 baseline) and profiled every hot compute shader offline using AMD RGA `2.15` (`gfx1032`), `dx12_pso_probe.exe`, `dxc.exe -dumpbin`, and `larp translate --validate`:

### 1. Exact GPU time share (`LARP_CARD_TIMES=1`, 4.6)

- **Steady (`31` windows `36..90 ms`, avg `68.58 ms`):** **`39f0e9aeb156a61c` (`CS_ScreenProbes_ActivateRays_d60186e6`) = `23.48 ms` avg (`24.02 ms` in `36..82.6 ms`, 29/29, max `33.79 ms`)** — ~40–50% of the entire steady GPU frame. Every other pass is `< 2.0 ms`: `456f02b5` (`1.96 ms`), `59b1ba49` (`1.45 ms`), `8bbcbda6` (`1.07 ms`), `11f05e25` (`0.97 ms`), `776d835d` (`0.82 ms`).
- **Wedges (`33` windows `67.8..311.9 ms`, avg `205.38 ms`):** `6697dff15287e544` (`GatherRaymarchedLocalLightsClassified16`) = **`121.98 ms` avg when seen (`max 209.17 ms`)**, `39f0e9` = `34.26 ms` (`max 55.16 ms`), `9c15f00bc28065f6` = `35.96 ms` when seen (`max 93.91 ms`), `7a071f906f98311b` = `65.28 ms` (`1/33`).

### 2. RDNA2 register exhaustion & scratch spilling

- All healthy steady compute shaders checked (`2dc364df`, `57724872`, `6f225b64`, `71883e40`, `776d835d`, `8bbcbda6`, `982f3ccc`) compile with **`SCRATCH_MEM = 0 B`**.
- All 5 heavy compute shaders (`[numthreads(32, 1, 1)]`) saturate `106 SGPRs` + `256 VGPRs` and spill **688–5,616 B/thread** to scratch VRAM:
  - **`39f0e9aeb156a61c` (`4,066` DXIL blocks, `154` CFG `live_in` at blk `9332`: `147` uniform vs `7` divergent, `16` simultaneous `annotateHandle`s, store-free middle `L1826..L23967`):**
    - 4.6 baseline (`!host_is_amd()` in `lower.rs:9508`, `nonUniform=27`): `compile_ms = 76,594.98 ms`, **`5,616 B` scratch**, `256 VGPRs`, `104 SGPRs`, **`1,209,900 B` ISA** (`228,641` lines; `29,640` `scratch_load`, `1,975` `scratch_store`, `3,708` `v_cmpx_ne_i32`).
    - `LARP_ALLOW_WIDEN_JOIN=1` (4.5.1 `split_join` widening restored): **`compile_ms = 45,352.72 ms` (-41%)**, **`3,744 B` scratch (-33%)**, **`590,196 B` ISA (-51.2%, `143,227` lines)**, `98 SGPRs` — confirming upstream commit `9c7e942` caused the `+8.7 ms` 4.6 steady regression vs 4.5.1. However widened `39f0e9` still emits **`26,471` `v_readfirstlane_b32` + `4,357` `scratch_load_dwordx4`** due to SGPR spills across basic-block boundaries.
  - **`6697dff15287e544` (`16,037`-line DXIL, `0` buffer stores, `206` CFG `live_in` at `%4949`: `105` uniform incl. `11` handles, `101` divergent, `1,386` `fcmp oeq 0.0` from `legacy_mul`):** **`3,632 B` scratch**, `256 VGPRs`, `102 SGPRs`, **`143,420 B` ISA** (`23,853` lines vs `25,872 B` console ISA; `2,162` `scratch_load`, `893` `scratch_store`, `382` `v_swap_b32`).
  - `7a071f906f98311b`: `3,616 B` scratch / `143,940 B` ISA. `9c15f00bc28065f6`: `3,056 B` scratch / `124,296 B` ISA. `87df99711607dd60`: `688 B` scratch / `51,172 B` ISA.

### 3. Opt-in offline prototype results (uncommitted, `larp translate --validate` exit 0)

| Variant | `6697dff1` (Scratch / SGPR / ISA) | `9c15f00b` (Scratch / ISA) | `87df9971` (Scratch / ISA) |
|---|---|---|---|
| Baseline (4.6) | `3,632 B / 102 / 143,420 B` | `3,056 B / 124,296 B` | `688 B / 51,172 B` |
| `LARP_TEST_SINK=1..3` (`sink_and_remat`) | `3,616 B / 104 / 142,864 B` | `3,040 B / 124,236 B` | `736 B / 51,644 B` |
| `LARP_TEST_PLAIN_MUL=1` (diag) | `3,632 B / 104 / 123,576 B` | `3,056 B / 105,116 B` | `672 B / 40,808 B` |
| `LARP_TEST_SINK=11` (`lds_spill`, 16 KiB `spill_k`) | **`2,528 B / 101 / 113,112 B`** | **`1,888 B / 91,168 B`** | **`448 B / 50,444 B`** |
| `lds11` + `PLAIN_MUL=1` (diag) | **`2,464 B / 89 / 92,828 B`** | **`1,856 B / 74,260 B`** | **`448 B / 40,804 B`** |
| `LARP_TEST_SINK=12` (16 KiB `volatile`) | `2,528 B / 101 / 113,656 B` | `1,888 B / 91,500 B` | `448 B / 50,392 B` |
| `LARP_TEST_SINK=13` (28 KiB `volatile`) | `2,384 B / 101 / 110,388 B` | `1,808 B / 91,816 B` | `416 B / 52,768 B` |
| `LARP_TEST_SINK=14` (24 KiB `vol` + `wrlf`) | **`2,192 B / 101 / 106,404 B`** | **`1,600 B / 96,432 B`** | **`0 B / 56,212 B`** |

Notes for next iteration:
- Setting DXIL `volatile` on `spill_v*` (`bitcode.rs:1187-1215`) validates cleanly and stops `amdxc64` Load-Forwarding/GVN completely (`224` `ds_write*`, `692` `ds_read*` kept; `6697dff1` `live_in` fell `206→77`, `scratch_load_dword` fell `2,126→1,087`). **`87df9971` reached `0 B` scratch in `lds14`**.
- However, `per-thread` `slot * 32 + tid` indexing tainted uniform reloads as divergent on `39f0e9` (`4,879` `v_cmpx_ne_i32` waterfalls, `5,200 B` scratch, `990,612 B` ISA, even while `v_readfirstlane_b32` dropped `26,471→854`). Switching uniform values to **constant-index 1-dword `spill_u[slot]`** (no `tid`, `shaders/replace/7c1419b5888b6d38.compute.hlsl` `march_k` style) + allowing `Phi`/body values in `blk 5872`/`4969` (`6697dff1`) is the direct path to `0 B` scratch without waterfalls.
- `crates/larp-gpu/src/pipeline.rs:512-527` (`stores_by_address`) marks raw `s_setpc_b64` without resolving compiler far jumps (`gfx10::control` in `crates/larp-shader/src/gfx10/mod.rs:123-197`), falsely triggering host address copybacks (`draw.rs:3157`) on `39f0e9`.
- `opt.rs` `stores_to_buffers` disables `FIXED` non-table load GVN globally even across `39f0e9`'s 22,140-line store-free middle (`L1826..L23967`).

### 4. Hot-batch audit and filtered winners (2026-12-09)

Baseline for comparison is the clean 5-set live session (`play.log` backed
up as `Temp\opencode\play-5set-m18mixed.log`): steady reports
(draws>=1500, ms<90, n=120) avg 55.8 ms / 4,274 draws; only 1 of 270 reports
was a >=90 ms wedge, and in that frame `f22a76fcb967ee59` was 43.0 ms of
117 ms. Top steady computes were `f22a76fc` (1.24 ms/all, seen 87/120,
longest stretch 111.9 ms), `919bafe0` Gather_Classified_11 (0.72/all,
avg_seen 2.11), `776d835d` (0.61/all), `6d7fe774` (0.61/all, stretch
46.0 ms), `940c2635` (0.50/all), `5d31643f` Gather_Classified_27 (0.48/all,
avg_seen 2.63). The replaced gathers are dramatically down (`6697dff1`
avg_seen 1.85 ms over 28 reports, 9c15 0.79, 39f0 0.46/frame every frame).

RGA audit (`gfx1032`, rs_max) of baseline (dump-test DXIL in
`Temp\opencode\shader-dump-hot`) vs mode-17 (32 KiB) DXIL for 20 of the
30-hash hot batch (full table in `matrix\audit\audit-results.txt`):

- **Real wins (656-688 B -> 0 B):** `919bafe017d59512` (Gather_Classified_11),
  `5d31643ffcd84085` (Gather_Classified_27), `915ed81ea580a276`
  (Gather_Classified_3). Mode 18 (16 KiB) also reaches 0 B for all three
  with slightly smaller ISA (64,328-64,972 B vs 66,680-67,028 B mode 17)
  at higher VGPR (256 vs 217); mode-18 files validate
  (`larp translate --validate` on the origs) and are installed live on top
  of the 5-set (`usable=94 refused=0`; revert = delete the 3 files).
- **Mode 17 regresses:** `0a5ecfee6b79e13b` (CS_GenerateShadowMasks_HairOnly)
  0 B -> **2,240 B**, ISA 67,448 -> 94,292 B. Likely a contributor to the
  hot-batch session's lower fps; never install.
- **Already 0 B at baseline (mode 17 only bloats ISA +25-46%):**
  `776d835d`, `57724872`, `940c2635`, `34fb51b8`, `bba90b2f`, `bc6ca78d`,
  `8cb27ccf`, `f0c91b4d`, `5cf00dc3`, `3b9d6c2d` (0 B, ISA 226,160).
  `26b8bbb2`, `3d002bca`, `f8425d3c` (ISA 364,120 B, uses 16 KiB LDS):
  mode 17 is a byte-identical no-op. Excluded.
- **Upstream-overlap hashes (audit by translate is meaningless):**
  `f22a76fc`, `6d7fe774`, `36f04a4d` already have upstream entries in
  `target\shader-replace\`; `larp translate` short-circuits to that DXIL
  ("replaced by our own code") and never runs the sink pass. Their in-game
  DXILs were measured directly with RGA using purpose-built root
  signatures (probe variants in `Temp\opencode\dx12_pso_probe4-7.cpp`;
  f22a needs an SRV table at t248 space1, 6d7fe needs SRV+UAV tables at
  t248): **both compile with 0 B scratch** (f22a: ISA 34,208, SGPR 75,
  VGPR 100; 6d7fe: ISA 78,508, SGPR 102, VGPR 121). Their live spikes
  (f22a 43 ms in the one wedge frame, 112 ms longest stretch; 6d7fe
  46 ms stretch) are intrinsic work/dispatch bursts, not spilling.
  The spill path is closed for them; a per-dispatch dig
  (`LARP_GPU_TIMING=1` diag build) is the remaining route if wanted.

Lesson: before generating sink variants for any hash, check it is not in
upstream `target\shader-replace\` (86 files) — otherwise `translate`
emits the upstream DXIL unchanged and mode flags are silently ignored.

### 5. Tracy + settles attribution; LATE_MOST 512 tested (2026-12-09)

Tracy 0.14.1 capture (240 s gameplay, `--profile tracy --features
tracy`; trace in scratch `tracy-capture-1.tracy`): submit thread blocks
9.7 ms/frame in `wait: the line of flights`; relay thread fence-bound
85% (productive); lander (`list::recycle`, 462 us/landing) at ~10%
utilization — not the bottleneck; `dstorage: read` ~2.4 cores aggregate
(streamer threads, off the submission path).

Clean diag session (diag profile without the diagnostics feature; only
the log cap lifted for `larp_gpu::host=debug`; the full diagnostics
build runs at ~5 fps and is unusable for measurement): **all 1.77
settles/frame are WHY_MOST** — the 256 host-lists-in-flight cap —
**12.93 ms/frame** waiting (max 29.2). READ/STALE/VALUE/FENCE/RUN
settles are all zero. Log: scratch `play-diag-clean.log`.

`LARP_LATE_MOST` env override added (`host.rs`, default 256, clamp
32..=4096). At 512 (`launch.ps1`): zero dropped draws (descriptor slots
held), but no gain — steady 52.4 ms at 4,906 draws with gaps 11.99 ms
and prep 7.05 ms, vs the 256 baselines at the same draw count
49.3 ms / gaps 9.50 ms / prep 5.82 ms (`play-storesfix1.log`). The
submitter's cap waits were overlapped with GPU work; the remaining
gaps are frame-boundary/recording-bound. Env reverted to default 256;
knob kept. GPU queue time at native 1080p is ~48 ms/frame, so the
remaining distance to 33 ms is GPU saturation, not submission stalls.

`LARP_DSTORAGE_FILE_READS=4` (throttling streamer reads, ~2.4 cores
aggregate in the trace): no benefit on a light route (per-draw cost
worse, gaps 11.95 ms at 3,422 draws) — reverted. Command-allocator pool
is unbounded (`allocators.rs`: `take()` pops `FREE` or creates), so the
512 result is not pool-size related.

Async compute research (next live session, zero-build): host side
already supports it — `queues.rs` has a COMPUTE host queue (direct
lists, index 1; `LARP_ONE_QUEUE` merges it), flights/relay handle
COMPUTE, and `larp-game` hooks cover async descriptor fills
(`cctx_descriptor_table_fill_impl`) and the async scheduler enqueue
(`cctx_kick_async_q` / `frame_gpuqueue_enqueue_batch`). The only
blocker is structural (`apps/larp/src/subrender.rs` module doc): added
recording threads would need 2 contexts each and the title has 12 track
slots. With the title's built 5 threads: 1 + 2*5 = 11 <= 12 fits.
`LARP_SUBRENDER_WORKERS=5` makes `asked()` return `None`, so
`recording_threads()` returns before *any* subrender patch — including
forcing the async switch off (`place()`) — leaving the title's own
`async_compute_enabled` setting in charge. Experiment:
workers=5 + `async_compute_enabled=on`; success signal is a non-zero
compute queue in card-times (currently always 0.00 ms). Cost: recording
threads 8 -> 5.

Wave32 offline check: `LARP_DUMP_WAVE=32` dumps of `39f0e9`/`6697dff1`
are byte-identical to wave64 — the dump path does not differentiate
for these console-wave32 programs. Parked (global wave32 was the run-12
disaster regardless).

## Runs 17–18 (2026-12-09 evening): async experiment, an evening transient, LATE_MOST on the dense route

All runs at native 1080p, Series S profile, second monitor; logs preserved
in scratch (`play-async1.log`, `play-control1.log`, `play-retest1.log`,
`play-latemost512-evening.log` + matching watch CSVs).

- **Async compute (run 17a): engages but does not help.** `async_compute_enabled=on`
  + `LARP_SUBRENDER_WORKERS=5` (new `LARPX_SUBRENDER_WORKERS` passthrough in
  `launch.ps1`) produced a real compute queue (4.6 ms/frame steady in
  boat windows) but the graphics queue did not shed work (42.0 vs 42.1 ms
  for the banked `play-dstorage4.log` at draws>=2500); the compute queue
  mostly waited behind graphics fences (`between lists (compute queue)`
  51 ms steady). Steady wall 55.9 ms vs 55.2 ms for the banked-config
  control the same evening (different route segments, hence the caveat).
  Reverted (`async_compute_enabled=default`); passthroughs kept, unset by
  default. Note `launch.ps1` no longer forces `LARP_CARD_TIMES=1`;
  measurement runs set `LARPX_CARD_TIMES=1` (plain `LARP_*` is cleared).
- **The evening collapses were a transient, not async.** The first two
  evening runs (19:52 async, 20:00 control) both showed the boat pickup
  sequence (user: drops whenever the NPC picks up the objective item)
  with `6697dff1` at 40–162 ms sustained and `39f0e9` at 8–16 ms. The
  banked control collapsing too killed the async hypothesis; settings
  lines morning-vs-evening are identical (71 keys, zero diffs), binary
  and shader-replace set unchanged. The same sequence was cheap in the
  morning run (`6697dff1` <=3.5 ms, `39f0e9` 0.5 ms) and cheap again in a
  20:17 retest (0 wedge windows in 121; panel RAM 93% there vs 95% in the
  bad runs; no OS errors 19:45–20:15). Cause unidentified — other apps
  during those two launches, or GPU clock/power state on cold starts.
  Scratch-heavy shaders are the canaries: they fall off a cliff first.
  If it recurs, capture the process list and GPU clocks live.
- **`LARP_LATE_MOST=512` on the dense route (run 18): neutral.** Via
  `LARPX_LATE_MOST` passthrough. Boat 2.5–5k draws unchanged (45.9 ms
  wall, prep 4.5, gfxQ 43.6 vs retest 46.9/4.7/43.1). Dense >=6k draws:
  only 6 windows (controller died mid-run; lower draws than retest), prep
  7.4 ms / gfxQ 47.2 vs retest 11.0 / 56.6 — prep-per-draw lower (~1.1 vs
  ~1.5 us) but route variance dominates. Default 256 stays.
- **Installed-shader measurements (RGA gfx1032, rs_max): spill path
  exhausted for the two named shaders.** Installed `6697dff1` = 2,192 B
  scratch / 16 KiB LDS / ISA 124,560 (matrix m15 2,128 B, m17 2,112 B —
  converged; a variant swap is pointless). Installed `39f0e9` = 1,600 B /
  ISA 602,968 (m15/m16/m17/m18 = 1,600/1,696/1,600/1,616 B — converged).
  Their remaining runtime cost is scene work, not spill overhead; the
  constant-index `spill_u` idea's ceiling is now ~1.6 KB of scratch on a
  shader that costs 0.5 ms on the boat route.
- **Where the boat-route 43 ms graphics queue actually sits** (retest,
  6,304 steady frames, draws 2,500–5,000): between-lists gaps total
  ~8.5 ms, biggest single draw 2.0 ms (`456f02b5`), ray-tracing builds
  1.3 ms, top compute 0.67 ms (`8bbcbda6`), then a long tail. No single
  target above 3.2 ms. Dense scenes (>=6k draws, retest): gfxQ 56.6 ms,
  prep 11.0 ms — native 30 fps there needs GPU-work cuts, not submission
  tweaks. Resting state is the banked config; all experiment knobs are
  env-only and unset for normal launches.

## Run 19 (2026-12-10): FSR Quality recheck — proven fallback, native kept

Upstream unchanged (`amd-4.6.1` still tip; fork in sync at `30927f9`).
Community context: issue #979 (7600 XT, median base 26 fps at FSR
Balanced + FG), #971 (6700 XT native 24.5 fps), #984 (RT-off question,
unanswered) — our native numbers are competitive for RDNA2.

FSRQ recheck (`upscaler=fsr`, quality/720p internal, rest banked; the
run's `play.log` did not flush after a hard close — title-bar CSV in
scratch `larp-watch-fsrq2.csv`): medians native -> FSRQ are boat
46.6 -> 33.5 ms, dense 57.8 -> 36.4 ms, all-gameplay 34.0 ms, i.e. at
the 30 fps cap most of the time. User visual verdict: water flicker
present but mild, no repeat of the severe pre-bundle water/ground
glitches. Decision: **revert to native** (`upscaler=off` restored);
FSRQ filed as the proven one-line fallback. Wedge screenshots that run
captured the desktop (watcher grabs the foreground window) — keep the
game focused during spikes. Close via window X for a flushed log.

## Run 20 (2026-12-10): stream_budget 1500 — neutral-negative, reverted

`stream_budget=1500` (native banked otherwise; `play-stream1500.log` in
scratch): shared VRAM max fell 1.76–2.0 -> 1.23 GB, boat wall/gfxQ a wash
(44.5/42.1 ms vs 45.9–46.9/43.1–43.6), but boat prep rose 4.7 -> 6.6 ms
(streamer churn). Dense sample thin and lower-draw (5 windows, avg 5,420
draws): median looked better (47.9 vs 57.8 ms) but per-draw gfxQ did not
improve — confounded. Pickup clean. Decision: revert to 2000 (banked
config unchanged). Stream budget joins async/LATE_MOST in the
tested-and-neutral drawer on this route.

## Batch A/B ticks (2026-12-10): A kept (2 of 4 no-ops), B deferred untested

Batch A (`map_msaa=off`, `max_tex_upgrades_per_frame=1`,
`texture_streaming_quality=low`, `lens_flares_screen_res_div_exponent=4`):
the log apply line shows the title already defaults `map_msaa=off` and
`texture_streaming_quality=low` (no-ops); effective changes are
max_tex 5->1 and flares 2->4. CSV medians vs banked: boat 45.9 vs 46.6,
dense 49.5 vs 57.8 (lighter segment), pickup clean. Kept, no regression.
Batch B (`decoration_resolution_shift=3`, `manual_mip_bias=1`,
`ped_prop_max_texture_quality=low`) is written into the live
`settings.ini` but was never launched — its recorder attached to the
still-running Batch A process, so that data is Batch A continuation.
Next fresh launch loads Batch B by default (or revert from the
pre-batchB backup in scratch). Lesson: check `Get-Process larp`
before assuming a log stub means a hard kill — a live process simply
has not flushed its tracing buffer yet.

## Batch A long-run validation (2026-12-10, 41 min)

The Batch A session was played long and closed gracefully, flushing the
full log (`play-batchA-longrun.log` in scratch): 23,011 frames, draws to
11,005, zero wedge windows, `6697dff1` <=3.5 ms and `39f0e9` <=0.6 ms
throughout. Boat 46.1 ms (gfxQ 42.9), dense >=5k draws 53.5 ms (gfxQ
49.9, prep 7.1; ~7.6 us/draw gfxQ, in line with banked native). Batch A
confirmed neutral-safe; the 2026-12-09 evening transient has not
recurred in five sessions since.

## Batch B (run 21, 2026-12-10): reverted wholesale — mip-bias lever closed

`decoration_resolution_shift=3`, `manual_mip_bias=1`,
`ped_prop_max_texture_quality=low` on top of Batch A: boat 52.1 ms /
gfxQ 49.9 and dense 59.6 / 56.6 at matched draws (Batch A: 46.1/42.9 and
53.5/49.9) — a broad ~7 ms gfxQ tax, and shared VRAM max rose
1.75 -> 2.16 GB instead of falling. Apply-line diagnostics: title
defaults are decoration shift 1, `manual_mip_bias=-1.5` (deliberately
finer than nominal; our +1 is a 2.5-level swing and the prime suspect
under virtual texturing), ped props ultra. No wedges. Reverted from the
pre-batchB backup; resting config = banked + Batch A. Mip-bias and
decoration-shift levers are closed for this title/hardware.

## Run 22 (2026-12-10): Anti-Lag 2 off strongly negative — reverted

Hypothesis: AL2's just-in-time tick manufactures part of the ~8 ms
GPU gaps. Result opposite: boat 58.7 ms / gfxQ 52.9 (Batch A long-run
46.1 / 42.9), dense 68.9 / 59.9 at matched draws. Frame-in-layer:
`the present` balloons 4.0 -> 62.0 ms/frame while blocking waits go
9.7 -> 0.0 — with AL2 off, pacing serializes inside present; with AL2
on it overlaps recording. AL2 stays on. Audit side-results: steady
computes all proven 0 B scratch (closed); pixel-spill RGA measurement
blocked by RGA 2.15 rejecting bindless root signatures in auto-gen
mode (needs graphics-PSO probe / cache extraction; top pixel is a
9.6 KB DXIL, deferred). Update: `dx12_pso_probe_ps` (graphics variant
of probe7, superset bindless RS) compiles the pair through the driver
fine, but graphics cached blobs are 954 B references without ELF, and
the fresh DxcCache deltas hold no validated AMD ELF headers — scratch
extraction needs `.parc` container parsing. Parked with tooling ready.

## T1 swap buffers (2026-12-10): neutral

`LARP_SWAP_BUFFERS=4` (default 3): CSV medians boat 46.6 ms (banked
46.6), dense 56.4 (n=70), pickup clean — present was not flip-buffer
starved; the AL2-off present balloon is submitter-side
(execute/settle inside `host::present`), not DXGI queue depth.
Code facts banked: layer tick-clock pacing (`frame.rs`, flip wait
returns immediately when late), sent-ahead presents (`late()`),
FLIP_DISCARD + `Present(0)` + tearing. Queued: `LARP_EVEN_PACING=1`.

## T2 even pacing (2026-12-10): neutral-to-negative

`LARP_EVEN_PACING=1` (verified active in log): boat 50.9 ms / gfxQ 47.8,
dense 57.3 / 53.3 at matched draws vs Batch A long-run 46.1/42.9 and
53.5/49.9 — small gfxQ tax both segments, gaps unchanged, pickup clean.
Phase alignment is not the gap lever; default off stays. Debug-level
attribution (`card_clock_line`: idle-behind-us vs title-not-submitted
vs submitter-waiting) is compiled out in release builds — `CAP = INFO`
in `larp-core/src/logging.rs` unless the diagnostics feature is on
(the full-diagnostics build measures at ~5 fps, unusable).

## Build

Toolchain present on the dev machine: Rust 1.98.0 (rustup, MSVC),
VS Community 18 (MSVC 14.52). `cargo build --release -p larp` expected;
shader cache in the installed package is keyed by host wave/settings
(`crates/larp-gpu/src/shader_cache.rs:97`), so a fork binary with default
settings should reuse it.

## VRS base rates (2026-12-10): real calls, zero gain - reverted

- The layer silently dropped `RSSetShadingRate`: newer list layout slot
  124 (`0x3f0`) was mapped to `ignored_state`. The title never calls
  `RSSetShadingRateImage` (`0x400` is unwritten; no missing-slot warning
  in any preserved log), so it uses tier-1 base rates only and our
  bundle's `vrs_enabled=on` (title default: off) did nothing on PC.
- Tier-1 pass-through implemented and built: slot 124 ->
  `state::shading_rate`, stored in `draw::State` like the viewports,
  applied with `ID3D12GraphicsCommandList5::RSSetShadingRate`, replayed
  in `set_again`; distinct-combo tracing.
- Trace at world entry: the title sets base 0 (1x1), 1 (1x2), 4 (2x1)
  and 5 (2x2), all with passthrough combiners (0,0) - it really does ask
  for coarse shading in-world.
- Measured (`LARPX_CARD_TIMES=1`, 5-7.6k draws, same route): gameplay
  median 45.9 ms vs Batch A 45.1; boat 2-5k 45.7 vs 45.2; dense >=5k
  49.7 vs 49.2; gfxQ 43.64. No measurable gain, and the user saw blocky
  cloud textures behind a distant building (the 2x2 pass). Reverted:
  sources restored, banked binary `C9040775...FACC3E` reinstalled.
- Conclusion: VRS-eligible passes are not the native-1080p bottleneck;
  frame cost is spread across draws, RT structure builds and submission
  gaps. Closed unless the future native port wants its own shading-rate
  surface. Evidence: `play-vrs1-world.log`, `larp-watch-vrs1-world.csv`.

## RGP: the frame's biggest compute is our own shadow-cascade replacement

A hardware-level capture (Radeon GPU Profiler 2.7.1, frame capture with
counters, native 1080p gameplay) ranked the frame's events by work
duration. The largest single event was `Dispatch(7560, 1, 1)
[indirect]` at **5.35 ms**: 1,935,360 threads, group dims `(256, 1, 1)`,
wave32, VGPR 160 (160 allocated), SGPR 100 (128 allocated), LDS 1024 B,
no scratch spill, 60,480 wavefronts, 22.5 us average wave.

### It is `191ecaed66eea3b1` = `CS_ShadowRenderTiledCascades_9945271c_Wrapped`

Identified offline, without another game run:

- `dxc -dumpbin` over every cached compute DXIL (8,038 under
  `cache\shaders`) gives 163 with `NumThreads=(256,1,1)` — the shape the
  capture's group dims require.
- RGA (`-s dx12 -c gfx1032 --cs-blob <dxil> --rs-bin rs_max.bin -a`) over
  those 163 plus all 92 replaced compute DXILs leaves exactly one shader
  with VGPR 160 and SGPR 100 together: `191ecaed66eea3b1`, one of the
  installed replacements, source `shaders/replace/191ecaed66eea3b1.
  compute.hlsl` (a hand reconstruction of the console program, 396 KB).
- Its installed DXIL declares `NumThreads=(256,1,1)`, matching the
  capture exactly, and its RGA ISA (95,676 B) matches the 96,824-byte
  wave32 ELF with vgpr 160 / sgpr 100 that is embedded in the trace.

### Why hash matching failed (don't repeat it)

The profiler's 128-bit "API shader hash" is *not* the DXBC checksum our
translator writes: our DXILs ship the shader-hash field as zeros (`dxc
-dumpbin` prints `shader hash: 0000...`), and the hash is not the MD5 of
the blob either. Its bytes appear nowhere in the `.rgp` nor in
`cache\pipelines\*`, and the driver's "internal pipeline hash" is not in
our stores. A trace does embed code objects (4,654 unique ELFs; e.g.
`39f0e9` ScreenProbes at 605 KB of text) but not this one. The ISA
listing the profiler shows is truncated (~1,977 lines against ~18,000
real instructions), so never use its line count as a fingerprint.

### Weight in gameplay

From the banked `LARP_CARD_TIMES` runs, this pass is the frame's largest
single compute whenever shadows are heavy: 4.53 and 4.67 ms a frame
(longest stretch 4.9 and 5.7 ms) in the 41-minute Batch A long run, 4.51
and 4.76 in the retest run, 4.63 and 4.74 in the dstorage run, 4.04 /
4.61 / 4.69 in the VRS run; in mild views it drops to 0.33-0.6 ms
(median 0.45 ms over 19 windows). So the captured 5.35 ms is the
shadow-heavy case, and it is still the top compute when it spikes.

### What it does, and the levers it leaves

One group per 16x16 tile of the title's tile list; per pixel it reads the
G-buffer and depth, rebuilds the position and a normal, picks a shadow
cascade, takes three compares against that cascade's shadow map plus a
march of depth samples, and writes two targets, setting a tile flag bit
when any pixel hits the mark -1. Three barriers, `wave_flags`
groupshared.

- **Occupancy is the structural weakness:** 4 of 16 waves per SIMD,
  limited by the 160 VGPRs (the profiler's own advice: cut 32 VGPRs to
  run more). Wave64 would be worse — 160 VGPR x 64 lanes is 1 wave/SIMD.
- Because the shader is our HLSL, lowering its register pressure is a
  DXIL swap in `bin\shader-replace` (no shader-cache re-key) rather than
  a translator change.
- Shadow settings that shrink the tile list or the sample march are the
  other lever; `shadow_alpha_shadow_quality` is already low.
- Submission work is closed: in gameplay "between lists" is 2-5 ms a
  frame and its true-idle part is 0 ms, so the queue is fully fed.

Reusable offline instruments: `dxc -dumpbin <dxil>` for container
metadata (`NumThreads`, shader hash), and `rga -s bin --co <elf>` to
**disassemble a compiled code object without the GUI**. Extraction and
sweep scripts live in `Temp\opencode\rgp\`.

## Register-pressure study of 191ecaed (offline, dxc + RGA)

Follow-up to the RGP identification: can the shadow-cascade replacement be
restructured to <=128 VGPR (5 waves/SIMD instead of 4)?

### An offline loop exists now (no game run needed)

`dxc -nologo -T cs_6_6 -E main -HV 2021 -O3 -Qstrip_reflect` on
`shaders/replace/191ecaed66eea3b1.compute.hlsl` reproduces the installed
`bin\shader-replace\191ecaed66eea3b1.compute.dxil` **byte for byte**
(sha256 50C7020A...E45, 173,496 B; dxc from Windows Kits 10.0.26100.0).
Driver ISA and stats come from `rga -s bin --co <driver ELF>
--isa/--livereg` and `rga -s dx12 -c gfx1032 --cs-blob x.dxil --rs-bin
rs_max.bin -a s.csv` on the ELF extracted from the RGP trace.

### Driver code object (gfx1032)

- 18,438 instructions, **no back edges** (straight line + 662 forward
  branches), matching the header's "no back edge".
- 0 B scratch; 160 VGPR allocated (max live 159); 100 SGPR of 106;
  512 B LDS; ISA 95,696 B.
- Live-register profile is **broad, not spiky**: average ~124 at the start
  rising to ~145 mid-program, max 159; 71% of instructions run at >=128
  live values; 3,145 at >=144, 941 at >=152, 169 at >=156. Values defined
  in the first 500 instructions are still live at ~80% through.

### Levers tested and closed

| Variant | VGPR | ISA |
|---|---|---|
| baseline -O3 | 160 | 95,676 |
| `[branch]` on all 352 `if (live)` | 160 | 97,604 |
| `[branch]` on 3,634 `if (ex)` | 160 | 97,060 |
| both | 160 | 99,100 |
| `-Gfp` (prefer flow control) | 160 | 99,100 |
| `-Gfa` | dxc refuses | - |
| `-O1` | 160 | 95,652 |
| `-Od` | 144 | 122,684 (+28%) |

- Branch flattening is not the pressure source (hints change nothing).
- Uniform-value relocation cannot help: at the peak 94% of live values are
  results of vector ops and only 5-8% are `v_mov` from SGPRs.

### Verdict

Getting 5 waves needs <=128 VGPR: shave ~31 at the peak and ~10 across 71%
of the program. That means a substantial rewrite of the reconstructed
dataflow (or a recompute-instead-of-keep pass over the ~30 longest-lived
values), with a ceiling of +25% occupancy on a pass that is 0.45 ms median
but ~4.6 ms in shadow-heavy windows. Parked as a big-rewrite option.
Scratch: `Temp\opencode\rgp\VGPR-STUDY.md` plus the scripts beside it.

### Restructure probes (same day, offline)

Source-level live-range ranking (`Temp\opencode\rgp\src_span.py`) showed the
longest-lived values are the ~53 view words (`e_*`/`sh_*`, live ~6,500
statements), the tile and pixel coordinates, and a set of console vector
registers (some duplicated: the two alternative march paths hold identical
1,748-2,003 statement spans each).

- **Inlining all 53 view words at their 246 use sites** (semantics
  unchanged: the table does not change within a dispatch): SGPR 100 -> 92,
  ISA 95,676 -> 97,948, **VGPR still 160**. Uniform-value pressure is not
  the VGPR driver.
- **Cutting either march path's body** (diagnostic, not shippable;
  0x3f90-0x4688 and 0x7618-0x7d10 hollowed out brace-preserving):
  **both variants still 160 VGPR** (ISA 90,680 / 91,352). No single region
  owns the peak - the pressure is inherent to the per-pixel dataflow, not an
  overlap artifact of the `live`-flag reconstruction style.

Conclusion: reaching <=128 VGPR is not reachable by incremental edits of
this reconstruction; it would need an algorithmic rewrite (phased
recomputation) of a 6,500-line exact-reconstruction shader. Parked.

## RT builds, f22a, top draw quantified (banked card-times, 2026-12-10)

Parsed every card-times window in the four banked native logs
(`Temp\opencode\rgp\RT-F22A-STATS.md`):

- **`layer: ray-tracing structure builds`: 1.0-2.5 ms/frame** whenever
  gameplay runs (weighted avg 1.58 longrun, 2.33 VRS run, 1.49 retest,
  1.16 dstorage), median 1.3-1.7 stretches/frame, longest single stretch
  22-33 ms in streaming bursts. Source: `rt.rs` `built()` hooks the
  title's Batched2X asks; the driver build is recorded per description
  under the cardzones `own()` label (rt.rs:3366/3381); flags are
  title-set (0x20 = PERFORM_UPDATE), and update-without-structure is
  promoted to a full build (rt.rs:2099). The builds/updates/tops split
  only exists in the `tracing::debug!` `rt::report()` summary, absent
  from all banked logs; `launch.ps1` gained an env-only `LARPX_LOG`
  passthrough for one debug-filtered run to capture it.
- **`f22a76fc` (ScreenProbes_TraceRays...WithFar): scene bursts, not a
  constant.** Median 0.33-0.89 ms but p90 12.5 ms in the VRS run's dense
  segment (gfxQ>=55 windows average 12.61 ms), always 1 stretch/frame,
  longest stretch to 48 ms. It is the upstream-optimized replacement
  (host TraceRayInline at 5 sites, already 0 B scratch): cost is
  hardware traversal over scene rays. No screen-probe key exists in the
  layer's 82-key settings table; GI/reflection quality are already low.
- **Top steady draw `e732a8b4 + 456f02b5`: a constant ~2.0 ms/frame** in
  every gameplay window of every log. Translator output (no owned
  HLSL): fullscreen-style VS/PS pair (POSITION.xy/TEXCOORD in, one
  float4 target out, wave ops in the PS; 9.6 KB DXIL). Fixed-resolution
  per-pixel cost, broad like the 191ecaed pressure - no offline lever
  identified.
- REA pass over the shipped binary: MCP Ghidra import exceeded its
  330 s startup deadline (retryable); target-free REA inspection
  confirms sha256 `c9040775...facc3e` (the banked binary), no
  cargo-auditable `.dep-v0`, inferred rustc commit `88d9e12a...`.
  A CLI search with a raised deadline is in flight.

### RT counts measured: updates dominate, tops are a constant 4/frame

One live run with the new counters (`play-rtcounts1.log`, 166 paired
windows / 17,533 frames; session ended in the known RX 6000
device-removed crash while a REA/Ghidra import was also running —
counts unaffected, timings likely inflated). Gameplay segments,
frame-weighted per frame:

| Segment | RT ms | builds | updates | tops | rehydr. | copies |
|---|---|---|---|---|---|---|
| boat (gfxQ 35-55) | 2.28 | 3.10 | 13.98 | 4.00 | 0.99 | 0.39 |
| dense (gfxQ >=55) | 3.26 | 3.13 | 17.62 | 4.00 | 2.00 | 0.73 |

- **Updates are the volume**: ~14-18 bottom-level refits per frame,
  title-issued. RT ms correlates updates 0.52, rehydrates 0.60,
  title build calls 0.50, builds 0.26, tops ~0.
- **Tops are exactly 4 top-level builds every gameplay frame** (median
  and max both 4.0) — a constant baseline inside the RT cost, not its
  variance.
- **Updates without a structure: 0.000 always.** No full-build
  promotions happen; that conversion lever is empty.
- Builds are flat boat->dense (3.10 -> 3.13) while RT ms rises ~1 ms,
  tracking updates (+3.6/frame) and rehydrates (+1.0/frame) instead.
  Marginal cost is roughly 0.2-0.3 ms per update at the segment edge
  (confounded), and rehydrates (streamed prebuilt structures) are the
  strongest single correlate.
- Counters patch: `rt::counts()` (+1 call in cardzones report),
  commit `7a7e891`. Banked binary `C9040775...` restored after the run;
  the rtcounts binary is kept in scratch as
  `larp.exe.rtcounts-DCE688E2.bak`.

### REA/Ghidra pass over the shipped binary (2026-12-10)

- MCP/SDK Ghidra import of the shipped `larp.exe` exceeded the 330 s
  startup deadline (retryable). The REA CLI 6.8.0 route works with
  `GHIDRA_INSTALL_DIR=C:\Users\sagea\tools\ghidra_12.1.4_PUBLIC`,
  `JAVA_HOME` at the JDK 21 install, and
  `REA_GHIDRA_STARTUP_TIMEOUT_MS=3600000`. Each CLI query re-imports
  (~15 min); the snapshot (0.25 MB in scratch) carries evidence
  metadata, not the analysis DB.
- `search_strings` for "layer: ray-tracing structure builds":
  `0x140aa6158` (evidence `ev_f31a5468...`). Xrefs (`ev_7d5a61d5...`):
  `0x14040d1bd`, `0x14040d1de`, both in `FUN_1404099e0` — the inlined
  `record_jobs` monolith (5,195 pseudocode lines, evidence
  `ev_fbbf80ae...`). The region matches source order exactly:
  "[layer: host ray-tracing builds]" used_pipeline, position write
  copies, then the cardzones `own()` guard with the string at
  rt.rs:3366, followed by the desc/scratch assembly loop (stride
  0x68) feeding the driver build call at rt.rs:3381. Shipped binary
  == source here; no hidden extra path.
- Target-free `inspect_rust_binary` (`ev_38f60597...`): sha256
  `c9040775...facc3e` (the banked binary), no `.dep-v0`, inferred
  rustc commit `88d9e12a...`.
- Scratch: `Temp\opencode\rea-larp\` (evidence JSONs, snapshot,
  `FUN_1404099e0.c`). Do not run live game sessions while a Ghidra
  import is running (CPU/RAM contention; the rtcounts session crashed
  with device-removed while an import was active).

### Stream 1500 with RT counts: RT work falls, frame does not (2026-12-10)

Run A of the Phase-1 plan (`play-stream1500-rtcounts.err`, 169 windows;
session closed by killing a wedged-on-exit process — the `.err` tracing
flush had all 168+ windows live). Boat segment vs stream-2000 baseline:

| | RT ms | builds | updates | rehydr. | tops | gfxQ |
|---|---|---|---|---|---|---|
| stream 2000 | 2.28 | 3.10 | 13.98 | 0.99 | 4.00 | 45.0 |
| stream 1500 | 1.88 | 1.67 | 10.16 | 0.53 | 4.00 | 44.9 |

Mechanism: a tighter stream budget means fewer streamed structures, so
the title updates/builds/rehydrates fewer BVHs (-0.4 ms RT boat) — but
the saved time does not reach the frame total (texture streaming churn
elsewhere absorbs it), and the user reported visibly potato textures/
NPCs after the boat scene. Stream budget closed for the second time,
now with the mechanism measured. Banked 2000 restored.

Also from the settings audit: all 81 table keys are set in
`settings.ini`, values floored except the texture family;
`texture_quality` itself has no reader in title code (settings.rs:538)
— a null lever, and a Phase-2 OGhidra question (who reads block+0x4d4?).
Run B pivoted to `ped_max_texture_quality=low` (documented reader,
untested alone).

Run B (`ped_max_texture_quality=low`) crashed during the first cutscene:
guest-image first-chance exception `0x80000003` at
`larp-image+0x2279daa` (unhandled) amid a cutscene-entry pipeline storm
(29 `dxil v2: malformed` drops), only 2 gameplay windows captured —
inconclusive. No device-removed. Banked config/binary restored
(`play-pedmaxlowB-crash.log` in scratch). The key's expected value was
low (NPC texture residency, not frame ms; the texture family tested
net-negative in Batch B), so B is skipped rather than retried; Phase 2
(OGhidra settings-block hunt) is the higher-value track.

### Phase 2 OGhidra settings-block hunt (2026-12-10)

Import: `analyzeHeadless` full auto-analysis of
`game_scarlett_master.exe` succeeded (4,203 s, 1.62 GB project
`Temp\opencode\oghidra-game\gta6.gpr`, program base 0x140000000).
Anchors from the fork's hook table map 1:1 to guest VAs:

- `frame_settings_mgr_apply` RVA 0x1D70C40 = `0x141d70c40`: copies the
  incoming block to manager+0x848 (`FUN_141d70750`, the field-by-field
  copy: 253 accesses, 159 distinct displacements up to +0x6f0 — the
  whole 0x6F8 block layout), then `FUN_145bf9da0` marks state.
  Manager layout: current block +0x848, pending flag +0x2488,
  restart flag +0x248B, set vtable slot +0x40; update RVA 0xCAB420,
  needs_update RVA 0x4F6C90.
- Displacement hunt (all functions, memory operands in
  [0x400,0x700]): the naive "many known offsets" ranking is polluted
  by coincidental struct overlaps (e.g. FUN_1455a77e0 reads +0x4a8 as
  float — a different struct) and by immediate operands equal to
  known offsets (FUN_145395d90 touches all 74 as immediates). The
  register-refined pass (one base register explaining >=32 known
  offsets in 11 functions) still mostly surfaces coincidental
  structs (FUN_14054fd30 is a 5x0xa0-block initializer, half-float
  patterns), **not** proven settings readers.
- Consensus candidate unexposed graphics-part fields (same-register
  accesses in >=4 of 11 refined functions, minus the 7 table keys a
  first parser missed): +0x480, +0x488, +0x490, +0x498, +0x4b0,
  +0x4cc, +0x4e0, +0x4e4, +0x4e8, +0x510, +0x56c, +0x570, +0x574,
  +0x578, +0x598, +0x5b0, +0x5c0, +0x600, +0x628, +0x630, +0x638,
  +0x640, +0x648. Several are wide/vector fields (16-byte stores at
  +0x480/+0x4cc/+0x56c/+0x5c0 in the initializer). Semantics NOT yet
  established for any of them — that needs readers traced from the
  manager singleton (apply callers -> manager global -> xrefs ->
  [block+disp] enum compares), a further round.
- Scratch: `Temp\opencode\oghidra-game\` (hunt_results.json,
  hunt_refined.json, known_offsets.json, scripts).

Reader-tracing round (same day): apply callers are
`0x141eb9350`, `0x145b56420` (big forwarders), `0x1422429d0` (restart
path: applies manager+0x1638 when +0x248b set), `0x142246720` (pending
path: applies manager+0xf40 when +0x248b clear), the latter called
only from `update` `0x140cab420` — chain fully verified against the
fork's hook table. Manager layout: current +0x848, pending +0xf40,
restart-pending +0x1638 (each 0x6F8), flags +0x2488/+0x2489/+0x248b.

Re-hunt requiring the manager+0x848 hop in-function found **73 reader
functions** touching candidate/known graphics-range displacements;
71 touch >=1 candidate field (top: `0x14227d1f0` 14 candidates + 27
known; per-field reader counts 9-20 for most candidates). BUT
semantics resisted: the top readers are block-management code
(zero-initializing field arrays, copies), no enum-compare context
around candidate accesses in the top 20 decompiles, and the big apply
callers are forwarder clusters without defaults writes. The genuine
boot-defaults initializer (which would give types/defaults per
candidate field) was not located in this round; subsystem readers
likely receive a cached block pointer and never hop +0x848 in-function.

Net Phase-2 deliverable: verified anchors + manager layout + 23
candidate fields + 73-function reader set (scratch
`hunt2_readers.json`). Naming fields needs per-field reader tracing
(the slow way) or the defaults initializer. Parked here pending
direction; Phase 3 (wave32 bisect) is the bounded alternative.

### Phase 3 wave32 bisect: closed cheaply (2026-12-10)

Dumped wave64 and wave32 translator forms (RDNA2 host flags) for the
18 highest-weight translator programs from the rtcounts log via
`dump_translations_for_an_amd_host` (`LARP_DUMP_WAVE`, new
`LARP_DUMP_RDNA2`): **17 of 18 are byte-identical DXIL**. The
translator's wave forms only differ where a program uses
wave-size-sensitive lowering; the compared top programs declare no
WaveSize either way, so the driver picks wave64 for the same DXIL.
The single differing program (`57724872`, 0.43 ms/fr) is worse at
wave32: VGPR 96 both, but LDS 0 -> 512 B (lane exchange via
groupshared), ISA +268 B. Per-program wave32 through the translator
is not a lever for the steady top list; the global wave32 disaster
mechanism lives elsewhere (forms outside this set / runtime paths)
and is not worth chasing for gains. DXILs in
`Temp\opencode\rgp\wavedump\`.

Defaults hunt (same day): apply's big callers `0x141eb9350` and
`0x145b56420` are forwarder/clone-with-getter-transform functions
(the latter clones manager current block field-by-field into a stack
block via `PTR_FUN_14655xxxx` getters, applies, copies back to
restart-pending at +0x1d30) — no defaults writes. The byte-copy
lookalike `FUN_145395d90` is a 9,165-line keycode switch. Manager
vtable slots are relocation-zeroed in file bytes (needs_update
referenced only as DATA). The boot-defaults initializer was not
located in this round; likely a .rdata template memcpy in the boot
chain (manager singleton from vtable DATA at 0x146194ce0 area).
Phase 2 deliverables banked: anchors, manager layout, copy function,
23 candidate fields, 73 readers. Semantics work remains open-ended.

### Tops conversion experiment: fires, saves nothing (2026-12-10)

`LARP_TOPS_UPDATE=1`: tops get `ALLOW_UPDATE` injected at `header()`
(the single flag choke point, so prebuild sizes/spans stay
consistent); `record_jobs` converts a top build into an in-place
refit when a standing updatable structure of equal
`ResultDataMaxSizeInBytes` stands there. V1 (conversion only, no
injection) converted 0.000/frame — title tops are built without
`ALLOW_UPDATE`, so nothing was eligible; that binary is the control.

V2 (`play-topsconv2.log` vs `play-topsconv1.log`, same foliage-heavy
driving style): converted **2.84/frame** in the boat segment (of
3.89 tops), 4.00 max — but RT-builds time is unchanged (**1.78 vs
1.66 ms** boat, gfxQ 49.3 vs 49.1; dense likewise within noise).
AMD refits of these tops cost what builds cost. No visual artifacts
reported. Knob kept env-gated and off by default (like LATE_MOST);
banked binary restored. Commit: `rt` experiment (see git log).

### Defaults initializer found; candidate fields typed (2026-12-10)

Boot chain traced in Ghidra: constructor `FUN_145812900` (vtable
`0x146194cc0`, slots via xref DB since file bytes are relocation-zero)
-> singleton `DAT_14aad3ce0[1]` -> slot1 `FUN_145b563a0(mode=1)` ->
`FUN_141d6fe80(mgr, current)` -> `FUN_145b37870(block+0x450)` writes
graphics-part defaults (validated: lod_scale=0.75f at +0x524,
max_tex_upgrades=5 at +0x560, vrs=0 at +0x619). Manager layout:
current +0x848, pending +0xf40, restart +0x1638 (0x6F8 each), flags
+0x2488/+0x2489/+0x248b.

Candidate field types/defaults from the initializer (+ globals in
.rdata): +0x510 f32=0.2 (between dir_ss_shadow and fur), +0x5b0
u8=1 (shadow cluster, between shadow_soft and ssro), +0x4cc u32=1
(between reflection and tessellation), +0x570 f32=16.0 and +0x574
f32=1.0 (before ped_max), +0x578 u32=1, +0x4b0 u32=0 (memset; not
written by the initializer), +0x598 u16 region=0, +0x600 u32=1,
+0x62x-0x66x video-part tail. Full map:
`Temp\opencode\oghidra-game\defaults_map.json`.

Semantics by decompile resisted (readers are block-management code;
register-reuse coincidences everywhere), so candidates are tested
empirically: `LARP_FIELD_POKE` env (larp-hle `applying()`, raw
off:kind:value writes into every applied block; launch.ps1
`LARPX_FIELD_POKE` passthrough). Batch 1 pokes the five scalar
candidates to zero; bisect on any movement.

Poke batch 1 result (`play-poke1.log`): all five pokes applied (log
lines confirm), **no measurable frame effect** vs the topsconv
control sessions on the same foliage-heavy route — `6697dff1` median
87.7 ms vs 91.3/46.5 control (the gather explosion is the area, not
the pokes; it is absent on the boat route, max 3.7 ms). User report:
cutscene potato, gameplay fine — one field (likely +0x570 f32=16.0)
is texture-streaming-related; not a perf lever. Batch fields crossed
off for frame purposes. The foliage-area gathers point at
`rt_local_shadows` for the next single-variable test.

`rt_local_shadows=off` (single variable, same foliage route):
**inert for the gathers** — `6697dff1` median 37.2 ms, 34/49 windows
>=5 ms (control sessions 46-91 ms median), gfxQ median 83.3. The
raymarched local-light gathers are not gated by that key. Restored.
Next test: foliage culling pushed further (`grass_lod` 0.5->0.25,
`small_cull_threshold` 2->4; both currently mid-scale values).

Foliage cull push (`grass_lod` 0.25 + `small_cull_threshold` 4, same
foliage route): user reports foliage much smoother but moving
strangely (grass LOD artifacts at 0.25). Numbers inconclusive vs the
poke1 control on the same area: gfxQ median 66.2 vs 78.9, `6697dff1`
weighted 19.4 vs 24.4 ms/fr, but between-lists gaps rose (3.7 -> 6.0)
and route variance dominates (44-48 windows). Not banked; restored.
The foliage-area gathers (`6697dff1` median 37-91 ms across sessions
there, vs <=3.7 ms on the boat route) remain the dense-route wall;
`rt_local_shadows=off` did not gate them.

`+0x4b0:u32:1` poke (foliage route): gathers in 16/29 present-windows
(55%) vs ~85% in control sessions, gfxQ median 55.3 (lowest of the
foliage sessions), but p90/max unchanged (118-152 ms bursts remain)
and route variance (83 windows) prevents a clean attribution. User:
same look, shaky leaf animation. Not banked. Candidate-field empirical
testing is at diminishing returns; the remaining certain lever for
the boat-route milestone is the already-proven FSR Quality fallback
(46.6 -> 33.5 ms CSV median, run 19), pending a user decision to
revisit it with precise card-times measurement.

### Pixel-tail audit blocked on tooling (2026-12-10)

RGA 2.15 graphics stats for translator pixel programs remain blocked:
auto-generated root signatures die on the
`CBV_SRV_UAV_HEAP_DIRECTLY_INDEXED` flag token; `--rs-bin` +
`--gpso` template fails PSO creation (RS/layout mismatch); single-stage
`--ps-blob` forces a VS autogen that fails. The D3D12-direct probe
(`dx12_pso_probe_ps`) compiles pairs through the real driver but
exposes no register stats, and `GetCachedBlob` yields only a 954 B
reference. Driver code objects live in AMD DxcCache `.parc` containers
(`%LOCALAPPDATA%\AMD\DxcCache`, 4.3 GB + 1.6 GB files) in AMD's own
chunked format — extracting ELFs needs a PARC parser (the 12-09 probe
found no validated ELF headers by scanning). Until then, pixel-program
VGPR/scratch screening is unavailable; DXIL-size ranking (top PS:
165 KB `11f05e25`, 85 KB `a9a0b814`, 81 KB `659fe9ca`, 78 KB
`59b1ba49`) is the only offline signal.

### Pixel-program screen via AMD_SC_OPTIONS dumps (2026-12-10)

The retail amdxc64 honors `--dump-prefix --dump-all=1`
(`AMD_SC_OPTIONS` env, format notes in PrimeBuild-pc's
rdna2-dx12-shader-research): per-shader ISA + `NumVgprs`/spills
without touching signed files. Harness: `dx12_pso_probe_ps` with
per-PS tailored dummy VS (exact input-signature masks/registers from
`dxc -dumpbin`), real pairs where available. Results dump txts in
`Temp\opencode\rgp\pixstats\`:

| program | ms/fr | VGPR | SGPR | spills | inst |
|---|---|---|---|---|---|
| a9a0b814cd938ec0 (PS) | 0.371 | **227** | 99 | **30 scalar** | 9690 |
| 48e74d16cbfa45e3 (PS) | 0.296 | **170** | 102 | **18** | 8187 |
| 659fe9cae59dbd88 (PS) | 0.660 | 112 | 69 | 0 | 9589 |
| 59b1ba494f18c894 (PS) | 0.678 | 103 | 60 | 0 | 6499 |
| 64ea0f3428db6a24 / 6539386a (PS) | 0.5/0.31 | 53 | 78 | 0 | 3336 |
| 456f02b52910aabc (PS) | 2.033 | 18 | ~40 | 0 | 837 |
| f3c75a8647f760c7 (VS) | 0.274 | 105 | 100 | 0 | 21819 |

Two spill outliers exist but total only ~0.67 ms/fr; the ~25 ms pixel
tail is hundreds of healthy programs. No broad structural fix:
translator wave forms are identical, SCOptions are unreachable
(PrimeBuild's negative control), and the sink/remat probes would
only address the two outliers' spill fraction. Mesh-paired PS
(`11f05e25` et al.) remain unscreened (probe is VS+PS only); several
real pairs fail probe RS superset matching (E_INVALIDARG).

Sink-probe experiment on the two spill outliers (patch re-applied,
then reverted): `sink_and_remat` modes 1-3 make both **worse** —
`a9a0b814` 227 VGPR/30 spills -> 234/34 (all modes identical stats),
`48e74d16` 170/18 -> 193/36. Rematerialized values pressure amdxc's
allocator more than the live ranges they replaced. Closed; DXILs in
`Temp\opencode\rgp\wavedump\sink*\`.

### Native f16 RNE (cherry-picked from larpcity/larp PR 2575): measured

Cherry-picked `4d598eeb` as `8a9b5e1` (off by default, `LARP_NATIVE_F16_RNE=1`;
part of the cache key, so a full retranslate when flipped). Offline deltas:
`59b1ba49` PS 6,499 -> 2,866 inst (-56%), VGPR 103 -> 64; `659fe9ca`
PS 9,589 -> 4,243 inst (-56%), VGPR 112 -> 80; `f8425d3c` CS ISA
364,120 -> 154,428 B (-58%), VGPR 105 -> 80. Live run
(`play-nativef16-rtcounts.log`, 1,352 windows / 165,780 frames):
**boat gfxQ 45.5 ms vs 45.0 baseline (neutral overall)**, but
`f8425d3c` median **1.20 -> 0.57 ms** - the one program whose ISA halved
did get faster. The session was a long, dense, foliage-heavy route
(gfxQ median 86.9), so other per-program medians are scene-confounded
and not comparable to the baseline. No visual complaints reported.
Exactness argument: after the pre-round to the half grid the fptrunc is
exact, so it does not depend on the driver's fptrunc rounding mode; the
f32 adder is RNE everywhere. Kept in the fork as an off-by-default
switch; banked binary restored.

Native f16 RNE, scene-matched run 2 (`play-nativef16b.log`, gfxQ median
49.8 vs 49.5 baseline): `f8425d3c` 1.20 -> 0.55 ms (-54%), `6d7fe774`
0.90 -> 0.66 (-27%), `36f04a4e` 0.54 -> 0.46 (-15%), `39f0e9` and
`3592426e` neutral, `191ecaed` 0.48 -> 0.58 (sparse windows). About
1 ms of per-program gains, frame total unchanged (the usual absorption
by the tail). Verdict: keep the switch (off by default), not a
frame-level win.
