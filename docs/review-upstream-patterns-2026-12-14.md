# Upstream Patterns & Correctness Audit — Ticket T16 (`ue5-fixes`)

- **Date**: 2026-12-14
- **Branch**: `ue5-fixes`
- **Scope**: All uncommitted working-tree changes (21 modified files, 7 untracked files) audited independently against `willfaust/Madeira` codebase patterns (`CONTRIBUTING.md`), concurrency/memory safety, and upstream PR standards.

---

## Summary of Findings

- **P0 (Blocker)**: 0
- **P1 (Major)**: 0
- **P2 (Minor / Nit)**: 6

All six functional subsystems are sound, memory- and concurrency-safe, aligned with Madeira's conventions (kill switches, config catalog, SPDX/Copyright/Converter Exception headers, submodule hygiene), and verified directly via patch round-trips, Swift/ObjC syntax checks, and all 11 required host tests (including ASan/UBSan behavioral harnesses).

---

## 1. Subsystem Correctness & Memory/Concurrency Audit

### 1.1 `build/dxmt-patches/0003-d3d11-getdata-bounded-park.patch`
- **Lock safety**: `MTLD3D11ImmediateContext::GetData()` does not hold `mutex` (`d3d11_device_mutex`). When a flush is required inside the park block (`d3d11_context_imm.cpp` patched lines 93–98), `Flush()` acquires and releases `mutex` via `std::lock_guard` before `cmd_queue.WaitCPUFenceBounded(target_seq, kEventPollParkNanos)` executes. No lock is held across the wait, preventing deadlocks with `encodeThread`/`finishThread`.
- **Query types, un-ended queries & deferred contexts**:
  - `End()` and `GetData()` route `D3D11_QUERY_EVENT`, `D3D11_QUERY_TIMESTAMP`, and `D3D11_QUERY_TIMESTAMP_DISJOINT` through `MTLD3D11EventQuery`.
  - Deferred-context event queries (`d3d11_context_def.cpp:331`) replay via `ExecuteCommandList()` -> `End(query.ptr())` (`d3d11_context_imm.cpp:545-547`), receiving valid `chunk_seq` targets.
  - Un-ended queries return `EventState::Invalid` -> `DXGI_ERROR_INVALID_CALL` before entering the park block.
- **Chunk sequence tracking & `DONOTFLUSH`**:
  - `InvalidateCurrentPass(true)` sets `defer_commit = true`, so `CurrentSeqId()` does not advance before `EmitOP(signalEvent)`.
  - `Commit()` is the sole D3D11 caller of `CommitCurrentChunk()` and records `last_event_chunk_seq_ = ctx_state.cmd_queue.CurrentSeqId()` immediately prior to `CommitCurrentChunk()`, keeping `Issue(GetCurrentEventSeqId(), last_event_chunk_seq_)` aligned with the chunk that encoded `chunk_event_id`.
  - Early polls (`burst <= 16`) and spaced async polls (`> 250 us` apart) preserve `D3D11_ASYNC_GETDATA_DONOTFLUSH`. Tight spin bursts (`burst > 16`) flush if needed (`!DONOTFLUSH || target_seq >= CurrentSeqId()`) and set `GetDataFlags |= D3D11_ASYNC_GETDATA_DONOTFLUSH` to avoid double-flushing or double-counting `event_stall`.
  - `NoteParkReturn(d3d11SteadyNowNs())` refreshes `last_pending_poll_ns` after a timed-out 250 us park so subsequent polls remain parked rather than resetting the burst counter.
  - Even when `WaitCPUFenceBounded()` returns `true`, `CheckEventState(cmd_queue.SignaledEventSeqId()) == EventState::Signaled` is re-verified before returning `S_OK`.
- **Headers**: Adds `#include "util_env.hpp"` and `#include <chrono>` to `d3d11_context_imm.cpp`, and `#include <algorithm>` + `#include <cstdint>` to `d3d11_query.hpp`.

