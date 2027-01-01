---
title: "Emerging Patterns"
sidebar_position: 7
---

# Emerging Patterns

This page tracks public conventions that have useful implementations but do not yet meet the registry's bar for the main README. Each entry names the missing evidence so maintainers know what to review next.

## REVIEW.md

**Status:** Watchlist

**Review after:** 2027-03-01

`REVIEW.md` provides repository-specific instructions for AI code review. GitHub Copilot code review reads it alongside other repository instruction files. Anthropic's Claude Code changelog also refers to `REVIEW.md` instructions in its Code Review service.

The file has support from two review products, but its scope, precedence, and expected structure are not defined by an independent specification. Keep it on the watchlist until more tools document compatible behavior.

- Docs: [GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review)
- Adoption: [Claude Code changelog](https://code.claude.com/docs/en/changelog)

## GUARDS.md

**Kind:** Emerging

**Status:** Watchlist

**Checked:** 2027-01-01

GUARDS.md stores rules for file access and actions that require approval in a Markdown file with YAML front matter. The reference implementation checks these rules through coding agent hooks and a local MCP proxy.

**Evidence to review:** Do independent clients implement the same rules for protected paths and approvals? The project's own adapters support several clients, but that alone does not establish independent adoption.

- Specification: [GUARDS.md specification](https://github.com/framerslab/guards.md/blob/master/SPEC.md)
- Implementation: [Framers Lab reference tools](https://github.com/framerslab/guards.md)

## Project MCP configuration

**Status:** Candidate

**Review after:** 2027-03-01

Project-level MCP configuration lets a repository declare the MCP servers available to its contributors and agents. Claude Code uses `.mcp.json` at the repository root. Cursor uses `.cursor/mcp.json`. Both formats define servers under an `mcpServers` object, but their paths and supported fields can differ.

The shared filename and object shape show convergence. Because the paths differ, repositories still need client-specific files. Verify each file with the target client.

- Docs: [Claude Code MCP configuration](https://code.claude.com/docs/en/mcp)
- Docs: [Cursor MCP configuration](https://docs.cursor.com/context/model-context-protocol)

## `.github/prompts/*.prompt.md`

**Status:** Candidate

**Review after:** 2027-03-01

GitHub Copilot prompt files store reusable prompts with optional inputs and tool declarations under `.github/prompts/`. The format is available across several Copilot surfaces, but GitHub still marks prompt files as public preview.

The repository already tracks `.prompt` and `system_prompt.txt` as broader prompt asset patterns. Keep Copilot's path-specific format as a candidate until the format stabilizes or another tool adopts it.

- Docs: [GitHub Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- Status: [GitHub Copilot response customization](https://docs.github.com/en/copilot/concepts/prompting/response-customization)

## Evidence and status

Each entry links its primary sources and names the evidence needed for promotion. The labels describe this registry's assessment rather than certification by a standards body.

## MCP Skills extension

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

The `io.modelcontextprotocol/skills` extension publishes Agent Skills alongside an MCP server. It defines skill discovery and retrieval while serving skill content through MCP resources; the published extension is beta even though its originating SEP is Final.

**Evidence to review:** Check support against the released extension and its implementation matrix. A merged SEP, a prototype, and released client support are different evidence levels.

- Spec: [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/)
- Implementations: [Released, partial, and planned implementations](https://github.com/modelcontextprotocol/ext-skills/blob/main/docs/implementations.md)

## MCP Events extension

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

The `io.modelcontextprotocol/events` extension addresses server-originated events, event-type discovery, subscriptions, and delivery. The working-group repository lists the extension as Beta and retains an incubation warning.

**Evidence to review:** Verify interoperability and released clients before promoting it. Do not infer stable extension status from SEP-3415 being Final.

- Spec and status: [MCP Tasks and Events working group](https://github.com/modelcontextprotocol/ext-events)
- Reference implementation: [MCP Everything server features](https://github.com/modelcontextprotocol/servers/blob/main/src/everything/docs/features.md)

## WebMCP

**Kind:** Emerging

**Status:** Watchlist

**Checked:** 2026-12-11

**Review after:** 2027-03-01

WebMCP exposes website functionality as structured JavaScript tools for browser agents. The current report is published by the Web Machine Learning Community Group and explicitly says it is neither a W3C Standard nor on the W3C Standards Track.

**Evidence to review:** Track browser shipping status, cross-browser interoperability, and changes to the API. Browser-side tool registration is a separate boundary from a remote MCP server.

- Draft: [WebMCP report and document status](https://webmachinelearning.github.io/webmcp/)

## Agent Payments Protocol (AP2)

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

AP2 specifies verifiable checkout and payment mandates for agents acting with a human present or under delegated authority. The v0.2 documentation defines open and closed mandates through its agent authorization framework.

**Evidence to review:** Find named, independent production deployments that implement the current mandate model. Partner announcements and sample integrations alone do not establish production adoption.

- Spec: [AP2 payment specification](https://ap2-protocol.org/ap2/specification/)
- Authorization: [AP2 agent authorization framework](https://ap2-protocol.org/ap2/agent_authorization/)

## Open Agentic Schema Framework (OASF)

**Kind:** Standard

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

OASF defines records for agent metadata, skills, domains, and modules, with public schemas and validation tooling. It describes capabilities for discovery rather than implementing agent-to-agent task exchange.

**Evidence to review:** Document independent production consumers of the same released schema. AGNTCY reference applications and a hosted schema validator are useful evidence but do not establish broad adoption by themselves.

- Schema: [agntcy/oasf](https://github.com/agntcy/oasf)
- Validation: [OASF schema server](https://docs.agntcy.org/oasf/oasf-server/)

## Agent Network Protocol (ANP)

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

ANP publishes a protocol suite for agent identity, descriptions, discovery, and messaging. Its specification index distinguishes released identity and discovery documents from draft authorization and meta-protocol documents; the whole suite should not receive one blanket stability label.

**Evidence to review:** Verify independent deployed implementations for each relevant specification and profile. Record the selected release instead of assuming every document in the repository has the same status.

- Specs: [Agent Network Protocol specification index](https://github.com/agent-network-protocol/AgentNetworkProtocol)
- SDK: [AgentConnect](https://github.com/agent-network-protocol/AgentConnect)

## NLWeb

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

NLWeb defines conversational website endpoints that return structured answers using Schema.org, with an MCP-accessible `ask` interface. Its canonical repository distinguishes the protocol from its Python reference implementation and associated tools.

**Evidence to review:** Evaluate the protocol contract and independent implementations separately from adoption of the reference server. Confirm the current canonical specification before selecting a version.

- Protocol and reference: [nlweb-ai/NLWeb](https://github.com/nlweb-ai/NLWeb)

## Agent Auth (AAuth)

**Kind:** Protocol

**Status:** Watchlist

**Checked:** 2026-12-11

**Review after:** 2027-03-01

The OpenID Foundation's AAuth working group is developing agent identity, principal binding, delegation, and authorization across trust domains. Its resources page records the drafts adopted at the group's first meeting.

**Evidence to review:** Track adopted draft revisions, independent implementations, and conformance work. Working-group adoption is a standards-process milestone, not a completed OpenID standard or an IETF RFC.

- Scope: [OpenID AAuth working group](https://openid.net/wg/aauth/)
- Drafts: [Adopted AAuth specifications](https://github.com/openid/aauth/blob/main/resources.md)

## Web Bot Auth

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

The Web Bot Auth working group is specifying HTTP Message Signatures for authenticated automated web traffic. Its charter focuses on authenticating the automated client; end-user authentication is outside that scope.

**Evidence to review:** Track the active working-group draft and independent deployments of compatible behavior. Existing HTTP Message Signatures do not make this agent-specific profile a finished RFC.

- Draft: [HTTP Message Signatures for automated traffic](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/)
- Scope: [Web Bot Auth working-group charter](https://datatracker.ietf.org/group/webbotauth/about/)

## Specification-driven artifact bundles

**Kind:** Convention

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

Kiro organizes feature work into `requirements.md`, `design.md`, and `tasks.md`. GitHub Spec Kit uses feature specifications, implementation plans, task lists, and a project constitution; these are related workflows with different paths and contracts.

**Evidence to review:** Check whether another tool can consume the same artifacts without conversion. Similar filenames show a recurring pattern but do not establish a shared format; Kiro's lowercase `design.md` is also distinct from the visual-system `DESIGN.md` entry.

- Workflow: [Kiro Specs](https://kiro.dev/docs/specs/)
- Artifacts: [GitHub Spec Kit task generation](https://github.com/github/spec-kit/blob/main/templates/commands/tasks.md)

## Persona and workspace files (`SOUL.md`, `IDENTITY.md`, `USER.md`)

**Kind:** Convention

**Status:** Watchlist

**Checked:** 2026-12-11

**Review after:** 2027-03-01

OpenClaw documents workspace files for persona, identity, user preferences, operating instructions, and startup behavior. The current English workspace documentation lists `HEARTBEAT.md` and `TOOLS.md` under retired files, with local tool notes moved into an `AGENTS.md` Tools section.

**Evidence to review:** Require independent tools with documented compatible semantics before promoting these filenames. Verify current English reference documentation because older or translated setup guides can describe retired layouts.

- Current reference: [OpenClaw agent workspace](https://docs.openclaw.ai/concepts/agent-workspace)

## Open Agent Spec

**Kind:** Standard

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

Oracle's Open Agent Spec describes agents and structured workflows in a framework-independent declarative language. The specification concerns portable system definitions; runtime adapters and the supporting Python package are implementations of that contract.

**Evidence to review:** Verify independent production use of portable definitions across runtimes, beyond examples and adapters maintained in the originating project.

- Spec and implementations: [oracle/agent-spec](https://github.com/oracle/agent-spec)

## Secure Low-Latency Interactive Messaging (SLIM)

**Kind:** Protocol

**Status:** Candidate

**Checked:** 2026-12-11

**Review after:** 2027-03-01

AGNTCY's SLIM provides secure messaging for agent applications, including point-to-point and group communication. It addresses message transport and security at a different layer from A2A's task and artifact model.

**Evidence to review:** Record a public wire contract and independent production deployments of compatible versions. Reference applications are useful for testing but should not be counted as unrelated adopters.

- Protocol and implementation: [agntcy/slim](https://github.com/agntcy/slim)

## IETF agentproto

**Kind:** Emerging

**Status:** Watchlist

**Checked:** 2026-12-11

**Review after:** 2027-03-01

The IETF Agent Communication Protocols working group has an approved charter for agentic dialog correlation, lifecycle, context propagation, and a reference architecture. Its charter distinguishes dialog identifiers and lifecycle state from model prompts, retrieved documents, and conversation memory.

**Evidence to review:** Track adopted documents and eventual specifications. An approved charter defines work to be done; it is not itself a deployed agent communication standard.

- Charter and milestones: [IETF Agent Communication Protocols](https://datatracker.ietf.org/doc/charter-ietf-agentproto/)
