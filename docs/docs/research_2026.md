---
title: "2026 Research Review"
sidebar_position: 8
---

# 2026 Research Review

**Sources checked:** 2026-12-11

**Scope:** Public agent formats and protocols, reusable skills, and code and AI engineering resources.

**Next review:** 2027-03-01

This review adds nine entries to the main registry and fourteen entries to [Emerging Patterns](./emerging_patterns.md). It also corrects existing skill metadata, discovery paths, and installation instructions.

The expanded [engineering resource catalog](./engineering_resources.md) adds 57 practical references covering skills, code performance, memory, context, inference, architecture, and evaluation. It includes Ponytail, No AI Slop, Cloudflare Security Audit, Impeccable, agent-browser, Planning with Files, GSD Core, and Matt Pocock's Skills, plus six direct examples inside existing collections. A further [GitHub survey](./github_resources_2026.md) records the observed popularity and source checks for sixteen additions. The [engineering playbook](./engineering_playbook.md) maps the resources to concrete patterns and measurements.

The selection below is an editorial assessment using this repository's [methodology](./methodology.md). An accepted registry entry can have a beta upstream specification when independent deployed implementations are documented; acceptance does not mean that a standards body has finalized it. Conversely, a published schema without adequate adoption evidence can remain a candidate.

## What changed during 2026

| Direction | Concrete developments | Registry consequence |
| --- | --- | --- |
| Portable capability packages | Agent Plugins specifies a common manifest for skills and MCP servers. MCP Skills distributes workflow instructions from servers. | Add the published plugin format; track the beta transport extension separately. |
| Interactive agent interfaces | MCP Apps embeds tool interfaces in hosts. A2UI describes client-rendered interfaces. AG-UI streams interaction events. | Add all three and state their different boundaries. |
| Model API interoperability | Open Responses specifies common items, tool invocation, and streaming events, with local model implementations. | Add the protocol and document implementation limits. |
| Agent-driven commerce | UCP and Agentic Commerce Protocol define commerce interactions; x402 and MPP address payment for resources. | Add protocols with public contracts and documented implementations. Keep AP2 under review for production evidence. |
| Discovery and trust | OASF and ANP describe agents and capabilities; OpenID AAuth and IETF Web Bot Auth address identity or authorization. | Track the specific schemas and drafts without treating foundation membership as adoption. |
| Repository and workspace state | Kiro and Spec Kit use specification bundles. OpenClaw separates persona, identity, user context, and startup files. | Track recurring file patterns while checking filename compatibility and retired layouts. |

These directions are inferred from the specifications and implementation evidence below. They are not market-share rankings.

## Additions to the main registry

