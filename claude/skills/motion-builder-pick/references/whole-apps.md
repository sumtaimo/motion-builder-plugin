# A whole app, one screen of it, or a product

`plan_section` has running apps for real businesses. They were built and tested, so the app is good when their files arrive whole and the business in them is right. That business is your work, not the screens.

## Which answer you have

| `match` | What it is | What to do |
| --- | --- | --- |
| `app` | A whole working app: a café, an office, a bank's customers, a salon, or the kit, one app that fits some thirty trades (guest house, clinic, school, pharmacy, repair shop, farm and more), or the work tracker of a team: board, list, tasks, comments, inbox, search | "The steps" below |
| `piece` | One finished screen of such an app, for an app the person already has ("payroll screen"). With `adapter` in it: comments with @names, a board, a timeline, an inbox, an approval of quotes and requests, a booking of times or a stock with its history, on the data they have | "One screen" or "A piece on their own data" below |
| `method` | The way to build an app, when they ask how, want it built their own way, or the kind of business is not known | "The way to build" below |
| `help` | The answer to `screen: {}`: every value the app takes, and for the kit its `lists` | Fill it from what the person said, then call again |
| `product` in the answer | Software sold to others: analytics, chat, docs, support | "A product" below |

## The steps

1. **Say what they get, then ask.** Two sentences from `app`, then what `ask` lists, in one message. Read them the lines of `trade.never`, what must never go wrong in their trade, and let them correct those. No answer? Go on with the sample, and say that it is one.
2. **Make the calls in `next`:** the one marked `first`, then those marked `together` (at the same time if your tool can), then `after`:
   - `make_brand`, with their colour as `brand` and their letters as `initials`. Their mark is drawn from the letters, so `make_mark` is only for another shape. Their own logo file always wins.
   - `plan_section` with `screen: { layout, name, hours, rows, rules }`. Send what they really have. A row names its list and takes the fields that `lists` gives. `rules: { sample: 0 }` is for their real records only.
   - The answer has `left`? Make the call that brings the rest, until no `left` comes back. An app with a file missing does not start.
   - `plan_section` for `core.css` and `DESIGN.md`, once for a project. They come as `core` and `design`, not in `files`: save both.
   - `get_component` with `includeSource: true`, one call for each part the app uses.
3. **Save every file at its path, unchanged.** The files fit each other. Do not rename, restyle or rewrite them, or build a second version beside them.
4. **Write only `theirs.ts`.** It holds the name, hours, prices, records and, in the kit, the whole plan: `areas` (the lists), their `fields`, `steps` and `moves`, and the cards of `today`. A field, a step or a list added there is on every screen by itself. The comments in `data.ts` say what each word means. Never put a rule into a screen.
5. **Read `notes`.** It names each value that was sent and not used, and what is still made up. Fix those in `theirs.ts` or ask the person.
6. **Prove it** (next section), then report.

Another file has to change after all? Change as little as you can, keep the rules in `data.ts` true, and name the file and the reason in your report.

**Dollars or riel?** Ask before the first record is written, because no sum changes later. Prices sent as "3000 riel", or `currency: "KHR"` in `screen`, make the kit keep every sum in whole riel, with dollars beside the totals. Otherwise it keeps US cents, with riel beside the totals.

A payment in the other money is kept as it was handed over: $1 and the rest in riel are two payments. A customer who is not in the list yet is written from inside the form, with the plus beside the field.

In Next.js, load the app only in the browser: a file with `'use client'` and `dynamic(() => import(...), { ssr: false })`.

