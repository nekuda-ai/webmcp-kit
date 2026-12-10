---
name: verify
description: Check that a locally running site's WebMCP tools register and execute correctly. Use to verify WebMCP tools, confirm document.modelContext tools appear on the right pages and auth states, or test @nekuda/webmcp-sdk tools in a browser.
argument-hint: "[base URL of the running site]"
---

# WebMCP Kit — verify

Runtime check that a site's WebMCP tools register and work. Runs standalone, and is the ladder the `implement` skill uses in its verify step.

## Before you start
- The site must run locally. Start it, its services and its seeded test accounts the way the repo documents (README, `AGENTS.md` or contributing guide, package scripts); take machine facts, such as a browser this machine already runs, from its setup notes or the developer.
- Drive the browser as *The browser* below says. Its *No browser* rule says what to do when that browser is not there.

## The browser

The ladder runs on Google's Chrome DevTools command, `chrome-devtools`, from the pinned `chrome-devtools-mcp@1.10.1`, run through npx (Node 20.19+, 22.12+ or 23+). This kit ships no browser driver of its own. Choose one session id once, made of hex digits and hyphens only (a UUID, for example from `uuidgen`; the command refuses any other character), and pass that same literal value to every command of the ladder: each command may run in a new shell. Run every command in full with a minimal environment, so the fetched package sees no tokens:

```sh
env -i PATH="$PATH" HOME="$HOME" npx --yes --package=chrome-devtools-mcp@1.10.1 -- chrome-devtools start --headless=true --isolated=true --category-experimental-webmcp=true --chrome-arg=--enable-features=WebMCP --performance-crux=false --usage-statistics=false --redact-network-headers=true --sessionId=<session id>
env -i PATH="$PATH" HOME="$HOME" npx --yes --package=chrome-devtools-mcp@1.10.1 -- chrome-devtools new_page "<local URL>" --output-format=json --sessionId=<session id>
env -i PATH="$PATH" HOME="$HOME" npx --yes --package=chrome-devtools-mcp@1.10.1 -- chrome-devtools list_webmcp_tools <pageId> --output-format=json --sessionId=<session id>
env -i PATH="$PATH" HOME="$HOME" npx --yes --package=chrome-devtools-mcp@1.10.1 -- chrome-devtools execute_webmcp_tool <pageId> <toolName> --input '<JSON object>' --output-format=json --sessionId=<session id>
env -i PATH="$PATH" HOME="$HOME" npx --yes --package=chrome-devtools-mcp@1.10.1 -- chrome-devtools stop --sessionId=<session id>
```

`take_snapshot`, `list_console_messages` and `list_network_requests` take the same form as `list_webmcp_tools`. On Windows, run the same `npx` command from PowerShell with only `PATH` and the user profile variables set. Behind a proxy or a private certificate authority, also pass the machine's proxy and `NODE_EXTRA_CA_CERTS` variables through `env -i`.

- **Launch.** `start` runs one isolated, headless Chrome with WebMCP turned on, usage statistics and CrUX off, and network headers redacted. It needs an installed Chrome 150+; pass `--executable-path=<path>` to `start` when it is not the default Chrome.
- **Attach.** When the machine's setup notes name a dedicated test browser that already runs, is WebMCP-capable and exposes the Chrome DevTools Protocol (a remote, CI or headless machine, often with no Chrome to launch; some name it in `WEBMCP_BROWSER_URL`), `start` takes `--browserUrl=<endpoint> --category-experimental-webmcp=true --performance-crux=false --usage-statistics=false --redact-network-headers=true --sessionId=<session id>` and no other flags, and every other command is the same. Point it only at that dedicated test browser, never the developer's own browser or profile: state-changing calls run in whatever session it holds.
- **Drive.** Use JSON output for page and tool commands, batch the ladder by page, and read the console and network.
- **Failure.** If `start` fails, keep its exact Node/npm, download, missing-Chrome, shared-library, or launch error for the report, then follow *No browser*. Never use `sudo`, a system package manager, or a normal Chrome profile. After an interrupted run, `stop` before one retry. Always stop the session and every server you started in cleanup, including after a failed rung (the `implement` skill's `verify.md` → *Servers you start*).
- **No browser.** When the command cannot give you a browser, solve it the way a developer on the team would. Use a WebMCP-capable browser this session already has (a browser tool of the host, or a test browser the setup notes name), under the same rule as *Attach*. If there is none, ask the developer: they can install Chrome, point to one, or tell you to go on without. With nobody to ask, or when they say to go on, prove what you can another way, such as the repo's unit tests on the tool handlers and a static read of each registration against its declared pages. Report those tools **could-not-verify**, with what you proved and how: a check without a browser never makes a tool **verified**.

## Ladder
1. **Boot.** Site starts; the baseline page renders; no *new* console errors versus a clean load.
2. **Discover.** On each declared page and auth state — check anonymous **and** signed-in where relevant — list the registered tools. Confirm each tool appears where it should, is **absent** where it should not (logged-out account tools, wrong-role tools), and unregisters on its declared exits (empty cart, logout). Navigation is the expensive unit: visit each page × auth state **once** and settle every tool's expectations for that page in that single pass — never one navigation per tool.
3. **Invoke read-only.** Call read-only tools with sample inputs; check the returned data **and** the visible ui_effect. Batch by page: invoke a page's tools in the visit that discovered them.
4. **Invoke state-changing.** Only against a positively confirmed local, development or seeded environment, with an explicit go-ahead; production and third-party services stay untouched. Confirm the persisted change by reading it back, never by a 2xx alone. A handoff tool is verified by the visitor landing on the handoff step with their choices kept; the card or credential step stays the visitor's. No safe way to invoke → report could-not-verify.

## Report — one state per tool
- **verified** — registered and invoked as declared (note the rung reached).
- **failed** — did not register or errored; must be fixed or dropped, never shipped.
- **could-not-verify** — not proven in a browser (no browser, or no safe way to invoke); ships flagged, with what was proven another way.

Print a per-tool table and restate any could-not-verify items.
