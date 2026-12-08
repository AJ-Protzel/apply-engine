# Apply Engine

[![ci](https://github.com/AJ-Protzel/apply-engine/actions/workflows/ingest.yml/badge.svg?branch=main)](https://github.com/AJ-Protzel/apply-engine/actions/workflows/ingest.yml)

**A job-posting pipeline that pulls from public applicant-tracking APIs, filters
by explicit rules, logs why each posting was dropped, and stops at the submit
button.**

## Why

Filtering job posts by hand is slow and inconsistent. Moving it into code makes
it repeatable and measurable, and leaves the decision to apply with a person.

## Results

One production run, 2026-08-30: **10,442 postings pulled, 184 duplicates
removed, 402 survivors**. The rejection log showed two rules caused 77% of all
drops, and exposed a rule that never fired: the config
blocked `internship`, but postings arrive typed as `intern`.

## How it works

- **Sources:** Greenhouse, Ashby, Lever, Workable, Recruitee, Remotive and
  RemoteOK, with retries, timeouts and rate limiting. Dead company boards
  deactivate themselves.
- **Normalize and dedupe** across sources.
- **Filter:** pure functions; every rejection stores the rule that caused it.
- **Ranking policy** (`scoring.py`): fit and growth thresholds, daily and weekly
  caps, a fully deterministic order and a digest, with the model call as a
  plug-in boundary.
- **Never submits:** a person makes the final click.

## Testing

164 pytest tests, offline, on recorded API payloads. They caught two connectors
silently returning empty fields.

```bash
pip install -e ".[dev]"
pytest -q
python -m apply_engine.run_ingest --dry-run   # live endpoints, no keys or database
```

A full ingest needs `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` and
`sql/001_init.sql`.

## Tools

Python, pytest, REST APIs, PostgreSQL, Supabase, GitHub Actions.

MIT licensed.
