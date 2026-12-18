# Motion Builder plugin

This package includes four small skills and tool-specific setup for the hosted Motion Builder MCP server. How MCP connects depends on your tool; follow the install steps below.

## What is inside

| Part | What it does |
| --- | --- |
| MCP setup | Claude Code and Antigravity connect through the plugin. Codex uses the setup from the MCP dialog, and other tools configure MCP separately. Your tool keeps the token; it is never written in these files. |
| `skills/motion-builder-guide` | Start here: the seven core rules, which skill does what, what Motion Builder cannot do, and what to do when the server refuses. |
| `skills/motion-builder-pick` | Plans a screen or finds one effect, and reads the real props. |
| `skills/motion-builder-brand` | Puts your colours, type and logo on the components. |
| `skills/motion-builder-own` | Copies a component, changes it safely, updates an edited copy without losing your changes, and checks the result. |
| `rules/AGENTS.md` | The same seven rules, always on in Antigravity. |
| `evals/evals.json` | Five real requests the skills are checked against. |

Your tool loads a skill when your request fits its description. The server sends the seven core rules to every connected tool as well, so the rules hold even before a skill loads.

## Before you install

1. Sign in on the Motion Builder site and ask for MCP access in the MCP dialog. TAIMO approves each person.
2. In the same dialog, make a token and copy it. It is shown once.

## Install in your tool

The plugin is published at [github.com/sumtaimo/motion-builder-plugin](https://github.com/sumtaimo/motion-builder-plugin).

| Tool | Command | Token |
| --- | --- | --- |
| Claude Code | `claude plugin marketplace add sumtaimo/motion-builder-plugin`, then `claude plugin install motion-builder@taimo` | Claude Code asks for it when the plugin is turned on and keeps it in its credential store. |
| Antigravity | `agy plugin install https://github.com/sumtaimo/motion-builder-plugin` | Set `MB_MCP_TOKEN` when Antigravity asks; the plugin stays off until it is set. |
| Codex | `codex plugin marketplace add sumtaimo/motion-builder-plugin`, then install Motion Builder from the plugin list | Codex gets the skills from the plugin. Connect the server with the Codex setup from the MCP dialog (`~/.codex/config.toml`). |
| Other tools | Copy the four folders in `skills/` into your tool's skills folder | Connect the server with the setup from the MCP dialog. |

No GitHub access? On the Skills tab of the site, open "Motion Builder for your app" and download the same plugin as a ZIP (signed in). Unzip it into a folder you keep, for example `~/.motion-builder/`, and use that folder path in the commands above.

Then ask your tool: "Use Motion Builder to list components for a pricing page."

## Keep the rules in your project (Claude Code and Codex)

Claude Code and Codex do not load a plugin's own rules file. The guide skill offers once to add a short Motion Builder block to your project's `AGENTS.md` (the MCP dialog copies the same block). Only that block is added; the rest of the file stays as it is.

## When something goes wrong

- **The token has ended or is not valid any more:** each token works for 90 days. Make a new token in the MCP dialog and set it again in your tool (Claude Code: turn the plugin off and on; Antigravity: the plugin's settings).
- **The daily limit is reached:** your tool stops and tells you when it resets. After the code limit, search and props still work.

## សង្ខេបជាភាសាខ្មែរ

Plugin នេះមានការរៀបចំ MCP និង skill ៤។ ចូលគណនី ស្នើសុំ MCP បង្កើត token ទាញយក plugin ពីផ្ទាំង Skills ហើយធ្វើតាមវិធីដំឡើងរបស់ឧបករណ៍អ្នក។ បញ្ចូល token តាមការកំណត់របស់ឧបករណ៍ ហើយកុំដាក់វាក្នុងឯកសារ plugin។

## Licence

This plugin is MIT (see `LICENSE`). The components you copy through the server are covered by the Motion Builder component licence instead: use and change them in your own projects and your clients' finished products, but do not republish them on their own.
