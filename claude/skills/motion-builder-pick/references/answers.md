# What the answers mean

The fields the hosted tools return, and what to do with each. Read the one you need; you do not have to read this file top to bottom.

## list_components

- `match`: the best fit for the whole query. `good` or `some`: pick from `items`. `weak` or `none`: nothing fits; say so and build that part yourself.
- `items[].fit` and `items[].why`: how well each hit fits and which words matched. A `some` hit that matched only in its description needs a `get_component` look before you choose it.
- `ruledOut`: controls that take another kind of value than the one asked for (a slider when a text field was asked for), each with the reason. Do not use them for that job.
- `fallback`: a native element to use when nothing fits, such as a plain `<input type="search">`.
- `sets` and `collection`: product sets an item belongs to. Pass a set id as `collection` to list the parts made for that kind of product.
- `webgl` (what you send): `false` leaves out components that draw with WebGL, for a screen that already has one; `true` lists only them. Leave it out to list both. Hits that draw with WebGL carry `webgl: true`.

## plan_section

- `recipes` or `sets`: what to build, part by part, in build order. Use the parts your screen needs.
- `task` and `reason`: what the planner read your words as (a working screen, a page for visitors, or both). If that is wrong, call again with clearer words.
- `notes`: two or three UI rules for this kind of screen. `checklist: true` returns all eight once.

## get_component

- `names` (what you send): a list of up to 10 names reads all their props in one call. The answer has `items` (one entry each, the fields below), `porting` once, and `missing` for names that matched nothing. It never returns code: for code, call with `name` and `includeSource: true`, one component per call.
- `required` and `props`: the exact names, types and defaults. `range` and `options` are the values the item was tuned for.
- `shapes`: the fields inside array and object props (an FAQ's items take `q` and `a`). Use them instead of guessing.
- `exampleProps` and `presets`: values that look right as they are. Start from one and change what the app needs.
- `theme`: `token: true` means it follows `--mb-accent` (from `make_palette` or `make_brand`); otherwise pass the colours through the props `theme.props` names.
- `webgl: true`: it draws with WebGL. Keep at most one such component on a screen.
- `notFor`: what it looks right for but is not, with what to use instead.
- `packages`: other packages the component needs in the user's project (every item is zero-dependency today, so it is empty; `afterCopy` names any that appear). `parts`: other Motion Builder components it imports; fetch each with its own `get_component` call and save it next to it.
- `renamedFrom`: the name you asked for is old. Use the new `name` in imports and file names.
- `porting`: how to move the React file to another stack, and the `keep` list that must still hold after the port.
- `quota`: calls and code downloads left today, and `resetAt`.
- `file` (with `includeSource`): `path` and `code`. The first line is the licence line; keep it.
- `afterCopy` (with `includeSource`): the steps right after saving the file: which packages it needs, which parts to fetch, and the copy-and-own reminder. Do each one.

## make_brand and make_palette

- `files`: path and content of each file to write (CSS tokens, logo mark, motion and type tokens, UI sound hook). Write them as they are.
- `imports` and `usage`: how to load them in the app.
- `anyStack`: the same output with no framework, for a project that is not React.
- `make_palette` `themes`: light and dark tokens with contrast checks; `failing` lists any pair that misses AA.

## grade_code and check_brand

- Send one whole `.tsx` file with its imports. Without the imports `grade_code` answers `ok: false` with a status saying it had too little to check.
- `findings`: fix every error; fix each warning or say why it stays.
- `coverage: true`: lists what was checked and what was not. Rendering and app flows are never checked here: look in a browser.
