<p align="center"><img src="assets/rda-hero.png" alt="Rule Decision Auditor: rules and context, decision record, verify" width="100%"></p>

# Rule Decision Auditor by OPS-X™

**Deterministic business-rule decisions for AI coding agents, with a replayable, SHA-256-fingerprinted audit trail.**

[![Available on Agensi](https://img.shields.io/badge/Available%20on-Agensi-0b1b3a)](https://www.agensi.io/skills/rule-decision-auditor-by-ops-x)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)
![Dependencies: none](https://img.shields.io/badge/dependencies-stdlib%20only-brightgreen)
![Network: none](https://img.shields.io/badge/network-offline-lightgrey)

> This repository is a portfolio showcase. The skill itself is a commercial product sold on
> [Agensi](https://www.agensi.io/skills/rule-decision-auditor-by-ops-x); its source is not published here.

---

## The problem

When an AI agent "reasons" through business rules (who approves an invoice, whether a refund needs a human,
which discount applies), the answer can change between runs and leaves no evidence of *why*. That is a
problem the moment someone asks: *which rule made that decision, and was it the rule in force at the time?*

## What it does

Rule Decision Auditor gives the agent a strict, reproducible engine instead of free-form reasoning:

- **Evaluates** versioned JSON business rules (priority, AND/OR/NOT conditions, actions, validity dates)
  against a JSON context and returns the decision.
- **Explains** which rule won, why every rule matched or not, and which rules it overrode.
- **Replays** a past decision *as of* any date, using rule version windows `[effective_from, effective_to)`.
- **Verifies** a stored decision record: any edited, reordered, added or removed field, including the
  per-rule trace, or any change to the rules file, is detected.
- **Validates** rule files with clear JSON errors before anything runs.

```mermaid
flowchart LR
    R[rules.json<br/>versioned rules] --> E[evaluate]
    C[context.json<br/>the case] --> E
    E --> D[decision record<br/>rule + version + reasons<br/>+ 2 SHA-256 fingerprints]
    D --> V[verify]
    R --> V
    V -->|exit 0| OK[verified]
    V -->|exit 1| X[altered]
```

## Real example

An invoice of 7,500, replayed as of 2026-02-01, when the "large invoice" threshold was 5,000:

```text
$ python scripts/rule_audit.py evaluate invoice-rules.json invoice-context.json --at 2026-02-01T00:00:00+00:00
```

| Priority | Rule | Version | Matched | Reason |
|---|---|---|---|---|
| 1 | invoice-blocked-vendor | 1 | no | vendor_status eq 'blocked' -> False (actual='active') |
| 10 | invoice-large | 1 | **yes (applied)** | amount gte 5000 -> True (actual=7500) |
| 100 | invoice-default | 1 | yes (overridden) | amount gt 0 -> True (actual=7500) |

Decision: `route_to: finance-director`, with
`decision_fingerprint sha256:85530151…3125386`.
Evaluated today, the same invoice routes to `team-lead`, because version 2 of the rule
(threshold 10,000) took effect on 2026-03-01.

Changing the routing inside the stored record and running `verify` returns
`"verified": false` with exit code 1.

## Engineering highlights

- **Deterministic by design.** Same rules + context + timestamp produce a byte-identical record;
  verified across Python 3.10, 3.11, 3.12 and 3.13.
- **Tested.** 94/94 tests pass, including 64/64 trace-integrity checks (16 cases × Python 3.10, 3.11,
  3.12 and 3.13, on Windows); the bundled example also ran successfully on Linux (Python 3.10.12).
- **Secure by default.** Python standard library only, no network calls, no environment variables,
  executes nothing from its inputs, installs nothing. Input limits: 5 MB, 5,000 rules, nesting depth 32.
- **Honest about limits.** Fingerprints prove integrity, not authenticity: they are SHA-256 hashes, not
  signatures. Text matching is literal. It applies the rules you write; it does not judge whether they
  are lawful or fair, and should not make legal, credit, employment, housing or medical decisions
  without human review.

## Who it is for

| Buyer | What they get |
|---|---|
| Developers adding business rules to apps | Approval and pricing logic that returns the same answer every time, with the reason attached |
| Teams building AI agents | A verifiable gate deciding whether an agent action may proceed or needs human approval |
| Ops, finance and compliance leads | Evidence for every routing decision, re-verifiable before an audit |
| Analysts reviewing policy changes | Which past cases a new threshold would route differently |

Works with any agent that follows the open `SKILL.md` standard and can run a terminal command
(Claude Code, Codex CLI, Cursor and others).

## Get it

**[Rule Decision Auditor on Agensi →](https://www.agensi.io/skills/rule-decision-auditor-by-ops-x)**

## About

Built by **Juan Camilo Montenegro** at **OPS-X™**, an AI and automation consultancy that builds
auditable, reproducible operations workflows for service companies in Latin America.

[OPS-X on LinkedIn](https://www.linkedin.com/company/ops-x%E2%84%A2)

---

OPS-X™ is a trademark used by its publisher; no registration is claimed.
