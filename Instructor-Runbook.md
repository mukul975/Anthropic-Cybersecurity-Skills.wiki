# Instructor Runbook

Read `ops/` before the show. This page is the summary; the files are the source of truth.

## The posture

**One posture ships: instructor-live, participants offline.** (`ops/POSTURE.txt`)

| | Instructor laptop | Participant stations |
|---|---|---|
| Model access | live, against your capped key | none |
| Real API key | this box only, supervised, never unattended | **never** |
| Settings profile | `ops/settings-instructor.json` | `ops/settings-station.json` |
| What they run | the agent | `tshark`, `jq`, `python3` + canned output in `backstop/` |

There is no gateway and no per-station token. That is a security decision, not a missing feature: a participant-live gateway means a proxy holding your real key, reachable from the venue LAN, on hardware you do not own, rotating every 30 minutes. The educational delta for one 20-minute block is small; the downside is your credential.

Participants are never blocked on your model access, because their path is offline by design. They leave with the kit and the cheat sheet and can run the live agent later on their own key.

## Day-before

```bash
./ops/preflight.sh          # which model path this network allows; branding check
./verify.sh                 # 9/9 PASS on every laptop
./ops/verify-security.sh    # must say ALL CHECKS PASSED
```

Send `ops/arsenal-ops-email.txt` — it unblocks the network access and the day-before slot that everything above depends on.

## The block

`≤5 min slides` → `≤5 min instructor demo` → `~20 min hands-on`

Run one scenario per block. Alternate S1/S2 across the day, or let the participant pick. `./reset.sh` between every rotation.

## The instructor demo

`demo-one-shot.md` holds one-prompt demos that compose five or six skills — the "watch this" moment that shows the library is an ecosystem rather than 817 isolated recipes.

**Do not put these on the participant worksheet.** They are:

- **Non-deterministic** — the agent picks which skills, in what order, how deep. Every run differs. A worksheet with an answer key needs a fixed path.
- **Expensive** — one prompt chains five or six skills into a long session with many tool calls. On rate-limited access inside a 20-minute block it can time out.
- **Safeguard-exposed** — a single sweep through SSRF plus privilege-escalation content is more likely to trip a content classifier mid-chain, and if it does the *whole* demo derails rather than one step.

The S2 one-shot's privilege-escalation step is the known trouble spot. Rehearse it on the booth's exact model before running it in front of anyone.

## If the agent stalls mid-demo

Say this, then move on:

> That's the platform being appropriately cautious about offensive content — and note it still composed the analysis. Here's the same investigation as guided steps.

Then fall back to the worksheet. A stalled orchestration must never eat the 20 minutes.

## If everything is down

`backstop/` is the universal fallback. If your key, the network, and the model are all unavailable, `backstop/flagship-lsass.txt` is the canned analysis and the lab still runs. The demo never hard-stops.

## Teaching beat worth catching

In a live run the agent over-mapped `T1567` (exfiltration over web service) where `T1530` (data from cloud storage) was correct. If you see it, **call it out loud**. That is the thesis of the whole lab: the agent is an accelerant, not an oracle. An audience that watches you correct it trusts the rest of the demo more, not less.

## Booth questions

`BOOTH-QA.md` has prepared answers for the questions that actually bite — affiliation, mapping validation, "is this just your company", safety, and "does it do <domain>". Presenter material; read it before the floor opens.

## Before the show — confirm

- Skill directory names against the live `index.json` (the set moved 754 → 817).
- D3FEND IDs at d3fend.mitre.org and CIS numbers for your benchmark version.
- `tshark` and `jq` exist on the supplied Kali build and the pcap parses there.
- Model access on the laptops — the one true showstopper.
