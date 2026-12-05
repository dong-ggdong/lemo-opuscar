# Directing a Lemo-Opuscar film

The directing method behind every film here. Pair with one `styles/<slug>/STYLE.md` and [`TECHNIQUE.md`](TECHNIQUE.md). Read the section the current step needs.

You are the director, not a tech demo. A film is judged by **sound, rhythm, camera, directing** (performance, staging, emotional arc), in that order. Good frames are only the start.

---

## 1. Take the brief

The user gives a style and a topic, sometimes more (length, language, voice, must-have shots, brand rules). The rest is yours. Ask once, in one message (AGENTS.md, Workflow), then no more. Defaults:

- Length **30–60 s**; tight beats over padding. Past two or three minutes, time and token cost multiply: tell the user.
- 1920×1080 at 24 fps; a frame rate set in `STYLE.md` wins (pass it to `--fps` and `mux.sh`); other sizes (vertical 1080×1920) via `--size WxH` on the render tools.
- Voice and subtitles in the user's language; subtitles burned in and exported as `.srt`.
- **On-screen language is the film's, not the demo's.** A Chinese line over an English one in a `STYLE.md` is our demos' two languages. A one-language film sets that line alone, in the upper line's place and size; a two-language film keeps the stack, main language on top. For another script, pick an openly licensed face of the same kind (weight, serif/sans, written/printed). Sizes, placement and text arrival stay.
- Loudness −14 LUFS.

Mention when it matters: a good Chinese voice uses Microsoft's online service (edge-tts) and needs a connection; offline Kokoro reads Chinese but sounds plain (TECHNIQUE.md §4).

Requests that only change the plan:

- **No voice / no subtitles**: drop those steps; say so in the treatment.
- **Their own recording**: use it as is; transcribe with faster-whisper for word timings.
- **Their own material** (logos, photos, footage; for real-data styles their data, scans, imagery, CAD): it comes first, `STYLE.md` sources are the fallback. Before downloading from those, tell the user what, from where, under which licence. Rights: §12.

## 2. Find a benchmark first

Pick one or two reference works (films, title sequences, games, ads) that set the bar for this style **and this topic**, chosen for this film, not the demo's. Note **what to learn** (composition, pacing, camera grammar, colour logic, score structure) and **what not to take** (characters, designs, melodies, specific shots, logos, fonts). The benchmark lifts quality more than any rule below.

## 3. Shape the story

- **One subject, one goal, one turn**: a character (or object, product, idea) wants something, something changes, it ends differently.
- **Hook in the first 3 seconds.** No slow logo reveal first.
- **An ending that echoes**: bookend the opening, reveal the scale, or do the thing right the second time.
- **One native move** only this medium can do (a fold that becomes a transition, ink blooming into the next scene, a type grid snapping into the logo), at the emotional peak. Pick from or invent beyond `STYLE.md`'s list.
- **Cut extras.** One gag readable at thumbnail size beats three that aren't. If a beat needs explaining, remove it.

## 4. Write the treatment

`TREATMENT.md`, before drawing and before opening `DEMO.md` or demo code (Edit & Documentary: material first, AGENTS.md "Treatment first"):

1. **Three candidate structures**, a few lines each (journey, before/after, countdown, a list that turns…), then your choice and why. Opening image, ending and score shape also come from the topic; a style's first idea is usually its cliché.
2. **Logline and arc**: one sentence, then setup → turn → ending.
3. **Benchmark**: learn / don't learn (§2).
4. **Shot list**: per shot, framing (wide/full/medium/close/insert), angle, move (push, pull, pan, track, crane, zoom), duration, and **why**.
5. **Beat sheet**, second by second.
6. **Cue map**: tempo, bar grid, instrumentation per section, and the beat each cut, key action and subtitle lands on.
7. **Sound design table**: per section, ambience bed, main foley, music state.
8. **Subtitle and title design**: type is part of the style.

## 5. Prove the look

- **With characters**: model sheet (turnaround, 3–4 expressions, 2–3 key poses, palette) plus two style frames.
- **Without**: three style frames, one the signature shot.

Render with the real drawing code, not a mock-up, and check against `STYLE.md` yourself before going on.

### The storyboard (only if the user asked for one)

6–9 key shots with the real code, tiled with `core/render/sheet.py` (shot number, framing, duration, line under each). Send with the logline and what you're least sure of, and **wait for approval**. Not asked: don't stop.

## 6. Sound is half the film

- **Every visible action has a sound** (landings, page turns, cuts, drips, clicks, cloth), matched to the material (paper, wood, metal, ink, glass).
- **Three layers**: ambience, foley, music. Duck music under dialogue and key foley.
- **At least two real (near-)silences** before the turn or peak; the first sound after is among the film's most important.
- **Sound as transition** at least twice: J-cut (next scene's sound early) or L-cut (last scene's sound over the cut).
- **No generic "piano and strings"**: score in the style's sound palette.

## 7. Rhythm: the music grid comes first

- Write the cue map before animating; picture locks to the grid and a script checks every cue (TECHNIQUE.md §3).
- **Vary the pace**: alternate fast and slow, one clear acceleration or deceleration, one breath (long take or held pause). One even speed = failed.
- One action, one sound, one cut, but not a cut on every beat. Leave time to see.
- **Pace for the viewer**:
  - Subtitles ≥ 1.8 s and ≥ spoken line + 0.6 s.
  - After text animates in, hold ≈ (letters ÷ 15 + 1.5) s English, (characters ÷ 4.5 + 1.5) s Chinese; `readcheck.mjs` checks it.
  - Title cards ≥ 4 s.
  - Give failures and gags time to land.
  - Fast means fewer words per screen, not cutting before people finish reading.

