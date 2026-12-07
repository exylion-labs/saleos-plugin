# SaleOS plugin

Adds SaleOS (https://saleos.exylion.ai) to Claude and ChatGPT, in the desktop apps
or the terminal. You sign in with your own SaleOS account.

## Claude Code

Paste these into Claude Code, one at a time:

```text
/plugin marketplace add exylion-labs/saleos-plugin
/plugin install saleos@saleos
```

Type `/reload-plugins`, then `/mcp`, choose saleos and authenticate.

## Codex CLI

Connect Chrome first. Close Codex if it's open, then run this in a terminal:

```text
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest --autoConnect
```

In Chrome, open `chrome://inspect/#remote-debugging` and tick Allow remote
debugging. This gives Codex full control of that Chrome, including its cookies
and saved data. Untick it to turn it off.

Start Codex, type `/plugins`, choose Add Marketplace and enter
`exylion-labs/saleos-plugin`. Choose SaleOS, then Install, and choose Allow in
the browser. SaleOS works in the same session.

## Claude desktop app

In the Code tab, open Plugins, choose Add, then Add marketplace, and enter
`exylion-labs/saleos-plugin`. Choose + next to SaleOS. Start a new session and
say hello, then open Connectors and choose Connect next to SaleOS.

## ChatGPT desktop app

Open Plugins, choose Add, then Add a marketplace, and enter
`exylion-labs/saleos-plugin`. Open the Personal tab, choose + next to SaleOS,
then choose Allow in the browser.

This repository is generated; changes made here are overwritten. All rights
reserved.
