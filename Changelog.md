# Changelog (driver)

Condensed driver-side changelog of `next` after RC1 (v2026.10.11-rc1). The full stack log is on the [OpenIMP wiki Changelog](https://github.com/Lu-Fi/openimp/wiki/Changelog). Everything here is in `next`, **not released**; build, module-build and host tests only, no soak yet. "Device-tested" means run on a camera on its topic branch.

## agg-38 (2026-10-12)

- **AWB statistics only from a current frame:** T23/T31 `GetAwbZone` (vendor 675-byte block, stock scaling: truncated zone means) and T41 `GetAwbStatistics` (three 15x15 planes, 2700 bytes) answer `-EAGAIN` unless the data comes from a statistics frame of the running stream within the last second. Device-tested on a T31, a T23 and a T41.
- **`fcrop_upscale_pct` capped at 100 (T23, T31):** a T31 with main 1920x1080 plus sub 640x360 ran clean through 10..100 % (windows down to 960x540); 150 % (2.5x) hard-hung the SoC until the hardware watchdog reset it. The default stays 0.
- **T31 sharpness:** the demosaic strength mapping is re-applied on a bank refresh like the stock driver (host test and module build only).
- **T41 reload fixes:** VIN index bounded in the CSI init (heap overwrite on reload), module pinned while frame-channel files are open, IRQs freed with their dev_id, `WaitFrameDone` woken from the frame-done event. 50 load/unload cycles clean on a T41. Known: `WaitFrameDone` still reports a constant frame counter.
- **T41 tuning controls** (stock 1.2.6 semantics, size-checked user copies): AWB converge step, AWB CT trend offset, TMO curve, EV/AT list, AE converge step (stored), statistics configuration (AWB grid change while streaming gives `-EBUSY`), `WaitFrameDone`. Seven of them device-tested on a T41; the TMO curve had no visible effect in that configuration (TMO map not running).
- **Vendor-compatible `/proc/jz/sensor`** file layout, all SoCs (host test only).
- **Build fix:** the T23 crop cap used `READ_ONCE`, which the 3.10 kernel does not have; it reads through `TX_ISP_READ_ONCE`.

## agg-37 (2026-10-11)

- **Smaller modules:** T31 exports only the symbols other modules import (about -46 KB); T10/T20 per-function sections and `--gc-sections` (about -20 KB each).
- **T23 `SwitchBin` reworked:** new banks built in a private validated buffer pair and published by pointer; a failing select leaves everything untouched.
- **T23/T31 `msca_flip_state`** (read-only): bit mask of who flips each axis.
- **T10/T20:** anti-fog preset that cannot hang (the stock preset pair raced the frame path), lens-shading scale control (`SetMeshShadingScale`); scaler capability no longer shrinks after `SET_SCALER`.
- **T40 and T23 kernel log quiet** in normal operation (about 180 T40 lines became info notes; `t40_runtime_trace=1` / `t23_runtime_trace=1` bring them back).
- **T41 stability (host build only at the time):** `/dev/isp-m0` handles counted (closing a second handle freed the tuning attributes under the running application; verified on a T41 in the agg-38 session), real DMA buffer for IVDC, IVDC and mode events delivered, out-of-object accesses of the recovered core removed, unrecovered WDR fusion body refused unless `t41_wdr_fusion_unsafe=1`, 55 progress lines quieted (`t41_runtime_trace=1`), `/proc/jz/isp` watcher (report only). `t41_msca_enable_at_frame` diagnostic (default 0).

## agg-36 (2026-10-11)

- T41 `SwitchBin`, `AutoZoom`, mask block and scaler level controls (host tests and module build only). T41 `SwitchBin` swaps in a fully validated bin without tearing and no longer holds the tuning mutex while waiting for the ISP thread.

## In progress, not in `next`

- The open T40 kernel driver on the T40XP board with the sc830ai sensor delivers real frames. It is not released and not part of any aggregate.
