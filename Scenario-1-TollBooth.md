# Scenario 1 — TollBooth (reactive DFIR)

**A breach already happened. You are the incident responder.** Reconstruct it from the evidence in `~/tollbooth`.

**~20 minutes.** Do the three **[CORE]** phases for the whole story. The two **[DEEP]** phases are for if you have time, or to run later — the cheat sheet is yours to keep.

## Setup

```bash
cd ~/tollbooth
claude
```

Paste each prompt **in order, in the same chat**, so the agent keeps context. Type only the prompt text.

> **One rule:** don't re-paste a phase you already ran. The agent remembers — repeat it and it will just tell you that you already asked. Move forward, or ask it to go *deeper* on the step instead.

---

## Phase 1 — Network `[CORE]`

> Using your cybersecurity skills, investigate `lab-tollbooth.pcap`: find how the web server's credentials leaked, extract the leaked AccessKeyId (it starts with `ASIA`), and tell me which external IP sent the malicious request. Quote the exact request line that did it. List the skills you used.

**You should see** an SSRF request aimed at `169.254.169.254`, a leaked key starting `ASIA`, and one external attacker IP.

**Stretch:** ask what the request was trying to reach, and why that address matters.

## Phase 2 — Cloud pivot `[CORE]`

> Now use your CloudTrail and S3 skills on the `cloudtrail/` folder: with that leaked AccessKeyId, list everything the attacker did, in order, and give me the exact S3 object keys they stole with timestamps. List the skills you used.

**You should see** recon calls, then a burst of `GetObject` downloads of customer data by the leaked key.

**Stretch:** ask which stolen object is the most damaging, and why.

## Phase 3 — Anomaly `[DEEP]`

> Separate the attacker from normal use: what does legitimate activity on this account look like, and what makes the attacker's calls stand out? Could you have caught them **without** already knowing the key?

**You should see** that legitimate calls originate from the instance's own IP while the attacker's come from outside — catchable by origin and burst rate, not by the key value.

**Stretch:** ask it to write one detection rule that fires on this with no prior IOC.

## Phase 4 — Mapping and self-check `[DEEP]`

> Map the full attack to MITRE ATT&CK technique IDs, then add the NIST CSF 2.0 categories and MITRE D3FEND techniques that are relevant to this incident. Skip MITRE ATLAS and NIST AI RMF — this isn't an AI-system attack, so they don't apply; say so rather than forcing a mapping. Check whether MITRE F3 (fraud) applies given the stolen payment data, and say if it doesn't. For every ID in every framework: is it directly evidenced in **this** data, or are you inferring it?

**You should see** an ATT&CK chain plus CSF categories and D3FEND countermeasures — and, more importantly, the agent correctly **declining** to force ATLAS or AI RMF onto a non-AI incident, and drawing a clear line between evidenced and inferred for every ID it does use.

This phase is the most interesting one to watch. An agent that maps everything to everything is not being helpful; it is being agreeable. The refusal is the signal.

**Stretch:** ask whether any two of its own IDs contradict each other, and to reconcile them.

## Phase 5 — Report `[CORE]`

> Write a short incident report: the full attack chain, only the **verified** ATT&CK IDs, and the single change that would have stopped it. Save it as `INCIDENT-REPORT.md`.

**You should see** SSRF → stolen credentials → discovery → S3 read, and one root-cause fix.

**Stretch:** ask what the *second*-best fix would be if that control weren't available.

---

## No agent, or the model is down

Every phase has a raw terminal equivalent on **page 3** of the printed cheat sheet. The lab completes either way. If the model is unavailable entirely, `backstop/flagship-lsass.txt` holds canned analysis so the block never hard-stops.

## Answers

Grading cues and the full answer key are in `scenarios/scenario1-tollbooth/ANSWER-KEY.md` — **presenter only**, and deliberately not reproduced here. Participants get the answer pages in the printed book.

## What comes next

[[Scenario 2 OpenDoor]] is the same story from the other end: the audit that would have prevented this. For the same attack hidden in a million events, see [[Advanced Tier]].
