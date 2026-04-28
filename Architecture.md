# Architecture

## Pipeline overview

`main.py` runs five stages in sequence. Each stage gets a `list[NewsItem]` and returns one. If any stage returns empty, the pipeline aborts early with a warning rather than sending an empty digest.

```
fetch_all()
    └─► prefilter()              # keyword/blacklist/age filtering (no LLM cost)
            └─► filter_seen()   # dedup against Supabase (exact + semantic)
                    └─► filter_all()     # LLM scoring via Groq
                            └─► notify_all()
                                    └─► save_items()  # only on success
```

Items are intentionally saved last. If notification fails, nothing is written to Supabase, so the same items will be retried on the next run.

---

## `src/fetcher.py`

**Responsibility:** fetch raw items from all sources, return `list[NewsItem]`.

### NewsItem

The central data model, defined here and passed through every stage:

```python
class NewsItem(BaseModel):
    title: str
    url: str
    source: str
    summary: str = ""
    published: str = ""
    one_liner: str = ""   # populated by filter stage
    score: int = 0        # populated by filter stage, used for sorting

    @computed_field
    def hash(self) -> str:
        return hashlib.md5(self.url.encode()).hexdigest()
```

`hash` is a computed Pydantic field — it's derived from `url` and is the identity key used for deduplication. It's not stored in the constructor, it's always recalculated.

### BaseFetcher and concrete fetchers

All fetchers implement `BaseFetcher`:

```python
class BaseFetcher(ABC):
    @abstractmethod
    def fetch(self) -> list[NewsItem]:
        ...
```