**The work tracker** (a team's tasks, projects, issues) comes the same way, in up to nine calls, with four more things in its answers:

- `designs` says which design this is and names the others, one line each: `studio` (the usual one, a board), `bench` (dense, by the keys), `copybook` (a page of lines, as simple as paper), `span` (a timeline with the days promised to clients), `rounds` (work in the field, for a phone and one hand) and `edition` (the week as a page, for people who publish). They change the layout and the way of working, never the brand. Did the person not choose one? Offer them in those lines, in their language, before you fetch the files, and send the name as `screen.layout`. Changing later means fetching the files again: keep their `theirs.ts` and `lang.ts`.
- `more` names the screens that come by name in `pieces` (projects, reports, settings, first steps, `server`). Offer them; fetch what the person wants.
- `edits` are lines to change in files you already have, so that a new screen is known. Put in each one where its `find` stands.
- `write` are the words of a language that is not in the files. They are your work: write each into the file it names, before you show the app.

**Other layouts of an app.** The café, bank, office, salon and kit answer with `layouts`: the one this is, the one that fits the trade best (`fits`), and one line for each other: `counter` (the till is the home: a café or shop), `figure` (one number leads: a bank, an office) and `dayline` (a lane for each person and the now line: a salon). Offer them in those lines, in their language, before you fetch the files, and send the name as `screen.layout` in every call; `classic` keeps the usual frame when their words chose another. A layout brings its own home screen and `layout.css`, mostly its own `App.tsx`; everything else is the same files, and their brand still decides the look.

## Prove it

It is done when the work was done in it once, not when it opens. `prove`, in the last answer with files, names the work of this app. Do every one of these:

1. The type check and the build of their project pass.
2. At 390 and at 1440 wide, with their own names and numbers: write one record, take it from its first step to its last, take the money, find it in the reports.
3. Try to break each line of `holds`: the app has to refuse, and say why.
4. Load the page again. With `SAMPLE` false, everything is still there.
5. Take one thing back. Open it as each role (`role` on `<App />`): each sees only its own work. Then once in the dark, and once in the other language.
6. `grade_code` and `check_brand` on each file you wrote or changed.

Something is wrong? Mend its cause and do the same steps again, three rounds at most. No browser to look in? Say so, and give the person this list. Never say that a step was done when it was not.

## What to tell the person

- What works, in their words, and which prices, names and rules are still samples.
- **What the app does not hold yet:** each line of `trade.never` that has no match in `holds`, and everything in `notCovered`. Build it, or say plainly that it is missing.
- **Where the records are.** Until their server is connected, everything is kept in this one browser: a second phone sees nothing of it, and clearing the browser deletes it. `server` lists what a server has to do. The sign-in, the roles and the payments are real only when their server checks them. The kit and the work tracker have a server ready: offer it (next section).
- What you could not try.

## Put it online

"Put it online", "my staff should use it from their phones", "with login and a database", "back it up": ask `plan_section` in those words. For an app made from the kit the answer is `online`, the way to Cloudflare in steps, and `pieces: ["server"]` brings the files. Only the kit and the work tracker have one.

1. Say what they get, `costs`, `data` and `notCovered` in a few sentences. They say yes before anything is made on their account.
2. Go through `setup` one step at a time, in their language. `who: "agent"` is yours. `who: "person"` is theirs: say what to press or type, and wait until they saw what `see` says.
3. **No secret passes through you.** The person makes both in a password manager and types them in their own terminal. One came into the chat? They make a new one.
4. `changes` says what is added and touched. All that they changed stays: add our lines to their files, never the other way round.
5. Try it on this computer first, as `prove` says: two people on one record, a backup, and one person stopped.
6. Leave them `care` in their language: how to back up, put back, stop somebody and go back.

## One screen

Name it in `pieces`. It comes with only the files it stands on and no menu of its own: their menu, header and routes stay. Put the line in `piece.use` in their page. Several screens of the same app share their data, so send only the names they do not have yet. Prove it inside their app.

## A piece on their own data

Ask in plain words: "add comments with @mentions to my app", "add quote approval to our CRM", "add booking to our existing app", "add stock tracking to my app". The files come with the first answer, one call for each piece.

1. Read how their app keeps its records and its people before you write anything.
2. Save `files` as they are, in `src/pieces`. Never change them for their data.
3. Write the file in `adapter` anew. It is the only one that knows both sides: `read` says what a record shows, and `onAdd`, `onMove` or `onRead` call their own functions. A file whose name ends in `Rules.ts` holds the rules without a screen: their store or server asks it again before it saves.
4. Change only what `touches.yours` names, and set `--pc-font` to their font and the other `--pc-` values from their colours. Pass their language as `lang`.
5. Do what `prove` says, then tell the person which files are new, which of theirs you changed and why. Without a server nobody else sees it: say so.

## The way to build

"How is this built? I want to make my own product like it" gets `core`: which files stay, which are theirs, what to learn from, and the order of the work. Write `theirs.ts` and one screen of their own, add the pieces it needs, and put a rule of theirs in its own file, as `rule` shows. Without `core` in the answer:

`build` is the order of work, each step with what "done" means; `trade` is what is known of their trade; `learn` names files to read as an example, not to rename into theirs. Their project, their stack and your own judgement come first. Do it in that order, one job whole before the next, with a test that tries to break each line of `never`. A running start is one call away: `screen: { layout: "kit" }`.

## Android and iPhone

A request for a phone app in Kotlin or Swift gets what the app does and its rules, and no React files. When `rules` comes without its code, the first call in `next` brings it. Write the rules file first, with the same checks, then the screens.

## A product: analytics, team chat, docs, support, a SaaS account

1. With `product.directions`: show them in your own words, say which one you would take and why, and let the person choose. They may mix two, or keep only one idea.
2. Call again with the same `intent` and `screen: { layout, name }`. The main screen comes back on sample data. Its rows, steps and words are not read from `screen`: change them in the words and data files it names, and put the questions in `ask` to the person.
3. Make two calls: `make_brand` with the look's arguments (`next` lists them) and their own colour as `brand`, then "core.css and DESIGN.md". Save every file in `files` of both answers. For a second direction in the same project, keep the `core.css` and DESIGN.md you have and take only what is new.
4. `product.screens` are its other screens, one call each. Say what is `missing`, and build that from `build` in the same frame and brand.