| Entry | Kind | Public contract and adoption evidence |
| --- | --- | --- |
| Agent Plugins (`plugin.json` and `mcp.json`) | Standard | Published 1.0.0 format; the project lists compatible clients and their supported components. VS Code independently documents the portable format. [Agent Plugins specification](https://agent-plugins.org/specification) · [Compatible clients and supported components](https://agent-plugins.org/compatible-clients) · [VS Code agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins) |
| MCP Apps | Protocol | Official extension with shipped host support documented by MCP maintainers. Basic MCP support does not imply UI-extension support. [MCP Apps documentation and specification](https://apps.extensions.modelcontextprotocol.io/) · [MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview) · [MCP Apps launch and client support](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) |
| Agent-to-User Interface (A2UI) | Protocol | Current 1.0 specification and product case studies. Some deployed renderers still implement 0.9 or 0.9.1. [A2UI 1.0 protocol](https://a2ui.org/specification/v1.0-a2ui/) · [Products and renderers built with A2UI](https://a2ui.org/built-with-a2ui/) · [Google: A2UI 1.0](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/) |
| Agent User Interaction Protocol (AG-UI) | Protocol | Public event contract and integrations across multiple independent agent frameworks; Microsoft documents its own integration. [AG-UI documentation](https://docs.ag-ui.com/introduction) · [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) · [Microsoft: Interactive agent UIs with AG-UI](https://techcommunity.microsoft.com/blog/AzureDevCommunityBlog/building-interactive-agent-uis-with-ag-ui-and-microsoft-agent-framework/4488249) |
| Open Responses | Protocol | Published model interface specification; LM Studio explicitly documents conformance work, while Ollama documents a Responses-compatible subset. [Open Responses specification](https://www.openresponses.org/specification) · [LM Studio: Open Responses support](https://lmstudio.ai/blog/openresponses) · [Ollama API compatibility and limitations](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx) |
| Universal Commerce Protocol (UCP) | Protocol | Public specification with Google implementation guidance and Shopify's commerce integration. [UCP specification](https://ucp.dev/latest/specification/overview/) · [Shopify: Universal Commerce Protocol](https://www.shopify.com/ucp) · [Google: Publish a UCP profile](https://developers.google.com/merchant/ucp/implementation/2026-01-23/publish-profile) |
| Agentic Commerce Protocol (ACP) | Protocol | Dated OpenAPI and JSON Schema releases, with production implementations documented by OpenAI and Stripe. Upstream still labels the specification beta. [Agentic Commerce Protocol repository](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) · [Agentic Commerce Protocol](https://www.agenticcommerce.dev/docs) · [Stripe agentic commerce](https://docs.stripe.com/agentic-commerce) |
| x402 | Protocol | Public HTTP payment protocol; Cloudflare documents both its gateway implementation and agent integrations. [x402 documentation](https://docs.x402.org/) · [Cloudflare Monetization Gateway: x402](https://developers.cloudflare.com/monetization-gateway/x402/) · [Cloudflare Agents: Agentic Payments](https://developers.cloudflare.com/agents/tools/payments/) |
| Machine Payments Protocol (MPP) | Protocol | Public payment specifications, Stripe-named deployed services, and Cloudflare agent support. The HTTP authentication document remains an Internet-Draft. [Machine Payments Protocol specifications](https://paymentauth.org/) · [MPP documentation](https://mpp.dev/) · [Stripe: Machine Payments Protocol and deployed services](https://stripe.com/blog/machine-payments-protocol) |

## Proposals and patterns kept under review

The detailed entries in [Emerging Patterns](./emerging_patterns.md) include the evidence question and review date. The decisions here concern the evidence reviewed for this registry, rather than claims that a project has no other users.

| Entry | Registry status | Upstream state and promotion question |
| --- | --- | --- |
| [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/) | Candidate | Beta extension. Check support against the released extension and its implementation matrix. A merged SEP, a prototype, and released client support are different evidence levels. |
| [MCP Events extension](https://github.com/modelcontextprotocol/ext-events) | Candidate | Beta; working-group incubation. Verify interoperability and released clients before promoting it. Do not infer stable extension status from SEP-3415 being Final. |
| [WebMCP](https://webmachinelearning.github.io/webmcp/) | Watchlist | Draft Community Group Report, 2026-12-10. Track browser shipping status, cross-browser interoperability, and changes to the API. Browser-side tool registration is a separate boundary from a remote MCP server. |
| [Agent Payments Protocol (AP2)](https://ap2-protocol.org/ap2/specification/) | Candidate | Published v0.2 specification and samples. Find named, independent production deployments that implement the current mandate model. Partner announcements and sample integrations alone do not establish production adoption. |
| [Open Agentic Schema Framework (OASF)](https://github.com/agntcy/oasf) | Candidate | Published versioned schema. Document independent production consumers of the same released schema. AGNTCY reference applications and a hosted schema validator are useful evidence but do not establish broad adoption by themselves. |
| [Agent Network Protocol (ANP)](https://github.com/agent-network-protocol/AgentNetworkProtocol) | Candidate | Released specifications mixed with drafts. Verify independent deployed implementations for each relevant specification and profile. Record the selected release instead of assuming every document in the repository has the same status. |
| [NLWeb](https://github.com/nlweb-ai/NLWeb) | Candidate | Public protocol and reference implementation. Evaluate the protocol contract and independent implementations separately from adoption of the reference server. Confirm the current canonical specification before selecting a version. |
| [Agent Auth (AAuth)](https://openid.net/wg/aauth/) | Watchlist | Working-group drafts adopted 2026-11-30. Track adopted draft revisions, independent implementations, and conformance work. Working-group adoption is a standards-process milestone, not a completed OpenID standard or an IETF RFC. |
| [Web Bot Auth](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) | Candidate | Active IETF working-group Internet-Draft. Track the active working-group draft and independent deployments of compatible behavior. Existing HTTP Message Signatures do not make this agent-specific profile a finished RFC. |
| [Specification-driven artifact bundles](https://kiro.dev/docs/specs/) | Candidate | Documented workflows; no shared artifact schema. Check whether another tool can consume the same artifacts without conversion. Similar filenames show a recurring pattern but do not establish a shared format; Kiro's lowercase `design.md` is also distinct from the visual-system `DESIGN.md` entry. |
| [Persona and workspace files (`SOUL.md`, `IDENTITY.md`, `USER.md`)](https://docs.openclaw.ai/concepts/agent-workspace) | Watchlist | Evolving OpenClaw conventions. Require independent tools with documented compatible semantics before promoting these filenames. Verify current English reference documentation because older or translated setup guides can describe retired layouts. |
| [Open Agent Spec](https://github.com/oracle/agent-spec) | Candidate | Published declarative language and adapters. Verify independent production use of portable definitions across runtimes, beyond examples and adapters maintained in the originating project. |
| [Secure Low-Latency Interactive Messaging (SLIM)](https://github.com/agntcy/slim) | Candidate | Released implementation and public protocol documentation. Record a public wire contract and independent production deployments of compatible versions. Reference applications are useful for testing but should not be counted as unrelated adopters. |
| [IETF agentproto](https://datatracker.ietf.org/doc/charter-ietf-agentproto/) | Watchlist | Active working group; protocol deliverables pending. Track adopted documents and eventual specifications. An approved charter defines work to be done; it is not itself a deployed agent communication standard. |

The existing candidates for project MCP configuration, Copilot prompt files, and `REVIEW.md` remain on the emerging page. This review does not silently promote them.

## Boundaries that are easy to confuse

| Contract | Connects or describes |
| --- | --- |
| `AGENTS.md` | Repository instructions consumed by coding agents |
| `SKILL.md` | Reusable workflow instructions and supporting assets |
| Agent Plugins | Packages containing skills, MCP configuration, and namespaced client extensions |
| MCP | Agent hosts connected to tools, resources, and prompts |
| MCP Apps | Tool-linked HTML interfaces inside an MCP host |
| A2UI | Interface structure, data, and actions rendered with the client's components |
| AG-UI | Interaction events and shared state between an agent backend and an application |
| A2A | Discovery and task exchange between independent agents |
| Agent Client Protocol | Coding agents connected to editors or other clients |
| Open Responses | Applications connected to model-provider APIs |
| UCP / Agentic Commerce Protocol | Agents and platforms interacting with merchant commerce systems |
| AP2 | Verifiable authority for agent-performed checkout and payment |
| x402 / MPP | Programmatic payment challenges, credentials, and resource access |

The two ACP names refer to separate projects. Spell out **Agent Client Protocol** or **Agentic Commerce Protocol** when discussing them together.

## Corrections to existing entries

- The Agent Skills specification requires `name` and `description`. A generic `tools` field and trigger metadata are not universal required fields; `allowed-tools` is explicitly experimental. [Agent Skills specification](https://agentskills.io/specification).
- Codex currently documents `.agents/skills/` and `~/.agents/skills/` for local discovery. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills).
- GitHub Copilot documents personal skills as well as project skills, with locations depending on the execution surface. [Copilot skill locations](https://docs.github.com/en/copilot/concepts/customizations/agent-skills).
- The skills.sh install command is `npx skills add owner/repo`. `npx skills init` creates a skill scaffold; project restores use `skills-lock.json` and `npx skills install`. The lockfile is a CLI convention, separate from the Agent Skills format. [skills.sh installation](https://skills.sh/docs) and [CLI commands and lockfile](https://github.com/vercel-labs/skills).
- `llms.txt` is a proposed documentation index, not an access-control mechanism for crawlers. [llms.txt proposal](https://llmstxt.org/).
- The current OpenClaw English workspace reference retires `HEARTBEAT.md` and `TOOLS.md`. Older guides that still list them are historical evidence. [OpenClaw workspace reference](https://docs.openclaw.ai/concepts/agent-workspace).

## Related projects not listed as standards

| Project or trend | Reason for excluding a standalone entry |
| --- | --- |
| OpenSandbox | A sandbox platform; a project entry needs a separately evaluated portable contract to qualify here. |
| OpenEnv | A framework for environments; framework membership alone does not establish a new agent standard. |
| agentgateway / Agent Router | Infrastructure implementations, rather than standalone file conventions or protocol specifications. |
| Skill directories and MCP server directories | Useful discovery resources, but a catalog is not a new format. Agent Plugins and MCP registries should be evaluated on their actual contracts. |
| Harness engineering and context engineering | Engineering practices that combine standards. The existing Harness Engineering page explains the composition. |

These exclusions concern standalone standards entries. A tool or implementation can still be evaluated for the companion engineering catalog. The Linux Foundation's [October 2026 project announcement](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) supports the project identities and governance changes; it does not establish that every hosted project is a protocol or meets the standards adoption bar.

## Research method

Searches covered protocol and standards bodies, official documentation, release announcements, implementation repositories, and adoption references across the Linux Foundation and AAIF, IETF, OpenID Foundation, browser vendors, cloud platforms, local model runtimes, commerce systems, and agent projects.

Secondary landscape maps were used to discover leads. The retained claims above point to primary sources. Each candidate has an explicit promotion question; partner counts, GitHub stars, SDK examples, and accepted proposals were not treated as independent production deployments.

For future updates, check the released specification and the consuming product's documentation together. Track upstream maturity separately from this registry's status, pin versions for payload examples, and recheck older guides when canonical documentation changes.
