# Verify — how and what

Shared by the `verify` skill and the `implement` flow. Every tool ends **verified** (name the
rung reached), **failed** (fix or drop the tool), or **could-not-verify** (state why).
Report case results separately. A skipped case supplies no runtime evidence.

## Run the repo the way it documents itself

Take install, build, lint, format, typecheck and test commands, how to start the app and the
services it needs, and its seeded test accounts from the repo itself: its README, `AGENTS.md` or
contributing guide, package scripts, Makefile, compose files. Take machine facts (which services
are already running, a browser this machine provides) from the machine's own setup notes or the
developer.

## Servers you start

Before starting a server, check its port; if something already listens there, it is the
developer's — choose another port and leave theirs alone.

1. **Start** each dev server, production server and service as its own process-group leader:
   `setsid <start command> > <log> 2>&1 &` (where there is no `setsid`, as on macOS, run `set -m`
   first, then `<start command> > <log> 2>&1 &`). Prefer the framework's binary
   (`node_modules/.bin/next dev -p <port>`) over an npm script wrapper. Record its process-group
   id (`$!`, which `ps -o pgid= -p $!` prints back) and port the moment it starts. Never wrap the
   start in `( … &)` or `nohup … &`: the group id is lost.
2. **Stop** it with `kill -TERM -- -<pgid>`. Wait up to about 10 s for the recorded port to close
   (`lsof -nP -iTCP:<port> -sTCP:LISTEN` prints nothing); if it is still open, send
   `kill -KILL -- -<pgid>`. Confirm the port no longer listens before you build or start the next
   one.

Never stop a process by name or pattern (`pkill -f`, `killall`, `pgrep -f … | xargs kill`, `fuser -k`):
other projects on this machine run servers with the same names. A recorded process that is already
gone, or a port held by a process you did not start, is reported to the developer, never killed.

When the build and the dev server share an output directory (Next.js `.next`), stop the dev server
as above, run the build, then start the production server the same way and record its new group id.
Stop every server you started in cleanup, including after a failed rung.

## Baseline, before your first write

Record whether the repo already typechecks, lints, builds and boots cleanly. Capturing it writes
nothing, so it never waits: start the static half as a background task while the repo is being read,
and record the boot half when the dev server first comes up. A baseline that is already broken is
not your change: report it, leave unrelated code alone, and mark the affected tools
could-not-verify.

## Approved Stage-5 cases

In `implement`, `.webmcp/evals.json` is the approved case inventory, not an instruction to run
Google's optional external tool-selection runner. For each named case with runnable steps, use
the planned page and auth state. Respect ordered steps; independent unordered steps can run in
either order. Call the registered tool with actual arguments from the approved seeded fixture
that satisfy its matchers (such as `$pattern`). Use real prior results for later steps, never
`mockOutput` or its example IDs. If there is no matching fixture, record could-not-verify.
An empty expected call or a case testing only a clarification or tool choice has no direct
runtime check. Mark that part skipped.

Check the runtime contract the case exercises: registered name and scope, accepted arguments,
result shape, actionable failure, page effect, and persisted state. This proves the approved tools
work; it does not claim that a model selected them from the case's conversational messages.

A case that would pay, delete, send, book, touch production, use a real person's data, or cross
another unsafe boundary is **skipped** unless a positively confirmed isolated fixture removes that
effect. Never weaken the case or substitute a harmless action and call it verified.

## The ladder

1. **Static** — every check the repo defines: typecheck, lint, format check, build, and the unit
   tests that cover the files you touched. A check passes on its exit status, with its full output
   read; a crashing linter or a filtered exit is unresolved, not passed. Start a watch-mode
   typechecker as a background task at the first write (once the SDK install has landed, since an
   unresolved SDK import before then is the install in flight), check the files just written as you
   go, and run the full set once after the last write. A new failure from your change → **failed**;
   fix formatting with the repo's own formatter.
2. **Boot** — start the app and its services as a background task (*Servers you start*, above)
   when generation starts, so this rung checks a server that is already up. Load the declared
   pages; no console error that the baseline did not have. Cannot boot while the baseline booted → **failed**; the baseline could not
   boot → **could-not-verify**.
3. **Registration** — on each declared page and auth state (anonymous **and** every signed-in role
   the plan names), list the registered tools once and settle every expectation for that page in
   that pass: each tool is present where it should be, **absent** where it should not be (account
   tools signed out, another role's tools), and gone after its exits (an emptied cart, sign-out).
   Navigation is the expensive unit: one visit per page × auth state, never one per tool. No WebMCP
   surface in the browser → **could-not-verify**.
4. **Read-only invocation** — call each read-only tool with realistic input in the visit that
   listed it, and check both the answer and the page effect. `ask_site` gets a question one of the
   site's pages answers, and one the site does not cover. A plan with no writes ends here.
5. **Writes on seeded data** — only against a positively confirmed local, development or seeded
   environment with a test account, and with the developer's go-ahead (the approved plan's
   Verification line counts). Confirm the **persisted** change by reading it back (the list, the
   record, a count), never by a 2xx or a navigation alone. For a handoff, confirm the visitor lands
   on the handoff step with their choices kept, and never drive the card or credential step. No
   confirmed isolated environment → **skipped** when the effect would be unsafe, otherwise
   **could-not-verify** when only the environment is missing.

## The browser

Drive the browser exactly as the `verify` skill's *The browser* section says: the pinned
`chrome-devtools` command through npx, one session id for the whole ladder, launch or attach, and
`stop` in cleanup. Use only that isolated session, or the attached dedicated test browser: no
`sudo`, system package manager or personal Chrome profile. A startup failure keeps its exact cause
and follows that section's *No browser* rule.

## Report

A per-case and per-tool table: the state, rung reached, and evidence. Restate skipped and
could-not-verify cases and the user-agent journeys that need developer wiring. In `implement`, this
table goes into the requested handoff or PR body.
