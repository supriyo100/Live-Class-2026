# `recipebox_fastmcp.py` — Line-by-Line Walkthrough

A detailed explanation of the FastMCP version of the RecipeBox server. Read
[`README.md`](README.md) first for the big-picture comparison with the
low-level SDK version; this file goes deep on **this one script**.

---

## 1. What this file is

An **MCP server**. That means: a program that speaks the *Model Context
Protocol* over some transport (here, stdin/stdout) so that an MCP **client** —
Claude Desktop, Cursor, the MCP Inspector, a LangChain agent, your own Python
code — can discover and call the capabilities it exposes.

MCP servers expose three kinds of things, and this file has one of each:

| Primitive | What it is | Who triggers it | In this file |
|---|---|---|---|
| **Tool** | A function the *model* decides to call | The LLM | `list_recipes`, `get_recipe`, `search_recipes` |
| **Resource** | Read-only data addressed by a URI | The *app / user* attaches it as context | `reciepe://tags` |
| **Prompt** | A reusable prompt template | The *user* picks it from a menu | `plan_weekly_meals` |

The whole server is ~40 lines of real code because **FastMCP generates the
protocol plumbing from ordinary Python functions**: type hints become JSON
Schema, docstrings become descriptions, function names become tool names.

---

## 2. The code, section by section

### 2.1 The docstring (lines 1–9)

```python
"""
RecipeBox -- the EXACT same server as recipebox_lowlevel.py, rebuilt with
the standalone `fastmcp` package. ...
Install: pip install fastmcp
Run:     python3 recipebox_fastmcp.py    (or: fastmcp dev recipebox_fastmcp.py)
Inspect: uv run fastmcp dev recipebox_fastmcp.py
"""
```

