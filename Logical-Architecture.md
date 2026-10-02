## Part 1: Architectural Style

browser-use is a hybrid: **layered at the package level, event-driven inside the browser layer, and
client-server at its two outer boundaries**. The top-level `browser_use/` directory has no
`controllers/`, `views/`, `routes/` or `repositories/`, so it isn't MVC or a repository-style
layout. It is split by capability instead: `agent/` decides, `tools/` carries decisions out,
`browser/` runs the browser, `dom/` reads the page, and `llm/` talks to AI providers. Counting
`from browser_use.<package>` imports shows the dependency direction is consistently downward:
`agent` imports `llm` 15 times, `browser` 8, `dom` 5 and `tools` 3; `tools` imports `browser` 7
times and `dom` 4; `browser` imports `dom` 9 times. The arrows that appear to point back up are not
real: `dom/service.py:29` and `actor/page.py` import `BrowserSession` only inside
`if TYPE_CHECKING:`, and the only `llm` to `agent` imports are in `browser_use/llm/tests/`. Inside
the browser layer the style changes to event-driven: `BrowserSession` owns a `bubus.EventBus`,
`Tools` dispatches a `ClickElementEvent` without naming a handler (`tools/service.py:731`), and 15
watchdog classes in `browser/watchdogs/` subscribe by method name, such as
`DefaultActionWatchdog.on_ClickElementEvent` (`default_action_watchdog.py:337`). At the edges it is
client-server twice over: `cdp-use` sends JSON-RPC over a websocket to a separate Chrome process,
and each provider package under `llm/` calls a vendor's HTTP API. The layering is a convention
rather than something enforced: there are no port or interface packages between layers, and one
genuine cycle exists between `BrowserSession` and the watchdogs, documented in Part 4.


