# Contributing

Thank you for considering a contribution. This curated registry uses a deliberate inclusion bar.

## Criteria for inclusion

An accepted standards entry belongs in the main registry if it meets all three conditions:

1. **Adopted by more than one team or tool in production.** A spec draft or personal project does not qualify. There must be observable, independent adoption.
2. **Has a public spec, docs, or canonical reference.** A GitHub repo, published doc site, or archived proposal counts. A blog post alone does not.
3. **Is a file-based convention or open protocol.** The entry must describe a file format, filename convention, or communication protocol.

Emerging entries may live in the documentation when they have a public source and a concrete question for maintainers to review. They do not need to meet the adoption bar for the main README.

## Classifying an entry

Choose the kind that describes the entry itself:

- `Standard` for a published specification with defined structure or behavior.
- `Protocol` for communication or interoperability rules.
- `Convention` for an adopted practice without a formal standards process.
- `Emerging` for a public proposal or pattern that still needs adoption evidence.

Kind and maturity are separate. The documentation uses `accepted`, `candidate`, `watchlist`, `legacy`, and `deprecated` to record maturity.

## How to open a PR

1. Fork the repository.
2. Edit `README.md` under the appropriate section. Run `npm run generate` from `docs/` and include generated updates when the mirrored documentation changes.
3. Write the description in plain prose: one or two sentences that say what the convention does and why it exists. No bullet points within the description. No marketing language.
4. Link to the primary source first (spec, official docs, canonical repo). Secondary references (guides, community repos) may follow.
5. Open a PR. Fill in the pull request template.

If you are unsure which section fits, explain your reasoning in the PR description. New sections may be created if warranted, but they require at least two entries.

## What does not qualify as a standards entry

- Frameworks and libraries (LangChain, LlamaIndex, AutoGen, etc.)
- Hosted products and commercial services
- Tooling that is not itself a file-based convention or protocol
- Anything that requires a single vendor's platform to function and has no independent spec

## Engineering resources

The companion engineering catalog accepts skill collections, inspection tools, memory implementations, inference systems, and technical guides with a concrete use for improving code or agent behavior. These references are not standards entries and do not receive the registry's maturity labels.

For each resource, link the original maintainer or author, describe what it does, identify when it helps, and state material client, version, deployment, or measurement limits. Label community collections accurately. Keep the short README entry and `docs/docs/engineering_resources.md` consistent; use `docs/docs/engineering_playbook.md` for patterns and evaluation methods.

Do not present installation counts, a hosted-service benchmark, or a vendor case study as evidence of improvement in every project. Keep deprecated catalogs linked to their current replacement when one is documented.

## Writing style

Descriptions in this list are factual and direct.

- Describe what the convention does with facts and examples.
- Avoid adjectives that carry no information: "powerful," "seamless," "elegant," "robust," "game-changing."
- Avoid phrases that substitute for evidence: "rapidly adopted," "industry standard," "everyone uses."
- Use present tense.
- Prefer specifics over generalities. Replace "tells agents what to do" with details such as build commands, coding conventions, and files the agent must not modify.

A description that reads like marketing copy will be asked to rewrite before merge.

## Updating existing entries

If a spec URL changes, a project is abandoned, or new official docs exist, open a PR with the correction. Corrections are welcome and do not require the same adoption bar as new entries.

## What happens after you open a PR

Maintainers review for criteria, accuracy, and writing quality. Feedback is given as PR comments. There is no SLA. If your PR sits for more than two weeks without response, feel free to leave a comment to request review.
