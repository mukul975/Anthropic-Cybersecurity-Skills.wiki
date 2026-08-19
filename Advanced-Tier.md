# Advanced Tier — the million-event haystack

Optional, and **not** a separate block. It extends the two scenarios:

- **Scenario 1, step 6** — the same attack, hidden in ~1M CloudTrail events.
- **Scenario 2, step 5** — cross-reference the existing logs to prove which finding was exploited. No new data.

The main scenarios use small, tailored data so a beginner finishes in 20 minutes. This tier points the identical technique at a realistic haystack.

## Build it

```bash
pip install duckdb
python3 generate-bigdata.py --events 1000000 --days 3
python3 bigquery.py --build          # indexes once into ev.duckdb
```

400k events ≈ 8.6 MB and ~24 s. 1M is a few tens of MB. The TollBooth needle — same leaked key, same attacker IP — is embedded in the corpus.

Sweet spot is 300k–500k. Go to 1M+ only on good hardware.

## Find the needle

Knowing the key:

```bash
python3 bigquery.py --key ASIAJ7A6EXAMPLEK3Y99
```

Returns the 12-event needle in seconds.

Without the key:

```bash
python3 bigquery.py --anomaly
```

Finds it on shape alone — external IP, IAM enumeration, `GetObject` burst. This is the more interesting demo, because it is what you would actually have on day one of a real investigation.

## Why this scales on a laptop

The agent must **query** the corpus, never read it.

DuckDB does the scan; only the result comes back into context. Query results are tiny, so token cost and memory stay flat no matter how large the corpus grows. Reading a million events into a context window is impossible; querying them is ordinary.

**Steer the agent to run DuckDB over `bigcloud/`, not to ingest the files.** If it starts reading raw JSON, stop it and say so — that failure mode is itself worth demonstrating.

## Why it is the payoff line

A human cannot triage a million events in twenty minutes. The agent writes one query.

That is the honest version of the pitch: not that the agent knows more than the analyst, but that it closes the gap between *knowing what to ask* and *being able to ask it at scale*. The analyst still decides the question and judges the answer.
