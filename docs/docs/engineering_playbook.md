---
title: "Engineering Playbook"
sidebar_position: 10
---

# Engineering Playbook

**Sources checked:** 2026-12-11

This page translates the [resource catalog](./engineering_resources.md) into choices for code quality, performance, memory, and agent behavior. The patterns are an engineering synthesis of the linked sources, rather than additional interoperability standards.

## Separate the four memory problems

| Memory surface | What it stores | Typical failure | Useful evidence |
| --- | --- | --- | --- |
| Application memory | Runtime objects, buffers, caches, retained references | Leaks, allocation pressure, long garbage-collection pauses | Heap snapshots, retained objects after repeated interactions, process memory |
| Model-serving memory | Model weights and attention KV states | Out-of-memory errors, cache eviction, low serving capacity | Device memory, cache utilization, request concurrency, prefill and decoding timings |
| Context window | Instructions, retrieved content, messages, tool schemas and results | Irrelevant context, lost details, expensive or slow turns | Token usage by source, retrieval relevance, repeated task results |
| Persistent agent memory | Durable facts, preferences, episodes, lessons, and task state | Stale facts, mistaken identity, missing provenance, ineffective recall | Recall cases across sessions, source links, timestamps, corrections, namespace isolation |

Browser [heap tools](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md), [vLLM prefix caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/), [tool context management](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context), and the [LangGraph memory overview](https://docs.langchain.com/oss/python/concepts/memory) address different rows. A prompt cache hit reuses computation; it does not establish durable knowledge about a user or project.

## Code quality and architecture patterns

| Pattern | Apply it when | Concrete practice | Evidence to keep |
| --- | --- | --- | --- |
| Measure before optimizing | A page, request, query, or mobile flow is slow | Capture a reproducible baseline and identify the dominant work before changing it | Traces, query plans, representative device or traffic conditions |
| Architecture as executable rules | Agent-generated changes cross module boundaries | Encode dependency constraints and invariants in linters or structural checks | Violations before and after the change |
| Reproduce, isolate, verify | A bug or regression has an uncertain cause | Establish the failing behavior, investigate the cause, then rerun the same scenario after a scoped change | Failure reproduction and relevant passing checks |
| Review the changed behavior | A patch affects security, contracts, or shared behavior | Inspect the diff and surrounding call sites, with targeted regression or property-based tests | Reproducible findings, invariants, and regression results |
| Version-aware API retrieval | Generated code may use an obsolete API | Fetch docs for the actual dependency version and verify the integration | Documentation version and executed checks |
| Smallest complete change | A patch adds abstractions, dependencies, or configuration beyond the task | Reuse the codebase's existing path, then platform features or installed dependencies; preserve validation and checks for risky behavior | Required behavior, callers, regression checks, readable diff |
| Evidence-backed vulnerability review | A change affects trust boundaries or sensitive operations | Identify the affected principal and resource, trace the source path, record validation status, and review the smallest effective fix | Source locations, reproduction or unresolved questions, coverage, verification verdict |

References: [Web Quality Skills](https://github.com/addyosmani/web-quality-skills), [Supabase Agent Skills](https://github.com/supabase/agent-skills), [OpenAI harness engineering](https://openai.com/index/harness-engineering/), [Superpowers](https://github.com/obra/superpowers), [Trail of Bits Skills](https://github.com/trailofbits/skills), and [Context7](https://github.com/upstash/context7).

[Ponytail](https://github.com/DietrichGebert/ponytail) is a concrete implementation of the smallest-change discipline. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) separates source-based leads, independently reviewed findings, and sandboxed reproduction. Choose the review scope before comparing results or cost.

For documentation and interface work, [No AI Slop](https://github.com/petergyang/no-ai-slop) addresses prose, while [Impeccable](https://github.com/pbakaus/impeccable) addresses UI design and technical quality. Evaluate factual accuracy, usability, and behavior separately from style.

## Agent performance patterns

| Pattern | Mechanism | Tradeoff to test |
| --- | --- | --- |
| Progressive disclosure | Expose a concise skill or tool index, then retrieve the needed instructions or schema | Discovery adds work; verify that the agent actually finds and uses the right capability |
| Just-in-time context | Retrieve authoritative code or docs when the task needs them | Retrieval quality and latency can dominate; stale snippets still cause errors |
| Programmatic tool composition | Filter, join, or summarize tool results in code before returning them to the model | Runtime setup, permissions, partial failures, and output validation remain necessary |
| Stable prompt prefixes | Keep reusable instructions and definitions stable for eligible cache reuse | Exact-prefix requirements and cache invalidation affect hits |
| Independent parallel operations | Overlap work that has no ordering or shared-state dependency | More concurrency can increase rate limits, costs, or conflicts |
| Explicit completion criteria | Define the expected artifact or state, applicable checks, and a termination condition | An agent can optimize a weak check while missing the actual user outcome |

Use [tool context management](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context), [code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp), [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), and [latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) to choose the mechanism that addresses the measured constraint.

For self-hosted inference, evaluate [vLLM](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/) and [SGLang](https://github.com/sgl-project/sglang) on the model, hardware, prompt distribution, and concurrency that will actually run. Keep application-level memory experiments separate from serving-engine experiments.

## Persistent memory patterns

| Pattern | Implementation choice | Failure case to include |
| --- | --- | --- |
| Separate thread state from cross-session knowledge | Checkpoint task state; store durable knowledge under a deliberate namespace | Resume a task in the right thread without importing another user's state |
| Preserve provenance and time | Retain the source episode, observed time, and validity of a remembered fact | A preference or project decision changes; the current answer must use the new evidence |
| Keep injected memory small | Load a concise index or essential state and retrieve details on demand | A long memory store must not crowd out the current task |
| Consolidate in the background | Extract or reconcile notes between interactions instead of on every response | A new correction arrives before consolidation finishes |
| Support correction and removal | Define which source wins, who may edit it, and how derived memories are updated | A wrong fact is corrected or removed without being reintroduced from an old summary |

References: [LangGraph memory](https://docs.langchain.com/oss/python/concepts/memory), [Graphiti](https://github.com/getzep/graphiti), [Anthropic's components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), [current Letta memory](https://docs.letta.com/agent-sdk/memory), and [LangMem](https://github.com/langchain-ai/langmem).

Compaction summarizes a conversation so it can continue. Persistent memory preserves selected knowledge for future sessions. A design may need either or both; evaluate them independently.

Recoverable task state is another practical choice. [Planning with Files](https://github.com/OthmanAdi/planning-with-files) keeps the plan, findings, and progress on disk; [GSD Core](https://github.com/open-gsd/gsd-core) organizes work into phases with persistent artifacts and fresh-context workers. Test recovery after a reset and measure the cost of updating, loading, and coordinating that state.

## Choose an agent pattern from the task

| Task structure | Candidate pattern | What to verify |
| --- | --- | --- |
| Known ordered stages | Prompt chaining or an ordinary workflow | Every stage has a valid output contract and failure path |
| Distinct task classes | Routing | Misroutes, uncertain inputs, and fallback behavior |
| Independent subtasks | Parallel workers | Result quality, merge conflicts, and total cost |
| Work must be decomposed dynamically | Orchestrator-worker | Scope control, coordination overhead, and completion criteria |
| A result can be graded and improved | Evaluator-optimizer | Grader agreement with the real objective and bounded iteration |
| The environment determines the next action | Tool-using agent | Tool correctness, action effects, recovery, and termination |

These patterns come from [Building effective agents](https://www.anthropic.com/research/building-effective-agents). Start with the smallest candidate that passes the actual task cases; adding agents changes the coordination problem and should be evaluated as a system change.

## Verify a skill or architecture change

Use the same representative cases before and after the change, keep model and tool settings comparable, and repeat trials where outputs vary. Include tasks where the skill should trigger, tasks where it should stay inactive, an ordinary success case, and a known failure case.

| Dimension | Measure |
| --- | --- |
| Task quality | Accepted outcomes, failed checks, critical regressions, review findings |
| Application performance | Relevant browser or device metrics, CPU, query time, allocation or retained-object changes |
| Agent latency | Time to first useful output and complete-task latency, with enough samples to compare distributions |
| Context and cost | Input, cached input, output tokens, tool calls, and cost per accepted task |
| Memory | Relevant recall, outdated facts, contradictions, correction behavior, cross-namespace errors |
| Maintainability | Change size, duplicated logic, architecture-rule violations, review and rework |
| Serving | Throughput under a fixed load, prefill and decoding timings, device memory, cache hit rate |

[Anthropic skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) provides a concrete skill-evaluation workflow. [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) explains trials, trajectories, graders, and final-state checks; [Promptfoo](https://www.promptfoo.dev/docs/intro/), [DeepEval](https://github.com/confident-ai/deepeval), and [Harbor](https://docs.harborframework.com/) are implementation options.

Record the version or commit of the skill, the test cases, environment, model configuration, and budget with the result. Keep a change when the measured result supports its intended purpose.
