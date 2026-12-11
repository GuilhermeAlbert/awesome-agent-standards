---
title: "Design and UI"
sidebar_position: 5
---

# Design and UI

> Design-system files and portable UI protocols for agent-generated interfaces.

## How To Evaluate Entries

Each entry in this family should make the following points clear:

- What the convention is.
- Where the file, URL, or protocol surface normally lives.
- When a team should use it.
- Adoption evidence from a public spec, canonical docs, or active ecosystem use.
- Which example illustrates the convention, if one exists.
- Related conventions that solve adjacent problems.

## Registry Entries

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
