# Understanding `_06_project_zero_agent.py`

This file assembles everything the earlier files built separately (a brain,
a tool, a schema) into one working loop: the model can call `get_weather`
zero or more times before giving a final answer, and a terminal REPL
(`chat()`) keeps the conversation going across turns.

## Flowchart

<img src="assets/agent_loop_flowchart.svg" alt="Agent loop flowchart" width="1100">

## Walkthrough

| Piece | Role |
|---|---|
| `get_weather(city)` | The actual tool — a plain function, no AI awareness. |
| `TOOL_SCHEMAS` | The "menu" the model sees instead of the function itself. |
| `TOOLS_BY_NAME` | Maps the schema's `name` string back to the real callable. |
| `get_client_and_model()` | Picks whichever provider (Groq/OpenRouter/OpenAI) has a key set. |
| `run_agent(messages, max_turns)` | The loop: call model &#8594; if `tool_calls`, execute them and feed results back &#8594; repeat until the model answers in plain text or `max_turns` runs out. |
| `chat()` | A `while True` REPL; `conversation_memory` is a plain list that `run_agent()` grows every turn — that list *is* the agent's memory. |

Each turn through the loop appends to `messages` in this order:
1. `{"role": "assistant", "tool_calls": [...]}`  — the model's decision
2. `{"role": "tool", "tool_call_id": ..., "content": str(result)}` — one per call, the result

That's what lets the *next* call to `chat.completions.create()` "remember" what the tool returned, without anything special beyond passing the growing `messages` list back in.

`max_turns` exists because nothing stops a confused model from calling a tool forever — it's a hard ceiling, not a normal exit path.

## How a tool schema actually works

A tool schema is just JSON Schema wrapped in an OpenAI-specific envelope:

```python
{
    "type": "function",
    "function": {
        "name": "get_weather",              # must match a key in TOOLS_BY_NAME
        "description": "...",               # the ONLY thing the model uses to decide relevance
        "parameters": {                      # JSON Schema for the arguments object
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}
```

The model never sees `get_weather`'s source code — only this dict. When it
decides the tool is relevant, it doesn't execute anything itself; it replies
with `message.tool_calls`, where each call has a `name` and a JSON-encoded
`arguments` **string**. Your code is responsible for:

1. `json.loads(call.function.arguments)` — parse the string into a dict
2. `TOOLS_BY_NAME[call.function.name]` — look up the real function
3. `tool_function(**arguments)` — actually run it
4. Feed `str(result)` back as a `"role": "tool"` message

If steps 2–3 are skipped, nothing happens — a schema with no matching entry
in `TOOLS_BY_NAME` is a tool the model can "call" into a `KeyError`.

The hand-written dict above is the most explicit way to build this, but it's
also the easiest to let drift out of sync with the function it describes
(rename a parameter in `get_weather` and forget to update the schema, and
you get a runtime `TypeError` with no warning at schema-definition time).
Two more structured alternatives:

### Pydantic → schema

Pydantic models already know how to describe their own shape as JSON
Schema via `model_json_schema()`. Reuse that instead of writing
`"parameters"` by hand:

```python
from pydantic import BaseModel, Field

class GetWeatherArgs(BaseModel):
    """Arguments for get_weather."""
    city: str = Field(description="The city name, e.g. 'Tokyo'.")

tool_schema = {
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city.",
        "parameters": GetWeatherArgs.model_json_schema(),
    },
}
```

Now the schema is generated from one source of truth (the model class), and
`GetWeatherArgs(**arguments)` can validate the model's tool-call arguments
before they ever reach `get_weather(**arguments)` — the same
validate-before-trust pattern `_03_structuring_with_pydantic.py` uses for
the model's *output*, applied here to the model's *tool-call input* instead.

### Decorator + docstring introspection

Frameworks like LangChain's `@tool` (and OpenAI's own `pydantic_function_tool`
helper) go one step further: they build the schema straight from the
function's signature and docstring, so the schema is *physically incapable*
of drifting from the function.

```python
import inspect
from typing import Callable, get_type_hints

JSON_TYPE = {str: "string", int: "integer", float: "number", bool: "boolean"}

def tool(func: Callable) -> Callable:
    """Attaches an OpenAI-style tool schema to `func` as `func.schema`,
    built from its signature (types, required-ness) and its docstring
    (summary line + "name: description" lines for each parameter).
    """
    doc = inspect.getdoc(func) or ""
    summary, _, body = doc.partition("\n")
    param_docs = dict(
        line.split(":", 1) for line in body.splitlines() if ":" in line
    )
    hints = get_type_hints(func)

    properties, required = {}, []
    for name, param in inspect.signature(func).parameters.items():
        properties[name] = {
            "type": JSON_TYPE.get(hints.get(name, str), "string"),
            "description": param_docs.get(name, "").strip(),
        }
        if param.default is inspect.Parameter.empty:
            required.append(name)

    func.schema = {
        "type": "function",
        "function": {
            "name": func.__name__,
            "description": summary.strip(),
            "parameters": {"type": "object", "properties": properties, "required": required},
        },
    }
    return func


@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city.

    city: The city name, e.g. 'Tokyo'.
    """
    ...
```

`get_weather.schema` now produces the exact same shape as the hand-written
`TOOL_SCHEMAS[0]` in this file — but derived from real type hints and the
docstring, not typed out twice. Rename a parameter or change its type and
the schema updates itself the next time the module is imported; forget to
update a hand-written dict and it just silently goes stale.

**Trade-off:** the hand-written dict (what `_06` uses) is the easiest to
read for a first pass through tool-calling, since every part of the schema
is right there with nothing to trace through. The decorator/Pydantic
approaches pay a small indirection cost in exchange for the schema never
being able to disagree with the function it describes — worth it once a
project has more than a couple of tools.
