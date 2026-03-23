# Valkurai

**Financial firewall for autonomous AI agents.**

Every agent transaction through three gates before a cent moves:

1. **Identity** — SHA-256 hashed agent keys. Zero raw secrets stored.
   Compromised key revoked instantly.
2. **Policy** — Spending caps, category allowlists, currency controls.
   Enforced per agent, not globally.
3. **Intent** — LLM classifies every transaction as SAFE, FLAGGED,
   or BLOCKED. Policy catches known violations. Intent catches
   adversarially-crafted ones.

FLAGGED transactions fire Slack, email, and SMS alerts instantly.
Every outcome — approved or blocked — writes to an immutable audit log.

Works with LangChain, CrewAI, OpenAI Assistants, Anthropic tool use,
and any HTTP-capable agent. Framework-agnostic by design.

## Status

Currently in private beta. Waitlist open at
[valkurai.com](https://valkurai.com).

## Repositories

| Repo | Description |
|------|-------------|
| [valkurai/sdk-python](https://github.com/valkurai/sdk-python) | Python SDK — LangChain, CrewAI, OpenAI, Anthropic wrappers |

## Quick start (beta)
```python
from valkurai import AgentWallet

wallet = AgentWallet(api_key="vk_live_...")
wallet.pay(
    amount=49.00,
    vendor="github",
    description="Copilot subscription renewal"
)
```

## Links

- [valkurai.com](https://valkurai.com) — waitlist and product info
- [AI Agent Financial Governance](https://github.com/danbi58/agent-financial-governance)
  — curated incidents and standards in this space
