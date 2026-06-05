# On-Call Agent — Design Showcase

An architecture and design write-up for an **AI-assisted, read-only-by-default
incident-investigation system** I built for a production, multi-cloud Kubernetes
platform. Give it an incident URL; an agent **orchestrator** drives a repeatable
investigation — parallel read-only sub-agents gather evidence, purpose-built skills
pull raw metrics/logs/PromQL, an adversarial verifier tries to *refute* the leading
hypothesis, and the system produces an **evidence-labeled, human-confirmed root-cause
hypothesis**.

> This is a **design showcase**, not a runnable project. Internal repository names,
> hostnames, account identifiers, and credentials are intentionally omitted. The full
> write-up — including the architecture diagrams — is in **[PORTFOLIO.md](./PORTFOLIO.md)**.

## At a glance

```mermaid
flowchart LR
    OP([Incident URL]) --> ORCH["Orchestrator<br/>(investigation procedure)"]
    ORCH --> GATE{Triage gate}
    GATE -->|benign & resolved| DONE["Wrap-up + log"]
    GATE -->|needs investigation| FAN["Parallel sub-agents<br/>cluster · metrics · change · config"]
    FAN --> SYN["Synthesis<br/>label every claim proven/inferred"]
    SYN --> VER["Adversarial verify<br/>refute the hypothesis"]
    VER --> HUMAN{"Operator<br/>confirms"}
    HUMAN -->|approve fix| FIX["Fix-prep<br/>diff + PR draft (human commits)"]
    HUMAN -->|triage only| WR["Write-up + retro"]
    FIX --> WR
```

## What it solves

- **Misleading alert values** — re-derives severity from raw PromQL instead of coarse
  window-averages.
- **Slow, serial investigation** — parallel read-only sub-agents gather every data
  stream at once.
- **Anchoring on a plausible-but-wrong cause** — an adversarial verifier must *refute*
  the hypothesis; every claim is tagged `[proven]` / `[inferred]`.
- **Closing real incidents as "known noise"** — the triage gate lets still-firing /
  node-implicated / mechanism-mismatch cases fall through to a full investigation.
- **Secret sprawl & accidental mutation** — runtime-decrypted secrets and an enforced
  read-only deny-list; every write is human-gated.

## Design highlights

- Orchestrator + workers pattern with a hard contract: **sub-agents return raw
  evidence, never conclusions** — synthesis lives in one place.
- **Adversarial verification** to counter anchoring (one skeptic per competing
  mechanism).
- **Proportional response** — cheap triage dispatches known-noisy pages in one pass;
  full fan-out is reserved for novel / high-sev / still-firing / node-implicated cases.
- **Read-only enforced, not just intended**, and every mutating action human-gated.

## Tech

Claude Code (agent orchestration, sub-agents, skills, MCP) · Python · Kubernetes ·
PromQL / Prometheus-style metrics · GitOps (Helm, Flux) and IaC (Terraform) ·
`sops`-encrypted secrets · short-lived certificate auth.

---

*Built for a production multi-cloud Kubernetes platform. This repository is a sanitized
design reference and contains no internal identifiers, source code, or incident data.*
