# WhoNeedsFPS

WhoNeedsFPS is a tuned fork of **[ImmediatelyFast](https://github.com/RaphiMC/ImmediatelyFast)
by RK_01 / RaphiMC** for Minecraft **26.2** (Fabric + NeoForge, Java 25). It keeps every
ImmediatelyFast optimization, turns on the one safe optimization that ships off by default,
and raises atlas sizes so text/map/sign rendering switches textures less often.

> **Credit / license:** All original code is by RK_01/RaphiMC and contributors, licensed
> **LGPL-3.0-or-later** (see `LICENSE`, kept unchanged). WhoNeedsFPS changes are limited to
> display name, tuned config defaults, atlas-size safety clamps, and removal of upstream
> publishing targets. Logo by [sydist](https://github.com/sydist) (from upstream).
> If you want the original, get ImmediatelyFast from RaphiMC — this fork exists for the
> Vision Client mod bundle. **Do not install WhoNeedsFPS and ImmediatelyFast together**
> (same mod id `immediatelyfast`, kept on purpose for bundle compatibility).

## What it optimizes

ImmediatelyFast optimizes immediate-mode rendering by batching draw calls and uploading
data to the GPU more efficiently. Optimized areas: entities, block entities, particles,
text rendering, GUI/HUD, and other mods' immediate-mode rendering — plus targeted
rewrites for map rendering, HUD rendering, and text rendering. In this 26.2 codebase
that is implemented as config-gated mixins (`ImmediatelyFastMixinPlugin`):

- `enhanced_batching` — forces render-type groups reorderable so draws batch together
  (with an Iris-compat fix; banner patterns excluded under Iris).
- `skip_text_translucency_sorting` — text render types skip sort-on-upload.
- `fast_text_lookup` — caches vertex-consumer lookups while rendering glyphs/nametags.
- `font_atlas_resizing` — font atlas bigger than vanilla 256×256 → fewer texture switches.
- `map_atlas_generation` — all map textures packed into atlas textures.
- `avoid_redundant_framebuffer_switching` — skips redundant framebuffer unbinds
  (auto-disabled on Intel UHD/Xe + OpenGL, where it glitches).
- `fix_slow_buffer_upload_on_apple_gpu` — only activates on Apple GPU + OpenGL without
  DSA/buffer-storage extensions.
- `batch_animated_item_updates` — animated GUI items share one atlas, cleared once per frame.
- `fast_gui_layer_lookup` — quadtree spatial lookup for GUI layer intersection tests.
- `experimental_sign_text_buffering` — sign text rendered once into an atlas and reused
  (cache expires after 5 s idle, clears on reload/level change, auto-disabled with Iris,
  falls back to normal rendering if the atlas fills).
- Resource-pack conflict handling — scans packs for incompatible core-shader changes and
  disables conflicting optimizations automatically.

## WhoNeedsFPS tuned defaults (vs stock ImmediatelyFast)

| Setting (`config/immediatelyfast.json`) | Stock | WhoNeedsFPS |
|---|---|---|
| `experimental_sign_text_buffering` | `false` | **`true`** |
| `font_atlas_size` | `1024` | **`2048`** |
| `map_atlas_size` | `2048` | **`4096`** |
| `whoneedsfps_sign_cache_seconds` | hardcoded `5` | **`30`** |
| `whoneedsfps_animated_item_headroom_percent` | hardcoded `50` | **`100`** |
| `whoneedsfps_gui_quadtree_leaf_capacity` | hardcoded `12` | **`12`** (now tunable) |
| all other regular optimizations | `true` | `true` (unchanged) |
| `experimental_disable_resource_pack_conflict_handling` | `false` | `false` (kept — forcing it breaks shader packs) |
| debug-only toggles | `false` | `false` (kept — they disable safety checks) |

Atlas sizes are clamped in code (font 256–4096, map 512–4096, sign 1024–4096) so a typo
cannot allocate a giant texture. Bigger atlases cost VRAM (4096×4096 RGBA8 = 64 MiB per
atlas texture) — on a very low-VRAM GPU, set `map_atlas_size` back to `2048` and
`font_atlas_size` back to `1024`.

**Existing installs:** defaults only apply to a fresh config. If
`config/immediatelyfast.json` already exists, edit the three values above (or delete the
file and restart to regenerate it with WhoNeedsFPS defaults).

## Compatibility

Designed to interfere with other mods as little as possible. Known incompatibilities
(from upstream): OptiFabric / OptiFine, and most closed-source clients (Lunar, LabyMod).
Sign text buffering may glitch with high-resolution/custom fonts — set
`experimental_sign_text_buffering` to `false` if sign text looks wrong. It is
automatically disabled when Iris is present.

## Building

JDK 25, Gradle wrapper included:

```bash
./gradlew build
# fabric/build/libs/WhoNeedsFPS-Fabric-*.jar
# neoforge/build/libs/WhoNeedsFPS-NeoForge-*.jar
```

CI: `.github/workflows/build.yml` (JDK 25, uploads both jars as artifacts).
Publishing to CurseForge/Modrinth/GitHub releases is disabled in this fork
(upstream project IDs were removed so it can never publish over ImmediatelyFast).

## Developer API

See [docs/API_DOCS.md](docs/API_DOCS.md) (upstream API, unchanged — main class
`net.raphimc.immediatelyfast.ImmediatelyFast`, mod id `immediatelyfast`).
