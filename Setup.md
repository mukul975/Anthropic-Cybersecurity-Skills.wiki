# Setup

Build **one** Kali image the day before, confirm it, then clone it to every laptop.

## Prerequisites

```bash
sudo apt-get update && sudo apt-get install -y jq tcpdump
```

`tshark` is usually already present on Kali. `python3-scapy` normally is too.

## One-shot path

```bash
git clone https://github.com/mukul975/BHUSA-Anthropic-CyberSecurity-Skills.git ~/tollbooth
cd ~/tollbooth
./setup.sh
```

`setup.sh` installs tooling, clones and links the agent skills, resets the data, and runs `verify.sh`. It is idempotent.

| Flag | Effect |
|---|---|
| `--all-skills` | link the entire skills library, not just the ten this lab needs |
| `--gen-events N` | pre-build the large CloudTrail corpus (see [[Advanced Tier]]) |
| `--no-apt` | offline / no sudo |

**Run it on one laptop first and confirm 9/9 before imaging the rest.**

`setup.sh` cannot provision model access or test the safeguard. It reports both and leaves them to you — see [[Security and Safety]].

## Step-by-step path

If you would rather do it by hand:

```bash
sudo apt-get install -y tshark jq          # 1. tooling
# 2. install Claude Code, pre-authenticate
./setup-skills.sh                          # 3. mount skills into ~/.claude/skills
cp -r . ~/tollbooth                        # 4. place the kit
./verify.sh                                # 5. expect 9/9 PASS
```

Then print `Arsenal-CheatSheet-Book.pdf` in colour — one per laptop. Six pages: pp. 1–3 are Scenario 1, pp. 4–6 are Scenario 2. Each set carries instructions, hints and answers, and the answer pages are red so they are obvious across a booth table.

## Verify

```bash
./verify.sh
```

Nine checks against the real data using real `tshark` and `jq` — not mocks. Among them:

- IMDS HTTP traffic present in the pcap
- the SSRF request references the metadata service
- the leaked `AccessKeyId` is recoverable from the pcap
- attacker actions on the leaked key appear in CloudTrail
- S3 `GetObject` exfiltration events present
- IAM enumeration present (`ListUsers`, `GetAccountAuthorizationDetails`)
- the S3 bucket policy is public (`Principal: *`)

Anything less than **9/9 PASS** means that laptop is not ready. Fix it before imaging.

## Between participants

```bash
./reset.sh
```

Restores the S1 and S2 data and clears the agent chat in under ten seconds. Run it every rotation — a previous attendee's conversation in the context window is the fastest way to confuse the next one.

## Model access

The single true showstopper. Decide before the show and read [[Security and Safety]] — the posture is instructor-live, participants offline.

```bash
./ops/preflight.sh
```

Run this on the venue network the day before. It reports which model path the network actually allows and checks for stray commercial branding.
