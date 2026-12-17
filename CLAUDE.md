# CLAUDE.md

Notes for Claude Code sessions working on this repo.

## What this is

**PoE2 Model Viewer**: an unofficial, single-file web page (`index.html`) that reads the 3D models of a locally installed **Path of Exile 2** and shows them with three.js. The owner is Maksymilian Dendura (GitHub `Noniv`); the repo is https://github.com/Noniv/PoE2ModelViewer. The goal is appreciating the game's art direction.

## Ground rules from the owner

- **One file, no build step.** All app code lives in `index.html`. Libraries come from jsDelivr via the import map, pinned to exact versions: `three@0.170.0` and `ooz-wasm@2.0.0`. Don't add a bundler or framework.
- **Opening the game: one "Choose game folder…" button.** The owner removed the editable path field, "Copy path", "Remember folder"/"Reopen", and drag-and-drop: a web page can't open a typed path, so an editable path only confuses users. Don't bring these back.
  - Under the button there is the default Steam path as **plain, read-only text** (`#pathHint`), as a reminder of where to look. It disappears once the folder has loaded.
  - The search box, type chips and count (`#searchBox`) stay **hidden until the index has loaded**, because there is nothing to search before that.
- **Default pose, no animation controls.** Every skeleton loops its default clip (`default_animation` from the `.ao`, else an idle, else the first clip) via `playDefaultClips`. The owner asked for this (Dec 2026) because some objects only look right in their clip pose (flail heads at an angle, the Heartseeker heart in the ribcage). **Never re-add an animation bar, timeline slider, play button, clip picker or move sets**: the owner found the old slider annoying.
- **Browser-neutral wording.** User-facing text says "your browser" or uses the detected `BROWSER` name, never a hard-coded "Chrome".
- **Ko-fi** (https://ko-fi.com/noniv): a quiet, outlined coral button at the right end of the top toolbar. It shows "Support on Ko-fi" when the viewport is wide and "Ko-fi" when it is narrower (a container query on `#view`). The link also appears in the About dialog, the README and `.github/FUNDING.yml`. Keep it identifiable but not pushy: no banners, pop-ups or animation.
- **GitHub source link** (`.gh`, neutral grey outline with the GitHub mark) sits just before the Ko-fi button. Both shorten as the viewport narrows (container queries on `#view`): "Source on GitHub" / "Support on Ko-fi" → "GitHub" / "Ko-fi" → GitHub icon only with slightly tighter toolbar buttons. They stay on the first toolbar row down to a ~1600 px window.
- **Never fabricate data.** If positioning or material info is missing, find it in the game files or leave the result as-is and say so. The owner explicitly does not want made-up numbers.
- **Never commit game files**, extracted assets, or screenshots of game art.
- **Don't push** unless the owner asks in that session. Committing is fine when asked. Author identity: `Maksymilian Dendura` (global git config).
- Licensing: **AGPL-3.0-only**, because the parsers are derived from openPOE2 (AGPL-3.0-only). Keep the license header at the top of `index.html`, the About & credits dialog, `README.md` and `LICENSE` consistent. Credit any new third-party code or format source in all three.

## Layout of index.html

Sections are separated by `/* ==== … ==== */` banner comments, in this order:

1. **Helpers**: `decodeText` (UTF-16LE with or without BOM, or UTF-8), the `F16` half-float table, `murmur64a` (BigInt), and the `Cur` byte reader.
2. **Mesh formats**: `parseDolm` (shared geometry block), `parseSmd`, `parseFmt`, `parseTgm`.
3. **Text formats**: `parseSm`, `parseTgt`, `parseAoText` (block/key parser), `parseMat`.
4. **`.ast`**: `parseAst`, which reads bones only (names, parents, parent-local matrices).
5. **`.dds`**: `parseDds`, which returns mip levels.
6. **Storage**: `S` (the `File` map from the folder input, or `?src=` URL mode), `readRange`, `bundleInfo`, `readBundle` (decodes only the needed 256 KB blocks, with an LRU block cache).
7. **Index**: `loadIndex` parses `_.index.bin`, builds an open-addressing hash table over the file records (`lookup(path)`), and generates only the paths the list needs (`.ao .sm .fmt .tgt`, plus `.ast` grouped by folder).
8. **Folder selection and the loader popup**: `pickFolder`, `useFileList`, `start`, the loader functions (`loaderShow`/`loaderStep`/`loaderHide`) and `BROWSER` (the browser's name from `navigator.userAgentData`, or "the browser").
9. **Model list**: virtualized tree and search (`LIST`, `rebuildList`, `renderList`, keyboard navigation).
10. **Three.js scene**: renderer, lights, the `OPT` toggles, the render loop, and `NATIVE_TO_THREE`.
11. **Textures and materials**: `ddsToTexture`, `loadTexture`, `getMaterial`, `applyMatOptions`, `patchNormalMap`.
12. **Geometry and skeletons**: `addMeshParts` (one static `Mesh` per shape, with shared attributes) and `buildSkeleton` (a `THREE.Bone` hierarchy, used for attachments and the skeleton helper).
13. **Loaders**: `loadFmt`, `loadSm`, `loadTgt`, `resolveAo` (cached, merges the `extends` chain), `loadAo` (attachments, sockets, base player rig).
14. **Load/unload**: `loadModel` (sequence token, `compileAsync`, swap), `frameModel`.
15. **Info panel, toolbar, shortcuts, startup.** `window.__viewer` exposes `loadModel`, `IDX` and `MODEL` for the test tools.

## Game data facts (verified against the install, Dec 2026)

- **Storage**: `Bundles2/_.index.bin` plus `*.bundle.bin`. A bundle has a 60-byte header, then u32 block sizes, then Oodle blocks of 256 KB each. `ooz-wasm` decodes all of them.
- **Texture streaming** (since a mid-December 2026 patch): the main index lists `foo.dds` in its path table but has no file record for it, only for `foo.dds.header` (a 28-byte header with the full size and mip count, then a small DDS with the lowest mips). The full DDS is in `_.index.high.bin` / `_.index.low.bin`, which have the same layout as the main index without the path table, and point to `HighQ/Streaming/…` / `LowQ/Streaming/…` bundles grouped per object. `locate()` checks the main index, then high, then low; `loadTexture` falls back to the small DDS in the `.header` file.
- **Path hash**: MurmurHash64A, seed `0x1337b33f`, over the lower-case path. All index paths are lower case.
- **Index**: ~65k bundles and ~4.3M files. Most entries are shader caches with no extension.
- **Coordinates**: native space is −Z up, −Y forward, **left-handed** (checked with the L/R shoulder and foot bones). The model root uses `NATIVE_TO_THREE` = (x, −z, −y), a mirror; three.js flips the winding automatically.
- **Bone matrices** in `.ast` are parent-local, and `Matrix4.fromArray` reads them correctly as column-major.
- **Normals** are signed int8/127. Older `.fmt` and `.smd` v1/v2 files store them biased by 128; `readVertices` detects which by checking vector length.
- **Normal maps** are often packed RG plus gloss/AO, so `patchNormalMap` rebuilds Z from XY.
- **`.tgt` sub-tiles** are `<root>_c{col}r{row}.tgm`, but 1×1 tiles use plain `<root>.tgm`.
- **Attachments**:
  - `attached_object = "<bone|socket|<root>> path.ao [alias X]"`.
  - The child `.ao` can override its pin point with `attach_bone_override = "chest_jntBnd"` (necklaces etc.); its rig is authored relative to that bone.
  - Sockets come from `ClientAnimationController` (`socket` / `parent` / `translation`).
  - Bone names are also matched loosely (`spine1` → `spine_1_jntBnd`).
- **Worn items** (`metadata/items/armours/…`, `metadata/characters/…`) have no skeleton of their own. They use the player base rig from `Metadata/Characters/Character.ao` → `Art/Models/CharactersFour/OneRig.ast`, including that file's sockets.
- **Animation data**:
  - v8+ `.ast` clip headers follow the lights, and the keyframe data is a nested bundle at the end of the file.
  - v6/v7 clips are inline: `[tracks][?][fps][flags][nameLen] name`, then the same per-bone track records as v8+. All 4,504 such files parse exactly to EOF.
  - Player move sets are copies of `onerig.ast` under `art/models/charactersfour/animations/<move>/` (not used: no clip selection).
  - Some objects only reach their in-game look through a clip, which is why the default clip plays: the Heartseeker armour's heart is placed in the ribcage by `dex_battle`, and flail heads hang at an angle.
- **Materials**: blending comes only from `Force*` graphs (`ForceAlphaTest*` → mask, `ForceAdditive` → additive, `ForceAlphaBlend`/`ForceNoZWriteAlphaBlend`/`ForceAlpha` → blend). Glow layers such as `GlowAdd…` must not switch a material to additive: that washed whole weapons out to white. A texture in an explicitly *emissive* graph (e.g. `MaskedAddTexEmissive`) is used as glow; that's how Prismatic Eclipse's blade glows.
- **Item drop vs held models**: an item's `ItemVisualIdentity.AOFile` is its drop model. Many flail drop models are one shared placeholder (`ArtificeOfKhatharDrop`), while the `…Held.ao` next to it has the real art. Daggers all share the placeholder `Dagger1.ao`, and several claws share `Claw1.ao`. Swords, daggers, flails, claws and axes are not obtainable yet (their unique-stash types are disabled, with 0 uniques).
- **Characters**: `metadata/characters/<attr>/<attr>four.ao` and `…fourb.ao` are the current classes. `strdexint/strdexintfourloginscene.ao` is the Scion. The plain `<attr>.ao` files are old low-poly models.

## Performance gotchas (all measured)

- **Chrome blocks `showDirectoryPicker` under `Program Files`**, so the app uses `<input webkitdirectory>`.
- **Clear the folder input right after reading it** (`$('#dirInput').value = ''` in `useFileList`). Otherwise Chrome stores every file path in the page state and re-sends ~66 MB to the browser process whenever a form control changes, freezing the whole browser.
- **Never write form controls every frame** (e.g. a slider value). Each change makes Chrome re-sync page state; the old animation timeline slider caused stalls before it was throttled.
- **Shaders**: `renderer.debug.checkShaderErrors = false`, plus `renderer.compileAsync` before a model is shown.
- **Folder selection**: Chrome itself blocks the page for ~6 s while building the ~60k-entry FileList. The loader popup only animates `transform`/`opacity`, so the compositor keeps it moving during that block (verified with a trace: 120 fps). The popup appears only after the dialog closes (focus regained or `document.hasFocus()` polling), never while the user is still choosing.

## Testing

```powershell
npm install
npm run serve                     # background: serves index.html + Bundles2 at :8765 (?src= mode)
npm run smoke                     # random models per type; exit code 1 on failures/page errors
npm run smoke -- <path> [<path>]  # specific files with screenshots in tools/out/
npm run perf                      # headful Chrome, file:// + folder input; fps and long tasks
```

- `tools/config.mjs` holds the paths; override with `POE2_DIR` and `CHROME_PATH`. The owner's machine: Steam install under `C:\Program Files (x86)`, Chrome, RTX 5070 Ti.
- Baseline (Dec 2026): smoke had 0 failures over hundreds of models. Perf was ~120 fps for every scene, with no long tasks after loading.
- Headless can't exercise the native folder dialog or Chrome's "Upload N files?" prompt. Tests set the folder with `uploadFile` on `#dirInput` (puppeteer), or use `page.waitForFileChooser()` with `chooser.accept([...])`.
- Huge Chrome traces (>512 MB) can't be passed to `JSON.parse`. Trace files have one event per line, so stream them line by line.

## Ideas not done yet

- Particle effects (`.pet`/`.epk`) and shader-graph effects are not rendered.
- Item and monster display names from `.datc64` tables (see POE2AssetBrowser's docs/FORMATS.md §9).
