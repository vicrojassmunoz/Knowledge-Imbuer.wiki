# Knowledge Imbuer — Wiki

This wiki covers the internals of Knowledge Imbuer in more depth than the README.

## Pages

- [Architecture](Architecture) — pipeline overview, module responsibilities, data flow
- [Configuration Reference](Configuration-Reference) — every `config.toml` key explained
- [Extending](Extending) — how to add sources, swap the LLM, add notification channels

## Quick orientation

The whole pipeline lives in five modules under `src/` and is orchestrated by `main.py`:

```
main.py
└── src/
    ├── config.py     # loads config.toml + .env, exports named constants
    ├── fetcher.py    # HTTP fetching, NewsItem model
    ├── dedup.py      # seen-URL history, backed by data/history.json
    ├── filter.py     # keyword prefilter + LLM scoring via Groq
    └── notifier.py   # Telegram + email delivery
tests/
    ├── conftest.py   # shared fixtures, env setup
    ├── test_fetcher.py
    ├── test_dedup.py
    ├── test_filter.py
    ├── test_notifier.py
    └── test_main.py
```

Data flows as a `list[NewsItem]` through each stage. Nothing persists between stages except the history file, which is only written after a successful notification.