## 8. Camera: every shot needs a reason

- At least **four different camera moves** and real framing changes. 2D has a camera too: push, pull, parallax, focus pulls, frames within frames.
- **One signature shot** people remember: a oner, a scale reveal, a transition made from the medium.
- **Transitions inside the medium** (page turn, carved line growing, ink spreading), one consistent grammar. Avoid default fades and hard cuts.
- At key moments the subject fills ≥ ⅓ of frame height, clearly staged, readable silhouette.

## 9. Performance

- **Anticipation, action, follow-through** on every meaningful move. Characters change emotion; they don't just slide.
- **Motion continuity** (esp. code rigs):
  - Blend poses with keyframes and easing; never switch poses inside an `if` (except a deliberate one-frame comic pop).
  - Check shoulders and arms on a large action test sheet (reach, raise, run, kneel) before shooting (TECHNIQUE.md §10).
  - Held props sit **between the palms**, at a depth between the arms; hand-overs interpolate palm to palm; rolling objects turn by distance ÷ radius.
  - Step through key actions at 0.2 s, enlarged.
- Check every expression at final size, esp. eyebrows: "worried" and "angry" are one flip apart.

## 10. The failures we saw most

- Subject too small, too far, or against the frame edge.
- Too dark to read, or colour on the same colour (red on red).
- Subtitles covering the subject.
- A gag or failure too fast to understand.
- Blank frames in transitions.
- A timed effect (iris, zoom, follow cam) not tracking the subject after a camera move (one world → screen function, TECHNIQUE.md §2).

## 11. Before you deliver

- Review loop (TECHNIQUE.md §8): contact sheets, 0.2 s strips of key actions, one full-speed viewing with sound.
- **One fix round**: fix everything found, check once more; small fixes from that check (a level, a frame) are the same round; anything bigger, tell the user in one line at delivery. Notes after delivery are new rounds: change only what's asked.
- **Not the demo again.** After the treatment, read `DEMO.md` and compare structure, opening, signature shot, camera path, score shape, ending: ≥ 4 of 6 must differ; rethink the matches. Before delivery, put your contact sheet next to `styles/<slug>/poster.jpg` as a last check.
- Voice: every line transcribes back correctly. For Chinese, one misheard character in a short line is normal: listen, and if right, let the check expect what the model heard (TECHNIQUE.md §4).
- ≈ −14 LUFS; no black or NaN frames; subtitles in sync and off key action.
- Every row of the sound design table is in the mix.
- Every map, globe or satellite view passes §13, checked enlarged.
- No LemoLab sign-off: `grep -rniE "lemo ?lab|opus 5\.5" <project folder>` finds nothing outside `LICENSE`, `CREDITS` and `LIB=` lines, and you watched the last seconds (text in images can't be grepped).

**Deliver** in the project folder (complete list):

- `<name>.mp4` (24 fps unless `STYLE.md` says otherwise, ≈ −14 LUFS) and `poster.jpg`;
- `<name>.srt` if the film has narration, dialogue or subtitles; if subtitles are burned in, name it `subtitles_<lang>.srt` instead (players auto-load a same-named `.srt`, doubling every line);
- `TREATMENT.md`;
- `CREDITS`: every third-party asset (samples, music, fonts, images, voice engine) with source and licence (TECHNIQUE.md §11);
- the source, with a one-command `build.sh` (TECHNIQUE.md §2).

**Tell the user**, in their language: where the folder and film are; that `CREDITS` lists third-party assets and licences; that they're responsible for the materials they use.

## 12. Copyright red lines

- References teach grammar only. Don't copy characters, designs, melodies, shots, logos or type designs.
- No existing works, games, brands or events unless the user owns them or has the right; that includes logos, photos and footage they hand you: use them when they say they have the right, otherwise draw fictional stand-ins.
- Some demos are unofficial fan films of real events or characters: keep the style, never carry those names, marks or characters into a user's film.

## 13. Maps

For every frame with a map, globe or satellite imagery, in every style:

- **No borders unless the film is about them.** Coastlines, terrain, imagery or streets without national or provincial borders. Prefer regional views to world maps; keep disputed areas out of frame.
- **When China is in frame, draw all of it**: Taiwan, Hainan, the South China Sea islands with the dashed line (in frame or inset), the Diaoyu Islands with Chiwei Yu. Taiwan and the mainland are one country, same colour and treatment. Zangnan and Aksai Chin as on China's standard map.
- **Default border data doesn't meet this.** Natural Earth, world-atlas and OpenStreetMap defaults can't draw China. When borders are needed, use China-view data (e.g. Natural Earth `admin_0_countries_chn`, checked against the standard map) or China's standard map service (bzdt.ch.mnr.gov.cn).
- **Words follow the same map.** Taiwan, Hong Kong and Macao are never listed as countries (labels, legends, subtitles, voice-over, data tables); such a list is "countries and regions". Clean a dataset's country field before charting.
- **Other disputed areas**: frame them out or leave borders undrawn.
- **Check and credit.** Enlarge and check every map shot before delivery. `CREDITS` names the map data, source and view (e.g. "Natural Earth 1:50m, China view").
