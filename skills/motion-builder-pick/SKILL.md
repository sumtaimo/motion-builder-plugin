---
name: motion-builder-pick
description: >-
  Picks Motion Builder components for the user's request through the hosted
  motion-builder MCP server: plans a whole screen (checkout, booking,
  dashboard, onboarding) part by part, or finds one effect (text reveal,
  moving background, like button, pricing toggle), and reads its real props.
  Use when the user asks for an animated section, a moving background, a text
  effect, a micro-interaction or a screen built with Motion Builder, also when
  the request is written in Khmer. Do NOT use to edit or update a copy already
  in the project (motion-builder-own does that), or when the motion-builder
  server is not connected.
---

# Pick the right parts

Follow the core rules in motion-builder-guide; the server sends them too.

## Steps

| Step | Call | Do with the answer |
| --- | --- | --- |
| 1. A whole screen | `plan_section` with a few words ("billing dashboard") | Build in the order of its recipe or set, using only the parts the screen needs; follow its `notes`. Call once with `checklist: true` for the eight-line UI checklist. |
| 2. One part | `list_components` with the need ("text reveal", "like button") | Prefer a Block for a section. `match` weak or none: say nothing fits and build that part yourself. Use a `fallback` when it gives one; never use an item listed in `ruledOut` for that job. |
| 3. Read | `get_component` on your pick, without code; for several picks, one call with `names` (up to 10) | Start from `exampleProps` or a `presets` entry. Check `notFor` against the request. Brand colour: `theme.token` true follows `--mb-accent`, otherwise pass it through the props `theme.props` names. |

Then hand over to motion-builder-own for the code, one component per call.

## Keep in mind

- Fetch code only for parts you will use: each code download counts against the daily limit (`quota` in every `get_component` answer).
- `webgl: true` marks a WebGL component; keep at most one on a screen, and pick a plain background for the rest. Once the screen has one, call `list_components` with `webgl: false` so the list leaves the others out.
- For a field you are not sure about, see [references/answers.md](references/answers.md).

## Report

Say which parts you picked for which job, and which parts you will build yourself because nothing fits.
