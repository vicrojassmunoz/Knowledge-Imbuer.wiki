# Configuration Reference

All tunable parameters live in `config.toml` at the project root. Secrets (API keys, credentials) are loaded from `.env` and are documented at the bottom.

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

## `[history]`

```toml
[history]
max_entries = 500
path = "data/history.json"
```

| Key | Type | Description |
|---|---|---|
| `max_entries` | int | Maximum number of URL hashes to keep in history. When the file exceeds this, the oldest entries are trimmed on save. 500 covers roughly a week of runs at default volume. |
| `path` | string | Path to the history file, relative to the project root. The `data/` directory must exist. |

---

## `[filter]`

```toml
[filter]
max_input_items = 50
max_workers = 3
min_score = 6
temperature = 0.1
max_tokens = 1024
system_prompt = "..."
```

| Key | Type | Description |
|---|---|---|
| `max_input_items` | int | Cap on how many items are sent to the LLM per run, taken from the front of the deduped list. Keeps costs and rate-limit exposure predictable. |
| `max_workers` | int | Number of parallel Groq API calls. Higher = faster, but hits TPM rate limits sooner. 3 is a safe default for the free tier. |
| `min_score` | int | Minimum score (1–10) an item must receive to be kept. 6 is the default; raise to 7–8 for a tighter digest. |
| `temperature` | float | LLM sampling temperature. Low (0.1) keeps scoring consistent and deterministic across runs. |
| `max_tokens` | int | Max tokens for the LLM response. The expected JSON output is short (~30 tokens), but reasoning models need headroom for their `<think>` block. |
| `system_prompt` | string | The editorial instructions given to the model. This is where the filtering personality lives — edit this to change what gets kept. |

### Tuning the filter

- **Too much noise getting through?** Raise `min_score` to 7 or 8.
- **Too many items getting dropped?** Lower `min_score` or soften the system prompt.
- **Runs too slow?** Raise `max_workers` (watch for 429s) or lower `max_input_items`.
- **Rate limits hitting hard?** Lower `max_workers` to 1–2.

---

## `[models]`

```toml
[models]
qwen = "qwen/qwen3-32b"
llama = "llama-3.3-70b-versatile"
scout = "meta-llama/llama-4-scout-17b-16e-instruct"
active = "qwen"
```

| Key | Type | Description |
|---|---|---|
| `qwen` / `llama` / `scout` | string | Groq model IDs. |
| `active` | string | Which model alias to use. Must match one of the keys above. |

To add a new model, add a key with its Groq model ID and update `active`.

---

## `[email]`

```toml
[email]
port = 465
```

| Key | Type | Description |
|---|---|---|
| `port` | int | SMTP port. 465 = SSL. Currently unused by the notifier (which uses Resend's API, not raw SMTP), but kept for a future SMTP path. |

---

## Environment variables (`.env`)

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | yes | Groq API key for LLM filtering. |
| `RESEND_API_KEY` | yes | Resend API key for email delivery. |
| `EMAIL_FROM` | yes | Sender address (must be verified in Resend). |
| `EMAIL_TO` | yes | Recipient address for the digest. |
| `TELEGRAM_TOKEN` | yes | Token for your Telegram bot (from @BotFather). |
| `TELEGRAM_CHAT_ID` | yes | Chat or channel ID to send the digest to. |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | no | SMTP credentials, reserved for a future raw-SMTP notifier. |
| `GEMINI_API_KEY` | no | Reserved, not used yet. |
