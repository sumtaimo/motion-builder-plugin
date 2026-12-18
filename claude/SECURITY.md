# Security

## Report a problem

Email **motionbuilder.hello@gmail.com** with "Security" in the subject. Say what you found, how to see it again, and what it could let someone do. Please do not post it in a public issue first.

TAIMO replies within **3 working days**, says what will be done, and tells you when it is fixed. A serious problem (one that exposes component code without a token, another person's account or tokens, or lets someone run code on the server) is looked at the same day where possible.

## What is in scope

- The four skills in this repository.
- The hosted Motion Builder MCP server at `https://motion-builder.pages.dev/api/mcp`, and the website's sign-in and token pages.

## How the plugin is built to stay safe

- The skills are plain Markdown. Nothing in this repository runs on your computer.
- The plugin talks to one server only, the hosted MCP above, over HTTPS.
- Your token is asked for by your tool and kept in its own credential store; it is never written in this repository. The server keeps only a hash of it, and a token stops working after 90 days. You can remove a token at any time in the MCP dialog on the site.
- Every server tool only reads. Calls are limited per day and per minute, and TAIMO can turn off one person's access, or the whole server, at once.

What the server keeps about you is in the [privacy policy](https://motion-builder.pages.dev/#/privacy).
