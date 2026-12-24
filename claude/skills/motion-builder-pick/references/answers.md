# What the answers mean

The fields the hosted tools return, and what to do with each. Read the one you need; you do not have to read this file top to bottom.

- `next` (on most answers): calls that may follow, each `{ tool, args, why }`. Read `why` and make only the ones the request needs; two of them can be a choice (a ready background, or one made for the page). After a `weak` match the first item can be the wrong one, and `includeSource: true` uses the daily code limit, so read the props first. Replace a placeholder in `args` (text in `<…>`) with the real file. A tool that is switched off is never named there.
- **read_first**: when an answer starts with it, something you sent was not used, was cut or was replaced. Read it, fix that value and call again before you use the rest.
- `notes` and `checks`: what the tool changed or could not do. Read them before you tell the person it is done.

## list_components

- `match`: the best fit for the whole query. `good` or `some`: pick from `items`. `weak`: read `hint` and the first item's `about`; after a long request it can still be the right one. If it is not, search again with 2 or 3 words that name the part, then build it. `none`: nothing fits; use the `fallback`, or say so and build that part.
- `readAs` and `notRead` (a request in Khmer): the English words it was read as, and the Khmer words it does not know. If the meaning is not the person's, search again in English.
- `items[].fit` and `items[].why`: how well each hit fits and which words matched. A `some` hit that matched only in its description needs a `get_component` look before you choose it.
- `ruledOut`: controls that take another kind of value than the one asked for (a slider when a text field was asked for), each with the reason. Do not use them for that job.
- `fallback`: what to do when nothing fits: a native element, short advice, or `make_motion` for a video. `asFile`: the same `make_motion` step beside items, when the request may mean a clip of their logo and not a logo on the page.
- `icons`, `look`, `missing`, `iconNames` (when you asked for icons): our own drawings as SVG, the look they came in, the pictures we do not have, and every name when you named none. With "animated" in the words, each icon has its `act`, and `motion` is the one file that plays them.
- `sets` and `collection`: product sets an item belongs to. Pass a set id as `collection` to list the parts made for that kind of product.
- `webgl` (what you send): `false` leaves out components that draw with WebGL, for a screen that already has one; `true` lists only them. Leave it out to list both. Hits that draw with WebGL carry `webgl: true`.

## plan_section

- `match`: `job` (a working screen with its business rules), `product` (a kind of software, such as docs, chat or analytics: `product` says how such a tool is framed, what everyone builds and should not be copied, the `directions` for its main screen, the other `screens` that are ready, each one call, and what is `missing`), `found` (a page recipe; with `product` beside it, its parts are parts, so read `design` first), `set` (parts for that kind of product), `page` (a page the person made in the Editor: keep its order and words), `part` (something added to a screen they have: do what `keep` and its "add" list say, with no new brand), `help` (the answer to `screen: {}`), `core` (`core.css` and `DESIGN.md`, and in `files` what the chosen screen still needs: save those too) or `none`.
- `screen` (what you send): the person's own words and data as an object, so the code comes back in them. `{}` answers with what it takes for this request. `yours` says the same beside a first guess.
- With `job`: `request` is what their words ask for: `request.has` is in the screen already, `request.add` is yours to build. `job` holds the goal, `flow`, `rules`, `states` and what the `server` does; `ask` is what only the person knows; `files` are the rules file and a sample app to run it; `then` names the next screens of the same business, each an `intent` for a new call.
- `notCovered`, with a job: what they asked for that this screen does not have. Build each, or tell the person it is left out.
- `design`, with some jobs: `directions` that differ in how the page is built, each with its `signature` (the one idea people remember; theirs is better), `pieces` by name, and `swap`, the library parts that can take a place. With no taste in the request there is no `starter` yet: choose, then call again with `screen: { layout, pieces }`, or write the screen yourself on the hook in `files`.
- `product.directions`: whole looks for the main screen, each with whom it `suits`, what is `biggest` and its `signature`. Choose with the person, then call again with the same `intent` and `screen: { layout, name }`. `design.shown` is the one you got, and `design.others` the rest. `screen` also takes `corners`, `texture`, `look` and `ground` for this one screen.
- `own` and `build`: how to get a screen that is none of ours: a staff list from `screen`, or the pieces and rules to build with.
- `recipes` or `sets`: what to build, part by part, in build order. Use the parts your screen needs.
- `task` and `reason`: what the planner read your words as (a working screen, a page for visitors, or both). If that is wrong, call again with clearer words.
- `notes`: two or three UI rules for this kind of screen. `checklist: true` returns all eight once.
- `starter`: a screen file (`path`, `code`) with its own `parts` in order (for a payment screen these are the paying steps, not the first set). Copy each part first and save the file. The line `const theme` at the top makes every part light or dark: set it to the page. Then replace every sample text, and pass your own lists where a comment says a part shows its sample; never leave an invented number on the page. Grade it last.

## get_component

