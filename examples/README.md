# Examples

> Minimal, copyable examples of file formats and protocol messages in the root README.

Protocol payloads are illustrative, not complete deployments or conformance tests. The `example.com` endpoints and `example-model` identifier must be replaced. The UCP profile pins the 2026-08-25 shape; the plugin files target Agent Plugins 1.0.0.

Each folder uses a stable slug instead of repeating filenames in the directory name. Inside each folder, the files keep the path or filename a project would normally use.

## Project-level context files

- [AGENTS.md](agents-md/AGENTS.md)
- [CLAUDE.md](claude-md/CLAUDE.md)
- [GEMINI.md](gemini-md/GEMINI.md)
- [MEMORY.md](memory-md/MEMORY.md)
- [Tool-specific rules](tool-specific-rules/)
  - [.cursor/rules/project.mdc](tool-specific-rules/.cursor/rules/project.mdc)
  - [.clinerules](tool-specific-rules/.clinerules)
  - [.github/copilot-instructions.md](tool-specific-rules/.github/copilot-instructions.md)
- [.aiignore](aiignore/.aiignore)
- [Memory Bank](memory-bank/)
  - [cline_docs/activeContext.md](memory-bank/cline_docs/activeContext.md)
  - [.roo/activeContext.md](memory-bank/.roo/activeContext.md)

## Workflow and state artifacts

- [PLAN.md](plan-md/PLAN.md)

## Prompt asset files

- [.prompty](prompty/summarize_release_notes.prompty)
- [.prompt](prompt-files/refactor.prompt)
- [system_prompt.txt](prompt-files/system_prompt.txt)

## Agent skill files

- [SKILL.md](skill-md/SKILL.md)
- [Agent Plugins manifest](agent-plugins/plugin.json)
- [Agent Plugins MCP configuration](agent-plugins/mcp.json)

## Design and UI conventions

- [DESIGN.md](design-md/DESIGN.md)

## Evaluation conventions

- [EVAL.yaml](eval-yaml/EVAL.yaml)

## Web and LLM discoverability

- [llms.txt](llms-txt/llms.txt)
- [llms-full.txt](llms-txt/llms-full.txt)
- [pricing.md](pricing-md/pricing.md)
- [auth.md](auth-md/auth.md)
- [ai-plugin.json](ai-plugin/.well-known/ai-plugin.json)
- [OpenAPI schema for ai-plugin.json](ai-plugin/openapi.yaml)

## Protocols

- [Model Context Protocol config](model-context-protocol/claude_desktop_config.json)
- [Agent Card](agent-cards/.well-known/agent-card.json)
- [Open Responses request](open-responses/request.json)
- [AG-UI event stream](ag-ui/events.jsonl)
- [UCP discovery profile](universal-commerce/.well-known/ucp)
