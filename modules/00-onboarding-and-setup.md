# Module 0 — Onboarding & Setup

**Category:** Setup / Python · **Time:** ~2 hours · **Prereq:** none

> Goal: by the end of this module you have a working Python + VS Code environment, a Hugging Face
> account with an access token, your AI pair-tutor ready, and you've run your very first line of Python.
> Nothing later in the course works without this, so don't skip it.

**Contents**
- [0.1 What you're setting up and why](#01--what-youre-setting-up-and-why)
- [0.2 Install Python](#02--install-python)
- [0.3 Install VS Code + extensions](#03--install-vs-code--extensions)
- [0.4 Create your project folder + virtual environment](#04--create-your-project-folder--virtual-environment)
- [0.5 Create a Hugging Face account + access token](#05--create-a-hugging-face-account--access-token)
- [0.6 Configure your AI pair-tutor](#06--configure-your-ai-pair-tutor)
- [0.7 Hello, course!](#07--hello-course)
- [✅ Module 0 checklist](#-module-0-checklist)

---

## 0.1 — What you're setting up and why

🎯 **Learn.** An AI agent is, in the end, **a Python program that talks to a language model and calls tools.**
To build one you need four things on your machine:

| Thing | Why you need it |
|-------|-----------------|
| **Python 3.11+** | The language every agent framework (smolagents, LangGraph, LlamaIndex) is written in. |
| **VS Code** | Your editor + integrated terminal + where Copilot/your AI tutor lives. |
| **A virtual environment** | Keeps each project's packages isolated so they don't collide. |
| **A Hugging Face account + token** | To call hosted models, and later to publish agents and Spaces. |

> ★ **Instructor Pick.** Do the setup *manually* once, even though an AI could script it for you.
> Knowing where Python lives, what a venv is, and how a token is stored saves you hours of confusion later.

---

## 0.2 — Install Python

🎯 **Learn.** "Python" is both a language and an interpreter program. You install the interpreter; your
code files (`.py`) are run *by* it.

🧪 **Do this (Windows):**

1. Go to <https://www.python.org/downloads/> and download **Python 3.11 or newer**.
2. Run the installer. **Critically: tick "Add python.exe to PATH"** on the first screen.
3. Finish the install.

Then open a **new** PowerShell window and run:

```powershell
python --version
```

✅ **What you should see** (your exact patch number may differ):

```text
Python 3.12.4
```

> If you instead see something about the *Microsoft Store* opening, the PATH alias is hijacked.
> Fix: Settings → Apps → Advanced app settings → App execution aliases → turn **off** the two
> "python.exe" / "python3.exe" entries, then reopen PowerShell.

🛠️ **Your task.** Also confirm `pip` (Python's package installer) works:

```powershell
pip --version
```

✅ **What you should see** — a version string ending in a path inside your Python install, e.g.:

```text
pip 24.0 from C:\Users\you\AppData\...\site-packages\pip (python 3.12)
```

🔎 **Demonstrate understanding.** In one sentence, what is the difference between *Python the language*
and *the `python` command* you just ran? *(Answer for yourself, then ask your AI tutor to check it.)*

---

## 0.3 — Install VS Code + extensions

🎯 **Learn.** VS Code is a code editor with a built-in terminal and an extension marketplace. The two
extensions you need:

- **Python** (by Microsoft) — syntax, debugging, venv detection.
- **GitHub Copilot / Copilot Chat** *(optional but recommended)* — your in-editor AI tutor.

🧪 **Do this:**

1. Download VS Code: <https://code.visualstudio.com/>.
2. Install it, open it.
3. Open the Extensions panel (`Ctrl+Shift+X`), search **"Python"**, install the Microsoft one.
4. *(Optional)* search **"GitHub Copilot"**, install, and sign in.

✅ **What you should see.** A left sidebar with the Extensions icon, and "Python" listed under *Installed*.

🛠️ **Your task.** Open VS Code's integrated terminal with `` Ctrl+` `` (backtick). Confirm it's PowerShell
and run `python --version` *inside VS Code* — it should match Step 0.2.

---

## 0.4 — Create your project folder + virtual environment

🎯 **Learn.** A **virtual environment (venv)** is a private copy of Python + packages for *one* project.
Without it, installing a package for project A can break project B. You'll create one venv for this course.

🧪 **Do this** in the VS Code terminal:

```powershell
# 1. Make a folder for your course work and move into it
mkdir agent-ready-work
cd agent-ready-work

# 2. Create a virtual environment named ".venv"
python -m venv .venv

# 3. Activate it
.\.venv\Scripts\Activate.ps1
```

✅ **What you should see.** Your prompt now starts with `(.venv)`:

```text
(.venv) PS C:\Users\you\agent-ready-work>
```

> If activation is blocked by an execution-policy error, run this once, then retry activation:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```

🛠️ **Your task.** With the venv active, install the packages we'll use across the course and freeze them:

```powershell
pip install requests rich python-dotenv
pip freeze > requirements.txt
```

✅ **What you should see.** `pip` downloads a few packages, and a new `requirements.txt` file appears
listing them with versions (e.g. `requests==2.32.3`).

🧪 **Smoke test — prove the packages import from this venv:**

```powershell
python -c "import requests, rich, dotenv; print('course packages ok')"
```

✅ **Expected output:**

```text
course packages ok
```

🔎 **Demonstrate understanding.** Why does `requirements.txt` matter? *(Hint: think about a teammate —
or future you — recreating this exact environment on another machine with `pip install -r requirements.txt`.)*

---

## 0.5 — Create a Hugging Face account + access token

🎯 **Learn.** Hugging Face (HF) is the "GitHub of AI" — it hosts models, datasets, and **Spaces** (hosted
apps). The real Agents Course publishes your agents here. You'll also use HF's hosted inference to call
models without a GPU. An **access token** is a secret password your code uses to authenticate to HF.

🧪 **Do this:**

1. Create a free account: <https://huggingface.co/join>.
2. Go to **Settings → Access Tokens**: <https://huggingface.co/settings/tokens>.
3. Click **Create new token**, give it a name like `agent-ready`, choose **Read** access for now, create it.
4. **Copy the token now** (you can't see it again later).

🛠️ **Your task — store the token safely (never hard-code secrets).** In your `agent-ready-work` folder,
create a file named exactly `.env`:

```text
HF_TOKEN=hf_your_copied_token_here
```

Then create a `.gitignore` so you never accidentally commit secrets:

```text
.venv/
.env
__pycache__/
```

✅ **What you should see.** Two new files, `.env` and `.gitignore`. Your token lives only in `.env`,
which git will ignore.

> ★ **Instructor Pick — security.** A leaked token can let others run inference on your account (and rack
> up usage). Treat it like a credit-card number: never paste it into code, screenshots, chats, or a public repo.
> If it ever leaks, revoke it on the tokens page and make a new one.
>
> **Later:** publishing a Space or pushing artifacts to the Hub may require a token with **Write** permission
> or `hf auth login`. Start with the least privilege you need: Read for learning/inference, Write only when
> you are ready to publish.

🔎 **Demonstrate understanding.** Explain why we put the token in `.env` and added `.env` to `.gitignore`,
instead of writing `HF_TOKEN = "hf_..."` directly in a Python file.

---

## 0.6 — Configure your AI pair-tutor

🎯 **Learn.** If you have **Claude Opus 4.8**, **GPT 5.5**, or another capable AI assistant available, use it
as your *tutor*, not your *autocomplete*. Set the relationship up correctly now.

🛠️ **Your task — paste this "system prompt" to your AI tutor at the start of each study session:**

```text
You are my patient programming tutor for an AI-agents readiness course.
Rules:
- When I share an error, explain the cause before giving a fix.
- When I ask for the answer to a task, FIRST ask me what I think, then guide me.
- Quiz me when I ask. Grade honestly and point out gaps.
- Prefer small, runnable examples. Keep explanations concrete.
- Never just hand me a finished solution to a "Your task" item unless I say "I'm stuck, show me."
```

✅ **What you should see.** The model acknowledges the rules and offers to begin. Try it: ask it to
*"quiz me on what a virtual environment is."*

🔎 **Demonstrate understanding.** Why is "explain before fixing" a better learning loop than "just give me
the corrected code"?

---

## 0.7 — Hello, course!

🎯 **Learn.** Time to run real Python. A `.py` file is a plain-text script the interpreter executes top to bottom.

🧪 **Do this.** In VS Code, create a file `hello.py` in `agent-ready-work` with:

```python
import sys

print("Agent-Ready: setup complete!")
print(f"Python version: {sys.version.split()[0]}")
print(f"Running from: {sys.executable}")
```

Run it from the terminal (venv still active):

```powershell
python hello.py
```

✅ **What you should see** (paths/version will differ):

```text
Agent-Ready: setup complete!
Python version: 3.12.4
Running from: C:\Users\you\agent-ready-work\.venv\Scripts\python.exe
```

> The key thing to notice: **"Running from" points inside `.venv`.** That confirms your editor and terminal
> are using the project's virtual environment, not some other global Python. This single check prevents a
> huge class of "but it works on my machine" problems.

🔎 **Demonstrate understanding.** Change the script to also print the result of `2 ** 10`. Predict the
number *before* you run it, then verify. *(`**` is "to the power of".)*

---

## ✅ Module 0 checklist

You're ready to start Module 1 when **all** of these are true:

- [ ] `python --version` shows 3.11+ in a fresh terminal.
- [ ] `pip --version` works.
- [ ] VS Code is installed with the **Python** extension.
- [ ] You created `agent-ready-work` with an **activated** `.venv` (prompt shows `(.venv)`).
- [ ] `requests`, `rich`, and `python-dotenv` are installed; the smoke test passes; `requirements.txt` exists.
- [ ] You have a Hugging Face account and a **Read** access token saved in `.env`.
- [ ] `.gitignore` contains `.env` and `.venv/`.
- [ ] Your AI tutor is primed with the tutor system prompt.
- [ ] `python hello.py` runs and "Running from" points inside `.venv`.

➡️ **Next:** [Module 1 — Python Foundations](01-python-foundations.md)
