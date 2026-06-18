# Glossary

Plain-English definitions for every term you'll meet in this course and in Unit 1 of the real Agents Course.
Skim it now; come back whenever a word feels fuzzy.

---

### Agent
A system that uses an LLM as its reasoning engine to **reason, plan, and act** on its environment via tools,
in order to achieve a user's goal. Compact equation: **Agent = LLM + Tools + Loop + Memory.**

### Agency (spectrum of)
How much control the model's output has over the program, from "no effect" (☆☆☆) up to "controls the loop
and can spawn other agents" (★★★). A multi-step agent is ★★★.

### API (Application Programming Interface)
A defined way for one program to talk to another. In this course, almost always a **web/REST API** you call
over HTTP and that returns **JSON**.

### Async / `await`
Python syntax (`async def`, `await`) for running slow operations (like network calls) without blocking the
rest of the program. Agents make many network calls, so frameworks use it under the hood.

### Backoff (exponential)
Waiting progressively longer between retries (1s, 2s, 4s, …) after a transient failure, to avoid hammering a
struggling or rate-limiting server.

### Chat template
The model-specific recipe that converts a list of role-tagged **messages** into the single flat string
(with **special tokens**) the model actually consumes.

### Context window
The maximum number of **tokens** a model can consider at once (input + output combined). An agent's entire
running history must fit inside it.

### CodeAgent
A smolagents agent type where the model writes **Python code** to call tools — expressive, supports chaining
and control flow, needs a safe execution environment.

### Decorator
A function that wraps another function to add behavior, written with `@name` above a `def`. `@tool` turns a
plain function into an agent tool.

### Docstring
The triple-quoted description directly under a function's `def`. For tools it is the model's **instruction
manual** — frameworks feed it to the LLM to explain what the tool does.

### Endpoint
A specific URL on an API that performs one operation, e.g. `/v1/forecast`. Think of it as a function you call
over the network.

### Exception / Traceback
An **exception** is Python's signal that something went wrong (`KeyError`, `ValueError`, …). The
**traceback** is the printed report of where; read it **bottom-up**.

### Few-shot prompting
Including one or more worked input→output examples in the prompt so the model imitates the pattern. Contrast
**zero-shot** (instruction only, no examples).

### Final answer
The agent's terminating output — when the model decides it has enough information and stops looping instead
of calling another tool.

### Function calling → see **Tool calling**

### GAIA
A benchmark of real-world assistant tasks; the **final challenge** of the Hugging Face Agents Course scores
your agent against it on the student leaderboard.

### HTTP
The request/response protocol of the web. Requests have a **method** (GET/POST/…), URL, headers, and
optional body; responses have a **status code** and usually a JSON body.

### Hugging Face (HF)
The "GitHub of AI" — hosts models, datasets, and **Spaces**. The real course publishes agents here. You
authenticate with an **access token** (`HF_TOKEN`).

### Inference
Running a trained model to get output. Each agent step is one (or more) inference calls.

### JSON (JavaScript Object Notation)
A text format for structured data that maps cleanly to Python: object→`dict`, array→`list`, `true`→`True`,
`null`→`None`. The data format of messages, tool calls, and API payloads.

### LLM (Large Language Model)
A model that predicts the next **token** given prior text. The "brain" of an agent. Examples: Llama, GPT,
Claude, Qwen, Gemini.

### Memory (agent)
The accumulating record of the conversation — messages, actions, and observations — that the model re-reads
each step. It lives inside the **context window**.

### Messages
The list of role-tagged dicts (`system`/`user`/`assistant`/`tool`) that modern chat models consume. The
universal currency of LLM apps.

### Prompt engineering
Specifying a task to an LLM precisely — role, instructions, examples, and required output format — to get
reliable results.

### Rate limit
A cap on how many requests you may make in a window. Exceeding it returns **`429 Too Many Requests`**.

### ReAct (Reason + Act)
The pattern of interleaving reasoning (**Thought**) with tool use (**Action**) and feeding results
(**Observation**) back — the loop at the heart of agents.

### `requests`
Python's most popular third-party HTTP library: `requests.get(url, params=..., timeout=...)` →
`.raise_for_status()` → `.json()`.

### REST API
An HTTP API organized around resources and methods (GET/POST/PUT/DELETE) that typically exchanges JSON.

### Serialize / Deserialize
**Serialize** = Python object → JSON text (`json.dumps`). **Deserialize/parse** = JSON text → Python object
(`json.loads`).

### Space (Hugging Face Space)
A hosted app on Hugging Face. The course uses Spaces for pre-configured labs and for publishing your agent.

### Special tokens
Reserved marker tokens (e.g. `<|eot_id|>`, `<|start_header_id|>`) that delimit roles/turns in a model's
prompt. Model-specific; inserted by the **chat template**.

### System prompt
The `system`-role message holding standing instructions: persona, rules, the tool list, and the required
output format. The model weights it strongly.

### Temperature
A sampling setting controlling randomness (~0 = focused/deterministic, higher = creative/varied). Use **low**
temperature for tools, extraction, and JSON.

### Token
A chunk of text (~¾ of a word on average) — the unit models read, generate, and bill by. "Tokenization"
splits text into tokens.

### Tool
A function the agent can call to act (do math, call an API, search). A great tool has a clear **name**,
**type hints**, a complete **docstring**, input **validation**, and a clean, small return value.

### Tool calling (a.k.a. function calling)
The mechanism by which a text model requests that a tool be run: it emits a structured (JSON) call with a
tool name and arguments; **your code** executes it and returns the result. The model proposes; your program
disposes.

### ToolCallingAgent
A smolagents agent type where the model emits **JSON** tool calls (vs. writing code). Reliable and safe;
maps cleanly to external APIs.

### Type hint
An annotation of a value's type, e.g. `city: str`, `-> float`. Helps you, your tools, and the LLM understand
the shapes of inputs and outputs.

### Virtual environment (venv)
An isolated, per-project copy of Python + packages so projects don't interfere with each other. Activate it
before installing or running.

### Zero-shot prompting
Asking the model to do a task from instructions alone, with no examples. Contrast **few-shot**.
