# Dario Egea

Lead AI Engineer. I build production agents that work with payroll and payments data.
They handle the clear cases and stop when they aren't sure.

**What I've built**

- **Payment reconciliation:** Payments had to be matched to records. I built it on rules first, with an LLM only for ambiguous cases. It has matched 1,000+ payments.
- **Payroll data access:** Answers were spread across a large production database. I built a semantic layer over 170+ tables and a read-only RAG assistant.
- **Agent evals:** An agent can sound right and be wrong. I built an LLM-as-judge eval harness, and automation only runs when confidence is high enough.

**Code you can read**

- [ledger-mcp-evals](https://github.com/eldaroo/ledger-mcp-evals): Read-only MCP server over a synthetic payments ledger, with evals.
- [beans-ai-assistant](https://github.com/eldaroo/beans-ai-assistant): Back-office assistant where the model proposes and the app decides what gets saved.
- [voice-ledger](https://github.com/eldaroo/voice-ledger): The model reads the sentence, code decides the money.
- [release-closure](https://github.com/eldaroo/release-closure): Turns a failed build into a tested draft pull request.

Most of my work is in private client repos. I'm happy to walk you through it.

Before this, I led a Scale AI squad (RLHF for code models). Full-stack since 2016.

[LinkedIn](https://www.linkedin.com/in/dario-egea/)
