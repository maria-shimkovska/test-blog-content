---
title: "Getting Started with Conductor"
description: "A beginner's guide to building your first workflow with Conductor, the open-source orchestration engine."
lastUpdated: "2024-06-10"
publication: "2024-06-01"
---

# Getting Started with Conductor

Conductor is an open-source workflow orchestration engine that lets you define, run, and monitor workflows made up of tasks — API calls, custom code, conditionals, parallel branches, and more.

## Why Conductor?

Most pipelines start as a cron job or a script. They work fine until they don't — a timeout here, a silent failure there, no audit trail, no retry logic. Conductor gives you all of that out of the box.

## Your First Workflow

A Conductor workflow is defined as JSON. Here's a minimal example that fetches a URL:

```json
{
  "name": "url-fetcher",
  "tasks": [
    {
      "name": "fetch_url",
      "type": "HTTP",
      "inputParameters": {
        "http_request": {
          "uri": "${workflow.input.url}",
          "method": "GET"
        }
      }
    }
  ]
}
```

## Next Steps

- Install the Conductor CLI: `npm install -g @conductor-oss/conductor-cli`
- Start a local server: `conductor server start`
- Register your workflow and run it from Claude Code