- `names` (what you send): a list of up to 10 names reads all their props in one call. The answer has `items` (one entry each, the fields below), `porting` once, and `missing` for names that matched nothing. It never returns code: for code, call with `name` and `includeSource: true`, one component per call.
- `required` and `props`: the exact names, types and defaults. `range` and `options` are the values the item was tuned for.
- `shapes`: the fields inside array and object props (an FAQ's items take `q` and `a`). Use them instead of guessing.
- `onlyWhen`, on a prop: it does something only when the other prop it names has that value.
- `exampleProps` and `presets`: values that look right as they are. Start from one and change what the app needs.
- `variants`: two or three looks of the same item. Pick one first and pass its `sets` as they are; a prop in its `styleProps` works only in the styles that list it. `list_components` shows the style names as `variants`.
- `pairsWith`: up to four items that sit next to it on a screen (never a second WebGL item). `preview`: its page on the Motion Builder site; give the link to the person so they can see it move before you copy it.
- `theme`: `token: true` means it follows `--mb-accent` (from `make_palette` or `make_brand`); otherwise pass the colours through the props `theme.props` names.
- `theme.page`: the item is dark or light by default; pass the `theme` it names when your page is the other.
- `webgl: true`: it draws with WebGL. Keep at most one such component on a screen.
- `notFor`: what it looks right for but is not, with what to use instead.
- `packages`: other packages the component needs in the user's project (every item is zero-dependency today, so it is empty; `afterCopy` names any that appear). `parts`: other Motion Builder components it imports. With `includeSource` they come in `partFiles`; `afterCopy` names any that did not fit, or that you took earlier today.
- `alsoTakes`: the item passes a plain element's attributes on, such as `onClick` and `disabled`, even when `props` does not list them.
- `yourCopy`: the person last took an older version. `changed` says what is new; offer the update as motion-builder-own says. No `yourCopy`: theirs is current, or they have not taken it.
- `renamedFrom`: the name you asked for is old. Use the new `name` in imports and file names.
- `porting`: how to move the React file to another stack, and the `keep` list that must still hold after the port.
- `quota`: calls and code downloads left today, and `resetAt`.
- `file` (with `includeSource`): `path` and `code`. The first line is the licence line; keep it.
- `partFiles` (with `includeSource`): the parts it imports, each with its own `path` and `code`. Save them all; they do not count toward the daily limit.
- `afterCopy` (with `includeSource`): the steps right after saving the file: which packages it needs, which parts to fetch, and the copy-and-own reminder. Ask before you add a package.

## make_brand, make_palette and the other make tools

- `files`: path and content of each file. Look through them, then save them unchanged. `imports` and `usage`: how to load them.
- `options`: every choice the tool takes. `knobs` in it names the numbers with their range, such as `bounce 0..0.5`; send one by its name.
- `recipe`: send it back to the same tool with only what should change. `make_brand` takes the recipes of the other tools too (`options.recipes` says under which name), so a part made alone stays as it was; the `next` of each tool is written that way.
- `make_palette` has no `files`: save its `css` in one stylesheet, once. `failing`, inside each of `themes`, lists any pair that misses AA.
- `make_surface` with no `kind` has no `files` either: it gives `css` and `jsx`.
- Not React: `make_brand` needs `stack: "any"`, then write its `files` and `anyStack`. `make_palette`, `make_type`, `make_mark`, `make_sound` and web `make_motion` give `anyStack` in the same answer. A shader, ascii or layers background is React only.
- `words` (`make_surface`): the text colour and the shade that keep words readable on it.

## make_motion

- The first answer lists the settings of the `scene` you named. Call again with yours. To change a clip later, send its `recipe` and, in `scene`, only what changes.
- `say` (a film): turns the person's own words into scenes. Read `notes` for anything left out.
- `adds` (a scene in a film): puts a button, a badge, a sticker, a photo or a cursor that presses on top of it, when the settings list `adds`.
- `captions` holds what is said, and `captions2` the same rows in a second language, such as Khmer.
- `checks`: fix every line before you give the link.
- `feel` with no `scene`: motion tokens for a web page, not a video.

## grade_code and check_brand

- Send one whole `.tsx` file with its imports. Without the imports `grade_code` answers `ok: false` with a status saying it had too little to check.
- `findings`: fix every error; fix each warning or say why it stays. A finding with `fix` is a sure edit: on that `line`, replace `fix.find` with `fix.replace`. Where there is no `fix`, choose the value yourself; never guess one from the message.
- In `check_brand` every `fix` is advice in words, not an edit; choose the token yourself.
- `status: "copy"`: the file is a Motion Builder copy. `grade_code` checked its first line, reduced motion and cleanup, not your own edits; `check_brand` leaves its colours alone. Check the page that uses it too.
- A finding `unknown-item`: Motion Builder has no component of that name. If you wrote it yourself, that is fine; if not, the name was invented: search for the real one.
- `status: "nothing_of_ours"`: the file has no Motion Builder component in it. That is no pass and no mistake: run `check_brand` on it instead.
- `look.seen`: what makes the page look unfinished. It fails nothing. Mend it and send the file again, three rounds at most, and keep whatever the person asked for.
- `coverage: true`: lists what was checked and what was not. Rendering and app flows are never checked here: look in a browser.
