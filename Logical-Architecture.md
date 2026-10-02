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

## Part 2: Logical Architecture Diagram

Every box is a real directory or module in the repository. Solid arrows point from the package that
imports to the package it imports. Dashed arrows are either imports that skip a layer, or calls that
leave the codebase.

```mermaid
flowchart TD
    subgraph entry["Entry points"]
        EX["examples/"]
        CLI["browser_use/cli.py<br/>browser_use/skill_cli/"]
        MCP["browser_use/mcp/<br/>server.py, client.py"]
    end

    subgraph decide["Decision layer"]
        AG["browser_use/agent/<br/>service.py (Agent), views.py"]
        MM["browser_use/agent/message_manager/<br/>service.py (MessageManager)"]
    end

    subgraph act["Action layer"]
        TO["browser_use/tools/<br/>service.py (Tools), registry/"]
    end

    subgraph browser["Browser layer"]
        BS["browser_use/browser/<br/>session.py (BrowserSession), events.py, profile.py"]
        WD["browser_use/browser/watchdogs/<br/>15 watchdog classes"]
        AC["browser_use/actor/<br/>page.py, mouse.py, element.py"]
    end

    subgraph page["Page layer"]
        DOM["browser_use/dom/<br/>service.py (DomService), views.py, serializer/"]
    end

    subgraph model["Model layer"]
        LLM["browser_use/llm/<br/>base.py (BaseChatModel)"]
        PROV["browser_use/llm/google, anthropic,<br/>openai, deepseek, ... (14 providers)"]
    end

    subgraph shared["Cross-cutting, used by every layer"]
        CFG["config.py, logging_config.py,<br/>observability.py, utils.py"]
        TOK["browser_use/tokens/"]
        FS["browser_use/filesystem/"]
        TEL["browser_use/telemetry/"]
    end

    subgraph outside["Outside the codebase"]
        BUS["bubus.EventBus"]
        CDP["cdp-use over a websocket<br/>to Chrome"]
        API["provider HTTP APIs"]
    end

    EX --> AG
    CLI --> AG
    MCP --> AG
    AG --> MM
    AG --> TO
    AG --> LLM
    TO --> BS
    TO --> DOM
    BS --> WD
    BS --> AC
    BS --> DOM
    WD --> DOM
    LLM --> PROV
    AG -. also imports directly .-> BS
    AG -. also imports directly .-> DOM
    AG -.-> shared
    BS -.-> shared

    WD -. publishes and handles events on .-> BUS
    BS -. drives .-> CDP
    PROV -. calls .-> API
```

### How to read it

- **Every arrow points down a layer**, except the two dashed ones labelled "also imports directly".
  Those mark where `agent/` reaches past `tools/` straight into `browser/` and `dom/`.
- **The browser layer is where the style changes.** `BrowserSession` and the watchdogs don't call
  each other directly; they pass events through `bubus.EventBus`.
- **Nothing in the model layer points back up.** `llm/` depends only on the cross-cutting modules
  and on the provider APIs, which is what makes swapping providers cheap.
- **Source:** `docs/architecture.md`, rendered copy at `docs/architecture.png`.


