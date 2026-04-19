# TODO

## High priority

### Fix Arxiv + Papers With Code RSS URLs
Both sources returned 0 items on the first run. The URLs in `config.toml` are likely stale or the feeds require different endpoints. Verify and update.

- Arxiv CS.AI: `https://arxiv.org/rss/cs.AI`
- Arxiv CS.LG: `https://arxiv.org/rss/cs.LG`
- Papers With Code: `https://paperswithcode.com/feeds/latest`

### `digest.yml` — GitHub Actions workflow
Automate the twice-daily run. Skeleton:

```yaml
on:
  schedule:
    - cron: '0 8,18 * * *'
  workflow_dispatch:   # manual trigger for testing
```

Secrets needed: `GROQ_API_KEY`, `RESEND_API_KEY`, `EMAIL_FROM`, `EMAIL_TO`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`.

---

### Scrape Twitter/X accounts for relevant posts
Monitor a curated list of ML/AI accounts and pull their recent posts as a source. Needs either the X API (paid) or a scraping approach. Output should plug into the existing `fetch_all()` pipeline as another `list[NewsItem]`.

---

## Refactoring

### ABC interfaces for fetcher, filter and notifier
The three modules have hardcoded implementations with `# TODO: Interface it` comments. Define abstract base classes so sources, LLM clients, and notification channels can be swapped without touching the pipeline.

Rough sketch:
- `BaseFetcher` → `fetch() -> list[NewsItem]`
- `BaseFilter` → `filter(items) -> list[NewsItem]`
- `BaseNotifier` → `notify(items) -> bool`

### Refine the pipeline
The current fetch → dedup → filter → notify flow is linear but could be smarter. Things worth thinking about:
- Pre-filter by title only (cheaper LLM call) before sending full summary
- Batch items into a single LLM call instead of one-per-item
- Weighted source priority (not all sources are equally noisy)

---

## Housekeeping

### `EMAIL_TO` defined twice in `config.py`
Lines 36 and 53 both assign `EMAIL_TO = os.getenv("EMAIL_TO")`. The second one silently overwrites the first. Clean up.

### Logging level from environment
`setup_logging()` has a hardcoded `INFO` level with a TODO comment. Read it from an env var (`LOG_LEVEL`) so it can be set to `DEBUG` locally without touching code.

### `data/` directory not guaranteed to exist
If `data/history.json` doesn't exist yet, `save_history()` will fail silently. Add a `data/.gitkeep` to the repo or create the directory in `save_history()` if missing.
