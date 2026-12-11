---
title: "open-responses/request.json"
---


# `open-responses/request.json`

Source: `examples/open-responses/request.json`

## When To Use This Example

Use this page as a concrete starting point when the file path and convention type match your project. Treat the content as a reference shape, not as a mandatory template.

## How To Adapt It

- Keep fields that describe real project behavior.
- Remove placeholders that do not apply to your repository.
- Prefer short, explicit instructions over broad policy language.
- Link the adapted file back to the convention it supports when possible.

## Source File

````json
{
  "model": "example-model",
  "input": "Find the repository setup instructions.",
  "tools": [
    {
      "type": "function",
      "name": "search_docs",
      "description": "Search project documentation.",
      "parameters": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string"
          }
        },
        "required": [
          "query"
        ],
        "additionalProperties": false
      },
      "strict": true
    }
  ],
  "stream": true
}
````
