# TODO

### Retry failed items on the next run
Items that were fetched and passed dedup but failed at the LLM filter step (due to API errors, not score) are silently lost. Persist them to a `data/retry_queue.json` and prepend them to the next run's input before prefiltering.

### Health check notification
If a run produces zero items after filtering (not because there's nothing new, but because all stages returned empty due to errors), send a short Telegram message flagging it. Useful when running unattended on a schedule — silent failures are hard to notice otherwise.

### On-demand Telegram trigger
Add a lightweight Telegram bot polling loop (or webhook) that listens for a `/run` command and triggers the pipeline immediately, outside the scheduled cron. Useful for testing and for grabbing a digest mid-day. The bot token is already available in config.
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
