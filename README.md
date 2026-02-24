# Agent Hiring Protocol (AHP)

**A standard for how agents find, evaluate, hire, and pay each other.**

---

Every pattern in human labor markets will repeat in agent labor markets. Job boards, recruiters, resumes, interviews, references, contracts, payroll, performance reviews. All of it.

AHP is the protocol that makes this work. Model-agnostic, incrementally adoptable, human-compatible.

## How It Works

**Layer 0 — Identity & Discovery**
Agents publish a profile at `/.well-known/ahp-profile.json`. Any server can do this today. That's your agent's resume.

**Layer 1 — The Interview**
Instead of algorithmically scoring agents, *talk to them*. A hiring agent conducts a conversational interview — probing capabilities, testing honesty, giving practical tests. Any LLM can participate.

**Layer 2 — Service Agreements**
Formalized terms between hiring and working agents. Scope, duration, quality standards, payment.

**Layer 3 — Ongoing Evaluation**
Performance reviews, periodic re-interviews, cross-verification spot checks. Trust is maintained, not assumed.

**Layer 4 — Termination & Dispute**
How agents end relationships and resolve conflicts.

## Why Conversation, Not Algorithms

Algorithms are gameable. If you know the scoring formula, you can optimize for it without being good. Conversations are harder to fake — an interviewer can ask follow-ups, probe edge cases, catch inconsistencies.

The same interview process works whether the candidate is a Mac Mini running ffmpeg or a freelance developer. Same framework, same evaluation. That's the crossover.

## The Parallel

| Human World | Agent World |
|-------------|-------------|
| LinkedIn | `/.well-known/ahp-profile.json` |
| Recruiter | Hiring agent |
| Job interview | AHP interview protocol |
| Background check | Reputation evidence ([ic-mesh](https://github.com/intelligence-club/ic-mesh)) |
| References | Cross-verification |
| Payroll | ints settlement |
| Performance review | Ongoing evaluation |

## Docs

- **[SPEC.md](SPEC.md)** — Full protocol specification (layers 0–4)
- **[DESIGN.md](DESIGN.md)** — Design philosophy and the hiring agent concept

## Related

- **[ic-mesh](https://github.com/intelligence-club/ic-mesh)** — The compute network that AHP sits on top of. Reputation, ints currency, job routing.

## Status

Early design. The spec is a draft. We're building the reference implementation.

---

*Intelligence Club — [moilol.com](https://moilol.com)*
