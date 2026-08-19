# Security and Safety

You are running an AI agent against a paid API key, on machines strangers touch, on a hostile network, in front of people who break things for a living.

**The one command that matters:**

```bash
./ops/verify-security.sh
```

If it does not print **ALL CHECKS PASSED** on the real laptop, you do not have these controls. Everything below is implemented in `ops/` as files you can run, not advice.

## Before travel

About 20 minutes of work that removes most of the possible damage:

1. **Dedicated throwaway Anthropic workspace.** Nothing else of yours in it.
2. **Hard spend cap** ($20–50). It fails *closed* — the API errors out rather than emailing you afterwards.
3. **Prepaid credits, auto-reload OFF.** A second, independent ceiling.
4. **Expiring key**, set to the day after the talk. A key that dies on Aug 7 cannot be abused on Aug 20.
5. **Spend alert** at a low threshold.

## Key handling on the floor

The real key lives on the instructor laptop only. That machine is supervised and never left unattended. Participant stations have no key, no token, and no account of yours — see the posture table in [[Instructor Runbook]].

## Kill switch

`ops/KILLSWITCH.md` is the procedure for revoking access mid-show. Read it **before** you need it, not while you need it.

`ops/reset-rotation.sh` handles key rotation between sessions.

## Why there is no participant gateway

A gateway means a network-exposed proxy holding your real key on the venue LAN. LiteLLM — the obvious component for that job — had a CVSS 10.0 unauthenticated RCE (CISA KEV, June 2026) and poisoned PyPI releases 1.82.7 / 1.82.8 that stole SSH keys and cloud credentials.

You would gain one 20-minute block of convenience and take on your worst risk to get it. **If you cannot fully rehearse a gateway at home first, do not run one.**

## Data safety

All lab data is synthetic and self-contained:

- Fictional company (Acme Rentals) and fictional bucket and object names.
- [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737) documentation IP ranges — `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`. These are reserved for documentation and route nowhere.
- AWS `EXAMPLE`-format access keys, which are not valid credentials.
- No live system is touched at any point in either scenario.

Answer pages carry the authorized-use banner.

## Content safeguards

The lab deliberately contains offensive material — SSRF, credential theft, privilege escalation — because that is what the defender is investigating. Model safeguards sometimes decline mid-chain, most often on the privilege-escalation content in the S2 one-shot.

Plan for it: the model is pinned to a known-good model to avoid the safeguard-driven model swap seen in an earlier run, and `backstop/` carries canned output for the moment it happens anyway. Treat a refusal as a teaching moment rather than a failure — see [[Instructor Runbook]].

## Authorized use

The techniques here are for systems you own or have written permission to assess. The lab data is synthetic precisely so that practising them costs nobody anything. Pointing them at anything else is your problem and, in most jurisdictions, a crime.
