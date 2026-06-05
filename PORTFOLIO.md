# On-Call Incident Investigation — Agentic Toolkit

> **Portfolio overview.** This document describes an AI-assisted, read-only-by-default
> incident-investigation harness I designed and built for a production, multi-cloud
> Kubernetes SaaS platform. Internal repository names, hostnames, account IDs, and
> credentials have been removed; this is an architecture and design write-up, not a
> runnable off-network copy.

## TL;DR

Feed the system a single incident URL (from the paging/alerting platform) and a
[Claude Code](https://docs.claude.com/en/docs/claude-code) **orchestrator** drives a
repeatable investigation: parallel read-only sub-agents gather evidence, purpose-built
skills pull raw metrics/logs/PromQL, an adversarial verifier tries to *refute* the
leading hypothesis, and the system produces an **evidence-labeled, human-confirmed
root-cause hypothesis** — without leaving the terminal. Every mutating action is
denied by default and every write is human-gated.

It's the kind of system the industry calls *AI-assisted incident triage and response*.

## The problem it solves

On-call investigation is slow, serial, and error-prone. Five failure modes I set out
to eliminate:

| Failure mode | Why it hurts | How the toolkit fixes it |
|---|---|---|
| **Misleading alert values** — paging-platform numbers are window-averages that understate true peaks by 10–30× | Severity gets misjudged at triage | Re-derive severity with fine-step **raw PromQL** before judging |
| **Serial, multi-tool investigation** — jumping between paging, dashboards, `kubectl`, source repos, chat | Slow MTTR, lost context | **Parallel read-only sub-agents** gather every data stream concurrently in one place |
| **Anchoring on a plausible-but-wrong story** | The #1 investigation dead-end | An **adversarial verifier** must *refute* the hypothesis; every claim is tagged `[proven]` / `[inferred]` |
| **Closing real incidents as "known noise"** | Missed outages | Triage gate matches the alert *pattern* but lets still-firing / node-implicated / mechanism-mismatch cases fall through to full investigation |
| **Secret sprawl & accidental mutation** | Security + blast-radius risk | Secrets decrypted at runtime (never persisted); a project-scoped deny-list **enforces** read-only |

## Architecture

```mermaid
flowchart TD
    OP([On-call engineer]) -->|incident URL| ORCH

    subgraph MAIN["Main loop — orchestrator (the only place that synthesizes & writes)"]
        ORCH["Investigation procedure<br/>orient → triage → execute →<br/>synthesize → verify → fix → write-up"]
        SYNTH["Synthesis + anti-anchoring rules<br/>label every claim proven / inferred"]
        GATE{"Triage gate<br/>benign & resolved?"}
    end

    ORCH --> GATE
    GATE -->|yes: known-noisy, resolved| WRAP["Wrap-up + log (done)"]
    GATE -->|novel / high-sev / still-firing / node-implicated| FANOUT

    subgraph FANOUT["Parallel read-only sub-agents"]
        A1["cluster<br/>live K8s state"]
        A2["metrics<br/>quantify peak/avg"]
        A3["change<br/>what moved + who's on it"]
        A4["config<br/>declared/intended state"]
    end

    FANOUT --> SYNTH
    SYNTH --> VERIFY["verify (adversarial)<br/>one skeptic per competing mechanism<br/>tries to REFUTE"]
    VERIFY --> PAUSE{"Operator confirms<br/>root cause?"}
    PAUSE -->|approve fix| FIX["fix-prep<br/>working-tree edit + diff + PR draft<br/>(never commits/pushes)"]
    PAUSE -->|triage only| WRITEUP
    FIX -->|human does signed commit/push/PR| WRITEUP["Write-up + retro + log"]

    subgraph SKILLS["Capability skills (used by main loop & sub-agents)"]
        S1["metric discovery"]
        S2["dashboard → PromQL"]
        S3["raw PromQL"]
        S4["application/pod logs"]
        S5["ops-action log query"]
        S6["semantic runbook KB"]
    end

    subgraph MCP["Read-only integrations (MCP)"]
        M1["paging platform"]
        M2["Kubernetes"]
        M3["metrics platform"]
        M4["CI/CD + IaC"]
        M5["source control + tickets"]
        M6["service catalog"]
    end

    FANOUT -.uses.-> SKILLS
    FANOUT -.uses.-> MCP
    ORCH -.uses.-> SKILLS
    ORCH -.uses.-> MCP

    SEC["Enforced read-only:<br/>deny-list blocks cloud CLIs, IaC apply,<br/>kubectl mutate, secrets reads"]
    SEC -. guards .-> MAIN
    SEC -. guards .-> FANOUT
```

### The pieces

- **Orchestrator (a single `CLAUDE.md` "brain").** Encodes a 7-step procedure plus a
  set of synthesis disciplines — *anti-anchoring*, *"label every claim proven/inferred,"*
  *"recurrence ≠ root-caused,"* *"recovering ≠ recovered,"* *"a denied tool is not a
  dead end."* In effect, a senior SRE's investigation judgment written down as guardrails.
- **Parallel sub-agents (read-only):** *cluster* (live K8s state), *metrics* (quantify),
  *change* (what recently shipped + who's already responding), *config* (declared
  source-of-truth), an adversarial *verify* agent, and a fenced *fix-prep* agent (the
  only one that edits, and only the working tree — it never commits/pushes).
- **Skills** that get past a metrics MCP's coarse window-averages: raw PromQL, metric/
  label discovery, dashboard-to-PromQL conversion, pod-log retrieval, ops-action-log
  querying, and a **semantic knowledge base** that indexes runbooks/docs into a local
  vector DB for retrieval during the investigation.
- **Prior-incident memory:** a folder of structured post-incident knowledge entries +
  a chronological on-call log, with a retro step that feeds learnings back in.

### Orchestrator → sub-agent → skill flow

A closer view of the layering — which worker reaches which capability, and the
parallel fan-out / raw-evidence-return contract:

```mermaid
flowchart TB
    subgraph L1["① ORCHESTRATOR — main loop"]
        direction LR
        ORCH["Investigation procedure<br/>orient → triage → execute →<br/>synthesize → verify → fix → write-up<br/><i>only place that synthesizes & writes</i>"]
    end

    subgraph L2["② SUB-AGENTS — parallel, read-only"]
        direction LR
        AC["cluster<br/><i>live K8s state</i>"]
        AM["metrics<br/><i>quantify peak/avg</i>"]
        ACH["change<br/><i>what moved + who's on it</i>"]
        ACF["config<br/><i>declared source-of-truth</i>"]
        AV["verify<br/><i>adversarial refute</i>"]
        AFX["fix-prep<br/><i>prepare fix · only mutator</i>"]
    end

    subgraph L3["③ SKILLS"]
        direction LR
        SM["metric discovery"]
        SD["dashboard → PromQL"]
        SP["raw PromQL"]
        GL["pod logs"]
        OL["ops-action log"]
        KB["semantic runbook KB"]
        OLOG["on-call log"]
        ORET["retro"]
        OWRAP["wrap-up"]
    end

    subgraph L3b["③ READ-ONLY INTEGRATIONS (MCP)"]
        direction LR
        K8S["kubernetes"]
        PD["paging"]
        HN["CI/CD"]
        EN["IaC deploy"]
        GH["source control"]
        AT["tickets"]
        BS["service catalog"]
    end

    ORCH ==>|fan-out| AC & AM & ACH & ACF
    ORCH ==>|pre-write-up| AV
    ORCH ==>|post-approval| AFX

    AC --> K8S
    AM --> SM & SD & SP
    ACH --> OL & PD & HN & EN & GH
    ACF --> GH
    AV --> SM & SP & K8S
    AFX --> GH

    ORCH -.direct.-> KB & OLOG & ORET & OWRAP & GL
    ORCH -.direct.-> PD & BS & AT

    AC & AM & ACH & ACF & AV -.raw evidence.-> ORCH
    AFX -.diff + PR draft.-> ORCH
```

- The four solid **fan-out** arrows run in parallel; *verify* fires before write-up,
  *fix-prep* only after operator approval.
- Dotted return arrows reflect the hard contract: **sub-agents return raw evidence,
  never conclusions** — synthesis stays in the orchestrator.
- Wiring is deliberate: the metric-heavy agents lean on the **raw-PromQL skills**
  (the workaround for coarse averaged metrics); *change* is the broadest correlator;
  *config* and *fix-prep* touch only read-only source control, and *fix-prep* never
  commits or pushes.

## Safety model (why it's safe to point at production)

- **Read-only is enforced, not just intended.** A project-scoped permission deny-list
  blocks mutating cloud CLIs, IaC `apply`, `kubectl` mutations, and even reading the
  local secrets file — investigation tools are unaffected.
- **Secrets never persisted in agent config.** Credentials live in a single
  encrypted file and are injected into integration launchers at runtime; the agent is
  explicitly denied the ability to read them.
- **Every write is human-gated.** The agent posts at most an investigation note; it
  never acknowledges/resolves incidents, and any code fix requires explicit operator
  approval plus a human-performed signed commit/push/PR.
- **Disposition is a claim that needs its own evidence.** A "benign / self-healed"
  conclusion isn't allowed until the system confirms the signal is at baseline *now*
  and can name the firing mechanism with a specific datum.

## Engineering highlights

- **Orchestrator + workers pattern** with a hard contract: sub-agents return *raw
  evidence only* (verbatim values/timestamps/log lines), never prose conclusions —
  synthesis stays in one place.
- **Adversarial verification** to counter anchoring: one skeptic per competing
  mechanism, each prompted to refute, defaulting to "uncertain" unless the evidence
  positively rules a rival out.
- **Proportional response:** a cheap triage gate dispatches known-noisy, already-resolved
  pages in one pass; full fan-out is reserved for novel / high-sev / still-firing /
  node-implicated incidents.
- **Idempotent installer** that symlinks skills (so updates land via `git pull`),
  configures runtime-decrypting integration launchers, and bootstraps the knowledge-base
  vector index.

## Tech

Claude Code (agent orchestration, sub-agents, skills, MCP) · Python (stdlib skills +
a `model2vec` / `sqlite-vec` semantic index) · Kubernetes · PromQL / Prometheus-style
metrics · GitOps (Helm, Flux) and IaC (Terraform) integrations · `sops`-encrypted
secrets · short-lived certificate auth.

---

*Built for a production multi-cloud Kubernetes platform. This portfolio version omits
all internal identifiers and is intended as a design reference, not a runnable copy.*
