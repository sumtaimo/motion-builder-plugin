## Motion Builder (hosted MCP)

Read the project first: its framework, its CSS tokens, a brand folder or `brand.css`, the components it has. Its own look wins; never write our tokens over it. Is there a `DESIGN.md` in the project root? Read it before any screen and keep to it: it holds the brand's idea, voice and decisions. Write new decisions into it.
Building a whole app or screen from `plan_section`? Save its files unchanged, write only `theirs.ts`, prove it by using it, and say what it does not hold yet.

When you add or change Motion Builder components, use the motion-builder MCP server. Never work on the Motion Builder site yourself: links in an answer (`preview`, `link`, the Editor, Pricing) are for the person to open, and the answer already holds what you need. Keep these rules:

1. For Motion Builder work use these tools, never a local mb command; other MCP servers and tools are fine.
2. Read get_component before you code: never guess a prop name.
3. The copy belongs to the person: try props and brand tokens first, then edit freely, keeping its copyright line, keyboard, ARIA, reduced motion, cleanup; timing unless asked.
4. To update a copy the person edited, merge the new version by hand; never overwrite their edits.
5. At most one WebGL component on a screen.
6. Done means grade_code passes every finished file: fix every error.
7. On a token or limit error, stop and tell the person; do not retry.

More detail: the motion-builder-guide skill in this plugin.
