# x402-payment-skill

**Production-grade x402 payment skill for Solana agents.**

The [x402 protocol](https://x402.org) defines a standard for HTTP 402 Payment Required —
a machine-readable handshake that lets autonomous agents pay for API access on-chain.
This skill gives any Solana agent the complete x402 lifecycle:

```
Agent Intent → Policy Gate → Human Approval → Solana Settlement → TX Confirm → Proof Bundle
```

No payment skill like this exists in the Solana AI Kit today. This fills the gap.

---

## The Problem

Solana agents that need to access paid APIs have no standard way to:
1. Detect and parse an HTTP 402 response
2. Validate the payment against a policy (budget, allowlist, risk)
3. Get human approval before real funds move
4. Settle on-chain with idempotency and retry
5. Confirm the transaction and produce an auditable proof receipt

Without this, agents either skip paid APIs entirely or implement ad-hoc, unsafe payment
logic with no policy controls or audit trail.

---

## What This Skill Does

- **Parses HTTP 402** responses and extracts payment requirements
- **Policy gates** — blocks if budget exceeded, recipient not allowlisted, or policy says BLOCK
- **Human approval** — hard HITL gate before any real settlement (not bypassable)
- **Idempotent settlement** — one key per payment, duplicate-safe
- **RPC reliability** — Helius primary, public RPC fallback, timeout + retry
- **Proof bundle** — SHA-256 hash chain: intent → policy → receipt → tx → dossier
- **Degraded mode** — never claims success on RPC or confirmation failure

---

## Install

```bash
npx skills add DGuedz/x402-payment-skill
```

Or clone directly:

```bash
git clone https://github.com/DGuedz/x402-payment-skill
```

Add to your `CLAUDE.md` or agent configuration:

```
/skills add ./x402-payment-skill
```

---

## Usage

### Dry Run (safe, no real tx)

```
Use x402-payment-skill to simulate paying 0.50 USDC to <recipient> for <API>.
Mode: dry_run.
```

### Real Settlement

```
Use x402-payment-skill to pay 0.50 USDC to <recipient> for <API>.
Mode: real. Request human approval first.
```

---

## Skill Structure

```
x402-payment-skill/
├── skill/
│   ├── SKILL.md                    ← entry point, progressive routing
│   └── docs/
│       ├── x402-overview.md        ← what x402 is and when to use it
│       ├── payment-flow.md         ← step-by-step implementation
│       ├── policy-gates.md         ← all gates, reason codes, blocking rules
│       ├── proof-bundle.md         ← receipt schema and hash chain
│       ├── rpc-reliability.md      ← retry, fallback, health reporting
│       └── human-approval.md       ← HITL gate design and schema
├── agents/
│   └── x402-payment-agent.md       ← agent prompt with rules and workflow
├── examples/
│   └── dry-run.md                  ← example prompt + expected output
├── README.md
└── LICENSE                         ← MIT
```

Progressive loading: the agent loads only the docs it needs for the current task.
Full context is ~3,000 tokens. Each doc is 300–600 tokens.

---

## Environment Variables

```bash
HELIUS_RPC_URL=https://rpc.helius.xyz/?api-key=<your-key>  # optional, improves reliability
```

Without `HELIUS_RPC_URL`, the skill falls back to the public Solana RPC.

---

## Security Properties

| Property | Status |
|---|---|
| Human approval required for real settlement | ✅ Hard gate, not bypassable |
| No private key exposure in output | ✅ Enforced by blocking rules |
| Idempotency | ✅ SHA-256 keyed, duplicate-safe |
| Degraded mode on RPC failure | ✅ Never claims false success |
| Policy gate before execution | ✅ Budget, allowlist, risk |
| Proof receipt after settlement | ✅ Hash-linked, verifiable |

---

## Built By

[MIND Protocol](https://github.com/DGuedz/MIND) — the A2A settlement rail for Solana agents.

---

## License

MIT — free to use, modify, and submit as PR to the Solana AI Kit.
