# TODO

## High priority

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

### Batch LLM calls
Currently one Groq API call per item. A single call with all items in the context would be faster and cheaper — worth testing whether scoring quality holds up with batching.

### Weighted source priority
Not all sources are equally noisy. Consider giving higher-signal sources (e.g. HF Daily Papers) a higher share of `max_input_items` instead of taking the front of a mixed list.

---

## Housekeeping

### `EMAIL_TO` defined twice in `config.py`
Lines 36 and 53 both assign `EMAIL_TO = os.getenv("EMAIL_TO")`. The second one silently overwrites the first. Clean up.

### Logging level from environment
`setup_logging()` has a hardcoded `INFO` level with a TODO comment. Read it from an env var (`LOG_LEVEL`) so it can be set to `DEBUG` locally without touching code.

### `data/` directory not guaranteed to exist
If `data/history.json` doesn't exist yet, `save_history()` will fail silently. Add a `data/.gitkeep` to the repo or create the directory in `save_history()` if missing.

---

## Done

- ~~**Fix Arxiv RSS URLs**~~ — switched to `rss.arxiv.org/rss/cs.AI` and `cs.LG`, confirmed working. Papers With Code replaced with HF Daily Papers.
- ~~**`digest.yml` GitHub Actions workflow**~~ — added at `.github/workflows/digest.yml`, runs at 08:00 and 18:00 UTC daily with `workflow_dispatch` for manual triggers.
- ~~**Prefilter stage**~~ — implemented in `src/filter.py` as `prefilter()`. Drops old items, blacklisted terms, and non-keyword matches before any LLM call.
- ~~**Fix `limited` variable unused in `filter.py`**~~ — `filter_all()` now correctly iterates over `limited` instead of the full `prefiltered` list.
