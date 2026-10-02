## Part 1: Architectural Style

**Verdict: a hybrid — layered at the package level, event-driven inside the browser layer, and
client-server at both outer edges.**

browser-use has no `controllers/`, `views/`, `routes/` or `repositories/` anywhere under
`browser_use/`, so it is neither MVC nor a repository-style layout. It is split by capability
instead: `agent/` decides what to do next, `tools/` carries those decisions out, `browser/` runs the
browser, `dom/` reads the page, and `llm/` talks to AI providers. Counting every
`from browser_use.<package>` import shows the dependencies running consistently downward through
those packages, with no shipped code importing back up a layer. Inside `browser/` the style changes:
components talk through a `bubus.EventBus` rather than calling each other. At the edges the project
is client-server twice over, once to a separate Chrome process and once to each AI provider's API.

### Evidence

| Claim | Where I found it |
|---|---|
| Layered, top down | `agent` imports `llm` 15×, `browser` 8×, `dom` 5×, `tools` 3×; `tools` imports `browser` 7× and `dom` 4×; `browser` imports `dom` 9× |
| Nothing imports back up | `dom/service.py:29` and `actor/page.py` import `BrowserSession` only inside `if TYPE_CHECKING:`; the only `llm` → `agent` imports are in `browser_use/llm/tests/` |
| Event-driven browser layer | `Tools` dispatches `ClickElementEvent` without naming a handler (`tools/service.py:731`); 15 watchdogs in `browser/watchdogs/` subscribe by method name, e.g. `DefaultActionWatchdog.on_ClickElementEvent` (`default_action_watchdog.py:337`) |
| Client-server edges | `cdp-use` sends JSON-RPC over a websocket to Chrome; each package under `llm/` calls a vendor HTTP API |

> **Where it isn't textbook:** the layering is a convention, not something enforced. There are no
> port or interface packages between layers, `agent/` reaches past `tools/` to import `browser/` and
> `dom/` directly, and one real cycle exists between `BrowserSession` and the watchdogs, which
> Part 4 documents.
