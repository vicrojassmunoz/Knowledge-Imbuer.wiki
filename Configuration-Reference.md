# Configuration Reference

All tunable parameters live in `configs/config.toml`. Secrets (API keys, credentials) are loaded from `.env` and are documented at the bottom.

---

## `[rss_sources]`

```toml
[rss_sources]
sources = [
    { url = "https://arxiv.org/rss/cs.AI", name = "Arxiv CS.AI" },
    ...
]
```

| Key | Type | Description |
|---|---|---|
| `sources` | array of `{url, name}` | RSS/Atom feeds to fetch. `name` is used as the `source` field on each item and shown in the digest. |

Add or remove entries freely — the fetcher iterates over this list with no hardcoded assumptions.

---

## `[hn]`

```toml
[hn]
query = "AI ML machine learning LLM"
min_points = 50
url = "https://hn.algolia.com/api/v1/search"
```

| Key | Type | Description |
|---|---|---|
| `query` | string | Full-text search query sent to the HN Algolia API. |
| `min_points` | int | Minimum score a story must have to be included. Raise this to get fewer, higher-signal HN items. |
| `url` | string | Algolia API endpoint. No reason to change this. |

---

## `[reddit]`

```toml
[reddit]
base_url = "https://www.reddit.com"
min_upvotes = 50
max_results = 25
subreddits = [
    { name = "MachineLearning", sort = "hot" },
    { name = "LocalLLaMA", sort = "hot" },
]
```

| Key | Type | Description |
|---|---|---|
| `base_url` | string | Reddit JSON API base URL. No reason to change this. |
| `min_upvotes` | int | Minimum upvotes a post must have to be included. |
| `max_results` | int | Maximum posts to fetch per subreddit per run. |
| `subreddits` | array of `{name, sort}` | Subreddits to monitor. `sort` can be `hot`, `top`, or `new`. |

---

## `[filter]`

```toml
[filter]
max_input_items = 30
max_workers = 2
min_score = 7
temperature = 0.1
max_tokens = 1024
system_prompt = "..."
```

| Key | Type | Description |
|---|---|---|
| `max_input_items` | int | Cap on how many items are sent to the LLM per run, after prefiltering. Keeps costs and rate-limit exposure predictable. |
| `max_workers` | int | Number of parallel Groq API calls. Higher = faster, but hits TPM rate limits sooner. 2 is a safe default for the free tier. |
| `min_score` | int | Minimum score (1–10) an item must receive to be kept. Default is 7; raise to 8–9 for a tighter digest. |
| `temperature` | float | LLM sampling temperature. Low (0.1) keeps scoring consistent and deterministic across runs. |
| `max_tokens` | int | Max tokens for the LLM response. The expected JSON output is short (~30 tokens), but reasoning models need headroom for their `<think>` block. |
| `system_prompt` | string | The editorial instructions given to the model. This is where the filtering personality lives — edit this to change what gets kept. |

### Tuning the filter

- **Too much noise getting through?** Raise `min_score` to 8 or 9, or tighten the system prompt.
- **Too many items getting dropped?** Lower `min_score` or soften the system prompt.
- **Runs too slow?** Raise `max_workers` (watch for 429s) or lower `max_input_items`.
- **Rate limits hitting hard?** Lower `max_workers` to 1.

---

## `[prefilter]`

```toml
[prefilter]
keywords = ["llm", "language model", "transformer", ...]
blacklist = ["hiring", "hackathon", "funding", ...]
max_age_hours = 24
```

| Key | Type | Description |
|---|---|---|
| `keywords` | array of strings | An item must match at least one of these (case-insensitive, checked against `title + summary`) to proceed to LLM filtering. |
| `blacklist` | array of strings | Items matching any of these are dropped before keyword checking. Takes priority over keywords. |
| `max_age_hours` | int | Maximum age of an item's `published` date. Items older than this are dropped. Items with no date pass through. |

Prefiltering runs before any LLM calls and is cheap — it only does string matching. Use it aggressively to keep LLM costs low.

---

## `[models]`

```toml
[models]
qwen = "qwen/qwen3-32b"
llama = "llama-3.3-70b-versatile"
scout = "meta-llama/llama-4-scout-17b-16e-instruct"
deepseek = "deepseek-r1-distill-llama-70b"
active = "qwen"
fallback_order = ["qwen", "llama", "scout", "deepseek"]
```

| Key | Type | Description |
|---|---|---|
| `qwen` / `llama` / `scout` / `deepseek` | string | Groq model IDs. Keys are aliases — the values are the actual Groq model identifiers. |
| `active` | string | Primary model alias. Must match one of the alias keys above. |
| `fallback_order` | array of strings | Ordered list of model aliases to try per item. On any API exception the next model in the list is tried; a low-score or `keep: false` response returns immediately without fallback. |

To add a new model: add a key with its Groq model ID, then append the alias to `fallback_order`. To promote a model to primary, change `active` — it doesn't need to be first in `fallback_order` (though keeping them aligned avoids confusion).

---

## `[logging]`

```toml
[logging]
level = "INFO"
```

| Key | Type | Description |
|---|---|---|
| `level` | string | Log level passed to Python's `logging` module. Set to `"DEBUG"` locally for verbose output. Accepts any standard level name (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |

---

## Environment variables (`.env`)

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | yes | Groq API key for LLM filtering. |
| `SUPABASE_URL` | yes | Supabase project URL (e.g. `https://xyz.supabase.co`). |
| `SUPABASE_KEY` | yes | Supabase anon or service role key. |
| `RESEND_API_KEY` | yes | Resend API key for email delivery. |
| `EMAIL_FROM` | yes | Sender address (must be verified in Resend). |
| `EMAIL_TO` | yes | Recipient address for the digest. |
| `TELEGRAM_TOKEN` | yes | Token for your Telegram bot (from @BotFather). |
| `TELEGRAM_CHAT_ID` | yes | Chat or channel ID to send the digest to. |
