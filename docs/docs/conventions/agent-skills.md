---
title: "Agent Skills"
sidebar_position: 4
---

# Agent Skills

> On-demand capability files and skill registries used by AI agents.

## How To Evaluate Entries

Each entry in this family should make the following points clear:

- What the convention is.
- Where the file, URL, or protocol surface normally lives.
- When a team should use it.
- Adoption evidence from a public spec, canonical docs, or active ecosystem use.
- Which example illustrates the convention, if one exists.
- Related conventions that solve adjacent problems.

## Registry Entries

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
