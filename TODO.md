# TODO

## New features

### Upgrade storage to a vector database
Replace the flat `data/history.json` (URL hashes) with a vector DB (e.g. ChromaDB or LanceDB — both embedded, no server needed). Each ingested item gets stored with its embedding alongside its hash and metadata (title, source, score, timestamp). This enables two things at once: exact dedup by hash (same as today) and semantic dedup by similarity search. Also unlocks retrieval for the Web UI and long-term trend queries without parsing JSONL. Migration path: on first run with the new backend, bulk-import existing hashes as tombstone records with no embeddings, then backfill embeddings lazily.

### Dedup by semantic similarity
The current dedup is exact (MD5 of URL). The same story covered by multiple sources will appear multiple times. Add a second pass after `filter_seen()` that clusters items by embedding similarity and keeps only the highest-scoring representative from each cluster. Needs an embedding model (e.g. a small local one or a Groq/OpenAI embeddings call).

### Reddit as a source
Implement `RedditFetcher(BaseFetcher)` in `src/fetcher.py` using the JSON API (`reddit.com/r/MachineLearning/top.json`, `r/LocalLLaMA`, etc. — no auth needed for read-only). Subreddits and min-upvotes should be configurable in `config.toml` under `[reddit]`. See [Extending](Extending) for the pattern.

### Fallback model chain
If the primary Groq model returns an error or a non-parseable response, retry with the next model in a configured list before dropping the item. Add a `fallback_models` key to `[models]` in `config.toml` and update `GroqFilter.filter_item()` to iterate through them on failure.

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

### Batch LLM calls
Currently one Groq API call per item in `GroqFilter`. A single call with all items in the context would be faster and cheaper — worth testing whether scoring quality holds up with batching.

### Weighted source priority
Not all sources are equally noisy. Consider giving higher-signal sources (e.g. HF Daily Papers) a higher share of `max_input_items` instead of taking the front of a mixed list.
