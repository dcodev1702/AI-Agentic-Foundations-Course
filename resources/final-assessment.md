# Final Assessment & Certificate Checklist

> Complete this to finish **Agent-Ready** and unlock your [Certificate of Completion](../certificate/certificate.html).
> It's self-graded and honest-effort based — the point is to *prove to yourself* you're ready for Unit 1.

There are three parts:
1. **Part A — Deliverables** (did you build the things?)
2. **Part B — Knowledge check** (20 questions across the three categories)
3. **Part C — Written synthesis** (3 short answers)

**Passing bar:** all Part A boxes checked · **16/20** on Part B · all three Part C answers written.

---

## Part A — Deliverables checklist

Tick each only if it actually runs without an uncaught traceback.

**Setup & Python**
- [ ] Module 0 complete: venv active, HF token in `.env`, `hello.py` runs from inside `.venv`.
- [ ] `tool_library.py` — four validated, typed, docstringed tools + demo (Module 1 checkpoint).
- [ ] `REFLECTION.md` started, with the `eval`/security note from Module 1.

**LLM**
- [ ] You called a model (real HF Inference **or** the No-API path) with a `system`/`user` messages list.
- [ ] `extractor.py` — structured-output extractor with defensive JSON parsing (Module 2 checkpoint).
- [ ] You can draw the Thought → Action → Observation loop from memory.

**APIs & JSON**
- [ ] `api_tools.py` — three agent-ready API tools (`get_weather`, `country_capital`, `wikipedia_summary`)
      with a shared `robust_get` (Module 3 checkpoint).
- [ ] You triggered a `404` and confirmed it does **not** trigger retries.

**Capstone**
- [ ] `mini_agent.py` — hand-built loop runs and visibly shows Thought/Action/Observation.
- [ ] A `smolagents` agent runs with at least one `@tool`.
- [ ] `eval_agent.py` — ≥ 3 cases, prints a score.
- [ ] 🏆 `CAPSTONE.md` — what it does, an example trace, the eval score, "what I'd improve," one safety note.

---

## Part B — Knowledge check (20 questions)

