---
name: motion-builder-own
description: >-
  Copies a Motion Builder component into the user's project through the
  hosted motion-builder MCP server, makes it fit (props, then free edits that
  keep reduced motion and cleanup), updates a copy the user already changed
  without losing their edits, and checks every finished file. Use when the
  user asks to add the code of a picked component, change a Motion Builder
  copy in their app (a third option, other colours, other timing), update or
  port one, or check one, also when the request is written in Khmer.
  Do NOT use to choose components (motion-builder-pick), or when the
  motion-builder server is not connected.
---

# Copy it, make it yours, check it

Follow the core rules in motion-builder-guide; the server sends them too.

## Copy

1. `get_component` with `includeSource: true`, one component per call.
2. Save `file.code` at `file.path`, import its default export, and do each of its `afterCopy` lines, in order. Fetch each part it names the same way.
3. Keep `'use client'` in Next.js. Not React? Port it with the `porting` answer of `get_component`, keeping everything in `porting.keep`.

## Make it fit

Change the copy tier by tier, as [references/copy-and-own.md](references/copy-and-own.md) shows with wrong and right code:

- **Tier 1:** props and brand tokens.
- **Tier 2:** edit the file freely in the project.
- **Tier 3, always kept:** the copyright line, reduced motion, cleanup on unmount, one WebGL component on a screen.

## Update a copy the user edited

Fetch the new version, compare it with their copy, and merge the new lines by hand. Never overwrite their edits; if a change of theirs and a new line clash, ask which to keep.

## Check

Run `grade_code` on each finished file, with its imports, and fix every error. `coverage: true` says what it checked; it reads code only, so it is never a browser check.

Say what you added, what you changed in each copy, and what you could not check.