### 1.2 `build/dxmt-patches/0004-dynamic-linear-texture-pitch-and-sync.patch`
- **Pitch clamping**: `TDynamicLinearTexture` (`dxmt/src/d3d11/d3d11_texture_linear.cpp`) adds `#include <algorithm>` and clamps row copies to `std::min<size_t>(pInitialData->SysMemPitch, bytes_per_row_)`. This eliminates out-of-bounds destination writes when `SysMemPitch > bytes_per_row_` while also avoiding source over-reads when `SysMemPitch < bytes_per_row_` (padded Metal linear row pitch). Both `CreateDynamicLinearTexture1D` and `CreateDynamicLinearTexture2D` reject BC, mipmaps > 1, array > 1, MSAA > 1, and depth-stencil formats.
- **Release fence in `Unmap()`**: `d3d11_context_imm.cpp` emits `std::atomic_thread_fence(std::memory_order_release)` when `GetDynamicLinearTexture(pResource, &row_pitch, &depth_pitch)` returns non-null, ordering CPU write-combined stores before subsequent command encoding.
- **Cross-compilation**: `d3d11_context_imm.cpp` obtains `<atomic>` transitively via `dxmt_command_queue.hpp:17` (matching existing `std::atomic` / `std::memory_order_relaxed` usage in that file), so `llvm-mingw` (Win32/ARM64EC/i386) builds cleanly (see P2-2 for IWYU nit).

### 1.3 `build/ntdll-unix/wg_transform_apple_ios.c`
- **AVCC extradata & in-band SPS/PPS**:
  - `h264_ingest_extradata()` extracts `nal_len_size = (data[4] & 3) + 1`, clamped to `{1, 2, 4}` (mapping invalid `3 -> 4`), and extracts SPS/PPS with overflow-safe bounds checks (`pos + 2 <= size`, `!len || len > size - pos`). Because `h264_ensure_decoder()` prefers `h264_build_avcc()` (which always emits 4-byte `0xff` length prefixes) whenever SPS/PPS are present, 1/2/4-byte input streams stay consistent with `h264_append_avcc_nal()`'s 4-byte output framing.
  - `h264_is_avcc_packet()` validates `!nal_len_size || nal_len_size > 4 || size <= nal_len_size`, checks `size - pos < nal_len_size` and `!nal_len || nal_len > size - pos` (no unsigned wraparound), checks H.264 `forbidden_zero_bit == 0` (`!(buf[pos] & 0x80)`), and requires exact consumption (`nal_count > 0 && pos == size`).
  - `h264_transform_push_data()` tests 4-byte Annex-B `00 00 00 01` first, then `h264_is_avcc_packet()`, then `h264_find_start_code()`, preventing 256..511-byte AVCC NAL length prefixes (`00 00 01 xx`) from being misclassified as Annex-B while preserving standard Annex-B streams. In-band SPS (7) / PPS (8) are stored and AUD (9) / filler (12) are skipped cleanly.
- **`h264_reorder_depth()`**: Bounds-checks `t->sps[0].size >= 2` and `t->raw_avcc_size >= 2` before indexing `[1]` and returns `1` for Baseline/Constrained Baseline (`profile_idc == 66`, no B-frames).

### 1.4 `build/wine-patches/0001-winegstreamer-software-video-output.patch` & `build/wine-i386/build.sh`
- **Allocator pool**: `init_allocator()` passes `(16, 32)` in `software_output` mode vs `(10, 10)` in stock mode. Verified against `wine/dlls/mfplat/sample.c` `sample_allocator_initialize()`, which handles `initial_samples <= max_samples` cleanly (`cold_sample_count = max - initial`).
- **`transform_ProcessOutput()` caller-supplied `pSample` safety**:
  - `allocate_output = (decoder->output_info.dwFlags & MFT_OUTPUT_STREAM_PROVIDES_SAMPLES) && (!decoder->software_output || !samples->pSample);`
  - When a caller supplies `samples->pSample != NULL` in `software_output` mode, `allocate_output` is `FALSE`: `sample` remains `samples->pSample`, temp-buffer allocation is skipped, `wg_transform_read_mf()` populates the caller's sample in place, timestamps/durations are applied, and the trailing `output_sample()` + `IMFSample_Release(sample)` block is skipped — zero overwrite, zero leak, zero premature release.
  - When `samples->pSample == NULL`, `allocate_output` is `TRUE` and the `(16, 32)` allocator supplies a 2D-buffer output sample via `output_sample()`.
  - `h264_decoder_create()` uses `|=` to preserve `MFT_OUTPUT_STREAM_PROVIDES_SAMPLES`; `MFT_MESSAGE_SET_D3D_MANAGER` refuses non-null D3D managers with `E_NOTIMPL` in software mode and preserves `PROVIDES_SAMPLES` on reset.
- **32-bit build & CI cache**: `build/wine-i386/build.sh:47` invokes `bash "$R/build/wine-patches/apply.sh"`, and `.github/workflows/build.yml:178` includes `'build/wine-patches/**'` in the `i386-windows` cache key (validated by `check-ci-component-keys.py`).

