# Contributing

This repository's primary demo is the synthetic-profile FastAPI service in `main.py` and `scoring.py`. Keep its four dimensions separate and explained. Do not add a compensatory total or introduce real-person data.

The Microsoft Entra workload-identity package is a separate project; send changes to its [canonical repository](https://github.com/sanandani/entra-trust-demo).

## Development

```bash
python -m pip install '.[dev]'
pytest
docker compose up --build -d
```

Add or update tests for behavior changes. Keep every example synthetic, and never commit tenant identifiers, tokens, or credentials.

## ACE-U framing

Authenticity, Credibility, Empathy, and Uniqueness are separate, non-compensatory dimensions. The framework is conceptual and has not been empirically validated. Never use the demo to assess real people or make decisions about them.
