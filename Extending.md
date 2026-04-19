# Extending

The codebase has a few clear extension points. None of them require touching the pipeline in `main.py`.

---

## Adding a new source

### RSS feed

Add an entry to `config.toml`:

```toml
[rss_sources]
sources = [
    ...
    { url = "https://example.com/feed.xml", name = "Example" },
]
```

That's it. `fetch_all()` iterates over this list — it'll be fetched in parallel with the rest.

### Custom source (non-RSS)

Write a function that returns `list[NewsItem]` and add it to `fetch_all()` in `src/fetcher.py`:

```python
def fetch_custom() -> list[NewsItem]:
    # your logic here
    return [NewsItem(title=..., url=..., source="Custom")]

def fetch_all() -> list[NewsItem]:
    with ThreadPoolExecutor(max_workers=len(RSS_SOURCES) + 2) as executor:
        futures = [executor.submit(fetch_rss, url, name) for url, name in RSS_SOURCES]
        futures.append(executor.submit(fetch_hn))
        futures.append(executor.submit(fetch_custom))  # add here
        ...
```

The only contract is: return `list[NewsItem]` and set a meaningful `source` field.

---

## Swapping the LLM client

The Groq client in `src/filter.py` is instantiated at module level and called directly — there's no abstraction yet (it's on the TODO list). To swap it:

1. Replace the `from groq import Groq` import with your client of choice
2. Update `filter_item()` to use the new client's API, making sure the response is still parsed into `{"keep": bool, "score": int, "one_liner": str}`
3. Update `src/config.py` to expose the new API key from `.env`

The `</think>` stripping logic is specific to reasoning models that emit a thinking block before the JSON. Keep it if your model does the same, remove it if not.

If you switch to a non-Groq provider, remove the `groq` dependency from `pyproject.toml` and add the new one.

---

## Adding a new notification channel

`notify_all()` in `src/notifier.py` currently calls `send_telegram()` and `send_email()` and requires both to succeed. To add a new channel:

1. Write a `send_X(items: list[NewsItem]) -> bool` function
2. Add it to `notify_all()`:

```python
def notify_all(items: list[NewsItem]) -> bool:
    telegram = send_telegram(items)
    email = send_email(items)
    slack = send_slack(items)          # new
    return telegram and email and slack
```

If you want a channel to be optional (failure doesn't block history save), just don't include it in the `return` expression:

```python
    send_slack(items)   # fire and forget
    return telegram and email
```

### Formatting helpers

Each channel has a `_format_X(items)` function that returns the channel-specific string/HTML. Keep this pattern — it makes it easy to test formatting independently from the actual send.

---

## Changing the editorial filter

The filtering behavior is entirely controlled by the system prompt in `config.toml`. The model is just enforcing the rules you give it.

A few things worth knowing:

- The prompt must instruct the model to return **only JSON** with no markdown or extra text, otherwise `json.loads()` will fail and the item gets dropped.
- The expected schema is `{"keep": bool, "score": int, "one_liner": str}`. If you add fields, update `filter_item()` to read them and populate the corresponding `NewsItem` field.
- `min_score` is your coarse dial; the system prompt is your fine dial. Changing the prompt has more impact than changing the threshold.
