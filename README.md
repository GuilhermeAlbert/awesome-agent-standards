# Awesome Agent Standards [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated index of standards, protocols, conventions, and emerging patterns for AI agents.

This registry tracks the files, formats, and protocols that agents use to read project context, share capabilities, coordinate work, and interact with tools.

The companion engineering resources cover reusable skills, code quality, application performance, agent memory, context management, and evaluation.

---

## Contents

- [Classification](#classification)
- [Project-level context files](#project-level-context-files)
  - [AGENTS.md](#agentsmd)
  - [CLAUDE.md](#claudemd)
  - [GEMINI.md](#geminimd)
  - [MEMORY.md](#memorymd)
  - [Cursor, Cline, and GitHub Copilot instruction files](#cursor-cline-and-github-copilot-instruction-files)
  - [.aiignore](#aiignore)
  - [Memory Bank (`cline_docs/` or `.roo/`)](#memory-bank-cline_docs-or-roo)
- [Workflow and state artifacts](#workflow-and-state-artifacts)
  - [PLAN.md](#planmd)
- [Prompt asset files](#prompt-asset-files)
  - [.prompty](#prompty)
  - [.prompt and system_prompt.txt](#prompt-and-system_prompttxt)
- [Agent skill files](#agent-skill-files)
  - [SKILL.md](#skillmd)
  - [skills.sh](#skillssh)
  - [Agent Plugins (`plugin.json` and `mcp.json`)](#agent-plugins-pluginjson-and-mcpjson)
- [Design and UI conventions](#design-and-ui-conventions)
  - [DESIGN.md](#designmd)
  - [MCP Apps](#mcp-apps)
  - [Agent-to-User Interface (A2UI)](#agent-to-user-interface-a2ui)
- [Evaluation conventions](#evaluation-conventions)
  - [EVAL.yaml](#evalyaml)
- [Observability and tracing conventions](#observability-and-tracing-conventions)
  - [OpenTelemetry GenAI Semantic Conventions](#opentelemetry-genai-semantic-conventions)
  - [OpenInference Semantic Conventions](#openinference-semantic-conventions)
- [Web and LLM discoverability](#web-and-llm-discoverability)
  - [llms.txt](#llmstxt)
  - [pricing.md](#pricingmd)
  - [auth.md](#authmd)
  - [ai-plugin.json](#ai-pluginjson)
  - [place-rules.json](#place-rulesjson-emerging)
- [Protocols](#protocols)
  - [Model Context Protocol (MCP)](#model-context-protocol-mcp)
  - [Agent2Agent Protocol (A2A)](#agent2agent-protocol-a2a)
  - [Agent Client Protocol (ACP)](#agent-client-protocol-acp)
  - [Agent User Interaction Protocol (AG-UI)](#agent-user-interaction-protocol-ag-ui)
  - [Open Responses](#open-responses)
  - [Universal Commerce Protocol (UCP)](#universal-commerce-protocol-ucp)
  - [Agentic Commerce Protocol (ACP)](#agentic-commerce-protocol-acp)
  - [x402](#x402)
  - [Machine Payments Protocol (MPP)](#machine-payments-protocol-mpp)
- [Engineering resources](#engineering-resources)
  - [Skill collections](#skill-collections)
  - [Task-focused skills and workflows](#task-focused-skills-and-workflows)
  - [Code performance and inspection](#code-performance-and-inspection)
  - [Skill security and validation](#skill-security-and-validation)
  - [Agent memory](#agent-memory)
  - [Context and inference performance](#context-and-inference-performance)
  - [Architecture and evaluations](#architecture-and-evaluations)
- [Examples](#examples)

---

## Classification

Each standards entry has a kind and a maturity status. Engineering resources are a companion catalog of implementations and guidance, with their scope and limitations documented separately.

| Kind       | Meaning                                                                       |
| ---------- | ----------------------------------------------------------------------------- |
| Standard   | A published specification with defined structure or behavior.                 |
| Protocol   | A specification for communication or interoperability.                        |
| Convention | An adopted practice without a formal standards process.                       |
| Emerging   | A recent proposal or pattern whose adoption is still developing.              |

The documentation tracks maturity separately as accepted, candidate, watchlist, legacy, or deprecated. Inclusion records evidence and adoption. It is not an endorsement.

---

## Project-level context files

These files live in a repository root and tell AI coding agents how to behave in that project. Think of them as a README written for agents.

### AGENTS.md

The cross-tool standard for agent context. The [Agentic AI Foundation](https://aaif.io), part of the Linux Foundation, maintains it after OpenAI donated the project in December 2025 alongside Anthropic's MCP and Block's Goose. Claude Code, Cursor, Copilot, Gemini CLI, and other agents can read the same file.

A typical AGENTS.md documents build commands, coding conventions, PR rules, and what the agent must not touch. In monorepos, each subdirectory can have its own AGENTS.md that inherits from the root. Agents read the nearest file in the directory tree.

Claude Code added `AGENTS.md` support in version 2.1.277. When a project has no `CLAUDE.md`, Claude Code reads `AGENTS.md` as its project instructions. Anthropic notes that this fallback is not yet available on Bedrock, Vertex, or Foundry.

- Spec: [GitHub: agentic-ai/AGENTS.md](https://github.com/agentic-ai/AGENTS.md)
- Guide: [devtk.ai: What is AGENTS.md](https://devtk.ai/en/blog/what-is-agents-md-guide/)
- Adoption: [Claude Code 2.1.277 changelog](https://code.claude.com/docs/en/changelog#2-1-277)
- Adoption: [GitHub Copilot repository instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide)

### CLAUDE.md

Claude Code's native memory file. Loaded automatically before every session. Anything in it enters the context window without prompting. Supports `@imports` for referencing other files (up to 5 levels deep), which keeps the main file lean while allowing each team or subdirectory to own its own rules.

CLAUDE.md is Claude-specific. For multi-tool teams, the common pattern is to make it a symlink to AGENTS.md: `CLAUDE.md → AGENTS.md`.

- Docs: [Anthropic: Customize your setup](https://www.anthropic.com/engineering/claude-code-best-practices)
- Guide: [mindstudio.ai: What is CLAUDE.md](https://www.mindstudio.ai/blog/what-is-claude-md-file-permanent-instruction-manual)
- Research: [arxiv.org: Agentic Coding Manifests study](https://arxiv.org/html/2509.14744v1) (253 CLAUDE.md files analyzed)

### GEMINI.md

Gemini CLI's default project context file. It can hold project instructions, coding conventions, and domain context. Gemini CLI loads these files hierarchically from global, workspace, and subdirectory locations, and supports `@file.md` imports for splitting instructions across files.

GitHub Copilot's cloud agent and CLI also recognize `GEMINI.md`. Gemini CLI can be configured to look for additional filenames, including `AGENTS.md`, through `context.fileName`.

- Docs: [Gemini CLI: Provide context with GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/)
- Adoption: [GitHub Copilot custom instruction support](https://docs.github.com/en/copilot/reference/custom-instructions-support)

### MEMORY.md

Claude Code's auto-memory file. Written by the agent, not the human. When Claude learns something about your codebase mid-session, it can persist that knowledge here. On next session, the index loads automatically; topic files load on demand. Complements CLAUDE.md: you write the instructions, the agent writes the learnings.

- Guide: [Medium: AI Agent Memory Files](https://medium.com/data-science-collective/the-complete-guide-to-ai-agent-memory-files-claudemd-agentsmd-and-beyond-49ea0df5c5a9)

### Cursor, Cline, and GitHub Copilot instruction files

Tool-specific equivalents. Cursor uses YAML-frontmatter scoped rules by glob pattern. GitHub Copilot uses `.github/copilot-instructions.md` for repo-wide defaults and path-specific `.instructions.md` files. Open-source agents like Cline and Roo Code use `.clinerules` or `.roorules` in the project root to ingest behavior on initialization. For teams using multiple tools, the symlink pattern prevents content from drifting apart across files.

- Docs (Cursor): [cursor.com/docs](https://cursor.com/docs)
- Docs (Copilot): [GitHub Copilot docs](https://docs.github.com/copilot)

### .aiignore

Tells AI agents which files and folders to skip, much like `.gitignore`. JetBrains Junie adopted this pattern. It can keep sensitive configuration, large binaries, and generated code outside the agent's context.

- Reference: [jetbrains.com: aiignore](https://www.jetbrains.com/help/junie/aiignore.html)

### Memory Bank (`cline_docs/` or `.roo/`)

A project state architecture popularized by open-source agents like [Cline](https://github.com/cline/cline) and [Roo Code](https://github.com/RooVetGit/Roo-Code). The agent maintains context across several Markdown files, such as `activeContext.md`, `productContext.md`, and `systemArchitecture.md`. It updates those files as the project changes across long-running sessions.

---

## Workflow and state artifacts

These files capture what an agent intends to do or what state a session should carry forward. Unlike project-level instruction files, they are usually produced during a task and then reviewed or consumed by a later execution phase.

### PLAN.md

A Markdown implementation plan generated or maintained by an agent before code changes begin. The file gives humans a reviewable artifact for objective, context, approach, implementation steps, and validation criteria, while giving a later execution agent a stable handoff document.

OpenHands documents this pattern in its Planning Mode: a planning agent writes a structured `PLAN.md` in the workspace, then an execution agent reads that file to implement the plan. The convention is still less universal than `AGENTS.md`, but it is a concrete file artifact used by agentic coding workflows.

- Docs: [OpenHands: Creating Custom Agent](https://docs.openhands.dev/sdk/guides/agent-custom)
- Product note: [OpenHands Planning Mode Beta](https://openhands.dev/blog/openhands-product-update---march-2026)

---

## Prompt asset files

These conventions standardize how prompts are stored, versioned, and shared inside codebases, keeping them cleanly separated from application logic.

### .prompty

An asset class and open file format for prompts. Prompty files are modified Markdown documents with YAML frontmatter containing model configurations, inputs, and execution metadata, followed by the prompt template in Markdown.

Initially introduced by Microsoft, it is now adopted by tools like Promptflow, LangChain, and Semantic Kernel.

- Spec: [prompty.ai](https://prompty.ai)

### .prompt and system_prompt.txt

A more informal but widespread convention across various LLM CLIs and custom toolchains. Storing prompts in `.prompt` files or `system_prompt.txt` keeps the prompt content out of the script file, making it easier for human developers to read and edit them like normal text documents.

- Reference: [Promptfoo](https://promptfoo.dev) natively parses `.prompt` files.

---

## Agent skill files

Skills are modular, on-demand capability files. An agent reads the relevant skill only when a task matches its description, which keeps unrelated instructions out of the context window. The format has converged into an open standard.

### SKILL.md

A directory containing a `SKILL.md` with required YAML frontmatter fields `name` and `description`, followed by Markdown instructions and optional supporting scripts, references, or assets. The specification also defines optional metadata and an experimental `allowed-tools` field; additional invocation and tool settings can be client-specific.

Published by Anthropic as an open standard in December 2025 and contributed to the Agentic AI Foundation in October 2026. Claude Code, Codex, and GitHub Copilot document compatible skill folders and load their instructions when relevant.

Documented local discovery locations:

| Agent | Personal | Project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` or `~/.agents/skills/` | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` |

Locations and availability depend on the client and execution surface. A personal skill on a developer's machine is not automatically available in a cloud session.

- Spec: [Agent Skills specification](https://agentskills.io/specification)
- Discovery: [Claude Code skills](https://code.claude.com/docs/en/skills), [Codex skills](https://learn.chatgpt.com/docs/build-skills), [GitHub Copilot skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- Governance: [Linux Foundation: Agent Skills joins AAIF](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox)
- Docs: [platform.claude.com: Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- Docs: [platform.claude.com: Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- Community repos: [skillmatic-ai/awesome-agent-skills](https://github.com/skillmatic-ai/awesome-agent-skills), [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

### skills.sh

A community registry and package manager for agent skills. Tracks install counts across a public leaderboard and lets anyone publish or discover skills for any supported agent. Install any skill into the current project with a single command:

```sh
npx skills add vercel-labs/agent-skills
```

Supports clients including Claude Code, Cursor, Codex, GitHub Copilot, Gemini, Cline, Windsurf, and OpenClaw. Check the CLI documentation for the current client list and installation behavior.

Project installs are recorded in `skills-lock.json`, with source commits and content hashes used by `npx skills install` to restore them. This lockfile is a skills CLI convention rather than part of the Agent Skills specification.

- Registry: [skills.sh](https://skills.sh/)
- Docs: [skills.sh installation guide](https://skills.sh/docs)
- Lockfile and commands: [Vercel skills CLI](https://github.com/vercel-labs/skills)

### Agent Plugins (`plugin.json` and `mcp.json`)

A portable package format that bundles agent skills and MCP server configuration under a root `plugin.json` manifest, with optional `skills/` and `mcp.json` components. The published specification defines discovery, schema versions, package-relative paths, and client extension namespaces; its compatibility directory lists VS Code, Cursor, GitHub Copilot, ChatGPT and Codex, Kiro, and other clients.

- Spec: [Agent Plugins specification](https://agent-plugins.org/specification)
- Adoption: [Compatible clients and supported components](https://agent-plugins.org/compatible-clients)
- Implementation: [VS Code agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins)

---

## Design and UI conventions

### DESIGN.md

A markdown file placed in the project root that defines a project's visual design system for AI design and coding agents. It combines YAML front matter for machine-readable tokens, such as colors, typography, spacing, and radius values, with Markdown prose that explains the visual intent and component patterns.

Google Stitch documents DESIGN.md as the design counterpart to AGENTS.md: a plain-text artifact that agents can read, edit, and apply when generating consistent screens. The format allows unknown sections and custom tokens, so teams can extend it for domain-specific design rules.

- Spec: [Stitch: DESIGN.md specification](https://stitch.withgoogle.com/docs/design-md/specification)
- Docs: [Stitch: What is DESIGN.md?](https://stitch.withgoogle.com/docs/design-md/overview)
- Repo: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
- Directory: [getdesign.md](https://getdesign.md)

### MCP Apps

An official MCP extension, identified as `io.modelcontextprotocol/ui`, that lets tools expose interactive HTML resources rendered inside a host-controlled iframe. The same tool-linked UI can run in compatible hosts such as Claude, ChatGPT, Goose, and VS Code, with support checked per client rather than inferred from basic MCP compatibility.

- Spec: [MCP Apps documentation and specification](https://apps.extensions.modelcontextprotocol.io/)
- Docs: [MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview)
- Adoption: [MCP Apps launch and client support](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)

### Agent-to-User Interface (A2UI)

A declarative protocol for describing interactive interfaces as streamed JSON messages, separating component structure, application data, and user actions so clients render their own registered components. A2UI has implementations in Google products, Alation, and ByteDance's Lynx; renderer support varies by protocol version, including after the November 2026 release of 1.0.

- Spec: [A2UI 1.0 protocol](https://a2ui.org/specification/v1.0-a2ui/)
- Adoption: [Products and renderers built with A2UI](https://a2ui.org/built-with-a2ui/)
- Release: [Google: A2UI 1.0](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)

---

## Evaluation conventions

These conventions make agent behavior testable and version-controlled. They sit near prompts, skills, and agent instructions so teams can catch regressions when changing tools, prompts, models, or workflows.

### EVAL.yaml

AgentEvals defines a declarative YAML format for evaluating AI agent capabilities. The main file is `EVAL.yaml`, with test cases, criteria, rubrics, and evaluator definitions such as code judges, LLM judges, tool trajectory checks, field accuracy, and execution metrics.

The pattern is useful when agent quality needs to be reviewed in pull requests or CI instead of living only in external dashboards. A repository can keep central evals in an `evals/` directory or colocate them with agent skills and prompts.

- Spec: [AgentEvals specification overview](https://agentevals.io/specification/overview/)
- Format: [AgentEvals EVAL format](https://agentevals.io/specification/eval-format/)
- Repo: [agentevals/agentevals](https://github.com/agentevals/agentevals)

---

## Observability and tracing conventions

These conventions give traces, spans, metrics, and events consistent names so agent runs can be inspected across model calls, tool execution, retrieval, guardrails, and evaluation.

### OpenTelemetry GenAI Semantic Conventions

The OpenTelemetry GenAI Semantic Conventions define common telemetry for generative AI systems. They cover model and agent spans, tool execution, token usage, duration metrics, exceptions, input and output events, and evaluation results using OpenTelemetry signals.

The GenAI conventions are currently marked as development. Implementations should pin the emitted convention version and expect changes before the specification reaches stable status. Prompt content, responses, tool arguments, and tool results may contain sensitive data and should not be captured by default without an explicit privacy policy.

- Spec: [OpenTelemetry: Semantic conventions for generative AI systems](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/README.md)
- Project: [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai)

### OpenInference Semantic Conventions

OpenInference defines OpenTelemetry-compatible attributes and span kinds for AI applications. Its semantic conventions cover LLM calls, embeddings, chains, agents, tools, retrievers, rerankers, guardrails, evaluators, and prompts, with instrumentations for multiple model SDKs and agent frameworks.

OpenInference traces can be exported to OpenTelemetry-compatible backends. Its content-capture controls can hide inputs, outputs, invocation parameters, and tool definitions when telemetry would otherwise expose sensitive or oversized payloads.

- Spec: [OpenInference: Semantic Conventions](https://arize-ai.github.io/openinference/spec/semantic_conventions.html)
- Project: [Arize AI: OpenInference](https://github.com/Arize-ai/openinference)
- Configuration: [OpenInference: Configuration](https://arize-ai.github.io/openinference/spec/configuration.html)

---

## Web and LLM discoverability

### llms.txt

A proposed Markdown index at `yourdomain.com/llms.txt` that helps LLMs locate documentation and context suitable for retrieval. It is guidance for finding content, rather than a crawler access-control or indexing policy. Proposed by Jeremy Howard (FastAI) in September 2024. A companion `llms-full.txt` contains the full content in a single file.

By mid-2025, over 600 websites had adopted the standard, including Anthropic, Stripe, Cloudflare, Perplexity, Cursor, Hugging Face, and ElevenLabs. The pattern is distinct from SEO: it targets AI agents that retrieve documentation to answer developer questions, not search crawlers.

- Spec: [llmstxt.org](https://llmstxt.org)
- Directory: [directory.llmstxt.cloud](https://directory.llmstxt.cloud)
- Guide: [gitbook.com: What is llms.txt](https://www.gitbook.com/blog/what-is-llms-txt)

### pricing.md

A machine-readable pricing file served at `yourdomain.com/pricing.md`. AI agents often fail to parse JavaScript-rendered pricing pages with interactive sliders. A static Markdown file at a predictable URL, optionally served through content negotiation with `Accept: text/markdown`, lets agents read plans, tiers, and overage rates without scraping the rendered page.

Popularized in 2025 by Resend, Auth0, and WorkOS, with the pattern spreading across developer-focused SaaS companies.

- Example: [resend.com/pricing.md](https://resend.com/pricing.md)
- Example: [auth0.com/pricing.md](https://auth0.com/pricing.md)
- Example: [workos.com/pricing.md](https://workos.com/pricing.md)

### auth.md

A markdown file served from `yourdomain.com/auth.md` that tells AI agents how to register, claim credentials, present credentials, handle errors, and recover from revocation. It acts as the prose companion to OAuth Protected Resource Metadata at `/.well-known/oauth-protected-resource`, which remains the authoritative source for endpoints and supported flows.

WorkOS documents the convention for agentic registration flows. A typical file walks agents through discovery, method selection, registration shapes, OTP claim ceremony, credential usage, errors, and revocation behavior.

- Docs: [WorkOS: The auth.md file](https://workos.com/auth-md/docs/auth-md)
- Example: [workos/auth.md AUTH.md](https://github.com/workos/auth.md/blob/main/AUTH.md)

### ai-plugin.json

A JSON manifest served from `/.well-known/ai-plugin.json` that lets an AI client discover an API plugin. The manifest describes the API in human-facing and model-facing terms, declares authentication, and points to an OpenAPI schema that defines callable operations.

OpenAI introduced the convention for ChatGPT plugins. Plugins have since been superseded by GPT Actions in OpenAI's product, but the file remains a real legacy convention and is still supported by some plugin import flows that understand OpenAI-style manifests.

- Example: [OpenAI/plugins-quickstart](https://github.com/openai/plugins-quickstart)
- Manifest example: [OpenAI/plugins-quickstart/.well-known/ai-plugin.json](https://github.com/openai/plugins-quickstart/blob/main/.well-known/ai-plugin.json)
- Reference: [Microsoft Security Copilot API plugins](https://learn.microsoft.com/en-us/copilot/security/plugin-api)

### place-rules.json (Emerging)

A JSON file a place may publish at `/.well-known/place-rules.json` so that apps and agents can read that place's rules on camera glasses, recording, AI capture, robots and drones. A companion open registry links each reported entry to a public source. The file and the registry are informational: a missing activity is unspecified, not permitted, and the data is not legal advice.

This is submitted as Emerging. We do not claim production adoption by multiple independent teams.

- Spec: [openplacerules.org/spec.html](https://openplacerules.org/spec.html)
- Schema: [place-rules.schema.json](https://openplacerules.org/spec/place-rules.schema.json)
- Registry and API: [openplacerules.org/developers/](https://openplacerules.org/developers/)

---

## Protocols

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

## Engineering resources

Practical skills, tools, and guides for improving code and agent systems. These resources have their own implementation scope; they are not classified as standards. The [engineering resource guide](docs/docs/engineering_resources.md) records when to use each one and its limits, and the [engineering playbook](docs/docs/engineering_playbook.md) connects them to measurable patterns.

### Skill collections

- [Anthropic Skills](https://github.com/anthropics/skills) - Reusable skill examples, including skill creation and evaluation workflows.
- [OpenAI Plugins](https://github.com/openai/plugins) - Codex plugin examples with skills for web, mobile, design, and other development work.
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - React and Next.js performance rules, React Native guidance, and component composition patterns.
- [Web Quality Skills](https://github.com/addyosmani/web-quality-skills) - Measurement-led web performance, Core Web Vitals, accessibility, and quality audits.
- [Supabase Agent Skills](https://github.com/supabase/agent-skills) - PostgreSQL query, connection, schema, locking, and row-level security guidance.
- [Expo Skills](https://github.com/expo/skills) - Expo and React Native project structure, data access, native behavior, debugging, and upgrades.
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - Differential security review, property-based testing, static analysis, and specification-to-code checks.
- [Cloudflare Skills](https://github.com/cloudflare/skills) - Workers, Durable Objects, agents, web performance, and production profiling workflows.
- [Superpowers](https://github.com/obra/superpowers) - Planning, systematic debugging, test-driven development, verification, and code review workflows.
- [Awesome Copilot](https://github.com/github/awesome-copilot) - Community-contributed skills, agents, instructions, and configuration examples.
- [ECC](https://github.com/affaan-m/ECC) - Skills, hooks, memory workflows, and verification gates for coding agents across several harnesses.
- [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) - Skills for specifications, incremental implementation, tests, code review, web performance, and accessibility.
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - UI design guidance, searchable style references, and design-system generation for several application stacks.

### Task-focused skills and workflows

- [Ponytail](https://github.com/DietrichGebert/ponytail) - Coding and review guidance that favors existing code, platform features, and the smallest complete change while retaining validation and tests for risky logic.
- [No AI Slop](https://github.com/petergyang/no-ai-slop) - Editing and detection of formulaic prose while preserving the writer's voice; useful for documentation, UI copy, and agent-written reports.
- [Security Audit by Cloudflare](https://github.com/cloudflare/security-audit-skill) - Source-based vulnerability review with full-codebase, incremental, and diff workflows, structured findings, and independent verification.
- [Impeccable](https://github.com/pbakaus/impeccable) - Interface design skills and commands for critique, accessibility, responsive behavior, performance, and visual refinement.
- [agent-browser](https://github.com/vercel-labs/agent-browser) - Browser automation CLI with version-matched skills, accessibility snapshots, and element references for inspecting and verifying web flows.
- [Planning with Files](https://github.com/OthmanAdi/planning-with-files) - Task planning and session recovery through persistent plan, findings, and progress files, with host-specific hooks and integrations.
- [GSD Core](https://github.com/open-gsd/gsd-core) - A development workflow framework for discussion, planning, execution, verification, and shipping, using persistent artifacts and fresh-context workers.
- [Matt Pocock's Skills](https://github.com/mattpocock/skills) - Composable engineering workflows for requirements, diagnosis, TDD, domain modeling, module design, and code review.
- [Karpathy-Inspired Coding Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) - Focused guidance on explicit assumptions, simple implementations, scoped edits, and verifiable goals.
- [Humanizer](https://github.com/blader/humanizer) - Writing revision based on recurring AI-writing patterns, with instructions for preserving meaning and voice.
- [Spec Kit](https://github.com/github/spec-kit) - Structured specification, planning, implementation, and verification processes with reusable templates and extensions.
- [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) - Role-based skills and workflows for product decisions, architecture, implementation, and verification.

### Code performance and inspection

- [Chrome DevTools for agents](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Browser traces, network and console inspection, and heap-snapshot analysis for coding agents.
- [Context7](https://github.com/upstash/context7) - Library documentation retrieval with library identifiers and version selection.
- [Playwright CLI and MCP](https://github.com/microsoft/playwright-mcp) - Browser interaction and inspection, with a documented choice between CLI-with-skills and MCP.
- [Graphify](https://github.com/Graphify-Labs/graphify) - Queryable repository graphs with dependency paths and labels for extracted versus inferred relationships.
- [Repomix](https://github.com/yamadashy/repomix) - Repository packing with include/exclude controls, token counts, and optional structural compression.
- [Browser Use](https://github.com/browser-use/browser-use) - A browser-automation agent loop with local library, CLI, and separate hosted deployment paths.

### Skill security and validation

- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - Static and optional model-based inspection of skill packages for injection, unsafe code, and supply-chain risks.
- [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) - Pattern, AST, and dataflow checks with optional semantic analysis for agent-skill risk.

### Agent memory

- [LangGraph memory overview](https://docs.langchain.com/oss/python/concepts/memory) - Thread-scoped state and long-term semantic, episodic, and procedural memory.
- [Letta Agent SDK memory](https://docs.letta.com/agent-sdk/memory) - Versioned memory, on-demand file retrieval, shared repositories, and background consolidation.
- [Mem0](https://github.com/mem0ai/mem0) - Persistent user, session, and agent memory with extraction and retrieval APIs.
- [Graphiti](https://github.com/getzep/graphiti) - Entities, relationships, source episodes, and facts with temporal validity.
- [Hindsight](https://github.com/hindsightai/hindsight) - Retain, recall, reflect, and background consolidation over scoped memory banks.
- [LangMem](https://github.com/langchain-ai/langmem) - Memory tools and background extraction or consolidation, including LangGraph store integration.
- [Claude-Mem](https://github.com/thedotmack/claude-mem) - Observe coding sessions, summarize activity, and retrieve selected context for later sessions.
- [Beads](https://github.com/gastownhall/beads) - Dolt-backed issue graphs and agent integrations for persistent tasks, blockers, and claimable work.

### Context and inference performance

- [Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) - Just-in-time retrieval, concise context, compaction, and structured persistent notes.
- [Manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context) - Tool search, programmatic calls, prompt caching, and removal of stale tool results.
- [Code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) - Compose tool calls and process intermediate results in code before returning concise outputs.
- [OpenAI latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) - Measure time to first token and end-to-end latency, then reduce work on the critical path.
- [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) - Reuse eligible unchanged prompt prefixes and inspect cache-hit usage.
- [vLLM prefix caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/) - Reuse computed KV states for shared prefixes during model serving.
- [SGLang](https://github.com/sgl-project/sglang) - LLM and multimodal model serving with workload- and hardware-specific optimization paths.

### Architecture and evaluations

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) - Prompt chaining, routing, parallelization, orchestrator-worker, and evaluator-optimizer patterns.
- [OpenAI harness engineering](https://openai.com/index/harness-engineering/) - Repository knowledge, executable architecture constraints, tools, and feedback loops for coding agents.
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) - Transcripts, notes, memory representations, injected context, and background dreaming.
- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Tasks, repeated trials, trajectories, graders, and final environment outcomes.
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) - Versioned evaluations for prompts, models, and retrieval-augmented applications.
- [DeepEval](https://github.com/confident-ai/deepeval) - Python-oriented evaluation of LLM outputs, agent steps, and complete trajectories.
- [Harbor](https://docs.harborframework.com/) - Run agent tasks in defined environments with verifiers, datasets, and recorded results.
- [Langfuse](https://github.com/langfuse/langfuse) - OpenTelemetry-based tracing, evaluation, and versioned prompt or skill management for agent applications.
- [DSPy](https://github.com/stanfordnlp/dspy) - Composable model programs and metric-driven optimization of prompts or model behavior.

---

## Examples

Minimal examples of file conventions and protocol payloads live in [examples/](examples/README.md). Each folder uses a stable slug and contains the file path a project would normally place in its own repository or service. To refresh the generated docs, run `npm run generate` from `docs/`.

---

## Contributing

This list follows the [Awesome manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md).

To add a convention:

1. It must be **adopted by more than one team or tool** in production
2. It must have a **public spec, docs, or canonical reference**
3. It must describe a **file-based convention or open protocol**

Open a PR with the convention name, a brief description in plain language, and links to the spec and at least one real-world reference.

For skills, tools, libraries, and technical guides in the companion catalog, follow the [engineering resource criteria](CONTRIBUTING.md#engineering-resources). These references need an original source, a concrete use, and stated limits rather than classification as a standard.
