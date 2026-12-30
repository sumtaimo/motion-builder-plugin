# Design the motion yourself

A template is a start, not the film. For motion that is your own, insert scenes of kind `compose` (or give any scene a `comp`) and design it as a motion designer would: `make_video` with nothing shows `compose`, with a worked example.

- **Layers**: text, rect, ellipse, line, path (an SVG `d` in hundredths of the frame), image (one of the scene's pictures) and group. Each has x, y, w, h, an anchor, a `parent` it moves with, a `mask` it is seen through, a `blend` and a `depth` for the camera.
- **Keys on every property**: any of x, y, w, h, scale, sx, sy, rotate, skew, opacity, blur, trim (a stroke drawn on), radius, line and size is a number or keys `[{ t, v, ease }]`, `t` in seconds from the scene's start. Eases: linear, in, out, inOut, snap, back, anticipate, spring, bounce, hold, or four numbers for a cubic-bezier.
- **Words a piece at a time**: a text layer's `anim` { by: letter, word or line, each, dur, ease, order, from { x, y, scale, rotate, opacity, blur } }. Khmer letters keep their subscripts and vowels.
- **Camera**: `comp.camera` { x, y, zoom, rotate } on keys; far layers (depth 1) move less than near ones (depth -0.5), so a move reads as space.
- **Product demo**: their real app, not screenshots. They (or you, with a browser tool you have) record the screen; the file goes in `assets/footage` and is the scene's picture. A compose scene's `comp.demo` { aspect, frame, clicks: [{ t, x, y }], keys } puts it in a window, glides a cursor to each click with a press ring and a press sound, and moves the camera in on each click and back out. Times are seconds of the recording; x, y hundredths of it.
- **Cuts**: a main item's `cut` may also be whip, iris, slide, split, fade or flash.
- Choreograph: stagger what comes in, let one thing lead and the rest follow it a beat later, ease out on landings, hold still before the point. Check the `storyboard` (`frames: true`) before you hand it over.

## Sound and saving

- A voice from a typed script is made in the Editor, in the person's browser. For Khmer, tell them "Clearest, as made" (the models' own voice, the first choice) sounds most natural; their own recording beats any made voice.
- Put a short sound on a moment that is seen: a demo's clicks sound by themselves; give a word that lands a `make_sound` name only where it matters.
- If Save video stops with an error, it can be pressed again at once; it no longer needs the project opened again.