- `RSSFetcher(url, source_name)` — uses `feedparser` to parse any RSS/Atom feed. Maps `entry.link` → `url`, `entry.summary` → `summary`.
- `HNFetcher(query, min_points)` — hits the [HN Algolia API](https://hn.algolia.com/api). Falls back to the HN item URL if the story has no external link.
- `RedditFetcher(subreddit, sort, min_upvotes, max_results)` — hits the Reddit JSON API (no auth). Filters out low-upvote posts and discussion-only threads. Subreddits and thresholds are configurable via `[reddit]` in `configs/config.toml`.
- `fetch_all(fetchers=None)` — fires all sources in parallel via `ThreadPoolExecutor`. Pass a custom list to override the defaults.

---

## `src/vector_store.py`

**Responsibility:** deduplicate items against Supabase using two passes, and persist kept items after notification.

### Exact dedup

All incoming URL hashes are checked against the `items` table in Supabase in batches of 200. Items whose hash already exists are dropped immediately.

### Semantic dedup

For each item that survives the hash check, an embedding is generated from `title + summary` using `sentence-transformers` (`all-MiniLM-L6-v2`). A Supabase RPC (`match_items`) runs a vector similarity search with a cosine threshold of 0.8. Items that exceed the threshold are considered duplicates and dropped, even if their URL is different.

```python
def filter_seen(items: list[NewsItem]) -> list[NewsItem]:
    # 1. batch hash lookup — O(1) per item
    seen_hashes = _get_seen_hashes([item.hash for item in items])
    candidates = [item for item in items if item.hash not in seen_hashes]

    # 2. semantic similarity — one embedding + vector search per candidate
    new_items = [item for item in candidates if not is_similar(item)]
    return new_items
```

### Saving items

`save_items(items)` is called by `main.py` only after `notify_all()` returns `True`. Each item is upserted with its hash, metadata, and embedding so it's available for both exact and semantic dedup on future runs.

---

## `src/filter.py`

**Responsibility:** remove noise cheaply, then score what remains with an LLM.

### BaseFilter and GroqFilter

All filters implement `BaseFilter`:

```python
class BaseFilter(ABC):
    @abstractmethod
    def filter(self, items: list[NewsItem]) -> list[NewsItem]:
        ...
```

`GroqFilter` is the default implementation. It accepts an optional `client` argument for dependency injection (used in tests). `filter_all(items, filter_=None)` creates a `GroqFilter()` by default.

### Prefilter

Before any LLM calls, `prefilter()` drops items using three fast rules (in order):

1. **Age** — items older than `max_age_hours` (default 24h) are dropped. Items with no `published` date pass through.
2. **Blacklist** — items whose title+summary contain any blacklist term (hiring, funding, hackathon, etc.) are dropped.
3. **Keyword** — items must match at least one keyword (llm, transformer, benchmark, github, etc.) to pass.

Matching is case-insensitive and done on the concatenated `title + summary` string.

### LLM filter

Each surviving item is sent to Groq via `GroqFilter.filter_item()` with the system prompt from `configs/config.toml`. The prompt instructs the model to return strict JSON:

```json
{"keep": true, "score": 8, "one_liner": "..."}
```

Items pass if `keep == true` AND `score >= min_score` (default 7). Passing items get their `one_liner` and `score` fields populated. The final list is **sorted by score descending** so the highest-signal items always appear first in the digest regardless of fetch order. Up to `max_input_items` (default 30) items are sent per run.

### Fallback chain

`filter_item` tries models in the order defined by `fallback_order` in `[models]`. If a model raises any exception (rate limit, timeout, network error), it logs a warning and moves to the next model. Only after all models are exhausted does the item get dropped with reason `llm_error`. A low-score or `keep: false` response is a content decision — it returns immediately without trying other models.

Default chain: **Qwen3-32B → Llama 3.3 70B → Llama 4 Scout → DeepSeek R1**

### Parallelism

LLM calls are parallelized via `ThreadPoolExecutor(max_workers=FILTER_MAX_WORKERS)`. Workers fire simultaneously, so `max_workers` directly trades throughput against rate limit pressure. At 2 workers, 30 items take roughly 15 sequential "slots" against Groq's TPM cap.

### Reasoning model handling

Qwen3 and DeepSeek R1 return a `<think>...</think>` block before the JSON when thinking is enabled. The filter strips it:

```python
if "</think>" in raw:
    raw = raw.split("</think>")[-1].strip()
```

If JSON parsing fails, the exception is caught and the next fallback model is tried.

---

## `src/notifier.py`

**Responsibility:** format and deliver the final digest.

### BaseNotifier and concrete notifiers

All notifiers implement `BaseNotifier`:

```python
class BaseNotifier(ABC):
    @abstractmethod
    def format(self, items: list[NewsItem]) -> str:
        ...

    @abstractmethod
    def notify(self, items: list[NewsItem]) -> bool:
        ...
```

Each notifier owns both its formatting and its delivery — `format()` produces the channel-specific string, `notify()` sends it.

- **`TelegramNotifier`** — formats as an HTML-tagged message and sends via the Bot API. Uses `<b>`, `<a>`, `<i>`, `<code>` tags. `disable_web_page_preview` is set to avoid Telegram generating link previews for 20+ items.
- **`ResendEmailNotifier`** — formats as an HTML table and sends via [Resend](https://resend.com). Each row has the title (linked), one-liner, and source.

`notify_all(items, notifiers=None)` defaults to `[TelegramNotifier(), ResendEmailNotifier()]`. Pass a custom list to override. It returns `True` only if **all** notifiers succeed — a failure in any one prevents `save_items()` from running, so nothing is silently lost.

---

## `src/config.py`

**Responsibility:** single source of truth for all configuration.

Loads `configs/config.toml` at import time using the stdlib `tomllib` and exposes everything as module-level constants. Also loads `.env` via `python-dotenv`. Anything from `configs/config.toml` becomes a named constant (e.g. `FILTER_MIN_SCORE`); secrets come from environment variables.

All other modules import only from `src.config` — they never touch the TOML or `.env` directly.

`setup_logging()` reads the log level from `[logging] level` in `configs/config.toml` (default `"INFO"`).
