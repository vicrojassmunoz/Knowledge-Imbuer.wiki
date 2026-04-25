# Extending

The codebase has three clear extension points built around abstract base classes. None of them require touching the pipeline in `main.py`.

---

## Adding a new source

### RSS feed

Add an entry to `configs/config.toml`:

```toml
[rss_sources]
sources = [
    ...
    { url = "https://example.com/feed.xml", name = "Example" },
]
```

That's it. `fetch_all()` iterates over this list — it'll be fetched in parallel with the rest.

### Custom source (non-RSS)

Implement `BaseFetcher` and pass an instance to `fetch_all()`:

```python
from src.fetcher import BaseFetcher, NewsItem, HNFetcher, RSSFetcher

class HackerNewsJobsFetcher(BaseFetcher):
    def fetch(self) -> list[NewsItem]:
        # your logic here
        return [NewsItem(title=..., url=..., source="HN Jobs")]

raw_items = fetch_all(fetchers=[
    *[RSSFetcher(url, name) for url, name in RSS_SOURCES],
    HNFetcher(),
    HackerNewsJobsFetcher(),
])
```

The only contract is: implement `fetch() -> list[NewsItem]` and set a meaningful `source` field.

> **Note:** Reddit is already implemented as `RedditFetcher` in `src/fetcher.py` and runs by default. Configure which subreddits to monitor under `[reddit]` in `configs/config.toml`.

---

## Swapping the LLM client

Implement `BaseFilter` and pass an instance to `filter_all()`:

```python
from src.filter import BaseFilter
from src.fetcher import NewsItem

class OpenAIFilter(BaseFilter):
    def filter(self, items: list[NewsItem]) -> list[NewsItem]:
        # call OpenAI, parse {"keep": bool, "score": int, "one_liner": str}
        # populate item.one_liner and item.score for kept items
        ...

kept_items = filter_all(new_items, filter_=OpenAIFilter())
```

A few things worth knowing:

- The expected JSON schema is `{"keep": bool, "score": int, "one_liner": str}`. Populate both `item.one_liner` and `item.score` on kept items — the score drives sort order in the digest.
- The `</think>` stripping logic in `GroqFilter` is specific to reasoning models that emit a thinking block before the JSON. Replicate it if your model does the same.
- If you switch providers, update `src/config.py` to expose the new API key from `.env` and remove the `groq` dependency from `pyproject.toml`.

---

## Adding a new notification channel

Implement `BaseNotifier` with both `format()` and `notify()`, then pass an instance to `notify_all()`:

```python
from src.notifier import BaseNotifier
from src.fetcher import NewsItem

class DiscordNotifier(BaseNotifier):
    def format(self, items: list[NewsItem]) -> str:
        # return a Discord-flavoured markdown string
        ...

    def notify(self, items: list[NewsItem]) -> bool:
        payload = self.format(items)
        # POST to Discord webhook
        ...

notify_all(kept_items, notifiers=[
    TelegramNotifier(),
    ResendEmailNotifier(),
    DiscordNotifier(),
])
```

`notify_all()` returns `True` only if all notifiers succeed. If you want a channel to be optional (failure doesn't block history save), call it outside of `notify_all()`:

```python
DiscordNotifier().notify(kept_items)   # fire and forget
success = notify_all(kept_items)       # only Telegram + email gate history
```

---

## Changing the editorial filter

The filtering behavior is entirely controlled by the system prompt in `configs/config.toml`. The model is just enforcing the rules you give it.

A few things worth knowing:

- The prompt must instruct the model to return **only JSON** with no markdown or extra text, otherwise `json.loads()` will fail and the item gets dropped.
- The expected schema is `{"keep": bool, "score": int, "one_liner": str}`. If you add fields, update `GroqFilter.filter_item()` to read them and populate the corresponding `NewsItem` field.
- `min_score` is your coarse dial; the system prompt is your fine dial. Changing the prompt has more impact than changing the threshold.