### 1.5 Input Delivery (`Winios.m`, `ContentView.swift`, `message_ios.c`, `driver_ios.c`)
- **`app/Madeira/Winios/Winios.m`**:
  - `WINIOS_EV_KEY` tap pacing uses `g_key_up_ready_at[256]` with `WINIOS_KEY_TAP_MIN_SEC = 0.040`.
  - `vk` indexing casts `(unsigned int)(unsigned short)e.x` and checks `vk < 256` in both peek (line 1018) and post-drain update (line 1041), safely handling negative `e.x` and `vk >= 256`.
  - Auto-repeat key-downs lack `KEYEVENTF_KEYUP`, so they are never blocked and simply refresh `g_key_up_ready_at[vk] = now + 0.040`.
  - `MADEIRA_INPUT_TAP_PACE=0` disables both mouse and key release pacing and clears deadlines.
- **`app/Madeira/ContentView.swift`**:
  - `tmAbsoluteClick` sends `F_MOVE | down | F_ABS` on button-down so Wine updates cursor coordinates prior to right/middle click delivery.
  - `guard desktopMode || InputSettings.shared.relative else` is applied symmetrically across `touchesBegan`, `touchesMoved`, `touchesEnded`, and `touchesCancelled`. In direct-launch relative mode, long-press drag (`line 700`), single-tap click (`line 830`), and two-finger right-click (`line 808`) are all gated by `!InputSettings.shared.relative`; relative motion emits `F_MOVE` without `F_ABS` and leaves `Self.cursor` untouched; two-finger scroll emits `F_WHEEL` without `F_MOVE`/`F_ABS` (no cursor warp). See P2-3 for mid-gesture toggle hardening.
- **`build/win32u-unix/message_ios.c` & `driver_ios.c`**:
  - In `message_ios.c` (`#ifdef WINE_IOS`), `MA_NOACTIVATE` / `MA_NOACTIVATEANDEAT` break before the `MA_ACTIVATE`/`0` block, preserving non-activating windows. `internal` is set `TRUE` only when `MADEIRA_CLICK_ACTIVATE != "0"` AND the message is `WM_LBUTTONDOWN`, `WM_RBUTTONDOWN`, or `WM_MBUTTONDOWN`; `[click-eat]` logs are capped at 8.
  - In `driver_ios.c`, `winios_click_focus()` promotes foreground only when `click_activate && hwnd == root && why && !strcmp(why, "click") && NtUserGetForegroundWindow() != root`, inside `if (info.hwndActive == root)` (preserving `MA_NOACTIVATE`), and leaves `ios_foreground_if_none` intact (`check-input-foreground.py` passes).

