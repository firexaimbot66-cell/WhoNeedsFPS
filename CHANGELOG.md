## WhoNeedsFPS 1.16.7-whoneedsfps1+26.2 (fork of ImmediatelyFast 1.16.7, Minecraft 26.2)

* Rebranded display name to WhoNeedsFPS; mod id `immediatelyfast`, packages and config keys unchanged for Vision Client bundle compatibility.
* Tuned defaults: `experimental_sign_text_buffering` on, `font_atlas_size` 1024 -> 2048, `map_atlas_size` 2048 -> 4096.
* Atlas sizes clamped in code (font 256-4096, map 512-4096, sign 1024-4096) for VRAM safety.
* Removed upstream publishing targets (RaphiMC CurseForge/Modrinth/GitHub) and funding file; LICENSE and author credit kept (LGPL-3.0-or-later).

### Upstream ImmediatelyFast changelog below

* New optimization: Optimized GUI layer intersection lookup (Improves UI rendering performance. Most noticeable in complex screens and the F3 debug graphs)
