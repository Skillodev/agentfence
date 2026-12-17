# AgentFence

**Inline API proxy and runtime guardrails for multi-agent LLM systems.**

![Status](https://img.shields.io/badge/status-design_phase-60A5FA?style=flat-square&labelColor=0B1220)
![License](https://img.shields.io/badge/license-Apache_2.0-A3E635?style=flat-square&labelColor=0B1220)

> This repo is the public write-up. The implementation is private while the design is finalised.

## The problem

Multi-agent systems call models, tools, APIs and each other. Most teams enforce safety inside the prompt, which an agent can ignore, forget or be talked out of. Once agents can move money, send messages or change records, "please don't" is not a control.

## What AgentFence does

AgentFence moves enforcement out of the prompt and into the request path. It sits between your agents and everything they call, so nothing reaches a model, tool or another agent without passing a check.

```
Agent A ──► AgentFence proxy ──► Model / Tool / Agent B
              │
              ├─ policy checks   what this agent is allowed to call
              ├─ scanning        inputs and outputs, before and after the call
              ├─ limits          rate and cost limits per agent
              ├─ approvals       human sign-off for sensitive actions
              └─ audit log       every allow and deny, recorded
```

| Principle | What it means |
|---|---|
| **Inline** | Every call goes through the proxy, so there is no side door. |
| **Runtime** | Decisions are made per request, not once at design time. |
| **Least privilege** | Each agent gets an explicit list of what it may do. |
| **Auditable** | Every decision is recorded and can be reviewed. |

## Who it's for

Teams putting agents into real products, especially where an agent's actions have financial or customer impact. The first target is finance-adjacent apps such as bookkeeping and invoicing, with the aim of generalising from there.

## Planned architecture

| Component | Language | Phase |
|---|---|---|
| Proxy core | Go | MVP |
| Dashboard and SDK | TypeScript | MVP |
| Scanning engine | Rust | Phase 2 |
| Approval service and SDK | Java | Phase 3 |

## Roadmap

- [ ] Policy format and evaluator
- [ ] Proxy core with allow/deny decisions
- [ ] Audit log
- [ ] Dashboard for policies and decisions
- [ ] First integration with a multi-agent workflow
- [ ] Scanning engine
- [ ] Human approval flow

## About

AgentFence is a product of [Savilinks Technology](https://savilinks.com), designed and built by [Emmanuel Pius](https://github.com/Skillodev).

Questions or early-access interest: [infoemmanuelpius@gmail.com](mailto:infoemmanuelpius@gmail.com)
