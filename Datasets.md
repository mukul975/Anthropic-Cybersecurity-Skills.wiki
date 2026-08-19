# Datasets

Everything is synthetic, self-contained, and analysis-only. Fictional company, [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737) documentation IP ranges, AWS `EXAMPLE`-format keys. Nothing resolves to a real host.

## Scenario data

| Path | Contents |
|---|---|
| `lab-tollbooth.pcap` | S1 capture — SSRF, IMDS request, leaked credentials, plus benign noise |
| `cloudtrail/*.json` | S1 CloudTrail — 12 malicious events buried in legitimate activity |
| `opendoor/*.json` | S2 config artifacts — S3 policy, public-access-block, IAM policy, IMDS options |

Both scenarios share one attacker IP and one leaked key, so evidence threads between them.

## Breadth datasets

`datasets/` holds six synthetic artifacts across other domains, each mapped to a real skill in the library and threaded to the **same** attacker as the main scenarios:

| Path | Domain |
|---|---|
| `datasets/credential-dumping/sysmon.log` | endpoint — credential dumping |
| `datasets/kerberos/kerberos-4769.log` | identity — Kerberos 4769 |
| `datasets/netflow/netflow.csv` | network — NetFlow |
| `datasets/domain-fronting/proxy.log` | network — domain fronting |
| `datasets/sandbox/report.json` | malware — sandbox report |
| `datasets/osint/indicators.csv` | threat intel — OSINT indicators |

Prompts and the answer key live in `SECURITY-OPS-COVERAGE.md`.

These exist to answer the booth question *"does it do anything other than cloud?"* with a file rather than a claim.

## Bonus samples

`samples/` holds two more analysis-only artifacts. They are **not** covered by `verify.sh` and **not** restored by `reset.sh` — they are static reference material.

- **`endpoint-auth.log`** — Windows Security-style events. Buried in normal logons: a brute-force burst (7× EventID 4625) against `administrator` from `203.0.113.66`, then a 4624 success and a 4672 privilege assignment. Detection target: T1110 → T1078.
- **`web-access.log`** — Combined Log Format. Benign traffic plus a probe burst from the same IP: SQLi with a sqlmap user agent, path traversal against `/etc/passwd`, the SSRF metadata fetch, and admin login probes. Triage target: T1190.

Both reuse the attacker IP from the main scenarios, so they chain into the cloud story rather than sitting beside it.

## Coverage router

`SECURITY-OPS-COVERAGE.md` routes any visitor — DFIR, hunting, detection engineering, web, cloud, GRC, CVE triage — to a copy-paste starter prompt and the skill families to use. Ten rows:

| Rows | Status |
|---|---|
| Reactive DFIR, Proactive audit, Network forensics | **playable** — the scenarios |
| Threat hunting, Web attack triage | **playable** — the `samples/` artifacts |
| Log analysis at scale | **playable** — the [[Advanced Tier]] |
| Endpoint forensics, Threat intel, CVE triage, GRC | **bring your own artifact** |

Stating plainly which rows are playable and which are not is deliberate. It is a more credible answer at a booth than implying everything is a demo.

## Regenerating

```bash
./reset.sh
```

Restores S1 and S2 data and clears the agent chat. Under ten seconds.
