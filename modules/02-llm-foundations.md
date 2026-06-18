# Module 2 — LLM Foundations

**Category:** LLM · **Time:** ~8 hours · **Prereq:** [Module 1](01-python-foundations.md)

> Goal: build an accurate mental model of how a Large Language Model works and how you *talk* to one in
> code — tokens, messages, chat templates, prompting, structured output, function calling, and the
> **Thought → Action → Observation** loop that is the heartbeat of every agent.

**Why this matters for agents:** the LLM is the agent's *brain*. Everything an agent does is the model
reading a carefully-structured pile of text (messages + tool descriptions) and emitting text that your
code interprets as a **thought**, a **tool call**, or a **final answer**. Understand the brain and the
rest of the course is downhill.

> **Two ways to do the code labs.** Some labs call a real model via the Hugging Face Inference API
> (free tier). If you'd rather not use your token yet, each lab also has a **No-API path** that simulates
> the same idea locally so you never get blocked. Both teach the concept.

**Contents**
- [2.1 What *is* an LLM? Tokens, context & temperature](#21--what-is-an-llm-tokens-context--temperature)
- [2.2 Messages & roles: system / user / assistant](#22--messages--roles-system--user--assistant)
- [2.3 Chat templates & special tokens](#23--chat-templates--special-tokens)
- [2.4 Prompt engineering that works](#24--prompt-engineering-that-works)
- [2.5 Structured output: making an LLM return JSON ★](#25--structured-output-making-an-llm-return-json-)
- [2.6 Tool / function calling](#26--tool--function-calling)
- [2.7 The Thought → Action → Observation loop (ReAct) ★](#27--the-thought--action--observation-loop-react-)
- [🏁 Checkpoint project: Structured-Output Extractor](#-checkpoint-project-structured-output-extractor)
- [✅ Module 2 checklist](#-module-2-checklist)

---

## 2.1 — What *is* an LLM? Tokens, context & temperature

🎯 **Learn.** A Large Language Model is a **next-token predictor**. Given some text, it outputs a
probability distribution over what token comes next, samples one, appends it, and repeats. That's it —
all the apparent reasoning emerges from doing this extremely well at massive scale.

Key vocabulary:

| Term | Plain meaning | Why you care |
|------|---------------|--------------|
| **Token** | A chunk of text (~¾ of a word on average). "coffee" might be 1 token; "antidisestablishment" several. | You're billed per token and limited by token count. |
| **Context window** | The max tokens the model can "see" at once (input + output). | An agent's whole history must fit here. |
| **Temperature** | Randomness of sampling, ~0 to ~2. Low = deterministic/focused; high = creative/varied. | For tools & structured output you want **low** temperature. |
| **Max tokens** | Cap on how many tokens to generate. | Controls cost and cutoff. |
| **Inference** | Running the model to get output. | Each agent step is one (or more) inference calls. |

🧪 **Example — see tokenization yourself (No-API).** Tokenization isn't word-splitting. Get an intuition:

```python
# A rough, illustrative tokenizer (NOT how real models tokenize, but builds intuition).
text = "Agents use tools to take actions."
words = text.split()
print("Words:", len(words))
print("Characters:", len(text))
# Rule of thumb: ~1 token per 4 characters of English.
print("Estimated tokens:", round(len(text) / 4))
```

✅ **What you should see:**

```text
Words: 6
Characters: 34
Estimated tokens: 9
```

> **See real tokenization** (highly recommended, 5 min): open the HF Agents Course tokenization demo
> <https://huggingface.co/spaces/agents-course/decoding_visualizer> or the OpenAI tokenizer
> <https://platform.openai.com/tokenizer>. Paste a sentence and watch it split into sub-word tokens.

🛠️ **Your task.** Estimate the token count of a 500-word email using the ~4-chars-per-token rule (assume
~6 chars/word incl. spaces). If a model's context window is 8,000 tokens, roughly how many such emails
fit at once?

🔎 **Demonstrate understanding.** An agent has been running for 20 steps and its conversation history is
now 7,900 tokens, in an 8,000-token window. Predict what happens on step 21 and why. *(This is the
"context overflow" problem — it motivates memory/summarization later.)*

---

## 2.2 — Messages & roles: system / user / assistant

🎯 **Learn.** Modern chat LLMs don't take one blob of text — they take a **list of messages**, each with a
**role**. This list is the universal currency of LLM apps (and agents).

| Role | Who it represents | Used for |
|------|-------------------|----------|
| `system` | The application's standing instructions | Persona, rules, tool list, output format |
| `user` | The human (or upstream code) | The request / task |
| `assistant` | The model's replies | Prior answers; the model continues this role |
| `tool` *(role)* | Output returned from a tool call | Feeding observations back to the model |

A messages list is just **a list of dicts** — you already know this shape from Module 1.3:

```python
messages = [
    {"role": "system", "content": "You are a terse assistant. Answer in one sentence."},
    {"role": "user", "content": "Why is the sky blue?"},
]
```

🧪 **Lab — call a real model (HF Inference API path).** Install the client, then run:

```powershell
pip install huggingface_hub
```

```python
import os
from dotenv import load_dotenv
from huggingface_hub import InferenceClient

load_dotenv()                                  # reads HF_TOKEN from your .env
client = InferenceClient(provider="auto", api_key=os.environ["HF_TOKEN"])

messages = [
    {"role": "system", "content": "You are a terse assistant. Answer in one sentence."},
    {"role": "user", "content": "Why is the sky blue?"},
]

resp = client.chat_completion(
    messages=messages,
    model="Qwen/Qwen2.5-7B-Instruct",
    max_tokens=80,
    temperature=0.2,
)
print(resp.choices[0].message.content)
```

✅ **What you should see** — one concise sentence about Rayleigh scattering, e.g.:

```text
The sky appears blue because air molecules scatter shorter blue wavelengths of sunlight more than other colors.
```

> Exact wording varies every run (that's the model sampling). Hugging Face Inference routes requests through
> Inference Providers; model/provider availability can change. If you get an auth error, recheck your `.env`
> token. If a model is busy/unavailable, keep the model explicit and swap `model=` for another instruct model
> that is currently available to your account/provider.

🧪 **No-API path — simulate the message→reply contract.** This teaches the *shape* without a network call:

```python
def fake_llm(messages: list[dict]) -> str:
    """Pretend to be an LLM: read the roles and 'respond'."""
    system = next((m["content"] for m in messages if m["role"] == "system"), "")
    user = next((m["content"] for m in messages if m["role"] == "user"), "")
    return f"[following system rule: {system!r}] Short answer to: {user}"

messages = [
    {"role": "system", "content": "Answer in one sentence."},
    {"role": "user", "content": "Why is the sky blue?"},
]
print(fake_llm(messages))
```

✅ **What you should see:**

```text
[following system rule: 'Answer in one sentence.'] Short answer to: Why is the sky blue?
```

🛠️ **Your task.** Build a messages list that makes the model reply **like a pirate** but still answer a
real question (use the `system` role for the persona). Run it (real or No-API). Then change *only* the
system message to "respond formally" and observe the difference.

🔎 **Demonstrate understanding.** Why put persona/format rules in the `system` message rather than tacking
them onto the `user` message? *(Hint: separation of standing instructions vs. the specific request — and
the model is trained to weight `system` strongly.)*

---

## 2.3 — Chat templates & special tokens

🎯 **Learn.** The model itself doesn't see your tidy dict list — it sees **one flat string** with special
delimiter tokens marking where each role begins and ends. Converting messages → that string is the job of
a **chat template** (each model family has its own). Understanding this demystifies a lot of "magic."

A Llama-style template turns your messages into something like:

```text
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
Answer in one sentence.<|eot_id|><|start_header_id|>user<|end_header_id|>
Why is the sky blue?<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

Those `<|...|>` chunks are **special tokens** — reserved markers (not normal text) that tell the model
"a system block starts here," "this turn ended" (`<|eot_id|>` = end of turn), etc. The model then
generates the assistant's reply token by token until it emits an end-of-turn token.

🧪 **Lab — see a real chat template (No-API, local).**

```powershell
pip install transformers
```

```python
from transformers import AutoTokenizer

tok = AutoTokenizer.from_pretrained("HuggingFaceH4/zephyr-7b-beta")  # small, public template
messages = [
    {"role": "system", "content": "You are a friendly assistant."},
    {"role": "user", "content": "Hello!"},
]
prompt = tok.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
print(prompt)
```

✅ **What you should see** — the messages rendered into that model's exact delimiter format, e.g.:

```text
<|system|>
You are a friendly assistant.</s>
<|user|>
Hello!</s>
<|assistant|>
```

> Different model = different markers (`<|system|>` vs `<|start_header_id|>system...`). **You almost never
> write these by hand** — the library/template does it. But knowing they exist explains why you must use
> the *right* template for a model, and what "special tokens" means when the course mentions them.

🛠️ **Your task.** Add an `assistant` message ("Hi there!") and a second `user` message to the list, re-render
the template, and identify in the output exactly where each turn's start/end markers appear.

🔎 **Demonstrate understanding.** If you used Model A's chat template to format a prompt but sent it to
Model B, why might you get garbled or degraded output? *(Tie to: special tokens are model-specific.)*

---

## 2.4 — Prompt engineering that works

🎯 **Learn.** Prompting is *specifying the task precisely*. A few high-leverage techniques:

1. **Be explicit about role, task, and format.** "You are X. Do Y. Return Z in this exact format."
2. **Show examples (few-shot).** Demonstrate input→output once or twice; the model imitates the pattern.
3. **Ask for a brief plan/rationale** for hard tasks — the seed of agent "thoughts" without needing to expose
   private full reasoning in production logs.
4. **Constrain the output.** "Reply with only a number." / "Return JSON and nothing else."
5. **Set low temperature** for deterministic tasks (extraction, tools, math).

🧪 **Example — zero-shot vs few-shot (works on real or No-API).** Few-shot dramatically improves consistency:

```python
# Few-shot prompt: teach the format by example, then ask.
prompt_messages = [
    {"role": "system", "content": "You label the sentiment of text as POSITIVE, NEGATIVE, or NEUTRAL. Reply with one word only."},
    {"role": "user", "content": "Text: I love this!\nLabel:"},
    {"role": "assistant", "content": "POSITIVE"},
    {"role": "user", "content": "Text: This is the worst.\nLabel:"},
    {"role": "assistant", "content": "NEGATIVE"},
    {"role": "user", "content": "Text: The package arrived on Tuesday.\nLabel:"},
]
# Send prompt_messages to the model (2.2 pattern). Expected next assistant message: NEUTRAL
```

✅ **What you should see** (real model) — exactly: `NEUTRAL` (one word, because you constrained it and
demonstrated the format).

> **Why few-shot helps agents:** tool-use and structured output are pattern-following tasks. A couple of
> worked examples in the system/context make the model far more reliable than a vague instruction.

🛠️ **Your task.** Write a **zero-shot** prompt that classifies a movie review as `1`–`5` stars and replies
with only the digit. Then convert it to **two-shot** by adding two example reviews with star labels. If you
have API access, run both on the same new review and compare consistency across 3 runs each.

🔎 **Demonstrate understanding.** Name two reasons low temperature is preferable when you need the model to
return a label or JSON, and one situation where *high* temperature is actually desirable.

---

## 2.5 — Structured output: making an LLM return JSON ★

> ★ **Instructor Pick.** Agents run on structured output. A tool call *is* the model returning a JSON
> object your code can parse and act on. This sub-module is the bridge between "LLM" and "agent."

🎯 **Learn.** Free-form prose is for humans; **JSON is for programs.** To use an LLM inside software you
ask it to emit a *strict* JSON shape, then parse it with `json.loads`. The two failure modes — and fixes:

- The model wraps JSON in prose or ```` ```json ```` fences → **instruct "return JSON only,"** and/or strip fences.
- The model returns slightly invalid JSON → **low temperature + a crisp schema + validation/retry.**

🧪 **Example — prompt for JSON and parse it.**

```python
import json

system = (
    "Extract structured data from the user's text. "
    "Return ONLY a JSON object with keys: name (string), age (integer), city (string). "
    "No prose, no code fences."
)
user = "Hi, I'm Mara, I'm 29 and I live in Lisbon."

messages = [
    {"role": "system", "content": system},
    {"role": "user", "content": user},
]

# --- Real model: send messages, then: raw = resp.choices[0].message.content ---
# --- No-API path: pretend the model returned this well-formed string: ---
raw = '{"name": "Mara", "age": 29, "city": "Lisbon"}'

data = json.loads(raw)              # str -> dict
print(type(data), data)
print("Name:", data["name"], "| Age + 1:", data["age"] + 1)
```

✅ **What you should see:**

```text
<class 'dict'> {'name': 'Mara', 'age': 29, 'city': 'Lisbon'}
Name: Mara | Age + 1: 30
```

> Notice `data["age"] + 1` does **math** — because `json.loads` gave us a real `int`, not the string
> `"29"`. That's the whole point: structured output turns model text into typed Python you can compute on.

🧪 **Defensive parsing — strip fences and fail gracefully** (you'll reuse this in Module 4):

```python
import json

def parse_json_block(text: str) -> dict:
    """Parse a JSON object from model output, tolerating ```json fences and stray prose."""
    text = text.strip()
    if text.startswith("```"):
        text = text.strip("`")
        text = text[text.find("{"):]          # jump to first '{'
    start, end = text.find("{"), text.rfind("}")
    if start == -1 or end == -1:
        raise ValueError(f"No JSON object found in: {text!r}")
    return json.loads(text[start:end + 1])

print(parse_json_block('```json\n{"ok": true, "n": 3}\n```'))
```

✅ **What you should see:**

```text
{'ok': True, 'n': 3}
```

🛠️ **Your task.** Write a system prompt that extracts a **to-do item** into JSON with keys
`task` (string), `priority` (one of "low"/"medium"/"high"), and `done` (boolean). Feed it
`"Remind me to urgently call the bank, haven't done it yet."` Parse the result with `parse_json_block`
and print the `priority`. *(No-API: hand-craft the expected JSON string to test your parser.)*

✅ **Expected parsed priority:** `high`

🔎 **Demonstrate understanding.** Why is `json.loads(raw)["age"] + 1` safe but `raw + 1` a `TypeError`?
Connect this to why structured output matters for tools.

---

## 2.6 — Tool / function calling

🎯 **Learn.** **Tool calling** is the mechanism that lets a text-only model *act*. The pattern:

1. You describe available tools to the model (name, purpose, parameter schema) — usually in the system message.
2. The model, instead of answering directly, emits a **structured request to call a tool** (a JSON object:
   tool name + arguments).
3. **Your code** executes the real function with those arguments.
4. You feed the function's **result back** to the model (as a `tool`/observation message).
5. The model uses that result to produce the final answer (or call another tool).

The model never runs your code — **it only *requests* calls; your program decides and executes.** That
boundary is where you enforce safety.

🧪 **Example — simulate one tool-calling round-trip (No-API, fully runnable).** This is a hand-built
version of what frameworks automate; building it yourself makes the concept click:

```python
import json

# 1) A real tool (your Python from Module 1)
def get_weather(city: str) -> str:
    """Return canned weather for a city."""
    data = {"Paris": "18°C and sunny", "Oslo": "9°C and rainy"}
    return data.get(city, "unknown")

TOOLS = {"get_weather": get_weather}

# 2) Pretend the model saw the tool list and decided to call it:
model_output = '{"tool": "get_weather", "arguments": {"city": "Paris"}}'

# 3) Your code parses + dispatches the call
call = json.loads(model_output)
tool_fn = TOOLS[call["tool"]]
result = tool_fn(**call["arguments"])         # ** unpacks the dict into kwargs

# 4) Feed the observation back (as a new message the model would read)
observation = {"role": "tool", "name": call["tool"], "content": result}
print("Dispatched:", call["tool"], call["arguments"])
print("Observation:", observation)
```

✅ **What you should see:**

```text
Dispatched: get_weather {'city': 'Paris'}
Observation: {'role': 'tool', 'name': 'get_weather', 'content': '18°C and sunny'}
```

> ★ **Instructor Pick — security boundary.** Step 3 is where a malicious or mistaken tool call must be
> stopped. *Never* `eval` the model's output, validate arguments before executing, and only register tools
> you trust. The model proposes; **your code disposes.**

🛠️ **Your task.** Add a second tool `add(a: int, b: int) -> int` to `TOOLS`. Simulate a model output that
calls `add` with `{"a": 7, "b": 5}`, dispatch it, and print the observation. Then simulate a *bad* call
naming a tool that doesn't exist and handle the `KeyError` with a clear message instead of crashing.

🔎 **Demonstrate understanding.** In your own words, who actually executes the tool — the model or your
program? Why is that distinction the cornerstone of agent security?

---

## 2.7 — The Thought → Action → Observation loop (ReAct) ★

> ★ **Instructor Pick — this is the heartbeat of every agent.** If you internalize one diagram from this
> whole course, make it this one.

🎯 **Learn.** An agent solves multi-step tasks by looping:

```text
        ┌─────────────────────────────────────────────┐
        │                                             │
        ▼                                             │
   THOUGHT  ──►  ACTION (call a tool)  ──►  OBSERVATION (tool result)
   "what should              "get_weather(Paris)"      "18°C and sunny"
    I do next?"                                          │
        ▲                                                │
        └────────────── loop until "final answer" ◄──────┘
```

- **Thought / plan**: the model emits a brief rationale for what to do next (often written out as text in
  teaching examples; production systems usually log concise decision summaries).
- **Action**: it chooses a tool and arguments (the structured call from 2.6).
- **Observation**: your code runs the tool and returns the result into the context.
- Repeat. When the model has enough information, it emits a **final answer** instead of an action.

This is the **ReAct** pattern (Reason + Act). Agent frameworks implement exactly this loop — they just
hide the plumbing. Building it once by hand (below, and fully in Module 4) is the best way to truly get it.

🧪 **Example — a tiny hard-coded ReAct trace (No-API, runnable).** We *script* the model's decisions to
expose the loop's structure; in Module 4 a real LLM makes these decisions:

```python
def get_weather(city: str) -> str:
    return {"Paris": "18°C and sunny"}.get(city, "unknown")

def run_scripted_agent(task: str):
    """A fake agent loop showing Thought/Action/Observation explicitly."""
    print(f"TASK: {task}\n")

    # Step 1
    print("THOUGHT: I need the weather in Paris. I'll use get_weather.")
    print("ACTION: get_weather(city='Paris')")
    obs = get_weather("Paris")
    print(f"OBSERVATION: {obs}\n")

    # Step 2 — model now has enough info
    print("THOUGHT: I have the weather. I can answer.")
    print(f"FINAL ANSWER: The weather in Paris is {obs}.")

run_scripted_agent("What's the weather in Paris?")
```

✅ **What you should see:**

```text
TASK: What's the weather in Paris?

THOUGHT: I need the weather in Paris. I'll use get_weather.
ACTION: get_weather(city='Paris')
OBSERVATION: 18°C and sunny

THOUGHT: I have the weather. I can answer.
FINAL ANSWER: The weather in Paris is 18°C and sunny.
```

> **Map it to the agent equation:** `Agent = LLM (chooses THOUGHT/ACTION) + Tools (executed in ACTION) +
> Loop (repeat) + Memory (the growing message history)`. Every framework you'll meet is a fancier version
> of `run_scripted_agent`.

🛠️ **Your task.** Extend `run_scripted_agent` to a **two-tool** task: "What's the weather in Paris, and
what is 18 plus 5?" Script a trace that calls `get_weather`, then an `add` tool, then gives a combined
final answer. Keep the THOUGHT/ACTION/OBSERVATION labels explicit.

🔎 **Demonstrate understanding.** In the loop, what exactly decides whether the agent loops again or stops?
Where does "memory" live in this design, and what fills up as the loop runs (tie back to context windows, 2.1)?

---

## 🏁 Checkpoint project: Structured-Output Extractor

> Your **Day 2 deliverable** and a certificate checklist item. It combines messages, prompting, structured
> output, and defensive parsing — the exact skills tool-calling depends on.

**Build `extractor.py`** that turns free-form text into validated structured data.

Requirements:

1. A function `build_messages(text: str) -> list[dict]` that returns a messages list whose **system**
   prompt instructs the model to extract a **contact** as JSON with keys:
   `name` (string), `email` (string or null), `phone` (string or null), `company` (string or null).
   It must say "return JSON only."
2. A function `extract_contact(text: str) -> dict` that:
   - gets the model output (real HF Inference call **or** a No-API stub you can toggle),
   - parses it with a `parse_json_block` helper (from 2.5),
   - **validates** that `name` exists and is a non-empty string (raise `ValueError` otherwise),
   - returns the dict.
3. A `__main__` block that runs it on at least **three** sample sentences, including one with missing
   fields (e.g., no phone) so you see `null` handled, and prints each result.

🧪 **Skeleton:**

```python
"""extractor.py — turn messy text into structured contact JSON."""
import json

USE_REAL_MODEL = False     # flip to True once your HF token works

def parse_json_block(text: str) -> dict:
    text = text.strip().strip("`")
    start, end = text.find("{"), text.rfind("}")
    if start == -1 or end == -1:
        raise ValueError(f"No JSON found in: {text!r}")
    return json.loads(text[start:end + 1])

def build_messages(text: str) -> list[dict]:
    system = (
        "Extract a contact from the user's text. Return ONLY a JSON object with keys "
        "name (string), email (string or null), phone (string or null), company (string or null)."
    )
    return [{"role": "system", "content": system}, {"role": "user", "content": text}]

def call_model(messages: list[dict]) -> str:
    if USE_REAL_MODEL:
        import os
        from dotenv import load_dotenv
        from huggingface_hub import InferenceClient
        load_dotenv()
        client = InferenceClient(provider="auto", api_key=os.environ["HF_TOKEN"])
        resp = client.chat_completion(
            messages=messages, model="Qwen/Qwen2.5-7B-Instruct",
            max_tokens=200, temperature=0.1,
        )
        return resp.choices[0].message.content
    # No-API stub: echo a plausible JSON so the pipeline is testable offline.
    return '{"name": "Test User", "email": null, "phone": null, "company": null}'

def extract_contact(text: str) -> dict:
    data = parse_json_block(call_model(build_messages(text)))
    if not isinstance(data.get("name"), str) or not data["name"].strip():
        raise ValueError("Extraction failed: missing 'name'.")
    return data

if __name__ == "__main__":
    samples = [
        "Reach Dana Okoro at dana@acme.io or 555-0100, she's at Acme Corp.",
        "Contact: Priya Nair, priya@example.com (no phone listed).",
        "Just call Sam at 555-9090.",
    ]
    for s in samples:
        print(extract_contact(s))
```

✅ **What success looks like.** `python extractor.py` prints three dicts with consistent keys, `null` where
data is absent, and **no uncaught exception**. With `USE_REAL_MODEL=True` and a working token, the extracted
values actually reflect each sentence.

🔎 **Demonstrate understanding (add to `REFLECTION.md`).** Your extractor is one tool-call away from being
an agent tool. Describe the two changes you'd make to turn `extract_contact` into a tool an agent could
invoke, and what could go wrong if the model returns malformed JSON in production.

---

## ✅ Module 2 checklist

- [ ] I can explain tokens, context windows, and temperature, and why low temp suits tools/JSON.
- [ ] I can construct a `system`/`user`/`assistant` messages list and call a model (real or No-API).
- [ ] I understand chat templates and special tokens (and why they're model-specific).
- [ ] I can write zero-shot and few-shot prompts and constrain output format.
- [ ] I can prompt for JSON and parse it defensively into typed Python.
- [ ] I can explain tool calling and *who actually executes the tool*.
- [ ] I can draw and explain the Thought → Action → Observation loop from memory.
- [ ] ✅ **Structured-Output Extractor checkpoint complete** with reflection.

➡️ **Next:** [Module 3 — APIs & JSON](03-apis-and-json.md)
