# Motion Builder plugin

This package includes five small skills, one builder agent for Claude Code, and tool-specific setup for the hosted Motion Builder MCP server. How MCP connects depends on your tool; follow the install steps below.

## What is inside

| Part | What it does |
| --- | --- |
| MCP setup | Claude Code and Antigravity connect through the plugin. Codex uses the setup from the MCP dialog, and other tools configure MCP separately. Your tool keeps the token; it is never written in these files. |
| `skills/motion-builder-guide` | Start here: the seven core rules, which skill does what, what Motion Builder cannot do, and what to do when the server refuses. |
| `skills/motion-builder-pick` | Brings a whole working app for a business (clinic, guest house, school, café, office, a team's work tracker and more) with its rules, plans a screen or finds one effect, and reads the real props. Makes a background in your colour, and writes one clip (a moving logo, taps on your app) as a link you open to save the MP4. |
| `skills/motion-builder-brand` | Makes your palette, type, logo mark and sounds, and puts them on the components. |
| `skills/motion-builder-video` | Makes a video project (explainer, promo, logo reveal, social short, app demo) as a folder with tracks, layers, captions in Khmer and English and sound, and a link you open in the Editor to save the MP4. Designs its own motion (layers on keys with easing, a camera) and product demos over a screen recording. |
| `skills/motion-builder-own` | Copies a component, changes it safely, updates an edited copy without losing your changes, and checks the result. |
| `agents/mb-builder` | Claude Code only: builds a page, a screen or an app with the whole chain in its own context and sends back the files it wrote, the check results and what it could not check. Other tools use the skills. |
| `rules/AGENTS.md` | The same seven rules, always on in Antigravity. |
| `evals/evals.json` | Twenty real requests, in English and Khmer, the skills are checked against. |

Your tool loads a skill when your request fits its description. The server sends the seven core rules to every connected tool as well, so the rules hold even before a skill loads.

## Before you install

1. Sign in on the Motion Builder site and ask for MCP access in the MCP dialog. It is turned on at once, or after we read the request.
2. In the same dialog, make a token and copy it. It is shown once.

## Install in your tool

The plugin is published at [github.com/sumtaimo/motion-builder-plugin](https://github.com/sumtaimo/motion-builder-plugin).

| Tool | Command | Token |
| --- | --- | --- |
| Claude Code | `claude plugin marketplace add sumtaimo/motion-builder-plugin`, then `claude plugin install motion-builder@taimo` | Claude Code asks for it when the plugin is turned on and keeps it in its credential store. |
| Antigravity | `agy plugin install https://github.com/sumtaimo/motion-builder-plugin` | Set `MB_MCP_TOKEN` when Antigravity asks; the plugin stays off until it is set. |
| Codex | `codex plugin marketplace add sumtaimo/motion-builder-plugin`, then install Motion Builder from the plugin list | Codex gets the skills from the plugin. Connect the server with the Codex setup from the MCP dialog (`~/.codex/config.toml`). |
| Other tools | Copy the five folders in `skills/` into your tool's skills folder | Connect the server with the setup from the MCP dialog. |

No GitHub access? On the Skills tab of the site, open "Motion Builder for your app" and download the same plugin as a ZIP (signed in). Unzip it into a folder you keep, for example `~/.motion-builder/motion-builder-client`, and use that folder path in the commands above.

Then ask your tool: "Use Motion Builder to list components for a pricing page."

## Three requests to try

- "Use Motion Builder to make a management app for my clinic: two doctors, open 7:00 to 18:00."
- "Add a payroll screen to our office app with Motion Builder."
- "Put our colour #0F766E and our logo on the Motion Builder components in this project."

## Update an older plugin

The server is always the newest, so the tools and their answers need nothing from you. The five skills are files on your computer: update them when your tool says a newer plugin is out. Your token stays.

| Tool | Command |
| --- | --- |
| Claude Code | `claude plugin marketplace update taimo`, then `claude plugin update motion-builder@taimo`, then start it again. To have this done for you: `/plugin`, Marketplaces, `taimo`, turn on auto-update. |
| Codex | `codex plugin marketplace upgrade taimo`, then start a new session. |
| Antigravity | Run the install command again. It replaces the old plugin. |
| ZIP or other tools | Download the ZIP again from the Skills tab and copy the five folders over the old ones. |

## Keep the rules in your project (Claude Code and Codex)

Claude Code and Codex do not load a plugin's own rules file. The guide skill offers once to add a short Motion Builder block to your project's `AGENTS.md` (the MCP dialog copies the same block). Only that block is added; the rest of the file stays as it is.

## When something goes wrong

- **The token has ended or is not valid any more:** each token works for 90 days. Make a new token in the MCP dialog and set it again in your tool (Claude Code: `/plugin configure motion-builder@taimo`; Antigravity: the plugin's settings).
- **A limit is reached:** your tool stops and tells you when it comes back. The day's limits start again at midnight UTC, Free's monthly calls on the 1st, and a pass's calls every 30 days from the day it began; the Pricing page on the site lists each plan's limits. After the code limit, search and props still work, and copying by hand on the site always does.

## សង្ខេបជាភាសាខ្មែរ

Plugin នេះមានការរៀបចំ MCP និង skill ៥។ ចូលគណនី ស្នើសុំ MCP បង្កើត token ទាញយក plugin ពីផ្ទាំង Skills ហើយធ្វើតាមវិធីដំឡើងរបស់ឧបករណ៍អ្នក។ បញ្ចូល token តាមការកំណត់របស់ឧបករណ៍ ហើយកុំដាក់វាក្នុងឯកសារ plugin។

## Licence

This plugin is MIT (see `LICENSE`). The components you copy through the server are covered by the Motion Builder component licence instead: use and change them in your own projects and your clients' finished products, but do not republish them on their own.