Answer on paper or in a `ANSWERS.md`. Solutions are in the [collapsible key](#answer-key) at the bottom —
**don't peek until you've committed an answer.** 1 point each.

### Python (Q1–Q7)
1. What three parts of a function does an agent framework read to decide whether/how to call it as a tool?
2. What's the difference between `/` and `//` in Python, and what type does `7 / 2` return?
3. Which built-in structure maps directly to a JSON object, and what are its Python type and literal syntax?
4. What does the `@` symbol above a function indicate, and what does `@tool` do conceptually?
5. You get `ModuleNotFoundError: No module named 'requests'`. Give the two most likely causes.
6. In a traceback, which line tells you *what* went wrong — the first or the last? Why?
7. Why is `dict.get("key", default)` often preferable to `dict["key"]` inside a tool?

### LLM (Q8–Q14)
8. In one sentence, what does an LLM fundamentally compute?
9. Define **token** and **context window**, and state why their relationship matters for a long agent run.
10. What goes in a `system` message vs. a `user` message, and why separate them?
11. What is a **chat template**, and what are **special tokens**? Why are they model-specific?
12. Why use **low temperature** for tool use and JSON extraction?
13. In tool calling, **who executes the tool** — the model or your code? Why does the answer matter for security?
14. Name the three phases of the ReAct loop and what decides when the loop stops.

### APIs & JSON (Q15–Q20)
15. Map these JSON values to Python: `true`, `null`, `[1,2]`, `{"a":1}`.
16. Which JSON gotcha breaks `json.loads('{"x": True}')`, and how do you fix it?
17. What does HTTP status `429` mean, and what should a well-behaved tool do about it?
18. Why should a tool call `resp.raise_for_status()` *before* `resp.json()`?
19. Why retry on `5xx`/`429` but not on `400`/`404`?
20. Give two reasons a tool should return a **small, clean** result instead of the raw API payload.

---

## Part C — Written synthesis (3 short answers)

Write 4–8 sentences each in your `ANSWERS.md`.

**C1 — The equation.** Explain `Agent = LLM + Tools + Loop + Memory` using *your own capstone* as the
example. Point to the code that implements each of the four parts.

**C2 — The security boundary.** Describe exactly where, in an agent, untrusted input enters and where you
enforce safety. Include one prompt-injection scenario and one mitigation.

**C3 — Readiness.** Which Unit 1 concepts of the real Hugging Face Agents Course have you already practiced
here, and what's the first thing you want to learn or build next?

---

## Scoring & claiming your certificate

1. Confirm **all Part A** boxes are ticked.
2. Score **Part B** against the key below — you need **≥ 16/20**.
3. Confirm **Part C** is written.

If you pass: open **[`certificate/certificate.html`](../certificate/certificate.html)** in your browser,
type your name and today's date into the highlighted fields, and use your browser's **Print → Save as PDF**
(enable "Background graphics") to keep a copy. The certificate has a **front** (the award) and a **back**
(your hours by module and the Python / LLM / APIs & JSON category breakdown).

> Didn't hit 16/20? That's useful signal — revisit the module each missed question maps to, then retest.
> The goal isn't the number; it's walking into Unit 1 genuinely ready.

### Missed-question remediation map

Use missed answers as a study guide:

| Missed | Revisit |
|--------|---------|
| Q1–Q7 | [Module 1 — Python Foundations](../modules/01-python-foundations.md) |
| Q8–Q14 | [Module 2 — LLM Foundations](../modules/02-llm-foundations.md) |
| Q15–Q20 | [Module 3 — APIs & JSON](../modules/03-apis-and-json.md) |
| Part C feels hard | [Module 4 — Capstone](../modules/04-capstone-build-your-first-agent.md) and your own `CAPSTONE.md` |

---

<details>
<summary><strong>Answer key (no peeking until you've answered!)</strong></summary>

1. The **name**, the **type hints**, and the **docstring** (esp. the `Args:` section).
2. `/` is float (true) division → `3.5`; `//` is floor/integer division → `3`. `7 / 2` returns a `float`.
3. `dict`; literal `{"key": "value"}`. A JSON object ↔ a Python `dict`.
4. A **decorator** — it wraps the function to add behavior. `@tool` registers the function as a callable
   agent tool, exposing its name/types/docstring to the model.
5. (a) The virtual environment isn't activated; (b) the package was installed into a *different* Python/venv.
   (Fix: activate venv, `pip install requests`.)
6. The **last** line (the exception type/message) says *what*; lines above say *where*. Read bottom-up.
7. `.get` returns a default instead of raising `KeyError` if the key is missing — tools get LLM-chosen input
   that may omit keys, so graceful defaults beat crashes.
8. It predicts the **next token** given the preceding text (a probability distribution it samples from).
9. A **token** is a sub-word chunk (~¾ word); the **context window** is the max tokens the model can see at
   once. A long run's history can exceed the window → truncation/failure, motivating memory management.
10. `system` = standing instructions (persona, rules, tools, format); `user` = the specific request.
    Separating them lets rules persist and be weighted strongly across turns.
11. A **chat template** converts the messages list into the single string the model consumes; **special
    tokens** are reserved delimiters (e.g. `<|eot_id|>`) marking roles/turns. Each model family was trained
    with its own, so they're not interchangeable.
12. Low temperature reduces randomness → more deterministic, format-faithful output (valid JSON, correct
    tool names/args), which is what programmatic consumers need.
13. **Your code** executes the tool; the model only *requests* it. This boundary is where you whitelist
    tools and validate arguments — never `eval` model output.
14. **Thought → Action → Observation.** The loop stops when the model returns a **final answer** (or hits
    `max_steps`).
15. `True`, `None`, `[1, 2]` (list), `{"a": 1}` (dict).
16. JSON booleans are lowercase (`true`/`false`); `True` is Python, not JSON. Use `true` (or build the dict
    in Python and `json.dumps` it).
17. `429 Too Many Requests` = rate-limited. The tool should wait (honoring `Retry-After`) and retry with
    backoff, not hammer the server.
18. A non-2xx response body (e.g. a `404` HTML page) usually isn't valid JSON; `raise_for_status()` gives a
    clear HTTP error instead of a confusing JSON-parse error.
19. `5xx`/`429` are transient (server/limit) and often succeed on retry; `400`/`404` are client errors —
    the request/arguments are wrong, so retrying unchanged just repeats the failure.
20. (a) The model must **read** the result, costing tokens/latency and risking confusion from noise;
    (b) a focused result improves the model's next decision and lowers cost. (Also: avoids leaking
    irrelevant/sensitive fields.)

</details>

---

*Congratulations in advance. When these boxes are full, you're not "ready to start" the Agents Course —
you've already done its first unit's hardest parts.* 🎓
