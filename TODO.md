# TODO

## New features

### Score-based sorting
Sort the final kept items by LLM score descending before sending, so the highest-signal items always appear first in the digest regardless of fetch order. One-line change in `filter_all()` before returning `results`.

### Upgrade storage to a vector database
Replace the flat `data/history.json` (URL hashes) with a vector DB (e.g. ChromaDB or LanceDB — both embedded, no server needed). Each ingested item gets stored with its embedding alongside its hash and metadata (title, source, score, timestamp). This enables two things at once: exact dedup by hash (same as today) and semantic dedup by similarity search. Also unlocks retrieval for the Web UI and long-term trend queries without parsing JSONL. Migration path: on first run with the new backend, bulk-import existing hashes as tombstone records with no embeddings, then backfill embeddings lazily.

### Dedup by semantic similarity
The current dedup is exact (MD5 of URL). The same story covered by multiple sources will appear multiple times. Add a second pass after `filter_seen()` that clusters items by embedding similarity and keeps only the highest-scoring representative from each cluster. Needs an embedding model (e.g. a small local one or a Groq/OpenAI embeddings call).

### Reddit as a source
Add `fetch_reddit()` to `src/fetcher.py` using the JSON API (`reddit.com/r/MachineLearning/top.json`, `r/LocalLLaMA`, etc. — no auth needed for read-only). Plug it into `fetch_all()` like `fetch_hn()`. Subreddits and min-upvotes should be configurable in `config.toml` under `[reddit]`.

### Fallback model chain
If the primary Groq model returns an error or a non-parseable response, retry with the next model in a configured list before dropping the item. Add a `fallback_models` key to `[models]` in `config.toml` and update `filter_item()` to iterate through them on failure.

### Retry failed items on the next run
Items that were fetched and passed dedup but failed at the LLM filter step (due to API errors, not score) are silently lost. Persist them to a `data/retry_queue.json` and prepend them to the next run's input before prefiltering.

### Health check notification
If a run produces zero items after filtering (not because there's nothing new, but because all stages returned empty due to errors), send a short Telegram message flagging it. Useful when running unattended on a schedule — silent failures are hard to notice otherwise.

### Run summary notification
After each successful run, append a brief stats footer to the Telegram digest:
- items fetched / survived dedup / passed prefilter / kept by LLM
- which sources contributed items
- run duration

Gives a quick sense of pipeline health without digging into logs.

### Track filter stats over time
Write per-run stats (timestamp, fetched, deduped, prefiltered, kept, sources breakdown) to `data/stats.jsonl` (one JSON object per line). Enables trend analysis — e.g. noticing if a source is consistently contributing 0 items, or if score thresholds are drifting. No external dependency needed.

### On-demand Telegram trigger
Add a lightweight Telegram bot polling loop (or webhook) that listens for a `/run` command and triggers the pipeline immediately, outside the scheduled cron. Useful for testing and for grabbing a digest mid-day. The bot token is already available in config.

### Web UI
A minimal read-only web interface to browse past digests stored from `data/stats.jsonl` and optionally a `data/digests/` archive. Could be a simple FastAPI + Jinja2 app or a static site generated after each run. Scope TBD — at minimum: list of runs, items per run, scores.

---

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
