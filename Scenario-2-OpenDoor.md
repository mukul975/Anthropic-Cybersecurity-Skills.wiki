# Scenario 2 — OpenDoor (proactive audit)

**Rewind. The breach in [[Scenario 1 TollBooth]] hasn't happened yet.** You are auditing Acme Rentals' cloud configuration. Find the holes before someone else does.

Lighter-weight than S1 — pure `jq` over JSON, no pcap tooling — which makes it the better fallback when model access or `tshark` is misbehaving.

## Setup

```bash
cd ~/tollbooth/opendoor
claude
```

The artifacts:

| File | What it is |
|---|---|
| `s3-bucket-policy.json` | bucket policy for the customer-data bucket |
| `s3-public-access-block.json` | the account's public-access-block settings |
| `iam-policy-webapp-role.json` | the policy attached to the web application's role |
| `ec2-metadata-options.json` | instance metadata service configuration |

## The three findings

There are exactly three, and each one maps to a step the attacker took in S1:

1. **A public S3 bucket** — the exfiltration target.
2. **An IAM privilege-escalation path** — what made the stolen role useful.
3. **IMDSv1 enabled** — what made the SSRF fatal instead of merely noisy.

Ask the agent to find them rather than looking them up. The point is watching it pick the right skill for each artifact type.

> Audit this AWS configuration end to end. Find every misconfiguration using the right skill for S3, for IAM, and for instance metadata. Give me a prioritized remediation report with CIS mappings and the list of skills you used.

**You should see** three findings, each with a CIS control reference, ordered by severity rather than by the order it read the files.

**Stretch:** ask which single fix removes the most risk, and make it defend the choice against the other two.

## Step 5 — cross-reference `[ADVANCED]`

This is the step that makes S2 more than a checklist. Same data, no new files:

> Now cross-reference `../cloudtrail` to decide which of your findings were actually **exploited**, which were only **probed**, and which were **bypassed**.

**You should see** three exploited, two probed, one bypassed. The interesting move is the agent distinguishing "this was open" from "this was used" — a finding that was never touched is a different remediation priority from one with attacker traffic against it.

That distinction is the whole argument for running the audit and the DFIR together.

## IMDSv1 and why it matters

If `ec2-metadata-options.json` allows IMDSv1, any server-side request forgery against `169.254.169.254` returns credentials with a plain `GET`. IMDSv2 requires a `PUT` to obtain a session token first, and sets a default hop limit of 1 — which is why the same SSRF against an IMDSv2-only instance returns nothing useful.

One configuration flag is the difference between S1 being an incident and being a blocked request.

## No agent

Page 6 of the printed cheat sheet has the raw `jq` for all three findings. They are one-liners — this scenario degrades gracefully.

## Answers

Answer pages are in the printed book (pp. 4–6, red). Presenter material stays in the repo.
