# Motion Builder for Claude

Four small skills and the hosted Motion Builder MCP server, for Claude Code and Claude: pick motion components for a screen, apply your brand, copy and change a component safely, and check the result.

## Before you install

1. Sign in on [motion-builder.pages.dev](https://motion-builder.pages.dev) and ask for MCP access in the MCP dialog. TAIMO approves each person.
2. In the same dialog, make a token and copy it. It starts with `mbt_` and is shown once.

## Install

Install Motion Builder from the Claude plugin directory, or in Claude Code:

```
claude plugin marketplace add sumtaimo/motion-builder-plugin
claude plugin install motion-builder@taimo
```

Claude asks for the token when the plugin is turned on and keeps it in its credential store. Then ask: "Use Motion Builder to list components for a pricing page."

Setup for other tools is in the [repository README](https://github.com/sumtaimo/motion-builder-plugin#readme).

## Licence

The skills are MIT ([LICENSE](LICENSE)). The components themselves stay on the Motion Builder server; you take them one at a time with your token, under the licence on the site.
