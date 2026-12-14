# macOS 26 NVIDIA Driver NVMTL patches

Community patches for the NullMoth NVIDIA driver's Metal plugin (NVMTL) on macOS 26.
Real bugs, root-caused, with a test program for each one.

> Unofficial. Not affiliated with NullMoth Systems. These are patches against driver **3.4.1**, not a driver.
> The patch files are not uploaded yet. For now this page tracks what is fixed.

**Tested on:** RTX 5080 16 GB · macOS 26.7.3 · 3440x1440 @ 100 Hz · Roblox

## Status

### Fixed

| What you saw | What was wrong |
|---|---|
| Shiny surfaces turn into giant white blobs (Roblox, max graphics) | `generateMipmaps` only filled layer 0, so cube maps and array textures kept garbage in their mips |
| Bloom 9x too strong at quality 10, dark areas glow, everything too bright (Roblox) | Ordinary shaders were mistaken for "stencil export" shaders and drawn 9 times each; additive glow stacked |
| VRAM fills up over time, then "OutOfMemoryGraphics" | Dead textures were held for minutes because a lifetime counter drifted |
| Roblox lights render as huge coloured blobs | The translator refused 4-operand atomics, so the light-culling shader never loaded |
| Desktop freezes for 100 ms while screen recording | A finished texture was published late |
| Sleep (S3 state) | *patch not in this repo yet* |

### Known, not fixed

- Translator: `texture2d_ms` inside an argument buffer is emitted as non-multisampled, and `depth2d` fields are dropped.
- Some Roblox games load slowly. First measurements point at the network, not the driver. Still being looked at.

## Extras

- **Uncapped fps per app:** `NVMTL_NO_VSYNC_APPS=<exe>` (99 -> 200 fps on a 100 Hz display in the vsync test).
- **Roblox app profile:** game mode and faster memory settings, since Roblox's Info.plist names no games category.
- **Frame capture built into the driver:** `NVMTL_CAPTURE=1` records every pass of the next 2 frames (pipelines,
  textures, constants, draws, pixels), with a viewer that turns a capture into PNGs and one HTML page.

## License

When the patches are uploaded they will carry the same licenses as the code they change:
PolyForm Noncommercial 1.0.0 for the plugin, LGPL-3.0-or-later for the translator, MIT for NVK.

The patches, tests and tools in this repo are Copyright (c) 2026 A359XWB.
The driver itself is Copyright (c) 2026 NullMoth Systems (https://nullmothsystems.com).