Just documentation. Two things are out of date for *this* machine and
fastmcp **4.x** — see [§5 Running it](#5-running-it-on-windows--fastmcp-4x).

### 2.2 The import (line 10)

```python
from fastmcp import FastMCP
```

`fastmcp` is the **standalone** FastMCP package (by Prefect), *not* the
`mcp.server.fastmcp` class bundled inside the official `mcp` SDK. They have
similar APIs but are separate packages with separate version numbers. This
project pins the standalone one in `Agent_3.0/pyproject.toml`.

### 2.3 The data (lines 12–16)

```python
RECIPES = {
    1: {"title": "Weeknight Pasta",      "minutes": 20,  "tags": ["quick", "vegetarian"]},
    2: {"title": "Slow-Roasted Chicken", "minutes": 150, "tags": ["sunday", "meat"]},
    3: {"title": "Five-Minute Salsa",    "minutes": 5,   "tags": ["quick", "vegan"]},
}
```

An in-memory "database". Keys are integer recipe ids; values are plain dicts.
There is no persistence — restart the server and it's the same three recipes.
In a real server this would be a DB query, an HTTP call, a file read, etc. —
the MCP layer doesn't care.

### 2.4 Creating the server (line 18)

```python
mcp = FastMCP("RecipeBox")
```

This one object *is* the server. `"RecipeBox"` is the server name that clients
see during the `initialize` handshake (the Inspector shows it in the top bar).
Everything after this line is *registering* things onto `mcp`; nothing runs
until `mcp.run()` at the bottom.

### 2.5 Tool 1 — `list_recipes` (lines 21–24)

```python
@mcp.tool
def list_recipes() -> list[dict]:
    """List every recipe in the box, with id and title only."""
    return [{"id": k, "title": v["title"]} for k, v in RECIPES.items()]
```

What `@mcp.tool` does with this function:

| Python thing | Becomes (in `tools/list`) |
|---|---|
| function name `list_recipes` | `"name": "list_recipes"`, `"title": "List Recipes"` |
| docstring | `"description": "List every recipe in the box, ..."` |
| no parameters | `"inputSchema": {"type": "object", "properties": {}}` |
| return hint `list[dict]` | `"outputSchema": {"result": {"type": "array", "items": {...}}}` |

Notice the output schema wraps the list in a `{"result": ...}` object — that's
the `x-fastmcp-wrap-result: true` you saw in the Inspector. MCP structured
output must be a JSON *object* at the top level, so FastMCP wraps non-object
return types for you.

The body deliberately returns only `id` + `title`: a "cheap" listing tool so
the model can see what exists without pulling every field.

### 2.6 Tool 2 — `get_recipe` (lines 27–32)

```python
@mcp.tool
def get_recipe(recipe_id: int) -> dict:
    """Get the full detail for one recipe by id."""
    if recipe_id not in RECIPES:
        raise ValueError(f"No recipe with id {recipe_id}")
    return RECIPES[recipe_id]
```

New things here:

- **A typed parameter.** `recipe_id: int` becomes
  `"properties": {"recipe_id": {"type": "integer"}}, "required": ["recipe_id"]`.
  FastMCP validates incoming arguments against this *before* calling your
  function — if a client sends `"recipe_id": "abc"` your code never runs; the
  client gets a validation error.
- **Raising an exception.** `raise ValueError(...)` does *not* crash the
  server. FastMCP catches it and returns an MCP tool result with
  `isError: true` and the message as text. The model then sees "No recipe with
  id 99" and can recover (e.g. call `list_recipes` first). This is the correct
  way to signal a tool failure.
- **Return type `dict`** → `"outputSchema": {"type": "object"}`, no wrapping
  needed since a dict already is an object.

### 2.7 Tool 3 — `search_recipes` (lines 35–39)

```python
@mcp.tool
def search_recipes(tag: str) -> list[dict]:
    """Search recipes by a single tag, e.g. 'quick' or 'vegetarian'."""
    return [{"id": k, **v} for k, v in RECIPES.items() if tag in v["tags"]]
```

- `tag: str` → `{"tag": {"type": "string"}}`, required.
- `{"id": k, **v}` merges the id *into* the recipe dict so each hit is
  self-contained (`{"id": 1, "title": ..., "minutes": ..., "tags": [...]}`).
- The docstring's *"e.g. 'quick' or 'vegetarian'"* is not decoration — it is
  the only hint the LLM gets about what valid tags look like. Docstrings are
  prompt engineering here.
- Matching is exact and case-sensitive (`"Quick"` finds nothing). An empty
  result is a normal, non-error response.

### 2.8 A resource — `reciepe://tags` (lines 41–49)

```python
VALID_TAGS = ["quick", "vegeterian", "sunday", "meat", "vegan"]

@mcp.resource("reciepe://tags")
def valid_tags() -> list[str]:
    """Return a list of all valid tags for reciepes"""
    return VALID_TAGS
```

A **resource** is data the *client application* can read and inject into the
model's context, addressed by a URI. Unlike a tool, the model doesn't "call"
it — the user/app attaches it (in the Inspector: **Resources** tab → click it
→ **Read Resource**).

- The URI scheme (`reciepe://`) is arbitrary; you invent it. It just has to be
  a valid URI.
- The return value is serialized to JSON and served as `text/plain` /
  `application/json` content.
- This is a *static* resource (no parameters). FastMCP also supports resource
  *templates* like `"reciepe://{recipe_id}"` where `{recipe_id}` becomes a
  function argument.

> ⚠️ **Two typos worth fixing** (they don't break anything, but they'll bite
> later): the list says `"vegeterian"` while `RECIPES` uses `"vegetarian"`,
> so a model that reads this resource and then searches with the tag it was
> told about gets zero results. And the scheme is `reciepe://` rather than
> `recipe://`. Neither is a bug in FastMCP — just data.

### 2.9 A prompt — `plan_weekly_meals` (lines 51–54)

```python
@mcp.prompt
def plan_weekly_meals() -> str:
    """Plan a weeks worth of meals, using receipies from the box"""
    return "I will plan a weeks worth of meals"
```

A **prompt** is a server-provided prompt template that the *user* selects
(slash-command style in Claude Desktop; **Prompts** tab in the Inspector).
Returning a `str` produces a single `user` message with that text.

Right now the body is a placeholder. A useful version would return the actual
instructions, e.g.:

```python
return (
    "Plan seven dinners using only recipes from the box. "
    "First call list_recipes, then get_recipe for each candidate, "
    "and keep total cooking time under 5 hours for the week."
)
```

Prompts can also take arguments (`def plan(days: int)`) which become a form
the user fills in before the prompt is sent.

### 2.10 The entry point (lines 57–58)

```python
if __name__ == "__main__":
    mcp.run()
```

`mcp.run()` with no arguments = **stdio transport**: the server reads
JSON-RPC messages from stdin and writes responses to stdout. That's why:

- running it directly in a terminal looks like it "hangs" — it's waiting for a
  client to talk to it on stdin;
- the server must **never `print()` to stdout** — that would corrupt the
  protocol stream. FastMCP's banner and logs go to *stderr* for exactly this
  reason. Use `logging` or `print(..., file=sys.stderr)` for debugging.

Other transports are one argument away: `mcp.run(transport="http", port=8000)`
serves the same tools over HTTP for remote clients.

The `if __name__` guard matters: `fastmcp dev inspector` and `fastmcp run`
*import* this file to find the `mcp` object and start it themselves, so the
guard prevents a double start.

---

## 3. What actually happens on the wire

When the Inspector connects, this is the sequence (all JSON-RPC 2.0 over stdio):

```
Client ──initialize──────────────▶ Server   (names, versions, capabilities)
Client ◀─────────────────initialize result─ Server   ("RecipeBox", has tools/resources/prompts)
Client ──notifications/initialized─▶ Server

Client ──tools/list───────────────▶ Server
Client ◀──────────3 tool definitions─ Server   (the JSON you saw in the Inspector)

Client ──tools/call {name: "search_recipes", arguments: {tag: "quick"}}──▶ Server
                                            FastMCP validates args → calls search_recipes("quick")
Client ◀── {content: [{type:"text", text:"[...]"}], structuredContent: {result: [...]}} ─ Server
```

`tools/call` returns **both** a text rendering (for clients that only understand
text) and `structuredContent` matching the `outputSchema` (for clients that
want typed data). You wrote neither — FastMCP derived both from the return value.

---

## 4. FastMCP vs the low-level SDK, on this exact file

| Concern | `recipebox_lowlevel.py` | `recipebox_fastmcp.py` |
|---|---|---|
| Describe tools | Hand-written `types.Tool(...)` with JSON Schema, ~25 lines | Type hints + docstring, 0 extra lines |
| Route a call to code | Manual `if name == ... elif ...` chain | Function name *is* the route |
| Validate arguments | You don't (or you write it) | Automatic, from the schema |
| Return a result | Wrap in `[types.TextContent(...)]` yourself | Just `return` |
| Handle errors | Exception escapes → protocol error | Caught → `isError: true` result |
| Structured output | Not provided | `outputSchema` + `structuredContent` for free |
| Start the server | `asyncio.run(main())` + `stdio_server()` context manager | `mcp.run()` |
| Resources / prompts | More handlers to register by hand | One decorator each |
| Async | Everything must be `async def` | Sync *or* async functions both work |

Same tools, same behaviour, verifiably identical `tools/list` output.

---

## 5. Running it (on Windows / fastmcp 4.x)

Everything below assumes you're in `E:\Live-Class-2026\Agent_3.0`, whose
`.venv` has `fastmcp` and `mcp` installed. The docstring's `python3` and
`fastmcp dev <file>` forms are Mac/Linux and fastmcp-3.x respectively.

**Run as a raw stdio server** (it will sit and wait — that's correct):

```powershell
uv run python "..\Complete MCP\MCP-Precoded\recipebox_fastmcp.py"
```

**Open it in the MCP Inspector** (the useful way):

```powershell
uv run fastmcp dev inspector --inspector-version latest "..\Complete MCP\MCP-Precoded\recipebox_fastmcp.py"
```

- `dev inspector` — in fastmcp 4.x `dev` is a command *group*; `inspector` is
  the subcommand.
- `--inspector-version latest` — otherwise fastmcp 4.0.x launches the
  deprecated Inspector v1.
- `--reload` is on by default: edit the `.py`, save, then **Disconnect /
  Connect** in the UI to see changes.
- `Ctrl+C` stops it. If a restart says *port in use*, something stale is still
  holding 6274/6275/6277:

  ```powershell
  Get-NetTCPConnection -LocalPort 6274,6275,6277,6278 -ErrorAction SilentlyContinue |
      ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
  ```

**Call it from Python without any UI** (handy for tests):

```python
import asyncio
from pathlib import Path
from fastmcp import Client

async def main():
    async with Client(Path(r"E:\Live-Class-2026\Complete MCP\MCP-Precoded\recipebox_fastmcp.py")) as c:
        print([t.name for t in await c.list_tools()])
        r = await c.call_tool("search_recipes", {"tag": "quick"})
        print(r.content[0].text)

asyncio.run(main())
```

Expected output:

```
['list_recipes', 'get_recipe', 'search_recipes']
[{"id":1,"title":"Weeknight Pasta","minutes":20,"tags":["quick","vegetarian"]},
 {"id":3,"title":"Five-Minute Salsa","minutes":5,"tags":["quick","vegan"]}]
```

---

## 6. Things to try next

1. **Fix the typos** in §2.8 and make `VALID_TAGS` derive from the data:
   `sorted({t for r in RECIPES.values() for t in r["tags"]})`.
2. **Add a resource template**: `@mcp.resource("recipe://{recipe_id}")` and
   watch it appear under *Resource Templates* in the Inspector.
3. **Give the prompt an argument**: `def plan_weekly_meals(days: int = 7)`.
4. **Add a tool that mutates state** (`add_recipe(title: str, minutes: int,
   tags: list[str]) -> int`) and see how `list[str]` becomes an array schema.
5. **Switch transport**: `mcp.run(transport="http", port=8000)` and connect the
   Inspector with *Streamable HTTP* at `http://localhost:8000/mcp`.
6. **Read the wire traffic** with `mcp_wiretap.py` in the parent folder to see
   the JSON-RPC from §3 for real.
