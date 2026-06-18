# Curated Resources

A hand-picked, mostly-free reading and reference list, organized by category. You don't need to read all of
this — the modules are self-contained — but these are the best places to go deeper or get unstuck.

> ★ = Instructor's top pick in each section. Start there.

---

## The destination: the real course

- ★ **Hugging Face AI Agents Course** — the course this readiness program prepares you for.
  <https://huggingface.co/learn/agents-course>
- **Unit 1 — Introduction to Agents** (Thought→Act→Observe, tools, your first agent):
  <https://huggingface.co/learn/agents-course/unit1/introduction>
- **Agents Course org** (Spaces, datasets, leaderboard):
  <https://huggingface.co/agents-course>
- **Student leaderboard** (the GAIA challenge target):
  <https://huggingface.co/spaces/agents-course/Students_leaderboard>
- **Course Discord** (study groups, `#agents-course-questions`):
  <https://discord.gg/UrrTSsSyjb>

---

## Python

- ★ **Official Python Tutorial** — authoritative and surprisingly readable.
  <https://docs.python.org/3/tutorial/>
- **Python `requests` docs** — the HTTP library you'll use for every API tool.
  <https://requests.readthedocs.io/>
- **Real Python** — high-quality tutorials on functions, decorators, venvs, errors.
  <https://realpython.com/>
- **`functools.wraps` / decorators** — what `@tool` is built on.
  <https://docs.python.org/3/library/functools.html#functools.wraps>
- **PEP 8 (style)** and **PEP 484 (type hints)** — the conventions agents and teammates expect.
  <https://peps.python.org/pep-0008/> · <https://peps.python.org/pep-0484/>
- **`venv` docs** — virtual environments, the official way.
  <https://docs.python.org/3/library/venv.html>

---

## LLM fundamentals

- ★ **Hugging Face LLM Course** (formerly the NLP Course) — tokens, transformers, chat templates, the works.
  <https://huggingface.co/learn/llm-course>
- **Tokenization visualizer (HF Agents Course Space)** — *see* text become tokens.
  <https://huggingface.co/spaces/agents-course/decoding_visualizer>
- **OpenAI Tokenizer** — paste text, watch it split.
  <https://platform.openai.com/tokenizer>
- **Chat templates (HF docs)** — how messages become a single prompt string with special tokens.
  <https://huggingface.co/docs/transformers/main/en/chat_templating>
- **`huggingface_hub` InferenceClient** — call hosted models from Python.
  <https://huggingface.co/docs/huggingface_hub/guides/inference>
- **The ReAct paper** (Reason + Act) — the academic root of the Thought/Action/Observation loop.
  <https://arxiv.org/abs/2210.03629>
- **Prompting guide** — practical prompt-engineering patterns.
  <https://www.promptingguide.ai/>

---

## APIs & JSON

- ★ **MDN — Working with JSON** — the clearest JSON primer on the web.
  <https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON>
- **MDN — HTTP overview & status codes** — methods, headers, the `4xx`/`5xx` families.
  <https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview> ·
  <https://developer.mozilla.org/en-US/docs/Web/HTTP/Status>
- **Python `json` module docs** — `loads`/`dumps` and options.
  <https://docs.python.org/3/library/json.html>
- **JSONLint** — paste-and-validate when a payload won't parse.
  <https://jsonlint.com/>

### Free, no-auth public APIs used in this course (great for practice)

- **Open-Meteo** (weather + geocoding, no key): <https://open-meteo.com/>
- **REST Countries** (country data, no key): <https://restcountries.com/>
- **Wikipedia REST summary** (page summaries, no key):
  `https://en.wikipedia.org/api/rest_v1/page/summary/{topic}`
- **JSONPlaceholder** (fake REST API for testing): <https://jsonplaceholder.typicode.com/>
- **Public APIs list** (find more for your capstone): <https://github.com/public-apis/public-apis>

---

## Agent frameworks (what you'll meet in Units 2–4)

- ★ **smolagents** (Hugging Face — used in Unit 1):
  <https://huggingface.co/docs/smolagents/index> · Guided tour:
  <https://huggingface.co/docs/smolagents/guided_tour>
- **smolagents — Building good agents** (tool-design wisdom):
  <https://huggingface.co/docs/smolagents/tutorials/building_good_agents>
- **LangGraph** (graph/state-machine agents):
  <https://langchain-ai.github.io/langgraph/>
- **LlamaIndex** (data/RAG-centric agents):
  <https://docs.llamaindex.ai/>

---

## Security & evaluation (don't skip these going pro)

- **OWASP Top 10 for LLM Applications** — prompt injection, insecure tool use, and friends.
  <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- **GAIA benchmark** (the real course's final challenge):
  <https://huggingface.co/datasets/gaia-benchmark/GAIA>
- **smolagents — secure code execution** (sandboxing for code agents):
  <https://huggingface.co/docs/smolagents/tutorials/secure_code_execution>

---

## Using your AI pair-tutor well

- Ask it to **explain errors**, **quiz you**, **review your tool signatures**, and **generate extra practice**.
- Keep it in *tutor* mode (see the system prompt in [Module 0.6](../modules/00-onboarding-and-setup.md#06--configure-your-ai-pair-tutor)).
- For every "✅ What you should see," try to produce the result **before** asking the AI.

*Links were selected for being free, authoritative, and stable. If one moves, search its title — these are
all well-known resources.*
