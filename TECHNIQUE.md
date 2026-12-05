# Technique: how the films are built

Every film is code: no video generation, no stock footage. This is the pipeline, with our tools in `core/` or your own stack. Pair with [`DIRECTOR.md`](DIRECTOR.md) and one `STYLE.md`; commands and flags are in [`core/README.md`](core/README.md). Read the section the current step needs.

```
timeline (single source of truth)
   ├─► picture:  web page with render(t) ──► headless Chrome, frame by frame ──► video.mp4
   ├─► voice:    TTS per line ──► speech-to-text check ──► word timings
   ├─► music:    score from the same timeline (samples + synthesis) ──► stems
   ├─► sound:    procedural foley at event times
   └─► subtitles: .srt + burned-in captions
mix (duck, compress, balance) ──► mux with ffmpeg, two-pass loudnorm −14 LUFS ──► film.mp4
```

## 1. Requirements and install

System tools (the user installs): **Node 20+**, **ffmpeg 7+** (6.x under-reports audio length through `loudnorm`, so `mux.sh` rejects the file as cut off), **Python 3.11+** or [uv](https://docs.astral.sh/uv/). Built on macOS (Apple silicon); Linux should work; Windows via Git Bash or WSL. 3D and shader-heavy styles want a GPU.

The rest installs in tiers from the library root (`$LIB` in skill mode), only when the film needs it:

| Command | Adds | Size |
|---|---|---|
| `sh plugin/skills/lemo-opuscar/scripts/setup.sh deps` | core: npm packages, headless browser, Python `.venv` (numpy, scipy, soundfile, soxr, pillow): render, synthesize, mux | ~350 MB |
| `… setup.sh deps voice` | Kokoro + model (English, offline), edge-tts (Chinese, online), faster-whisper (check) | ~0.55 GB + a Whisper model on first check (~145 MB en, ~480 MB zh) |
| `… setup.sh deps music` | numba for plucked strings (`pluck.py`); the sampler needs only core | ~140 MB |
| `sh tools/fetch.sh instruments <lib>` | a sample library: `freepats`, `karoryfer`, `salamander`, `vcsl`, `vsco2ce` or `all` | 70–400 MB each |
| `sh tools/fetch.sh hdri` | HDRIs for 3D styles | 12 MB |

Packages a `STYLE.md` lists (LiDAR reader, slide-scan decoder, CAD importer) you install yourself into a private venv or `node_modules` in the project folder, never `$LIB/.venv`.

✦ styles also need an image generator the library doesn't include and you don't install: the user's signed-in Codex CLI (`core/image/gen_image.py`) or another tool they have; prompts go to that service (core/README.md, "Image generation").

A synthesized score needs no download. A sampled one needs its instruments' libraries: `sampler.py` fetches missing ones at render time (`LEMO_FETCH=0` prints the `fetch.sh` commands instead). Put `"$LIB/.venv/bin/python" core/audio/sampler.py --need <your mix.py>` at the top of `build.sh` so they arrive before the long picture render. A pack needs ~2× its size free while unpacking. Downloads come from npm, PyPI, GitHub Releases and Hugging Face (`HF_ENDPOINT` sets a mirror).

## 2. The picture is a function of time

Each film is a folder with an `index.html` (`<demo>` below) that exposes:

```js
window.DUR = 54.2;                 // seconds
window.render = (t) => { ... };    // draw the frame at time t, deterministic
window.READY = true;               // set once fonts and images are loaded
window.EV = [{t, type, ...}];      // optional: sound / cue events for the mixer
window.TEXTS = (t) => [{id, text, x0, y0, x1, y1}];   // optional: every text visible at t, for readcheck (pass: true = not meant to be read in full)
```

**Paths:** pages use absolute URLs (`/core/lib.js`, `/node_modules/three/build/three.module.js`); scripts and `build.sh` use `$LIB`. Never `../..`.

`build.sh` for both modes (skill mode: `LIB=<path setup.sh printed>` at the top):

```sh
#!/bin/sh
set -e
HERE=$(cd "$(dirname "$0")" && pwd)
LIB=${LIB:-$(cd "$HERE/../.." && pwd)}          # clone mode: <repo>/films/<name>/
export LIB
[ -f "$LIB/core/render/video.mjs" ] || { echo "set LIB to the library folder"; exit 1; }
cd "$LIB"
node core/render/events.mjs "$HERE"
node core/render/video.mjs "$HERE" --fps 24 --out "$HERE/out/video.mp4"
"$LIB/.venv/bin/python" "$HERE/mix.py"                               # score, foley, voice → out/mix.wav
sh core/render/mux.sh "$HERE/out/video.mp4" "$HERE/out/mix.wav" "$HERE/<name>.mp4" 24
```

Rules:

- **Deterministic.** No `Date.now()`, no unseeded `Math.random()` (`core/lib.js` has `mulberry`, `hash`), no state from the previous frame. Any frame renders alone, in any order, on any worker.
- **Canvas 2D** for most 2D; **three.js** for 3D (§9); **WebGL2** shaders for post passes (film damage, CRT, ink redraw).
- **Animate on twos where the style wants it** (12 fps stepping for stop-motion, pixel, cel), but keep camera and light smooth every frame; a stepped camera reads as lag.
- **One world → screen function.** Every subject-following effect (iris, zoom, spotlight) goes through it; never hand-type screen coordinates.
- **Draw for the frame you render.** Default 1920×1080; otherwise pass `--size WxH` (e.g. `1080x1920`) to every render tool and lay out from `innerWidth` × `innerHeight`.

Capture (`core/render/`):

```sh
node core/render/still.mjs <demo> 1.5 12 --range 0:50:2   # review stills; exits on page errors
node core/render/video.mjs <demo> --fps 24 --workers 3     # all frames → <demo>/out/video.mp4
node core/render/events.mjs <demo>                         # export DUR + EV → events.json
node core/render/readcheck.mjs <demo>                      # every on-screen text stays long enough to read
```

Alternate content: `--q 'content=content_alt.json' --out …/alt.mp4` (same for `events.mjs`).

Capture is fast thanks to JPEG screenshots, one browser per worker, and **grain added in ffmpeg** (grain drawn in the page makes frames incompressible and slow).

## 3. One timeline drives everything

Keep sections, tempo, beats and hit points in one `timeline.js`, exported to JSON for score, mixer, subtitles and checks:

```js
export const SECS = [{ id: 'chase', t: 12.0, bpm: 144, beats: 12 }, ...];
export const HIT  = { pratfall: ['chase', 6], ... };   // section + beat
```

`cuecheck.py` (in `styles/<slug>/demo/tools/` of several demos) compares every visual hit with its music cue. Aim for 0 ms.

## 4. Voice

- **TTS is only the default**; a user recording or named voice wins. Otherwise:
  - **English**: [Kokoro](https://github.com/thewh1teagle/kokoro-onnx), local (an unknown `voice` makes `tts.py` print the list; `af_`/`am_` American, `bf_`/`bm_` British; cast for this film, not the demo). `core/tts/tts.py lines.json out/` → one WAV per line + durations. Its Chinese (`"lang": "cmn"`) works offline but sounds plain.
  - **Chinese**: `core/tts/tts_zh.py lines.json out/`, [edge-tts](https://github.com/rany2/edge-tts) neural voices (`zh-CN-XiaoxiaoNeural`, `zh-CN-YunxiNeural`…), same outputs, per-line rate, silence trimmed. **Needs a network connection.**
- Numbers spelled out in TTS text, digits in subtitles.
- **Check every line**: `core/tts/asr_check.py` (faster-whisper; `--lang zh` matches numbers by value, 十九 = 19, the rest by character); regenerate until it exits 0. A misheard character in a short Chinese line is normal: listen, and if right, put what the model heard in the line's `asr` field. It also writes word timestamps for lines and subtitles.
- **Before mixing**: compress the voice (TTS has a high peak-to-average ratio), then balance by RMS, voice ≈ 10 dB above music.

## 5. Music

An original score from the cue map, in the style's sound palette; no generic piano and strings.

- **Samples**: `core/audio/sampler.py` plays free libraries (VSCO 2 CE, VCSL, FreePats, Karoryfer, Salamander; licences in `core/audio/INSTRUMENTS.md`). Score as events `(time, instrument, pitch, duration, velocity, pan)`; long notes extend seamlessly, round-robins avoid machine-gunning.
- **Plucked and folk strings** (guqin, pipa, shamisen, banjo…): `core/audio/pluck.py`, Karplus–Strong with bends and vibrato.
- **Synthesis** with numpy for chiptune, drones, effects; no download.
- **Balance the low end**: measure band energy after mixing; keep 20–120 Hz ≈ −3 dB relative to the rest, no pad notes below MIDI 48, give the bass 2nd/3rd harmonics so it speaks on small speakers.

## 6. Sound effects and mix

- `core/audio/sfx.py` synthesises foley (click, whoosh, thump, ding, paper, noise beds…) with filters, envelopes and `add(buffer, sound, at, gain, pan)`. Drive it from `window.EV` so every sound sits on its frame.
- **Master**: `sh core/render/mux.sh video.mp4 mix.wav out.mp4 24 [grain]` muxes, two-pass loudnorm to −14 LUFS with true-peak limit, adds grain, prints measured loudness; non-zero exit on failure. Less grain on light backgrounds; none for pixel and vector.
- Grain baked into the picture compresses badly: re-encode with `-tune grain` and a higher CRF.

## 7. Subtitles

- `.srt` via `core/render/srt.py cues.json out.srt` (cues `[{t0, t1, text}]`); burn styled captions into the page: caption design is part of the style.
- Timing rules: DIRECTOR.md §7.

## 8. Review loop

1. Contact sheets: a frame every 1–2 s (`still.mjs --range`), tiled with `core/render/sheet.py`. At least two full passes.
2. 0.2 s frame strips for every key action (hand-overs, falls, hits).
3. Final file: `ffmpeg -af ebur128` (loudness), `blackdetect` (blank frames), whisper on the final mix if voiced.
4. Watch once at full speed with sound.

## 9. 3D notes

- three.js r170, headless WebGL2 on the GPU; physical DoF and GTAO from `core/three/post.js`, rendered at 2× and downsampled.
- Soft area lights plus a low-intensity Poly Haven HDRI read more "real" than bright ambient.
- `post.js` assumes a perspective camera; for orthographic swap `perspectiveDepthToViewZ` for `orthographicDepthToViewZ` in its depth pass, or DoF silently breaks.

## 10. Characters drawn in code

- A 2.5D rig (torso, head, limbs solved per frame) is enough for pantomime.
- Shoulder rotation order: abduction, then flexion; the reverse crosses raised arms into an X.
- Raise and advance the shoulder girdle as the arm lifts, and don't outline the arm where it overlaps the torso: that line makes a joint look like a puppet seam.

## 11. Assets, credits and fonts

Only CC0, CC BY or OFL material, each in `CREDITS` with source and licence (`core/audio/sampler.py credits(names)` writes instrument lines). Public domain counts as CC0; "no known restrictions" does not. Other open licences (ODbL, CC BY-SA, open hardware) only after naming the licence and its terms to the user and getting agreement. The user's own material is fine as is. Generated images (✦) are listed: tool, model, that they're generated, where prompts are kept; user drawings are credited to them.

A fact-stating film (real-data or scan styles, per `STYLE.md`) keeps `FACTS.md`: each claim with source URL and quoted wording, or the measurement behind it.

Fonts: Google Fonts (OFL), self-hosted in the project. `STYLE.md` typefaces aren't in the library: download from `https://github.com/google/fonts/tree/main/ofl/<family>` into the project's `fonts/`. `core/fonts/` has a few Latin display fonts and a ~200-glyph Chinese display font, not enough for running text. For Chinese, subset a CJK font to the characters used: `https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@700&text=<URL-encoded characters>` returns just those glyphs; download the font file it points to into `fonts/` and load with `@font-face`. Never link Google Fonts at render time.

## 12. Where to look in our demos

| If you need… | Look at |
|---|---|
| 2D character animation and lip sync | `styles/scifi-toon/`, `styles/cel-anime-80s/` |
| a timeline-driven score with cue checking | `styles/microgame/`, `styles/silent-film/` |
| an image-to-ink redraw and film-damage post pass | `styles/silent-film/demo/engine/` |
| a brush or stroke engine | `styles/watercolor/`, `styles/ink-wash/`, `styles/impasto/` |
| 3D with depth of field and real materials | `styles/brick-toy/`, `styles/paper-popup/` |
| a CRT or VHS look | `core/post/crt.js`, `styles/ascii-crt/`, `styles/backrooms/` |

Each `DEMO.md` says how its demo was built. Open it and the code only after your treatment exists, to learn a technique, never to rebuild our film (Edit & Documentary material tools come first: AGENTS.md, "Treatment first"). In skill mode: `sh <skill folder>/scripts/setup.sh demo <slug>`. Copied demo code often reaches the library with `../..`: replace with `$LIB` or absolute URLs.
