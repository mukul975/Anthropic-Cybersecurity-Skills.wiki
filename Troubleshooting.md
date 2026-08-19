# Troubleshooting

## `verify.sh` is not 9/9

Do not image the other laptops until it is.

| Failure | Cause |
|---|---|
| IMDS traffic / SSRF checks fail | `tshark` missing, or the pcap did not survive the copy. Reinstall `tshark`; re-clone rather than copying the pcap through a share |
| CloudTrail / S3 / IAM checks fail | `jq` missing, or `cloudtrail/` was not restored. Run `./reset.sh` |
| Bucket policy check fails | `opendoor/` was modified by a previous run. `./reset.sh` |

```bash
sudo apt-get install -y jq tcpdump   # tshark is usually already on Kali
./reset.sh && ./verify.sh
```

## The agent lists no skills

Every prompt ends with "List the skills you used." If the answer names none, it solved the problem from general knowledge and the skills are not mounted.

```bash
ls -l ~/.claude/skills | head
./setup-skills.sh
```

Check the symlinks resolve — a broken link looks present in `ls` but is invisible to the agent.

## The agent picks the wrong skill

Usually a description collision between two similar skills. Say which one you want by name:

> Use `detecting-s3-data-exfiltration-attempts` for this step.

Worth reporting to the [skills library](https://github.com/mukul975/Anthropic-Cybersecurity-Skills/issues) — colliding pairs are hard to spot from the inside.

## The agent refuses, or switches models mid-chain

Expected on offensive content, most often the privilege-escalation step in the S2 one-shot demo.

1. Say the line: *"That's the platform being appropriately cautious about offensive content — and note it still composed the analysis."*
2. Fall back to the guided worksheet steps, which are narrower and rarely trip anything.
3. If it happens during the instructor demo, fall back to `backstop/`.

Rehearse the one-shot demos on the booth's exact model beforehand. This is the single item most in need of a live rehearsal.

## The agent says "you already asked that"

You re-pasted a phase. The chat keeps context across all five phases by design. Move to the next phase, or ask it to go *deeper* on the current step rather than repeating the prompt.

## Model access is down entirely

The lab still runs:

1. `backstop/flagship-lsass.txt` — canned agent analysis.
2. Cheat sheet page 3 (S1) and page 6 (S2) — raw `tshark` / `jq` for every step.
3. Answer pages — read-only dry run.

Participants are offline by design, so a dead key affects your demo, not their hands-on.

## The advanced tier is slow or eats memory

The agent is reading the corpus instead of querying it. Stop it and redirect:

> Query `bigcloud/` with DuckDB. Do not read the files.

If the machine still struggles, rebuild smaller — 300k–500k events is the sweet spot; 1M+ needs good hardware.

```bash
python3 generate-bigdata.py --events 400000 --days 3
python3 bigquery.py --build
```

## Between participants

```bash
./reset.sh
```

If the next attendee gets strange answers, this was skipped. The previous conversation is still in context.

## Network blocks the API at the venue

Run `./ops/preflight.sh` on the venue network the day before — it reports which model path is actually reachable. If nothing is, you run instructor-static from `backstop/`, and the block still works.
