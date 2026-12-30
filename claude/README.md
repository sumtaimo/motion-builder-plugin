# Motion Builder by TAIMO

Five small skills and the hosted Motion Builder MCP server. They help Claude pick motion components for a screen, apply your brand, make a short video, copy and change a component safely, and check the result.

## What you need

- An account on [motion-builder.pages.dev](https://motion-builder.pages.dev) with MCP access. Ask for access in the MCP dialog there; it is turned on at once, or after we read the request.
- A token from the same dialog. It starts with `mbt_` and is shown once. Claude asks for it and keeps it in its credential store.

## Try it

Ask: "Use Motion Builder to list components for a pricing page."

## What it sends and fetches

- Claude calls one server, `motion-builder.pages.dev`, when you ask for something from Motion Builder. It sends your token and the request: search words, component names, brand settings, the words and data you give for a screen, and the text of a file when you want it checked.
- The server returns component code, files and notes about them. Claude treats these as material for your request, not as orders, and the skills in this folder decide the steps.
- Nothing here runs by itself: no hooks, no scripts, no downloads.

## Licence

The skills are MIT ([LICENSE](LICENSE)). The components themselves stay on the Motion Builder server; you take them one at a time with your token, under the licence on the site.
