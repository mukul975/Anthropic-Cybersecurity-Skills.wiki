# Skills Used

The agent loads skills from [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills). `setup-skills.sh` links the ten this lab needs; `setup.sh --all-skills` links the whole library.

## Scenario 1 — TollBooth

| Phase | Skills that should fire |
|---|---|
| 1 — Network | `analyzing-network-traffic-with-wireshark`, `performing-network-packet-capture-analysis`, `analyzing-network-packets-with-scapy` |
| 2 — Cloud pivot | `detecting-aws-cloudtrail-anomalies`, `performing-cloud-forensics-with-aws-cloudtrail`, `detecting-s3-data-exfiltration-attempts` |
| 3 — Anomaly | `detecting-aws-cloudtrail-anomalies`, `building-detection-rules-with-sigma` |
| 4 — Mapping | `mapping-mitre-attack-techniques`, `analyzing-threat-actor-ttps-with-mitre-attack` |
| 5 — Report | `building-incident-response-playbook`, `triaging-security-incident` |

## Scenario 2 — OpenDoor

| Step | Skills that should fire |
|---|---|
| S3 policy | `auditing-aws-s3-bucket-permissions`, `remediating-s3-bucket-misconfiguration` |
| IAM policy | `performing-aws-privilege-escalation-assessment`, `securing-aws-iam-permissions` |
| IMDS options | `auditing-cloud-with-cis-benchmarks`, `exploiting-server-side-request-forgery` |
| Cross-reference | `detecting-aws-cloudtrail-anomalies` |

## Ask the agent

Every prompt in both scenarios ends with **"List the skills you used."** That is not decoration. It turns an opaque answer into an auditable one, and it is the fastest way to notice the agent solved the problem from general knowledge without loading any skill at all.

If it lists no skills, the skills are not installed correctly — see [[Troubleshooting]].

## Known gaps

Stated openly, because a booth visitor will find them:

- **No dedicated IMDS/SSRF-to-metadata skill.** The coverage lives inside `exploiting-server-side-request-forgery`.
- **No VPC Flow Log skill.** Only NetFlow.
- **No security-group / NACL audit skill.** That coverage sits inside `auditing-cloud-with-cis-benchmarks`.

Both scenarios route around these. They are also the best "contribute a skill" call to action at the booth — a visitor who spots the gap is exactly the person to fill it.

## Verify before the show

Skill directory names change as the library grows (the set moved 754 → 817). Confirm the names above against the live `index.json` before you present:

```bash
jq -r '.skills[].name' index.json | grep -E 'cloudtrail|s3|wireshark|imds|ssrf'
```