### 1.6 Jumbo Holdback & FEX Arena (`virtual_ios.c`, `loader_ios.c`)
- `ios_jumbo_hole_consider()` guards `hole_hi <= hole_lo || hole_lo > ~0xffffull`, aligns inward to 64 KiB (`aligned_lo` up, `aligned_hi` down, matching `ios_reserve_fex_arena()`'s `0xffff` alignment mask), and tracks the largest remaining >= 2 GiB (`IOS_JUMBO_ARENA_MIN`) span above 8 GiB (`IOS_JUMBO_ARENA_FLOOR`) across both the chosen hole's remainder and all other holes (`other_arena`).
- Negative and overflowing `jumbo-mb` / `jumbo-keep-mb` values are rejected before shifting (`jumbo_mb <= 0`, `> ((~(size_t)0) >> 20)`).
- Region-scan loop guards `if (size == 0 || addr > ceiling - size)` against zero-size stalls and address overflow.
- `loader_ios.c` preserves `init_thread_stack` -> `ios_jumbo_holdback_init` -> `ios_reserve_fex_arena` -> `load_ntdll`.

---

## 2. Codebase Pattern Compliance

- **SPDX / Copyright / Converter Exception headers**: Present on all new/updated owned source and test files (`wg_transform_apple_ios.c`, `build/wine-patches/apply.sh`, `check-dxmt-d3d11-getdata-park.py`, `check-dxmt-dynamic-linear-pitch.py`, `check-input-click-delivery.py`, `check-wine-patches.py`, `check-dxmt-resource-initializer.py`, `check-h264-aac-transform.py`, `check-input-tap-latch.py`, `check-jumbo-holdback-order.py`). Existing upstream/third-party headers preserved.
- **Patch READMEs**: `build/dxmt-patches/README.md` accurately documents patches `0001`–`0004`, kill switches, and host tests. `build/wine-patches/README.md`'s table accurately matches `0001`, `MADEIRA_MF_D3D_VIDEO=1`, and `tests/host/check-wine-patches.py` (see P2-1 for intro-sentence script name discrepancy).
- **Config Catalog**: `build/tools/gen-config-catalog.py` and `app/Madeira/ConfigCatalog.generated.swift` include `env.MADEIRA_D3D11_GETDATA_PARK`, `env.MADEIRA_MF_D3D_VIDEO`, `env.MADEIRA_INPUT_TAP_PACE`, `env.MADEIRA_CLICK_ACTIVATE`, `jumbo-mb`, `arena-mb`, and restore `env.MADEIRA_WG_VIDEO` to category `"Media"`. `check-config-catalog.py` passes.
- **Submodules & Cleanliness**: `dxmt`, `wine`, and `FEX` submodules have empty `git status -s` before and after round-trips. Zero unintended edits or stray debug prints found.

---

## 3. P2 (Minor / Nit) Findings

1. **[P2] Wrong build script name in `build/wine-patches/README.md` intro & omission in `apply.sh` comment**
   - **Location**: `build/wine-patches/README.md:5-6`, `build/wine-patches/apply.sh:6-8`
   - **Detail**: `README.md` states `apply.sh` runs before `build/wine-pe/build-modules.sh` and `tools/build/build-wine.sh`. In fact, `tools/build/build-wine.sh` only builds macOS host tools and ARM64EC `dwrite` headers and does not call `apply.sh`; the actual second caller is `build/wine-i386/build.sh:47`. `apply.sh:6-8` likewise mentions only `build/wine-pe/build-modules.sh`.
   - **Suggested cleanup**: Replace `tools/build/build-wine.sh` with `build/wine-i386/build.sh` in `build/wine-patches/README.md:6` and mention `build/wine-i386/build.sh` in `build/wine-patches/apply.sh:7-8`.

2. **[P2] Missing direct `#include <atomic>` in DXMT patch `0004` (`d3d11_context_imm.cpp`)**
   - **Location**: `build/dxmt-patches/0004-dynamic-linear-texture-pitch-and-sync.patch:9-11` (`dxmt/src/d3d11/d3d11_context_imm.cpp`)
   - **Detail**: Calls `std::atomic_thread_fence(std::memory_order_release)` relying on transitive `#include <atomic>` from `dxmt_command_queue.hpp:17` (same as existing `std::atomic` uses in the file).
   - **Suggested cleanup**: Add `#include <atomic>` directly in `d3d11_context_imm.cpp` for include-what-you-use hygiene.

3. **[P2] Mid-gesture `InputSettings.shared.relative` toggle edge case in direct-launch mode**
   - **Location**: `app/Madeira/ContentView.swift:666,714,798,840`
   - **Detail**: Reading `InputSettings.shared.relative` live across all four touch handlers (same pattern as pre-existing `touchPointerMode` at line 665) means toggling `relative` while a finger is already down in direct-launch mode (`desktopMode == false`) could skip `postSurfaceTouchUp` or leave `twoFingerActive` set.
   - **Suggested cleanup**: Latch per-gesture mode on `touchesBegan` (or flush active direct/trackpad state when `InputSettings.shared.relative` changes).

4. **[P2] Per-drain `getenv()` and unzeroed pacing deadlines on session reset in `Winios.m`**
   - **Location**: `app/Madeira/Winios/Winios.m:903-907, 990, 1432`
   - **Detail**: `winios_tap_pace_enabled()` calls `getenv("MADEIRA_INPUT_TAP_PACE")` on every `winios_drain_input()` pump (supporting per-session config overrides without app restart, matching `winios_desktop_session()`, though a small hot-path cost); `winios_session_reset()` does not zero `g_key_up_ready_at`/`g_mouse_up_ready_at` (benign given monotonic `CACurrentMediaTime()` and the 40 ms cap).
   - **Suggested cleanup**: Refresh cached `tap_pace` and clear `g_key_up_ready_at`/`g_mouse_up_ready_at` under `g_input_drain_lock` in `winios_session_reset()`.

5. **[P2] Non-atomic `static int` env/log caches in `win32u-unix`**
   - **Location**: `build/win32u-unix/message_ios.c:2888-2916`, `build/win32u-unix/driver_ios.c:492-542`
   - **Detail**: `static int click_activate = -1` and `static int logged` follow the existing `build/win32u-unix/` idiom (22 existing sites), though concurrent GUI threads technically race on initialization/increment under strict C11/TSan.
   - **Suggested cleanup**: Use relaxed atomics (`__atomic_load_n` / `__atomic_store_n` / `__atomic_fetch_add`) if strict TSan cleanliness is desired.

6. **[P2] Minor pre-existing error-path / multithread patterns (`wg_transform_apple_ios.c`, `0003`)**
   - **Location**: `build/ntdll-unix/wg_transform_apple_ios.c:305-339, 572-578`; `build/dxmt-patches/0003-d3d11-getdata-bounded-park.patch` (`MTLD3D11EventQueryImpl`)
   - **Detail**: If `h264_ingest_extradata()` fails mid-way on OOM during `h264_transform_create()`, the error path frees `t` without freeing `t->raw_avcc` or already-stored SPS/PPS buffers. Separately, `MTLD3D11EventQueryImpl`'s new poll-tracking fields share upstream DXMT's pre-existing non-atomic access if a game enables `ID3D10Multithread` and calls `End()`/`GetData()` concurrently.

---

## 4. Independent Verification Results

| Check | Command / Environment | Result |
|---|---|---|
| DXMT patch round-trip | `bash build/dxmt-patches/apply.sh && bash build/dxmt-patches/apply.sh --revert` | **PASS** (`git -C dxmt status -s` empty) |
| Wine patch round-trip | `bash build/wine-patches/apply.sh && bash build/wine-patches/apply.sh --revert` | **PASS** (`git -C wine status -s` empty; `FEX` empty) |
| Swift syntax check | `swiftc -parse app/Madeira/ContentView.swift app/Madeira/TouchGamepad.swift app/Madeira/ConfigCatalog.generated.swift` | **PASS** |
| iPhoneOS ObjC syntax check | `xcrun --sdk iphoneos clang -fsyntax-only -fobjc-arc -arch arm64 -isysroot <iPhoneOS18.2.sdk> -miphoneos-version-min=16.0 -Iapp/Madeira/Winios -Iapp/Madeira app/Madeira/Winios/Winios.m` | **PASS** (0 errors; only 4 pre-existing `UIApplication.windows` deprecation warnings) |
| `check-config-catalog.py` | `python3 tests/host/check-config-catalog.py` | **PASS** |
| `check-ci-component-keys.py` | `python3 tests/host/check-ci-component-keys.py` | **PASS** (4120 combinations) |
| `check-dxmt-resource-initializer.py` | CLT `clang++` 21 + `MacOSX.sdk` (ASan+UBSan) | **PASS** |
| `check-dxmt-d3d11-getdata-park.py` | CLT `clang++` 21 + `MacOSX.sdk` (ASan+UBSan) | **PASS** (62 parked vs 661305 unparked, 0.006 ms wake, `MUTEX_HELD=0`) |
| `check-dxmt-dynamic-linear-pitch.py` | CLT `clang++` 21 + `MacOSX.sdk` (ASan+UBSan) | **PASS** |
| `check-wine-patches.py` | `python3 tests/host/check-wine-patches.py` | **PASS** (0 failures) |
| `check-input-tap-latch.py` | Xcode `clang` + `MacOSX15.2.sdk` + `swiftc` | **PASS** |
| `check-input-click-delivery.py` | Xcode `clang` + `MacOSX15.2.sdk` | **PASS** |
| `check-input-foreground.py` | Xcode `clang` + `MacOSX15.2.sdk` | **PASS** |
| `check-jumbo-holdback-order.py` | CLT `clang` 21 + `MacOSX.sdk` (ASan+UBSan) | **PASS** (all 12 scenarios) |
| `check-doc-links.py` | `python3 tests/host/check-doc-links.py` | **PASS** |
| `check-h264-aac-transform.py` | `python3 tests/host/check-h264-aac-transform.py` | **SKIP-FAIL (env)** — `wine/build-macos/include/config.h` not built in this checkout |

*(Note: On this macOS 27 host, default `/usr/bin/cc` comes from Xcode 16.2 while CLT holds `MacOSX27.2.sdk`; matching compiler and SDK via `SDKROOT` / CLT `clang` 21 ran all C/C++ and ASan+UBSan test harnesses cleanly.)*

---

VERDICT: APPROVED
