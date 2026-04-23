# Architecture

## Pipeline overview

`main.py` runs five stages in sequence. Each stage gets a `list[NewsItem]` and returns one (or a tuple). If any stage returns empty, the pipeline aborts early with a warning rather than sending an empty digest.

```
fetch_all()
    └─► filter_seen()            # dedup against history
            └─► filter_all()     # keyword prefilter, then LLM scoring
                    └─► notify_all()
                            └─► save_history()  # only on success
```

History is intentionally saved last. If notification fails, the items are not marked as seen, so they'll be retried on the next run.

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
- `fetch_all(fetchers=None)` — fires all sources in parallel via `ThreadPoolExecutor`. Defaults to `[RSSFetcher(...) for each RSS source] + [HNFetcher()]`. Pass a custom list to override.

---

## `src/dedup.py`

**Responsibility:** filter out items already seen in previous runs.

History is stored as a flat JSON array of URL hashes at `data/history.json` (path configurable). On load it becomes a `set[str]` for O(1) lookups. The `data/` directory is created automatically if it doesn't exist.

```python
def filter_seen(items) -> tuple[list[NewsItem], set[str]]:
    history = load_history()
    new_items = [item for item in items if item.hash not in history]
    updated_history = history | {item.hash for item in new_items}
    return new_items, updated_history
```

`filter_seen` returns both the filtered list and the *updated* history set. The updated set is passed along and only written to disk by `save_history()` after notification succeeds. This means a failed run won't silently skip items next time.

History is capped at `max_entries` (default 500) on save — the oldest entries are dropped.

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

Each surviving item is sent to Groq via `GroqFilter.filter_item()` with the system prompt from `config.toml`. The prompt instructs the model to return strict JSON:

```json
{"keep": true, "score": 8, "one_liner": "..."}
```

Items pass if `keep == true` AND `score >= min_score` (default 7). Passing items get their `one_liner` and `score` fields populated. The final list is **sorted by score descending** so the highest-signal items always appear first in the digest regardless of fetch order. Up to `max_input_items` (default 30) items are sent per run.

### Parallelism

LLM calls are parallelized via `ThreadPoolExecutor(max_workers=FILTER_MAX_WORKERS)`. Workers fire simultaneously, so `max_workers` directly trades throughput against rate limit pressure. At 2 workers, 30 items take roughly 15 sequential "slots" against Groq's TPM cap.

### Reasoning model handling

Qwen3 returns a `<think>...</think>` block before the JSON when thinking is enabled. The filter strips it:

```python
if "</think>" in raw:
    raw = raw.split("</think>")[-1].strip()
```

If parsing fails for any reason, the item is silently dropped and logged as an error (not a crash).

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

`notify_all(items, notifiers=None)` defaults to `[TelegramNotifier(), ResendEmailNotifier()]`. Pass a custom list to override. It returns `True` only if **all** notifiers succeed — a failure in any one prevents history from being saved, so nothing is silently lost.

---

## `src/config.py`

**Responsibility:** single source of truth for all configuration.

Loads `config.toml` at import time using the stdlib `tomllib` and exposes everything as module-level constants. Also loads `.env` via `python-dotenv`. Anything from `config.toml` becomes a named constant (e.g. `FILTER_MIN_SCORE`); secrets come from environment variables.

All other modules import only from `src.config` — they never touch the TOML or `.env` directly.

`setup_logging()` reads the log level from `[logging] level` in `config.toml` (default `"INFO"`).
