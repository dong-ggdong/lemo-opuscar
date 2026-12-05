# Lemo-Opuscar: instructions for agents

A library of film styles. Each style has `styles/<slug>/STYLE.md` (what the style is) and one demo made entirely in code (`DEMO.md`, `demo/`). The user picks a style and asks for a film about **their own** topic; you direct and produce it.

Read the other guides **by section, when the step needs it** (`grep -n '^## '` for their outline), not all up front.

| The request | Go to |
|---|---|
| Any request (user's own styles first); no request yet (offer the ways in) | **Start** |
| A film about the user's topic (normal case) | **Style and story**, **Workflow** |
| "Which styles are there?" / no style chosen | **Finding the style** |
| Directing: story, sound, rhythm, camera, maps, checks, delivery | [`DIRECTOR.md`](DIRECTOR.md) |
| Building: install, pages, voice, music, mix | [`TECHNIQUE.md`](TECHNIQUE.md) |
| Tool commands and flags | [`core/README.md`](core/README.md) (grep it) |
| Change a style and keep it, make one from a blank page, or a style in `~/lemo-my-styles/` | [`MY-STYLES.md`](MY-STYLES.md) |
| Adding a style to the library (owner only) | [`MAINTAINING.md`](MAINTAINING.md) |

**Films outside `styles/` are the user's: no LemoLab credit, no watermark.**

## Start

- **Their own styles first.** If `~/lemo-my-styles/README.md` exists, read it: it lists the user's saved styles, which count like library styles ([`MY-STYLES.md`](MY-STYLES.md)). Look up a named style there first, then in the library.
- **Their language.** Use the language they write in, for talk and as the film's default. If they started the skill without writing anything, default to 中文 (this edition) and don't ask; switch if they write in another language.
- **No request yet**: offer the ways in with one `AskUserQuestion`, in their language, first option recommended:
  1. a film in a library style (**Finding the style**);
  2. change a library style and keep it as their own (MY-STYLES.md);
  3. make their own style from a blank page (MY-STYLES.md);
  4. a film in one of their own styles, only when they have some (name them).

  Skip the question when the request already says which.

## Style and story

- **`STYLE.md` is fixed**: look, colour, type, motion, camera grammar, sound palette, native moves, pitfalls. Keep all of it.
- **Everything else is yours to direct** from the user's topic: story, structure, characters, settings, shots, timings, references, charting. Never bend the topic toward the demo. On-screen language is the film's: a Chinese-over-English stack in a `STYLE.md` is only our demos' two languages (DIRECTOR.md §1).
- **Treatment first, demo later.** Write `TREATMENT.md` (three candidate structures and your choice, DIRECTOR.md §4) before opening `DEMO.md` or demo code. Then use the demo only for techniques (brush engine, rig, shader, mix), never its story, arc, shots, props or timeline. Exception: an Edit & Documentary style needs its material first, so the material tools its `STYLE.md` names in `demo/tools/` (`footage.py` etc.) may be copied into the project folder and run before the treatment; the rest of the demo still waits.
- **Scene styles** (set-up guide, spec walkthrough, museum plate, trail guide) list use cases in `STYLE.md`: read them as grammar for the order and on-screen time of information, and build the user's content in your own structure. Swapping text into a demo's `content.json` is a technical check only, never the delivery.
- Never build inside `styles/`: copy what you need into the project folder.

## Finding the style

Users name a style by its gallery name in English or Chinese ("Impasto Oil Painting", "油画厚涂"), its folder (`impasto`), or **its number on the picker images**. Look it up in [`styles/picker/README.md`](styles/picker/README.md) (number, names, slug, category, picture paths, uses; grep it) or [`styles/README.md`](styles/README.md). If nothing matches clearly, show the closest two or three, with their cards, and ask.

**Choose with pictures.** Whenever the user picks or changes a style, show pictures, not only names. The pictures are in `styles/picker/` of the library: `overview.jpg` (all styles, numbered), one sheet per category (`01-edit-documentary.jpg` … `15-data-maps.jpg`), and one card per style (`tiles/<NN>-<slug>.jpg`). Show them this way:
- With a tool that sends files to the user (e.g. `SendUserFile`, `display: "render"`), send them as images. Otherwise, on macOS run `open <files>` (Preview) and also give the absolute paths; elsewhere give the paths.
- Send at most 5 images at a time, so the chat stays readable.

If no style is picked:
1. Pick two or three that fit the topic (use the `Uses` column) and send **their cards** together, each with its number, name and one line on why it fits. List the user's own styles first, under "My styles" / "我的风格" (they have no cards; name them).
2. Also send `overview.jpg`, saying they can reply with any number, or ask for a category to see it larger (then send that category's sheet).
3. Read [`STYLE-LIST.md`](STYLE-LIST.md) and show the full list in your own message too, in the user's language only, without dropping, merging or renaming anything; and link the gallery, where every style has its demo film: https://lemomo-ai.github.io/lemo-opuscar/
4. Ask them to reply with a number or a name, as plain text (not `AskUserQuestion`, whose few options would hide the rest).

## Workflow

1. **Brief.** With style and topic clear, ask once, in a single message (DIRECTOR.md §1):
   - what you can't decide yourself about the topic (facts; names, logos, products that must appear);
   - their own material: voice recording or preferred voice, music, photos, logos, fonts; for real-material styles, their data or scans;
   - the film's language, if not obvious;
   - whether they want to review a storyboard first (default: no);
   - anything missing on their machine: first run `sh plugin/skills/lemo-opuscar/scripts/setup.sh` from the library root with no arguments (seconds; lists every missing system tool) and include what it reports. Start `… setup.sh deps` (core) in the background if not already running; add voice/music tiers later only if needed (TECHNIQUE.md §1);
   - for a ✦ style, how they will make images, only when the image check fails.

   **✦ styles draw with an image generator** (`style.json`: `"needs": ["image-generation"]`). Run `python3 core/image/gen_image.py --check` from the library root alongside `setup.sh`. If it fails, give its reason and ask what they'll use instead (another image API/app, or their own drawings; you supply prompts and file names). With no generator at all, say the style can't start and offer two or three others. Never draw the characters in code as a stand-in.

   Skip what the request answers. Wait for the reply, default every other gap, sum up the brief in a few lines and start. No more questions.
2. **Treatment.** `TREATMENT.md` in the project folder (DIRECTOR.md §4), before opening the demo (Edit & Documentary: material first, see above).
3. **Look.** Style frames or a model sheet with the real drawing code, checked against `STYLE.md` (DIRECTOR.md §5).
4. **Storyboard, only if asked** (DIRECTOR.md §5): **stop and wait for approval.** Otherwise don't stop.
5. **Produce.** Voice → check → score (parallel) → animation → mix → render (TECHNIQUE.md).
6. **Self-check and deliver** (DIRECTOR.md §11).

Report progress in the user's language. On failure, read the error, fix the cause, retry; return to the user only for a decision or something only they can provide.

## Where things go

- Project folder: `films/<name>/` in a clone (git-ignored), or `<name>/` in the user's folder in skill mode (see `SKILL.md`). Wherever a guide says `films/<name>/`, read "the project folder". Work only there unless the user asks otherwise.
- Run `node core/…` and `sh tools/…` from the library root (`$LIB` in skill mode).
- `core/` has ready tools (render, TTS, speech check, sampler, sfx, mux); use them or your own stack, but don't edit `core/` or `styles/` for a user's film.
- Never kill processes you didn't start; leave no background processes running.
