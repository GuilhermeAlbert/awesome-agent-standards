---
title: "Protocols"
sidebar_position: 9
---

# Protocols

> Open protocols for connecting agents, tools, resources, and other agents.

## How To Evaluate Entries

Each entry in this family should make the following points clear:

- What the convention is.
- Where the file, URL, or protocol surface normally lives.
- When a team should use it.
- Adoption evidence from a public spec, canonical docs, or active ecosystem use.
- Which example illustrates the convention, if one exists.
- Related conventions that solve adjacent problems.

## Registry Entries

### Model Context Protocol (MCP)

An open protocol for connecting AI models to external tools, APIs, and data sources. Anthropic created MCP and donated it to the Agentic AI Foundation, part of the Linux Foundation, in December 2025 alongside AGENTS.md and Goose.

MCP defines a standard interface between an LLM host (Claude, Cursor, VS Code, etc.) and MCP servers that expose tools, resources, and prompts. The protocol replaced dozens of fragmented tool-calling integrations across the industry.

- Spec: [modelcontextprotocol.io](https://modelcontextprotocol.io)
- Docs: [platform.claude.com: MCP](https://platform.claude.com/docs/en/build-with-claude/mcp)
- Servers list: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

### Agent2Agent Protocol (A2A)

Agent2Agent Protocol is an open protocol for communication between independent agentic applications. It defines discovery through Agent Cards, task lifecycle management, messages, artifacts, streaming, and extension negotiation without requiring agents to expose their internal memory or tools.

A2A is hosted by the Linux Foundation and has implementations across multiple cloud and agent ecosystems. MCP connects a model host or agent to tools and data. A2A coordinates work between independent agents.

- Spec: [A2A Protocol specification](https://a2a-protocol.org/latest/specification/)
- Project: [A2A Protocol](https://a2a-protocol.org/latest/)
- Governance: [Linux Foundation: Agent2Agent project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)

### Agent Client Protocol (ACP)

Agent Client Protocol is an open JSON-RPC protocol between coding agents and editors or other client interfaces. It standardizes session setup, prompts, streaming updates, tool calls, file changes, terminal output, and capability negotiation so an agent can work across compatible clients.

ACP occupies a different boundary from MCP and A2A: ACP connects a client to a coding agent, MCP connects an agent to tools and data, and A2A connects independent agents. Zed and JetBrains jointly develop the protocol, with implementations for multiple editors and agents.

- Spec: [Agent Client Protocol](https://agentclientprotocol.com/protocol/overview)
- Project: [Zed: Agent Client Protocol](https://zed.dev/acp)
- Adoption: [JetBrains: Agent Client Protocol](https://www.jetbrains.com/acp/)

### Agent User Interaction Protocol (AG-UI)

An event-based protocol between an agent backend and a user-facing application, covering run lifecycle, streamed messages, tool calls, and shared state. Implementations include Microsoft Agent Framework, Google ADK, LangGraph, and CrewAI; AG-UI carries interaction events and can transport generative UI payloads such as A2UI.

- Spec and integrations: [AG-UI documentation](https://docs.ag-ui.com/introduction)
- Project: [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- Implementation: [Microsoft: Interactive agent UIs with AG-UI](https://techcommunity.microsoft.com/blog/AzureDevCommunityBlog/building-interactive-agent-uis-with-ag-ui-and-microsoft-agent-framework/4488249)

### Open Responses

An open specification for interoperable model APIs, defining input and output items, function calls, multimodal content, and semantic streaming events for agent loops. It is hosted by the Agentic AI Foundation, with implementations such as LM Studio and Ollama; support for stateful requests and provider extensions must be checked separately.

- Spec: [Open Responses specification](https://www.openresponses.org/specification)
- Adoption: [LM Studio: Open Responses support](https://lmstudio.ai/blog/openresponses)
- Implementation: [Ollama API compatibility and limitations](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx)

### Universal Commerce Protocol (UCP)

An open commerce protocol for capability discovery, checkout, orders, and related extensions, co-developed by Google and Shopify. Businesses publish a JSON profile at `/.well-known/ucp` so compatible agents and platforms can discover services, negotiate capabilities and versions, and identify supported payment handlers.

- Spec: [UCP specification](https://ucp.dev/latest/specification/overview/)
- Adoption: [Shopify: Universal Commerce Protocol](https://www.shopify.com/ucp)
- Implementation: [Google: Publish a UCP profile](https://developers.google.com/merchant/ucp/implementation/2026-01-23/publish-profile)

### Agentic Commerce Protocol (ACP)

An open protocol maintained by OpenAI and Stripe for programmatic commerce between buyers, agents, merchants, and payment providers, with dated OpenAPI and JSON Schema releases. Its repository documents production implementations from OpenAI and Stripe while still labeling the specification beta; this commerce protocol is distinct from the Agent Client Protocol used by editors.

- Spec and schemas: [Agentic Commerce Protocol repository](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)
- Docs: [Agentic Commerce Protocol](https://www.agenticcommerce.dev/docs)
- Implementation: [Stripe agentic commerce](https://docs.stripe.com/agentic-commerce)

### x402

An open payment protocol that uses HTTP `402 Payment Required` to let clients pay for APIs, content, or tools and retry the request with payment authorization. Its public documentation defines the buyer, seller, and facilitator roles, while implementations such as Cloudflare's Monetization Gateway and agent tooling document concrete use of the protocol.

- Spec and docs: [x402 documentation](https://docs.x402.org/)
- Implementation: [Cloudflare Monetization Gateway: x402](https://developers.cloudflare.com/monetization-gateway/x402/)
- Adoption: [Cloudflare Agents: Agentic Payments](https://developers.cloudflare.com/agents/tools/payments/)

### Machine Payments Protocol (MPP)

An open machine-payment protocol co-authored by Tempo and Stripe that exchanges HTTP payment challenges, credentials, and receipts using the `Payment` authentication scheme. Stripe documents deployed services including Browserbase and PostalForm, and Cloudflare supports MPP in its Agents SDK; the underlying HTTP authentication specification remains an Internet-Draft.

- Spec: [Machine Payments Protocol specifications](https://paymentauth.org/)
- Docs: [MPP documentation](https://mpp.dev/)
- Adoption: [Stripe: Machine Payments Protocol and deployed services](https://stripe.com/blog/machine-payments-protocol)
- Implementation: [Cloudflare Agents: Agentic Payments](https://developers.cloudflare.com/agents/tools/payments/)

---
