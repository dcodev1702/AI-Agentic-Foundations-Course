# Agent-Ready: Foundations for the Hugging Face AI Agents Course

> A 2–3 day, hands-on readiness course that gets you fluent in the three skills you
> need before you start the [🤗 Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course):
> **Python**, **LLM fundamentals**, and **APIs & JSON** — then bridges you straight into
> building your first working agent.

**Instructor:** Lorenzo J. Ireland
**Format:** Self-paced, project-based · Markdown lessons + runnable code
**Designed pace:** 3 days @ ~8–10 hrs/day (compressible to 2 long days)
**Total guided time:** ~28 hours
**Tools you'll use:** Python 3.11+, VS Code, a Hugging Face account, and an AI pair-tutor
(for example, Claude **Opus 4.8** and/or **GPT 5.5**, if available to you)

---

## Table of contents

1. [Who this is for](#who-this-is-for)
2. [What you'll be able to do](#what-youll-be-able-to-do)
3. [Part 1 — The Readiness Outline](#part-1--the-readiness-outline) *(the original briefing, as a reference outline)*
4. [Part 2 — The Course](#part-2--the-course)
5. [The 3-day schedule](#the-3-day-schedule)
6. [How each lesson is structured](#how-each-lesson-is-structured)
7. [How to use your AI pair-tutor (Opus 4.8 / GPT 5.5)](#how-to-use-your-ai-pair-tutor)
8. [Completion & certificate criteria](#completion--certificate-criteria)
9. [Instructor's recommended "required learning"](#instructors-recommended-required-learning)
10. [Module index](#module-index)

---

## Who this is for

You're about to take the Hugging Face AI Agents Course, whose only stated prerequisites are
**basic Python** and **basic LLM knowledge**. "Basic" hides a lot — the hands-on units expect you
to comfortably write functions, read JSON, call APIs, and reason about how a language model
turns text into actions. This course closes that gap **fast and for real**, with code you run
yourself and checkpoints that prove you understand it.

No prior agent experience is required. If you can install software and follow instructions, you can do this.

> **How this fits the official Hugging Face course:** the official course is designed so many labs can run in
> hosted Spaces or notebooks. This readiness course intentionally makes you build locally first so Python,
> virtual environments, API calls, JSON, and debugging feel familiar before you enter those hosted labs.

## What you'll be able to do

By the end you will be able to:

- Write clean Python **functions, type hints, and docstrings** that are good enough to become *agent tools*.
- Explain how an **LLM** turns tokens into text, and structure a conversation with **system/user/assistant** messages.
- **Prompt** an LLM to return reliable **structured JSON**, and reason about temperature, context windows, and tokens.
- Read and write **JSON**, call **REST APIs** with `requests`, and handle **auth, errors, rate limits, and retries**.
- Wrap a real API as a **tool** and wire up a **Thought → Action → Observation** loop by hand.
- Build and run your **first working agent** with `smolagents`, then reason about **evaluation and safety**.

---

## Part 1 — The Readiness Outline

*This is the original "what to consider before you start" briefing, captured as a quick-reference
outline. The full lessons in Part 2 teach the skills; this part is the map.*

### 1. Prerequisites to shore up first
- **Python basics** — functions, decorators, type hints, virtual environments (`venv`/`conda`), `pip`. You'll
  write Python functions that become agent "tools," so be comfortable with clear signatures and docstrings.
- **LLM fundamentals** — what a language model does, prompting, and context windows. Unit 1 recaps this, but a
  working mental model going in helps enormously.
- **API/JSON literacy** — agents pass structured messages and call tools via JSON-like payloads. Reading JSON
  and calling REST APIs comfortably pays off immediately.
- **Git/GitHub basics** — you'll push agents and Spaces to the Hugging Face Hub.

### 2. Setup & logistics
- **Create a free Hugging Face account** and generate an **access token** early (needed for the Hub and Spaces).
- **Join the Discord** and verify your HF account — study groups and `#agents-course-questions` are genuinely useful.
- **Plan for an LLM provider** — HF Inference (free tier, rate-limited) or your own API key (OpenAI/Anthropic/etc.).
- **Pace**: ~1 chapter/week in the real course, 3–4 hrs each. No deadlines; it's self-paced.
- **Decide your path**: audit vs. certification.

### 3. Certification requirements (real course)
- **Fundamentals certificate**: complete Unit 1.
- **Certificate of completion**: Unit 1 + one use-case assignment + the final challenge (an agent benchmarked
  on **GAIA**, ranked on the student leaderboard).

### 4. Key concepts to focus on, per unit
- **Unit 1 — Agent Fundamentals** (the gate for certification):
  - The **Thought → Action → Observation** loop (ReAct-style reasoning cycle).
  - **Tools** — defining Python functions as tools; why names/docstrings/type signatures matter.
  - **Messages, special tokens, and chat templates** — how prompts are actually structured.
  - **Function/tool calling** — how the model decides to invoke a tool and parse results.
- **Unit 2 — Frameworks**: how fundamentals map onto **smolagents**, **LangGraph**, **LlamaIndex**. Learn the
  *concept-to-API mapping*, not one library by heart.
- **Unit 3 — Use Cases**: agentic **RAG** and real-world patterns — retrieval, multi-step workflows, orchestration.
- **Unit 4 — Final Assignment**: building and **evaluating** an agent against the GAIA benchmark.
- **Bonus units**: fine-tuning for function-calling; **observability & evaluation**; agents in games.

### 5. Cross-cutting ideas worth internalizing
- **Agent = LLM + tools + a loop + memory/state.** Keep that decomposition in mind throughout.
- **Tool design is the real skill** — clear interfaces beat clever prompts.
- **Observability & evaluation** — how do you know your agent works? Don't skip this.
- **Cost & rate limits** — agent loops make many LLM calls per task; watch token usage.
- **Prompt/tool security** — be mindful of prompt injection when agents consume external content or call powerful tools.

### 6. Practical advice
- **Do the quizzes and assignments**, don't just read — the loop only clicks once you build one.
- **Don't over-index on one framework**; learn fundamentals so you can switch libraries easily.
- **Keep a small project in mind** and apply each unit to it.

---

## Part 2 — The Course

The course is **four core modules plus an onboarding module**, building from raw Python to a working agent.

| # | Module | Category | Hours | What you walk away with |
|---|--------|----------|------:|--------------------------|
| 0 | [Onboarding & Setup](modules/00-onboarding-and-setup.md) | Setup / Python | 2 | A working dev environment, HF account + token, and your AI tutor configured. |
| 1 | [Python Foundations](modules/01-python-foundations.md) | Python | 8 | Functions, type hints, docstrings, decorators, venvs, errors — a personal "tool library." |
| 2 | [LLM Foundations](modules/02-llm-foundations.md) | LLM | 8 | Tokens, messages, chat templates, prompting, structured output, the ReAct loop. |
| 3 | [APIs & JSON](modules/03-apis-and-json.md) | APIs & JSON | 6 | JSON mastery, HTTP, `requests`, auth/retries, and an API wrapped as a tool. |
| 4 | [Capstone — Build Your First Agent](modules/04-capstone-build-your-first-agent.md) | Integration | 4 | A real, multi-step agent you built — first by hand, then with `smolagents`. |

**Supporting material:**
- [Curated resources](resources/curated-resources.md) — the best free references, hand-picked.
- [Glossary](resources/glossary.md) — every term you'll meet, in plain English.
- [Final assessment & checklist](resources/final-assessment.md) — prove your understanding and unlock the certificate.
- [Certificate of completion](certificate/certificate.html) — open in a browser; print front + back.

---

## The 3-day schedule

> Built for **6–10 focused hours/day**. Take a 10-minute break each hour and a real lunch.
> If you only have two days, merge Day 3's capstone into the evening of Day 2.

### Day 1 — Python (10 hrs)

| Block | Time | Activity |
|-------|------|----------|
| Morning | 2 hrs | Module 0: Onboarding & Setup |
| Morning | 2 hrs | Module 1.1–1.3: syntax, functions, data structures |
| Afternoon | 3 hrs | Module 1.4–1.6: decorators, virtual environments, errors |
| Afternoon | 1.5 hrs | Module 1.7: files, modules, async intro |
| Wrap-up | 1.5 hrs | **Checkpoint project:** build your Tool Library |

### Day 2 — LLMs (8–9 hrs)

| Block | Time | Activity |
|-------|------|----------|
| Morning | 2.5 hrs | Module 2.1–2.3: tokens, messages, chat templates |
| Afternoon | 2.5 hrs | Module 2.4–2.5: prompt engineering + structured output |
| Afternoon | 2 hrs | Module 2.6–2.7: tool/function calling + ReAct |
| Wrap-up | 1.5 hrs | **Checkpoint project:** Structured-Output Extractor |

### Day 3 — APIs, JSON & your first agent (9–10 hrs)

| Block | Time | Activity |
|-------|------|----------|
| Morning | 3 hrs | Module 3.1–3.3: JSON, HTTP, `requests` |
| Morning/Afternoon | 2.5 hrs | Module 3.4–3.5: auth/retries + wrap an API as a tool |
| Afternoon | 3 hrs | Module 4: Capstone — build a real agent |
| Wrap-up | 1 hr | [Final assessment](resources/final-assessment.md) + claim your certificate |

---

## How each lesson is structured

Every sub-module follows the same rhythm so you always know what to do:

- **🎯 Learn** — the concept, explained plainly with a mental model.
- **🧪 Example** — runnable code you can paste and execute.
- **✅ What you should see** — the exact expected output, so you can self-verify.
- **🛠️ Your task** — a small challenge to do yourself (this is where the learning happens).
- **🔎 Demonstrate understanding** — a question or mini-deliverable that proves you got it.

> **Rule of the course:** never copy a code block without running it, and never finish a task
> without first predicting the output. Prediction-then-verification is how this sticks.

## How to use your AI pair-tutor

If you have access to **Claude Opus 4.8**, **GPT 5.5**, or another capable model, treat it like a patient
senior engineer sitting next to you, **not** like an answer key. Use it to:

- **Explain** an error message: *"I ran X, got this traceback, explain what it means and why."*
- **Quiz you**: *"Ask me 5 questions about Python decorators and grade my answers."*
- **Review your code**: *"Here's my tool function — critique the signature, types, and docstring."*
- **Generate variations**: *"Give me three more practice tasks like this one, increasing in difficulty."*
- **Rubber-duck a design**: *"I want an agent that does X — what tools would it need and why?"*

**Anti-pattern to avoid:** pasting a task and copying the answer. You'll feel productive and learn nothing.
For every "✅ What you should see," try to produce the result **before** you ask the AI. When you're stuck for
more than ~15 minutes, *then* ask — and ask it to explain, not just fix.

---

## Completion & certificate criteria

To earn the **Certificate of Completion**, finish all of the following:

1. ✅ Complete Modules 0–4 (read the lessons and run the examples).
2. ✅ Submit the three checkpoint projects (Day 1, Day 2, Day 3 wrap-ups).
3. ✅ Build and run the **Capstone agent** in Module 4.
4. ✅ Pass the [Final Assessment](resources/final-assessment.md) (self-graded checklist + short written answers).

When done, open [`certificate/certificate.html`](certificate/certificate.html) in a browser, fill in your
name and the completion date, and print or "Save as PDF" (front and back).

---

## Instructor's recommended "required learning"

*Beyond the strict prerequisites, these are the things I (Lorenzo) believe every agent builder should
internalize. They are woven into the modules and flagged with an **★ Instructor Pick** badge.*

1. **Type hints and docstrings are non-negotiable.** In agent frameworks the LLM reads your function's
   name, types, and docstring to decide *whether and how* to call it. Sloppy signatures = broken agents.
2. **Learn to read a traceback before you learn a framework.** 80% of agent debugging is plain Python debugging.
3. **JSON is the lingua franca of agents.** Messages, tool calls, and API payloads are all JSON. Be fluent.
4. **Always validate at the boundary.** Where your code meets an API or an LLM output, assume it can be malformed.
5. **Think in loops and state.** An agent is a `while` loop with memory. If you understand the loop, you
   understand the agent.
6. **Cost/latency awareness from day one.** Every step is an API call. Know roughly what a run costs in tokens.
7. **Security mindset.** Treat LLM output and external content as untrusted input (prompt injection is real).
   Never let an agent run arbitrary code or hit powerful tools without guardrails.
8. **Evaluate, don't vibe-check.** Define what "correct" means for your agent and measure it.

---

## Module index

- **[Module 0 — Onboarding & Setup](modules/00-onboarding-and-setup.md)**
- **[Module 1 — Python Foundations](modules/01-python-foundations.md)**
- **[Module 2 — LLM Foundations](modules/02-llm-foundations.md)**
- **[Module 3 — APIs & JSON](modules/03-apis-and-json.md)**
- **[Module 4 — Capstone: Build Your First Agent](modules/04-capstone-build-your-first-agent.md)**
- **[Resources — Curated links](resources/curated-resources.md)**
- **[Resources — Glossary](resources/glossary.md)**
- **[Resources — Final assessment](resources/final-assessment.md)**
- **[Certificate of completion](certificate/certificate.html)**

---

*Course materials © 2026 Lorenzo J. Ireland. Built as a readiness companion to the Hugging Face AI
Agents Course. Hugging Face, smolagents, and course content are property of their respective owners.*
