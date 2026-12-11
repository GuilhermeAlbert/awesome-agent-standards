---
title: "GitHub Resource Survey"
sidebar_position: 11
---

# GitHub Resource Survey

**Observed:** 2026-12-11

This survey adds sixteen projects to the [engineering catalog](./engineering_resources.md), selected for practical relevance and GitHub interest. It is a survey of additional references, not a ranking of every AI repository. The existing catalog already includes projects such as Superpowers, Ponytail, Anthropic Skills, and Vercel Agent Skills.

## Popularity snapshot

Counts below came from GitHub repository metadata during this review. They are dated observations, not live counters. "Last push" concerns repository activity, not the date of a stable release or proof that an implementation works. None of the selected repositories was marked archived in the observed metadata.

| Additional project | GitHub stars | Catalog area | Last push (UTC) |
| --- | ---: | --- | --- |
| [ECC](https://github.com/affaan-m/ECC) | 321,262 | Skill collections | 2026-12-10 |
| [Karpathy-Inspired Coding Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) | 240,062 | Task-focused skills and workflows | 2026-04-20 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 162,535 | Skill collections | 2026-12-10 |
| [Graphify](https://github.com/Graphify-Labs/graphify) | 159,836 | Code performance and inspection | 2026-12-09 |
| [Spec Kit](https://github.com/github/spec-kit) | 155,137 | Task-focused skills and workflows | 2026-12-11 |
| [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) | 124,177 | Skill collections | 2026-12-03 |
| [Browser Use](https://github.com/browser-use/browser-use) | 123,242 | Code performance and inspection | 2026-12-11 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | 122,593 | Agent memory | 2026-12-11 |
| [Humanizer](https://github.com/blader/humanizer) | 79,518 | Task-focused skills and workflows | 2026-11-19 |
| [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) | 56,537 | Task-focused skills and workflows | 2026-12-11 |
| [DSPy](https://github.com/stanfordnlp/dspy) | 39,491 | Architecture and evaluations | 2026-12-11 |
| [Langfuse](https://github.com/langfuse/langfuse) | 38,509 | Architecture and evaluations | 2026-12-11 |
| [Repomix](https://github.com/yamadashy/repomix) | 29,825 | Code performance and inspection | 2026-12-06 |
| [Beads](https://github.com/gastownhall/beads) | 29,576 | Agent memory | 2026-12-11 |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,473 | Skill security and validation | 2026-12-11 |
| [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) | 2,824 | Skill security and validation | 2026-12-07 |

The [machine-readable snapshot](https://github.com/GuilhermeAlbert/awesome-agent-standards/blob/main/research/github_resources_2026-12-11.json) records canonical repository names, exact observed counts, source URLs, default branches, archive flags, and last-push timestamps. Each linked repository is the primary source for its implementation and current documentation.

## What these projects add

| Need | References | Practical contribution |
| --- | --- | --- |
| Coding process and scope | ECC, Karpathy-Inspired Coding Guidelines, Addy Osmani's Agent Skills | Reusable planning, verification, focused-change, and review practices |
| Specifications and delivery | Spec Kit, BMad Method | Requirements, decisions, implementation workflows, and recorded verification |
| UI and writing | UI UX Pro Max, Humanizer | Design-system exploration and prose revision |
| Repository context | Graphify, Repomix | Dependency traversal or bounded repository snapshots |
| Browser tasks | Browser Use | A model-driven browser agent with local and hosted deployment paths |
| Persistent coding state | Claude-Mem, Beads | Session observations or dependency-aware task graphs |
| Skill package review | SkillSpector, Cisco Skill Scanner | Inspection of skill instructions, code, and package risks |
| Measurement and optimization | Langfuse, DSPy | Traces and evaluations, or metric-driven program optimization |

These are editorial groupings. The catalog describes implementation requirements and limits rather than treating stars as evidence of code quality, security, or interoperability.

## Decisions that need source checks

- **Authorship:** Multica maintains the Karpathy-inspired file. Its name does not make it a project authored or endorsed by Andrej Karpathy.
- **Current sources:** Use `affaan-m/ECC`, `Graphify-Labs/graphify`, and `gastownhall/beads` as the canonical repository names observed here. Graphify's default branch was `v8`; links that assume `main` can be wrong.
- **Similar-sounding tools:** Graphify builds code and document graphs. Graphiti models temporal facts. Beads stores task dependencies, while Claude-Mem records selected coding-session context.
- **Deployment paths:** ECC, UI UX Pro Max, Graphify, Browser Use, Claude-Mem, and Langfuse describe hosted or paid features alongside their repository offerings. Compare the specific deployment being considered.
- **Coverage:** SkillSpector and Cisco Skill Scanner can assist package review; their findings and omissions need interpretation. A clean scan does not certify a skill.
- **Maturity:** Spec Kit and BMad are implementation workflows. Their inclusion does not promote specification bundles from the registry's candidate list to an interoperable standard.

Cisco Skill Scanner has fewer stars than the other additions. It is retained for its maintainer provenance and distinct, documented skill-security workflow. Popularity is one discovery signal, not the only selection rule.

## How to repeat the review

Use landscape lists to find leads, then inspect the original repository metadata and README. Record the date, canonical name, archive state, current branch, and the concrete task the project addresses. Check runtime requirements, licensing, host support, and whether benchmark claims concern the same configuration you would deploy.

Compare overlapping tools on representative tasks before adopting several at once. For skills, test triggering and outcomes; for memory, test corrections and recovery; for context tools, test retrieval and token use; for optimizers, use held-out cases. Keep reference material even when updates are infrequent if it is stable and useful, but do not infer maintenance quality from star count or a recent push alone.
