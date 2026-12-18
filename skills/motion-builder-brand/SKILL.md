---
name: motion-builder-brand
description: >-
  Puts the user's brand on Motion Builder components through the hosted
  motion-builder MCP server: colours, type pairing, a logo mark and sound,
  written once as files the components read. Use when the user asks to make
  Motion Builder components follow their brand colour, theme, fonts or logo,
  or to check that a page keeps to the brand, also when the request is
  written in Khmer. Do NOT use to pick components (motion-builder-pick) or to
  edit a copy's code (motion-builder-own), or when the motion-builder server
  is not connected.
---

# Put the brand on

Follow the core rules in motion-builder-guide; the server sends them too.

## Steps

| Need | Call | Do with the answer |
| --- | --- | --- |
| Everything at once | `make_brand` once | Write each of its `files` at its path. Do not call the single tools below as well. |
| Colours only | `make_palette` | Write its CSS file; components with `theme.token` true follow `--mb-accent` from it. |
| Type, mark, surface, sound or motion only | `make_type`, `make_mark`, `make_surface`, `make_sound`, `make_motion` | Write the file each returns, at its path. |
| Check | `check_brand` on every file you wrote or changed | Fix what it reports. |

## Keep in mind

- A component with `theme.token` false takes the brand through the props `theme.props` names: pass the colour there, never edit its code for colour alone.
- Use the user's own brand values when they gave them (a Tailwind theme, a hex colour, a font); never invent a brand colour.
- These tools start switched off for some accounts. If one is missing from the tool list, say so and pass the colour through props instead.

## Report

Say which brand files you wrote, where, and what `check_brand` found.
