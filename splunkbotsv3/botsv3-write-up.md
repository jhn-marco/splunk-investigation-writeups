# BOTSv3 Capture the Flag: Investigation Write-up

The **Capture the Flag** track applies the same investigation workflow to the BOTSv3 Frothly incident: 58 questions spanning AWS/CloudTrail/S3/IAM, email and phishing, web activity, Windows process/registry telemetry, and DNS/network evidence. The question prompts are available in [questions.csv](questions.csv); exact-match flags are graded locally and never published.

## Methodology

1. **Orient on the data** — identify which sourcetype and index hold the relevant telemetry before chasing a specific answer.
2. **Pivot and correlate** — move from one indicator (an IAM user, a sender address, a host, a process) to related events across AWS, email, web, and endpoint logs.
3. **Validate before submitting** — check counts and field extractions so a plausible guess doesn't cost a submission.
4. **Document the technique** — a report is optional to solve, but saving an SPL query or a short technique description before submitting earns the 5-point bonus. Hints are free and revealed one at a time; they never reduce your score.

The tutorial write-up is kept separately in [tutorial-write-up.md](../splunktutorial/tutorial-write-up.md). The sections below are generated from CTF progress and show **Solved points** and hints revealed.

<!-- BEGIN AUTO-GENERATED CTF CONTENT — edit docs/templates/ctf-writeup-intro.md or docs/templates/ctf-writeup-outro.md instead -->

## Scoreboard

| Metric | Value |
| --- | --- |
| Questions | 58 |
| Max points | 23340 |
| Solved | 1 |
| Solved points | 50 |

### Solved questions

| # | Question | Points | Bonus | Hints | Solved |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | This is a simple question to get you familiar with submitting answers. What is the name of the company that ma… | 50 | 0 | 0 | 2026-12-26 |

### Investigation notes

No reports or evidence files attached to solved questions yet. Add a report to a CTF question to earn the 5-point technique bonus and link it here.

### Hints revealed

| Question | Hints revealed | Status |
| --- | ---: | --- |
| Q200 | 2 | in progress |
| Q201 | 3 | in progress |
| Q202 | 1 | in progress |
| Q203 | 1 | in progress |
| Q204 | 1 | in progress |
| Q210 | 3 | in progress |

### Question bank coverage

| Topic family | Questions |
| --- | ---: |
| AWS / CloudTrail / S3 / IAM | 11 |
| Email / phishing | 6 |
| Web / HTTP | 9 |
| Windows / processes / registry | 5 |
| DNS / network | 2 |

<!-- END AUTO-GENERATED CTF CONTENT -->

## About this portfolio

This repository is a public, automatically synced copy of investigation outputs: generated write-ups, CTF reports, SPL queries, and screenshots. [questions.csv](questions.csv) contains question prompts only — answer keys and hint text stay local and are never published.

See the [root README](../README.md) for an overview or open [index.html](../index.html) for the web-based viewer.
