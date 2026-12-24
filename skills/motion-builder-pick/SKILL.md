---
name: motion-builder-pick
description: >-
  Picks Motion Builder components, backgrounds and video clips through the
  hosted motion-builder MCP server: plans a whole screen (checkout, booking,
  dashboard, onboarding) part by part, finds one effect (text reveal, like
  button, pricing toggle) and reads its real props, makes a moving background
  (their colour, photo or a Khmer pattern), or writes a promo video, app demo
  or logo animation as a link. Use when the user asks for any of these, also
  when the request is written in Khmer. Do NOT use to edit or update a copy
  already in the project (motion-builder-own does that), or when the
  motion-builder server is not connected.
---

# Pick the right parts

Follow the core rules in motion-builder-guide; the server sends them too.

## Steps

| Step | Call | Do with the answer |
| --- | --- | --- |
| 1. A whole screen | `plan_section` with a few words ("billing dashboard") | `match` job: rules that work and a choice of looks, see below. `match` product: say which screens `product.screens` has ready and what is `missing`, then make one call for each. Else build in the order of its recipe or set, using only the parts the screen needs; follow its `notes`. Call once with `checklist: true` for the eight-line UI checklist. |
| 2. One part | `list_components` with the need ("text reveal", "like button"), in English or Khmer | Prefer a Block for a section. `match` weak: read the first item's `about`; if it does not do the job, search again with 2 or 3 words. None: say nothing fits and build that part yourself. Use a `fallback` when it gives one; never use an item listed in `ruledOut` for that job. |
| Icons | `list_components` with "icons: home, search, heart" (add "outline" or "filled" for another look) | Save the SVGs it returns and follow `use`. `missing`: we have no such icon; follow `fallback`. An app with its own icon set keeps that set. |
| 3. Read | `get_component` on your pick, without code; for several picks, one call with `names` (up to 10) | Start from `exampleProps` or a `presets` entry. Check `notFor` against the request. Brand colour: `theme.token` true follows `--mb-accent`, otherwise pass it through the props `theme.props` names. |

Then hand over to motion-builder-own for the code, one component per call.

## A job: booking, ordering, a room, the owner's day, a staff list, a website, billing, a bank account, team tasks

For these `plan_section` answers `match: "job"`: the rules are ready and firm, the look is yours and the person's. Two businesses never get the same page.

1. Ask first, in one message: `before.ask` (logo or colour, photos, taste) and the directions in `design`, with the one you would take and the one idea that belongs to this business alone (`before.idea`). No answer? Choose for them and say why. Run make_brand before you build.
2. Make it theirs before you copy anything. Call again with the same `intent` and `screen`: the name, words, services or menu, prices, hours, and for a staff list the columns, steps and who may move what, all from what the person said and from their project. `yours` lists what it takes (`screen: {}` too). Never make up a price or a name: ask. Then read `request`: `request.add` holds the wishes the screen does not meet yet, each with how to build it. Then read the person's words once more for anything it missed.
3. Copy the parts, save `starter` and every file in `files` at its path, and run it on its sample data first. Put the questions in `ask` to the person too; until they answer, say which prices, hours and words are samples.
4. Keep the rules file and run the same file on the server; `job.server` says what each call must do. Never invent a payment code or a "paid" state.
5. `starter` is one example. Change what is biggest, the order, the ground and the picture before the colour; use other pieces, or write your own on the hook. Take pictures at 390 and 1440 wide, look, and fix the weakest thing. Keep every step in `job.flow` and every case in `job.states`. Offer the next screen in `then`, such as the owner's page after the order page.
6. `match: "none"` with `build`: nothing ready does it. Build it from the request with those pieces, or, when it is a list with columns and steps, call again with `screen: { fields, steps, rows }` and get it working.

## A background made for the page

`make_surface` with a `kind`, and `brand` (one hex) for their colour:

- `shader`: moving colour, drawn with WebGL. `ascii`: moving characters, no WebGL.
- `layers`: up to 6 layers, or a ready `preset`. `photo`, `logo`, `gradient` and `kbach` (Khmer patterns) also work alone. No `kind`: a still texture.

Write every file in `files`, and put headings in `ReadableText` when the answer has it. Use this or a ready background, never both.

## A video or a moving logo

No tool returns a video file. `make_motion` writes the clip and gives a link; the person opens it in the Motion Builder Editor and saves an MP4 (Edge or Chrome).

1. Send `scene: { scene: "film" }` for a whole video, `"app"` for taps on their screenshots, or `"logo"` for their logo moving. The answer lists the settings; call again with yours.
2. In a film, `say` turns the person's own words into scenes: read `notes` for anything left out. A scene's `adds` puts a button, a badge, a sticker, a photo or a cursor that presses on top of it, when the settings list `adds`. `captions` holds what is said, and `captions2` the same rows in a second language, such as Khmer.
3. Fix every line in `checks`. Give the person the whole `link` and what `person` says, and say you have not watched the clip.
4. To change it, send its `recipe` and, in `scene`, only what changes.

It makes no GIF, no filmed or AI-made pictures and no voice: the person adds their own photos, logo and voice in the Editor. Never invent a price, a number or a review. `feel` with no `scene` gives motion tokens for a web page, not a video.

## Keep in mind

- Fetch code only for parts you will use: each code download counts against the daily limit (`quota` in every `get_component` answer).
- `webgl: true` marks a WebGL component; keep at most one on a screen, and pick a plain background for the rest. Once the screen has one, call `list_components` with `webgl: false` so the list leaves the others out.
- For a field you are not sure about, see [references/answers.md](references/answers.md).

## Report

Say which parts you picked for which job, and which parts you will build yourself because nothing fits.
