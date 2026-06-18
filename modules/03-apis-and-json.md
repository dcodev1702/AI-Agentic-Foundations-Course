# Module 3 — APIs & JSON

**Category:** APIs & JSON · **Time:** ~6 hours · **Prereq:** [Module 2](02-llm-foundations.md)

> Goal: become fluent in **JSON** (the data format of everything in agent-land) and **HTTP/REST APIs**
> (how tools reach the outside world). You'll finish by wrapping a real public API into a clean,
> validated, agent-ready tool.

**Why this matters for agents:** an agent's *actions* are almost always API calls — search the web, look
up weather, query a database, post a message. The model emits a JSON tool call; your tool turns it into an
HTTP request; the API returns JSON; you hand a clean result back. **JSON in, HTTP out, JSON back.**

> All labs in this module use **free, public, no-auth APIs** so you can run everything immediately.

**Contents**
- [3.1 JSON deep dive ★](#31--json-deep-dive-)
- [3.2 HTTP fundamentals](#32--http-fundamentals)
- [3.3 Calling REST APIs with `requests`](#33--calling-rest-apis-with-requests)
- [3.4 Auth, headers, rate limits & retries](#34--auth-headers-rate-limits--retries)
- [3.5 Wrap an API as a tool ★](#35--wrap-an-api-as-a-tool-)
- [🏁 Checkpoint project: The API Tool Pack](#-checkpoint-project-the-api-tool-pack)
- [✅ Module 3 checklist](#-module-3-checklist)

---

## 3.1 — JSON deep dive ★

> ★ **Instructor Pick.** "JSON is the lingua franca of agents." Messages, tool calls, and API payloads are
> all JSON. Fluency here pays off on every single day of the real course.

🎯 **Learn.** **JSON** (JavaScript Object Notation) is a text format for structured data. It maps almost
perfectly onto Python types you already know from Module 1.3:

| JSON | Python | Example |
|------|--------|---------|
| object | `dict` | `{"name": "Alfred"}` |
| array | `list` | `[1, 2, 3]` |
| string | `str` | `"hello"` |
| number | `int` / `float` | `42`, `3.14` |
| `true` / `false` | `True` / `False` | note the lowercase in JSON |
| `null` | `None` | absence of a value |

Two operations are everything:
- **Parse / deserialize:** JSON text → Python object (`json.loads`).
- **Serialize:** Python object → JSON text (`json.dumps`).

🧪 **Example** — `m3_json.py`:

```python
import json

# A JSON string (note: double quotes only, lowercase true/null)
raw = '''
{
  "agent": "Alfred",
  "version": 2,
  "ready": true,
  "tools": ["web_search", "weather"],
  "owner": null
}
'''

obj = json.loads(raw)            # JSON text -> Python dict
print(type(obj), obj["agent"])
print("Tool count:", len(obj["tools"]))
print("Ready?", obj["ready"], "| Owner:", obj["owner"])

# Back to JSON text, pretty-printed
back = json.dumps(obj, indent=2)
print(back)
```

✅ **What you should see:**

```text
<class 'dict'> Alfred
Tool count: 2
Ready? True | Owner: None
{
  "agent": "Alfred",
  "version": 2,
  "ready": true,
  "tools": [
    "web_search",
    "weather"
  ],
  "owner": null
}
```

> Notice the round-trip: `true`→`True`→`true`, `null`→`None`→`null`. **Common JSON gotchas:** only double
> quotes (no single quotes), no trailing commas, keys must be strings. A single typo makes the whole
> document invalid — which is exactly why Module 2's defensive parsing matters for LLM output.

🧪 **Navigating nested JSON** (real APIs are deeply nested — practice the "drill down"):

```python
import json
payload = json.loads('''
{
  "city": "Paris",
  "current": {"temp_c": 18, "conditions": ["sunny", "breezy"]},
  "forecast": [{"day": "Mon", "high": 20}, {"day": "Tue", "high": 17}]
}
''')

print(payload["current"]["temp_c"])          # 18
print(payload["current"]["conditions"][0])   # "sunny"
print(payload["forecast"][1]["high"])        # 17
```

✅ **What you should see:**

```text
18
sunny
17
```

🛠️ **Your task.** Given this JSON string, parse it and print the email of the **second** user, and the
total number of users:

```python
raw = '{"users":[{"name":"Ada","email":"ada@x.io"},{"name":"Lin","email":"lin@x.io"}]}'
```

✅ **Expected output:**

```text
lin@x.io
2
```

🔎 **Demonstrate understanding.** Why does `json.loads('{"x": True}')` fail, but `json.loads('{"x": true}')`
succeed? *(JSON booleans are lowercase; `True` is Python, not JSON.)* Try both and read the error.

---

## 3.2 — HTTP fundamentals

🎯 **Learn.** APIs talk over **HTTP**, the request/response protocol of the web. A request has:

- A **method** (the verb): `GET` (read), `POST` (create/submit), `PUT`/`PATCH` (update), `DELETE` (remove).
- A **URL** with an optional **query string**: `https://api.example.com/weather?city=Paris&units=metric`.
- **Headers** (metadata): `Authorization`, `Content-Type`, `User-Agent`, etc.
- An optional **body** (data you send, often JSON — for `POST`/`PUT`).

The response has:

- A **status code** (the outcome), grouped by first digit:

| Range | Meaning | Examples |
|-------|---------|----------|
| `2xx` | success | `200 OK`, `201 Created` |
| `3xx` | redirect | `301`, `304` |
| `4xx` | **you** sent something wrong | `400` bad request, `401` unauthorized, `404` not found, `429` rate-limited |
| `5xx` | the **server** broke | `500`, `503` |

- **Headers** and usually a **body** (often JSON).

> **Mental model:** an API endpoint is a function you call over the network. The URL + method + query/body
> are the *arguments*; the status code tells you if it worked; the JSON body is the *return value*.

🧪 **Example — anatomy of a URL** (`m3_url.py`, no network needed):

```python
from urllib.parse import urlencode

base = "https://api.open-meteo.com/v1/forecast"
params = {"latitude": 48.85, "longitude": 2.35, "current": "temperature_2m"}
url = f"{base}?{urlencode(params)}"
print(url)
```

✅ **What you should see:**

```text
https://api.open-meteo.com/v1/forecast?latitude=48.85&longitude=2.35&current=temperature_2m
```

> `urlencode` builds the `?key=value&key=value` query string safely (escaping spaces/special chars).
> You rarely build it by hand — `requests` does it for you (next section) — but seeing it once explains
> what "query parameters" are.

🛠️ **Your task.** Match each scenario to its likely status code: (a) you forgot your API key,
(b) the resource ID doesn't exist, (c) you called too fast, (d) it worked, (e) the provider's server crashed.

🔎 **Demonstrate understanding.** For an agent tool, why must you treat a `4xx` differently from a `5xx`?
*(Hint: `4xx` usually means fix the request/arguments; `5xx` means retry later.)*

---

## 3.3 — Calling REST APIs with `requests`

🎯 **Learn.** `requests` is Python's most popular third-party HTTP library. The core pattern is four lines:

```python
import requests
resp = requests.get(url, params={...}, timeout=10)
resp.raise_for_status()        # turn 4xx/5xx into an exception
data = resp.json()             # parse JSON body -> Python dict/list
```

🧪 **Lab — call a real, free, no-auth API (Open-Meteo weather).** Run `m3_requests.py`:

```python
import requests

def get_current_temperature(latitude: float, longitude: float) -> float:
    """Get the current temperature (°C) for a coordinate via Open-Meteo."""
    resp = requests.get(
        "https://api.open-meteo.com/v1/forecast",
        params={"latitude": latitude, "longitude": longitude, "current": "temperature_2m"},
        timeout=10,
    )
    resp.raise_for_status()
    data = resp.json()
    return data["current"]["temperature_2m"]

paris = get_current_temperature(48.85, 2.35)
print(f"Paris is currently {paris}°C")
```

✅ **What you should see** (the number changes with real weather):

```text
Paris is currently 19.3°C
```

> You just did the entire "tool action" pipeline: build params → GET → check status → parse JSON → pull
> the value out of nested data. Sit with that — **this is what a weather tool *is*.**

🧪 **Another free API — REST Countries** (practice navigating a different JSON shape):

```python
import requests

def country_facts(name: str) -> dict:
    """Return capital, region, and population for a country."""
    resp = requests.get(f"https://restcountries.com/v3.1/name/{name}", timeout=10)
    resp.raise_for_status()
    c = resp.json()[0]                 # API returns a list; take the first match
    return {
        "capital": c["capital"][0],
        "region": c["region"],
        "population": c["population"],
    }

print(country_facts("Norway"))
```

✅ **What you should see** (population updates over time):

```text
{'capital': 'Oslo', 'region': 'Europe', 'population': 5379475}
```

🛠️ **Your task.** Using the free **JSONPlaceholder** test API, write `get_post_title(post_id: int) -> str`
that GETs `https://jsonplaceholder.typicode.com/posts/{post_id}` and returns the `"title"` field. Call it
with `1`.

✅ **Expected:** a title string (for id `1` it begins `"sunt aut facere..."`).

🔎 **Demonstrate understanding.** What does `resp.raise_for_status()` do, and why is calling it *before*
`resp.json()` a good habit for a tool? *(Hint: a `404` page isn't valid JSON — parsing it would throw a
confusing error instead of a clear "not found.")*

---

## 3.4 — Auth, headers, rate limits & retries

🎯 **Learn.** Real APIs add three concerns your tools must handle gracefully.

**1. Authentication** — proving who you are, usually via a header:

```python
headers = {"Authorization": f"Bearer {api_key}"}
resp = requests.get(url, headers=headers, timeout=10)
```

> ★ **Instructor Pick — secrets.** Load keys from environment/`.env` (Module 0), **never** hard-code them.
> The `Bearer <token>` pattern is exactly how you'll send your `HF_TOKEN` to Hugging Face.

**2. Rate limits** — providers cap requests; exceeding them returns **`429 Too Many Requests`**, often with
a `Retry-After` header. Agents make *many* calls, so you *will* hit these.

**3. Retries with backoff** — transient failures (`429`, `5xx`, timeouts) should be retried a few times with
increasing delays (**exponential backoff**), not hammered instantly.

🧪 **Example — a robust GET with retries & backoff** (`m3_robust.py`). This is solid starter plumbing for
agent tools:

```python
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
import random
import time

import requests

def retry_after_seconds(value: str | None, fallback: float) -> float:
    """Parse Retry-After seconds or HTTP-date; fall back if it is absent/invalid."""
    if not value:
        return fallback
    try:
        return max(0.0, float(value))
    except ValueError:
        try:
            retry_at = parsedate_to_datetime(value)
            if retry_at.tzinfo is None:
                retry_at = retry_at.replace(tzinfo=timezone.utc)
            return max(0.0, (retry_at - datetime.now(timezone.utc)).total_seconds())
        except (TypeError, ValueError, OverflowError):
            return fallback

def robust_get(
    url: str,
    params: dict | None = None,
    max_retries: int = 3,
    timeout: float = 10,
) -> dict | list:
    """GET JSON with retries on timeouts, connection errors, 429, and 5xx.

    Args:
        url: The endpoint.
        params: Optional query parameters.
        max_retries: How many times to retry transient failures.
        timeout: Per-request timeout in seconds.

    Returns:
        The parsed JSON body.

    Raises:
        requests.RequestException: on network failures, non-retryable errors, or exhausted retries.
        ValueError: if max_retries is less than 1.
    """
    if max_retries < 1:
        raise ValueError("max_retries must be at least 1")

    headers = {"User-Agent": "agent-ready-course/1.0"}
    delay = 1.0
    for attempt in range(1, max_retries + 1):
        try:
            resp = requests.get(url, params=params, headers=headers, timeout=timeout)
        except (requests.Timeout, requests.ConnectionError) as e:
            if attempt == max_retries:
                raise
            wait = min(delay, 30.0) + random.uniform(0, 0.25)
            print(f"[retry {attempt}] {type(e).__name__}; waiting {wait:.1f}s")
            time.sleep(wait)
            delay *= 2
            continue

        if resp.status_code == 429 or resp.status_code >= 500:
            if attempt == max_retries:
                resp.raise_for_status()
            wait = min(retry_after_seconds(resp.headers.get("Retry-After"), delay), 30.0)
            if "Retry-After" not in resp.headers:
                wait += random.uniform(0, 0.25)
            print(f"[retry {attempt}] {resp.status_code}; waiting {wait:.1f}s")
            time.sleep(wait)
            delay *= 2                      # exponential backoff
            continue

        resp.raise_for_status()             # raise on other 4xx (e.g. 404) — don't retry
        return resp.json()

    raise RuntimeError("unreachable")

data = robust_get(
    "https://api.open-meteo.com/v1/forecast",
    params={"latitude": 59.91, "longitude": 10.75, "current": "temperature_2m"},
)
print("Oslo temp:", data["current"]["temperature_2m"], "°C")
```

✅ **What you should see** (no retries needed on a healthy API):

```text
Oslo temp: 8.4 °C
```

> **Why this is here:** when your agent calls a flaky search API on step 6 of 10, this backoff logic is the
> difference between "recovered and finished" and "crashed the whole run." The real course's tools rely on
> exactly this resilience.

🛠️ **Your task.** Change the `User-Agent` value to include your initials (some APIs require a useful
User-Agent). Then deliberately call `robust_get("https://jsonplaceholder.typicode.com/posts/99999")` and
confirm a `404` raises *immediately* (no pointless retries), with a clear error.

🔎 **Demonstrate understanding.** Why retry on `429`/`5xx` but **not** on `404`/`400`? Connect this to the
`4xx`-vs-`5xx` distinction from 3.2.

---

## 3.5 — Wrap an API as a tool ★

> ★ **Instructor Pick.** This sub-module is the literal seam between Module 1 (functions), Module 2 (tools),
> and the real course. A "tool" is just a great function that (often) calls an API and returns a clean result.

🎯 **Learn.** An agent-ready API tool combines everything so far:

1. **Great signature** — descriptive name, type hints, docstring with `Args:` (Module 1.2).
2. **Validate inputs** — the *LLM* picks the arguments; check them (Module 1.6).
3. **Call the API robustly** — params, status check, retries (Module 3.3–3.4).
4. **Return a clean, small result** — not the raw 5,000-line payload. The model has to *read* what you
   return, so distill it (and keep token cost down).
5. **Fail with a clear message** — a good error is something the agent can read and recover from.

🧪 **Example — a polished weather tool** (`m3_tool.py`):

```python
import requests

def get_weather(city: str) -> str:
    """Get the current weather for a city, as a short human-readable string.

    Args:
        city: The city name to look up, e.g. "Paris" or "Tokyo".

    Returns:
        A concise weather summary, or a clear message if the city can't be found.
    """
    if not city or not city.strip():
        raise ValueError("city must be a non-empty string")

    # 1) Geocode the city name -> latitude/longitude (free, no auth)
    geo = requests.get(
        "https://geocoding-api.open-meteo.com/v1/search",
        params={"name": city, "count": 1}, timeout=10,
    )
    geo.raise_for_status()
    results = geo.json().get("results")
    if not results:
        return f"Could not find a city named {city!r}."
    place = results[0]
    lat, lon = place["latitude"], place["longitude"]

    # 2) Fetch current weather for those coordinates
    wx = requests.get(
        "https://api.open-meteo.com/v1/forecast",
        params={"latitude": lat, "longitude": lon,
                "current": "temperature_2m,wind_speed_10m"},
        timeout=10,
    )
    wx.raise_for_status()
    cur = wx.json()["current"]

    # 3) Return a SMALL, clean result the model can read cheaply
    return (f"{place['name']}, {place.get('country', '')}: "
            f"{cur['temperature_2m']}°C, wind {cur['wind_speed_10m']} km/h.")

if __name__ == "__main__":
    print(get_weather("Paris"))
    print(get_weather("Tokyo"))
    print(get_weather("Nowhereville123"))
```

✅ **What you should see** (numbers vary; the structure won't):

```text
Paris, France: 19.1°C, wind 8.3 km/h.
Tokyo, Japan: 24.6°C, wind 11.0 km/h.
Could not find a city named 'Nowhereville123'.
```

> **Look how agent-ready this is:** an LLM reading the name `get_weather`, the typed `city: str`, and the
> docstring knows exactly when and how to call it. The chained geocode→forecast logic is hidden behind a
> single clean call — which is *exactly* what a good tool does. In Module 4 you'll add one decorator and
> hand this to a real agent.

🛠️ **Your task.** Build a second tool `country_capital(country: str) -> str` using REST Countries (3.3) that
returns just `"<Country>'s capital is <Capital>."`, validates input, and returns a clear message for an
unknown country (handle the request error). Keep the return string short.

✅ **Expected:** `country_capital("Japan")` → `"Japan's capital is Tokyo."`

🔎 **Demonstrate understanding (add to `REFLECTION.md`).** Your tool could return the API's full raw JSON
instead of a short string. Give two concrete reasons a *small, clean* return value is better for an agent.
*(Think: the model must read it (tokens/cost), and noise hurts its next decision.)*

---

## 🏁 Checkpoint project: The API Tool Pack

> Your **Day 3 (morning) deliverable** and a certificate checklist item. These tools become your agent's
> capabilities in the capstone.

**Build `api_tools.py`** containing **three** agent-ready tools, each meeting the 5-point bar from 3.5
(great signature · input validation · robust call · clean small return · clear errors):

1. `get_weather(city: str) -> str` — from 3.5 (reuse it).
2. `country_capital(country: str) -> str` — from your 3.5 task.
3. `wikipedia_summary(topic: str) -> str` — URL-encode the topic path (for example with
   `urllib.parse.quote(topic.strip().replace(" ", "_"), safe="")`), GET
   `https://en.wikipedia.org/api/rest_v1/page/summary/{topic}` with your shared `User-Agent`, and return the
   `"extract"` field (the short summary), trimmed to ~max 500 characters. Handle a `404` (unknown topic) with
   a clear message.

Add a shared `robust_get` helper (from 3.4) and use it in all three tools. Finish with a `__main__` block
that demonstrates each tool on a valid input and a deliberately-bad input.

✅ **What success looks like.** `python api_tools.py` prints clean one/two-line results for valid inputs and
graceful messages (no raw tracebacks) for bad inputs. Every function has full type hints + an `Args:` docstring.

🔎 **Demonstrate understanding (REFLECTION.md).** For each tool, write the one-sentence description an LLM
would read to decide whether to call it. Then explain: if two of your tools could plausibly answer the same
query, how does a *clear, distinct* description help the model choose correctly?

> ★ **Instructor Pick.** Keep `api_tools.py`. In Module 4 you'll register these exact functions with a real
> agent and watch the model decide which one to call. Everything has been building to that moment.

---

## ✅ Module 3 checklist

- [ ] I can parse and serialize JSON and navigate deeply-nested objects/arrays.
- [ ] I can map every JSON type to its Python equivalent (incl. `true`/`null`).
- [ ] I understand HTTP methods, query params, headers, bodies, and status-code families.
- [ ] I can call a REST API with `requests`, check status, and parse JSON.
- [ ] I can add auth headers, and implement retries with exponential backoff for `429`/`5xx`.
- [ ] I can wrap an API into a validated, clean-returning, agent-ready tool.
- [ ] ✅ **API Tool Pack checkpoint complete** with reflection.

➡️ **Next:** [Module 4 — Capstone: Build Your First Agent](04-capstone-build-your-first-agent.md)
