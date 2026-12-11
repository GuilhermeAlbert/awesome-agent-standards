---
title: "ag-ui/events.jsonl"
---


# `ag-ui/events.jsonl`

Source: `examples/ag-ui/events.jsonl`

## When To Use This Example

Use this page as a concrete starting point when the file path and convention type match your project. Treat the content as a reference shape, not as a mandatory template.

## How To Adapt It

- Keep fields that describe real project behavior.
- Remove placeholders that do not apply to your repository.
- Prefer short, explicit instructions over broad policy language.
- Link the adapted file back to the convention it supports when possible.

## Source File

````text
{"type":"RUN_STARTED","threadId":"thread-1","runId":"run-1"}
{"type":"TEXT_MESSAGE_START","messageId":"message-1","role":"assistant"}
{"type":"TEXT_MESSAGE_CONTENT","messageId":"message-1","delta":"The setup instructions are in the README."}
{"type":"TEXT_MESSAGE_END","messageId":"message-1"}
{"type":"RUN_FINISHED","threadId":"thread-1","runId":"run-1"}
````
