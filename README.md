# Marlong skills

Skill bundle for **Marlong** — the Hermes Agent Telegram bot running on the
Prized box `quince`. Bounty audit + safety gates only.

## What is in here

Safety gates (must-read before any live work):

- `classifier_safe_live_probing` — safe live-probing rules: no subagent swarms
  for live probing, verification language, cite programme authorization, stop
  and report if output is deleted.
- `bounty-operator-hunt-with-gate` — gates a finding before any report is
  written; stops at the first drop or duplicate.
- `bounty-operator-challenge-report` — checks a draft report against the code
  it cites before filing.

Audit (finding bugs):

- `pashov-solidity-auditor` — multi-pass parallel Solidity audit.
- `0xsimao-ai` — accounting-first audit, 12 lenses.
- `evm-audit-master` — index of the EVM audit domain skills below.
- `evm-audit-general`, `evm-audit-defi-amm`, `evm-audit-defi-lending`,
  `evm-audit-erc4626`, `evm-audit-oracles`, `evm-audit-bridges`,
  `evm-audit-proxies`, `evm-audit-precision-math`.
- `bsc-contract-audit` — fast due-diligence audit for BSC token contracts.

## What is NOT in here (on purpose)

Mint skills (`mint_hunter`, `mint_analyst`, `mint_executor`, `fastmint-fcfs`)
are **excluded**: mints run on the main VM (Karyawan), where the wallets,
scripts and fee tooling live — not on quince.

## Install on quince

```bash
git clone https://github.com/vivid-raven-88/marlong-skills.git
cp -r marlong-skills/* ~/.claude/skills/
# restart the gateway afterwards:
#   Ctrl+C, then: hermes gateway run
```

## Standing rules (not a skill — put these in Marlong's own AGENTS.md/memory)

- Every claim needs firsthand evidence (code read / eth_call / fork output /
  measured numbers). Unverifiable = DROP, never written as proven.
- Mechanism-based duplicate check (Known Issues + ineligible list + Previous
  Audits + live board) BEFORE drafting any report.
- Show the draft report preview to Boss BEFORE filing — never file from a
  summary alone.
- NEVER put a payout address in a report body.
- Free mints only; never execute a mint from quince (no wallets there).
