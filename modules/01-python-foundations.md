# Module 1 — Python Foundations

**Category:** Python · **Time:** ~8 hours · **Prereq:** [Module 0](00-onboarding-and-setup.md)

> Goal: write Python that is clean enough to become **agent tools**. By the end you'll be fluent with
> functions, type hints, docstrings, the core data structures, decorators, errors, and modules — and
> you'll ship a small **Tool Library** as your Day 1 checkpoint.

**Why this matters for agents:** in every agent framework, the LLM decides whether to call your function
by *reading its name, type hints, and docstring*. Python quality is not cosmetic here — it is the
**interface the model reasons over**. We'll keep pointing back to this.

**Contents**
- [1.1 Syntax, variables & data types](#11--syntax-variables--data-types)
- [1.2 Functions, type hints & docstrings ★](#12--functions-type-hints--docstrings-)
- [1.3 Core data structures: list, dict, tuple, set](#13--core-data-structures-list-dict-tuple-set)
- [1.4 Decorators](#14--decorators)
- [1.5 Virtual environments & packages (deeper)](#15--virtual-environments--packages-deeper)
- [1.6 Errors, exceptions & reading tracebacks ★](#16--errors-exceptions--reading-tracebacks-)
- [1.7 Files, modules & a taste of async](#17--files-modules--a-taste-of-async)
- [🏁 Checkpoint project: Your Tool Library](#-checkpoint-project-your-tool-library)
- [✅ Module 1 checklist](#-module-1-checklist)

---

## 1.1 — Syntax, variables & data types

🎯 **Learn.** Python runs top-to-bottom. **Variables** are names bound to values. Python is **dynamically
typed** (you don't declare types) but **strongly typed** (it won't silently add a string to a number).
Core scalar types:

| Type | Example | Notes |
|------|---------|-------|
| `int` | `42` | whole numbers, unbounded |
| `float` | `3.14` | decimals |
| `str` | `"coffee"` | text; single or double quotes |
| `bool` | `True` / `False` | note the capitals |
| `None` | `None` | "no value" — you'll see this constantly |

**Indentation is syntax.** Blocks are defined by 4-space indentation, not braces.

🧪 **Example** — create `m1_basics.py`:

```python
name = "Alfred"          # str
cups = 3                 # int
price_each = 2.5         # float
is_ready = False         # bool

total = cups * price_each
print(f"{name} will brew {cups} cups for ${total:.2f}")

if total > 5:
    print("That's a big order.")
elif total > 0:
    print("Small order.")
else:
    print("No order.")

# Loops
for i in range(1, cups + 1):
    print(f"Brewing cup {i}...")
```

✅ **What you should see:**

```text
Alfred will brew 3 cups for $7.50
That's a big order.
Brewing cup 1...
Brewing cup 2...
Brewing cup 3...
```

> **f-strings** (`f"...{expr}..."`) are the modern way to build strings. `{total:.2f}` formats to 2 decimals.
> `range(1, n+1)` counts `1..n` (the end is *exclusive*).

🛠️ **Your task.** Write a script that, given `temperature_c = 22`, prints `"It is 22°C (71.6°F)."`
using the formula `F = C * 9/5 + 32`. Format the Fahrenheit value to 1 decimal place.

✅ **Expected output:** `It is 22°C (71.6°F).`

🔎 **Demonstrate understanding.** What does `type(cups / 1)` return — `int` or `float`? Predict, then run
`print(type(cups / 1))`. *(Division with `/` always yields a float; use `//` for integer division.)*

---

## 1.2 — Functions, type hints & docstrings ★

> ★ **Instructor Pick — the single most important sub-module in this course.** Tool design *is* function design.

🎯 **Learn.** A **function** packages reusable logic. Its anatomy:

```python
def function_name(param: Type, other: Type = default) -> ReturnType:
    """One-line summary of what it does.

    Args:
        param: what this argument is.
        other: what this one is.

    Returns:
        what comes back.
    """
    return something
```

Three parts the LLM cares about when this becomes a tool:

1. **Name** — a verb-y, descriptive name (`get_weather`, not `gw` or `do_stuff`).
2. **Type hints** — `param: str`, `-> float`. They tell the model (and you) the shapes of inputs/outputs.
3. **Docstring** — natural-language description, including each argument. This is the model's *instruction manual*.

🧪 **Example** — `m1_functions.py`:

```python
def brew_coffee(cups: int, strength: str = "medium") -> str:
    """Brew a number of cups of coffee at a given strength.

    Args:
        cups: How many cups to brew. Must be 1 or more.
        strength: One of "light", "medium", or "strong".

    Returns:
        A short status message describing the brew.
    """
    return f"Brewed {cups} cup(s) of {strength} coffee."


print(brew_coffee(2))                       # uses default strength
print(brew_coffee(1, strength="strong"))    # keyword argument
print(brew_coffee(cups=3, strength="light"))
```

✅ **What you should see:**

```text
Brewed 2 cup(s) of medium coffee.
Brewed 1 cup(s) of strong coffee.
Brewed 3 cup(s) of light coffee.
```

> **Positional vs keyword arguments:** `brew_coffee(2)` passes `cups` positionally; `strength="strong"`
> passes by name. Keyword arguments make calls self-documenting — prefer them for anything non-obvious.

🧪 **Compare these two tool definitions.** This is *exactly* the difference between an agent that works and
one that doesn't:

```python
# ❌ Bad: the LLM has no idea what this does or what to pass.
def f(x, y):
    return x * 9/5 + 32 if y else (x - 32) * 5/9

# ✅ Good: name, types, and docstring make it self-describing.
def convert_temperature(value: float, to_fahrenheit: bool = True) -> float:
    """Convert a temperature between Celsius and Fahrenheit.

    Args:
        value: The temperature to convert.
        to_fahrenheit: If True, convert Celsius->Fahrenheit; if False, Fahrenheit->Celsius.

    Returns:
        The converted temperature.
    """
    if to_fahrenheit:
        return value * 9 / 5 + 32
    return (value - 32) * 5 / 9
```

🛠️ **Your task.** Write a fully-typed, fully-docstringed function
`word_count(text: str) -> int` that returns the number of words in `text`
(split on whitespace). Then call it on `"the quick brown fox"`.

✅ **Expected output:** `4`

🔎 **Demonstrate understanding.** Ask your AI tutor: *"Here's my `word_count` function — grade its name,
type hints, and docstring as if an LLM had to decide whether to call it. What would you improve?"* Apply the feedback.

---

## 1.3 — Core data structures: list, dict, tuple, set

🎯 **Learn.** Four workhorses you'll use constantly (dicts especially — they map 1:1 to JSON).

| Structure | Looks like | Ordered? | Mutable? | Use it for |
|-----------|-----------|----------|----------|------------|
| `list` | `[1, 2, 3]` | yes | yes | sequences you iterate/append |
| `dict` | `{"key": "value"}` | yes (insertion) | yes | labeled data / JSON objects |
| `tuple` | `(1, 2)` | yes | **no** | fixed groups (coordinates, returns) |
| `set` | `{1, 2, 3}` | no | yes | uniqueness / membership tests |

🧪 **Example** — `m1_structures.py`:

```python
# List
tools = ["web_search", "calculator", "weather"]
tools.append("calendar")
print(tools[0], "->", tools[-1])      # first and last
print(len(tools), "tools")

# Dict — the JSON twin
agent = {
    "name": "Alfred",
    "tools": tools,
    "max_steps": 5,
}
print(agent["name"])
agent["status"] = "ready"             # add a key
for key, value in agent.items():
    print(f"  {key}: {value}")

# Tuple — fixed, unpackable
point = (40.71, -74.01)
lat, lon = point                      # "unpacking"
print(f"lat={lat}, lon={lon}")

# Set — unique membership
seen = {"a", "b", "a"}
print(seen, "->", "a" in seen)
```

✅ **What you should see:**

```text
web_search -> calendar
4 tools
Alfred
  name: Alfred
  tools: ['web_search', 'calculator', 'weather', 'calendar']
  max_steps: 5
  status: ready
lat=40.71, lon=-74.01
{'a', 'b'} -> True
```

> **Why dicts matter so much:** the dict `{"name": "Alfred", "max_steps": 5}` is *byte-for-byte* the shape
> of a JSON object. When you learn JSON in Module 3, you'll realize you already know it — it's just a dict
> as text. Tool calls, LLM messages, and API payloads are all dicts/JSON.

🛠️ **Your task.** Build a dict called `tool_registry` mapping three tool names to their one-line
descriptions. Then loop over it and print `"<name>: <description>"` for each. Finally, print how many
tools are registered using `len()`.

✅ **Expected output** (your descriptions will vary):

```text
web_search: Search the public web for a query.
calculator: Evaluate a basic arithmetic expression.
weather: Get the current weather for a city.
3 tools registered.
```

🔎 **Demonstrate understanding.** What happens if you do `point[0] = 99` on the tuple above? Predict the
error type, then try it. *(This previews Module 1.6 — tuples are immutable, so you'll get a `TypeError`.)*

---

## 1.4 — Decorators

🎯 **Learn.** A **decorator** is a function that wraps another function to add behavior, written with `@`
above the function. You'll meet them immediately in agent frameworks — smolagents turns a plain function
into a tool with `@tool`. You don't need to *write* complex decorators yet, but you must *recognize and
use* them confidently.

🧪 **Example** — `m1_decorators.py`:

```python
import time
from functools import wraps

def timed(func):
    """A decorator that prints how long the wrapped function took."""
    @wraps(func)                       # preserves func's name & docstring
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"[timed] {func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timed
def slow_add(a: int, b: int) -> int:
    """Add two numbers, slowly."""
    time.sleep(0.2)
    return a + b

print("Result:", slow_add(2, 3))
print("Name still intact:", slow_add.__name__)
```

✅ **What you should see** (timing will vary slightly):

```text
[timed] slow_add took 0.2013s
Result: 5
Name still intact: slow_add
```

> **The mental model:** `@timed` above `slow_add` means `slow_add = timed(slow_add)`. The decorator returns
> a *new* function (`wrapper`) that runs extra code (timing) around the original. `@wraps` keeps the
> original's `__name__`/docstring — which matters because **agent frameworks read those to describe your tool.**

🧪 **Preview — what `@tool` will look like in Module 4** (don't run yet, just read):

```python
from smolagents import tool

@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city.

    Args:
        city: The city to look up, e.g. "Paris".
    """
    return f"It is sunny in {city}."
```

That's the *entire* leap from "Python function" to "agent tool" — one decorator. Everything you did in 1.2
(name, types, docstring) is what makes it work.

🛠️ **Your task.** Write a decorator `announce` that prints `"calling <name>..."` *before* the function runs
and `"...done"` *after*. Apply it to a function `greet(name: str) -> str` that returns `f"Hi {name}"`.

✅ **Expected output** of `print(greet("Sam"))`:

```text
calling greet...
...done
Hi Sam
```

🔎 **Demonstrate understanding.** Remove `@wraps(func)` from the `timed` example and reprint
`slow_add.__name__`. What does it become, and why is that a problem for agent tools?

---

## 1.5 — Virtual environments & packages (deeper)

🎯 **Learn.** You created a venv in Module 0. Now understand *why* and the package workflow you'll repeat
for every project.

- A **package** is reusable code others published (e.g. `requests`). You install it with `pip`.
- A **virtual environment** isolates a project's packages so versions don't collide between projects.
- `requirements.txt` is the **manifest** that lets anyone recreate your environment.

🧪 **Example — the everyday workflow:**

```powershell
# (Always confirm your venv is active — prompt shows (.venv))
pip install rich                 # install a package
pip show rich                    # inspect it (version, location, summary)
pip list                         # everything installed
pip freeze > requirements.txt    # snapshot exact versions
```

Use the package you just installed — `m1_packages.py`:

```python
from rich import print as rprint   # 'rich' makes pretty terminal output
from rich.table import Table

table = Table(title="My Agent Tools")
table.add_column("Tool", style="cyan")
table.add_column("Purpose", style="green")
table.add_row("web_search", "Find information online")
table.add_row("calculator", "Do arithmetic")
rprint(table)
```

✅ **What you should see** — a nicely bordered, colored table titled "My Agent Tools" with two rows.
*(Colors require a capable terminal; the VS Code terminal works.)*

> ★ **Instructor Pick.** When something "can't be found" (`ModuleNotFoundError`), 9 times out of 10 your
> venv isn't active or you installed the package into a *different* Python. The fix is almost always:
> activate the venv, then `pip install` again. Memorize this — it'll save you next week.

🛠️ **Your task.** Create a brand-new throwaway folder, make a second venv in it, install **only**
`python-dotenv`, run `pip list`, and notice it does **not** contain `rich`. Then delete the folder.
This proves environments are isolated.

🔎 **Demonstrate understanding.** A teammate clones your project and runs `pip install -r requirements.txt`.
In your own words, what just happened and why didn't they have to guess any versions?

---

## 1.6 — Errors, exceptions & reading tracebacks ★

> ★ **Instructor Pick.** "Learn to read a traceback before you learn a framework." Most agent debugging
> is ordinary Python debugging.

🎯 **Learn.** When Python hits a problem it **raises an exception** and prints a **traceback** — read it
**bottom-up**: the last line is *what* went wrong; the lines above are *where*. Common exceptions:

| Exception | Typical cause |
|-----------|---------------|
| `NameError` | used a variable/function that doesn't exist (typo?) |
| `TypeError` | wrong type, e.g. `"3" + 5` |
| `ValueError` | right type, bad value, e.g. `int("abc")` |
| `KeyError` | dict key doesn't exist |
| `IndexError` | list index out of range |
| `ModuleNotFoundError` | package not installed / wrong venv |

🧪 **Example — read this traceback** (`m1_errors.py`):

```python
data = {"name": "Alfred"}
print(data["tools"])      # 'tools' key does not exist
```

✅ **What you should see:**

```text
Traceback (most recent call last):
  File "m1_errors.py", line 2, in <module>
    print(data["tools"])
          ~~~~^^^^^^^^^
KeyError: 'tools'
```

Read it bottom-up: **`KeyError: 'tools'`** → the key is missing; **line 2** → here's where.

🧪 **Now handle it gracefully** — three patterns you'll reuse in tools:

```python
data = {"name": "Alfred"}

# Pattern 1: try/except
try:
    tools = data["tools"]
except KeyError:
    tools = []
    print("No 'tools' key; defaulting to empty list.")

# Pattern 2: .get() with a default (cleaner for dicts)
tools = data.get("tools", [])

# Pattern 3: validate input and raise a clear error (great for tools)
def safe_divide(a: float, b: float) -> float:
    """Divide a by b. Raises ValueError if b is zero."""
    if b == 0:
        raise ValueError("b must not be zero")
    return a / b

print(safe_divide(10, 2))
try:
    print(safe_divide(10, 0))
except ValueError as e:
    print(f"Handled: {e}")
```

✅ **What you should see:**

```text
No 'tools' key; defaulting to empty list.
5.0
Handled: b must not be zero
```

> ★ **Instructor Pick — "validate at the boundary."** A tool will be fed arguments chosen by an *LLM*,
> which can be wrong or malicious. Check inputs and raise **clear** errors. A good error message is feedback
> the agent can read and recover from on its next step.

🛠️ **Your task.** Write `get_nth_word(text: str, n: int) -> str` that returns the n-th word (1-indexed).
If `n` is out of range, catch the `IndexError` and return the string `"<no such word>"` instead of crashing.

✅ **Expected:** `get_nth_word("a b c", 2)` → `"b"`; `get_nth_word("a b c", 9)` → `"<no such word>"`.

🔎 **Demonstrate understanding.** Why is returning a clear sentinel string (or raising a descriptive error)
better for an *agent tool* than letting the program crash with a raw `IndexError`?

---

## 1.7 — Files, modules & a taste of async

🎯 **Learn.** Two more essentials, plus a concept you'll meet later.

**Reading/writing files** (agents log steps, cache results, load configs):

```python
# Write
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Agent run started\n")
    f.write("Step 1 complete\n")

# Read
with open("notes.txt", "r", encoding="utf-8") as f:
    content = f.read()
print(content)
```

> `with` ensures the file is closed automatically even if an error occurs. Always pass `encoding="utf-8"`.

**Modules** — split code across files and import it:

```python
# file: tools.py
def greet(name: str) -> str:
    """Return a greeting."""
    return f"Hello, {name}!"

# file: main.py
from tools import greet
print(greet("world"))
```

**A taste of async** (you don't need to master this now — just recognize it). Agents make many slow
network calls; `async`/`await` lets a program *wait* on those without blocking everything else:

```python
import asyncio

async def fetch(label: str) -> str:
    await asyncio.sleep(0.1)          # pretend this is a slow API call
    return f"done: {label}"

async def main():
    # run two "calls" concurrently
    results = await asyncio.gather(fetch("a"), fetch("b"))
    print(results)

asyncio.run(main())
```

✅ **What you should see:**

```text
['done: a', 'done: b']
```

> **Why it's here:** later you'll see `async def` in framework code and chatbots streaming tokens.
> For now, just know: `async def` defines a coroutine, `await` pauses it until the awaited thing is done,
> and `asyncio.run(...)` starts the whole thing.

🛠️ **Your task.** Create a module `temperature.py` containing your `convert_temperature` function from 1.2.
In a separate `main.py`, import it and print `convert_temperature(100, to_fahrenheit=True)`.

✅ **Expected output:** `212.0`

🔎 **Demonstrate understanding.** Why is `with open(...)` preferred over manually calling `open()` and
`close()`? What goes wrong if an exception happens before you reach `close()`?

---

## 🏁 Checkpoint project: Your Tool Library

> This is your **Day 1 deliverable** and the first item on your certificate checklist. It pulls together
> everything above and produces functions you'll literally reuse in the Module 4 capstone.

**Build a file `tool_library.py` containing four well-formed "tool" functions.** Every function must have:
a descriptive name, full **type hints**, a complete **docstring** (with an `Args:` section), input
**validation**, and a sensible return value.

Required tools:

1. `convert_temperature(value: float, to_fahrenheit: bool = True) -> float` — from 1.2.
2. `word_count(text: str) -> int` — from 1.2; raise `ValueError` if `text` is empty.
3. `calculate(expression: str) -> float` — evaluate a **safe** arithmetic string like `"3 * (4 + 2)"`.
   *Hint:* don't use `eval`. Parse with `ast`, allow only numbers and `+ - * / ( )` plus unary `+/-`,
   reject exponentiation/function calls/names, and cap the expression length.
4. `summarize_list(items: list[str]) -> dict` — return a dict like
   `{"count": 3, "first": "...", "last": "..."}`; handle the empty-list case.

Then add a `if __name__ == "__main__":` block that **demonstrates each tool** with at least one valid call
and one call that triggers your validation error (wrapped in `try/except`).

🧪 **Starter skeleton:**

```python
"""tool_library.py — my first set of agent-ready tools."""
import ast
import operator

_BINARY_OPERATORS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
}
_UNARY_OPERATORS = {
    ast.UAdd: operator.pos,
    ast.USub: operator.neg,
}

def _eval_arithmetic(node: ast.AST) -> float:
    """Evaluate only the small AST subset needed for basic arithmetic."""
    if isinstance(node, ast.Expression):
        return _eval_arithmetic(node.body)
    if (
        isinstance(node, ast.Constant)
        and isinstance(node.value, (int, float))
        and not isinstance(node.value, bool)
    ):
        return float(node.value)
    if isinstance(node, ast.BinOp) and type(node.op) in _BINARY_OPERATORS:
        left = _eval_arithmetic(node.left)
        right = _eval_arithmetic(node.right)
        return float(_BINARY_OPERATORS[type(node.op)](left, right))
    if isinstance(node, ast.UnaryOp) and type(node.op) in _UNARY_OPERATORS:
        return float(_UNARY_OPERATORS[type(node.op)](_eval_arithmetic(node.operand)))
    raise ValueError("Only numbers and + - * / parentheses are allowed.")

def calculate(expression: str) -> float:
    """Safely evaluate a basic arithmetic expression.

    Args:
        expression: A short string with numbers and + - * / parentheses only.

    Returns:
        The numeric result.
    """
    if not expression or len(expression) > 80:
        raise ValueError(f"Unsafe or empty expression: {expression!r}")
    try:
        tree = ast.parse(expression, mode="eval")
    except SyntaxError as e:
        raise ValueError(f"Invalid arithmetic expression: {expression!r}") from e
    try:
        return _eval_arithmetic(tree)
    except ZeroDivisionError as e:
        raise ValueError("Division by zero is not allowed.") from e

# TODO: convert_temperature, word_count, summarize_list

if __name__ == "__main__":
    print(calculate("3 * (4 + 2)"))    # 18.0
    try:
        calculate("__import__('os')")  # should raise
    except ValueError as e:
        print("Blocked:", e)
```

✅ **What success looks like.** Running `python tool_library.py` prints a short demo of all four tools,
including at least one cleanly-handled validation error per applicable tool, with **no uncaught traceback**.

🔎 **Demonstrate understanding (write 3–5 sentences in a `REFLECTION.md`).** For your `calculate` tool,
explain the security risk of `eval`, why simple character whitelists are still fragile, and how the AST
allow-list mitigates the risk. Why does an *agent* make this risk worse than in an ordinary script?
*(Tie it back to "LLM chooses the arguments.")*

> ★ **Instructor Pick.** Keep `tool_library.py` — you will import these exact functions as real agent tools
> in Module 4. Good Day 1 work pays off on Day 3.

---

## ✅ Module 1 checklist

- [ ] I can write a typed, docstringed function and call it with positional + keyword args.
- [ ] I can explain why name/types/docstring matter for *tools* specifically.
- [ ] I'm comfortable with list, dict, tuple, set — and I see how dict ≈ JSON.
- [ ] I can use and write a simple decorator, and explain what `@tool` will do.
- [ ] I can install packages, snapshot `requirements.txt`, and diagnose `ModuleNotFoundError`.
- [ ] I can read a traceback bottom-up and handle exceptions three ways (`try/except`, `.get()`, validate-and-raise).
- [ ] I can read/write files and import my own modules.
- [ ] ✅ **Tool Library checkpoint complete** with `REFLECTION.md`.

➡️ **Next:** [Module 2 — LLM Foundations](02-llm-foundations.md)
