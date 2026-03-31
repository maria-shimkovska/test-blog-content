---
title: "Building Parallel Workflows with FORK_JOIN"
description: "Learn how to use Conductor's FORK_JOIN and FORK_JOIN_DYNAMIC task types to run tasks in parallel and dramatically speed up your workflows."
lastUpdated: "2023-11-20"
publication: "2023-11-15"
---

# Building Parallel Workflows with FORK_JOIN

One of the most powerful features of Conductor is the ability to run tasks in parallel. Instead of processing items one by one, you can fan out across all of them simultaneously and join the results when everything is done.

## Static Parallelism: FORK_JOIN

Use `FORK_JOIN` when you know the parallel branches at definition time:

```json
{
  "name": "fork_research",
  "type": "FORK_JOIN",
  "forkTasks": [
    [ { "name": "task_a", "type": "HTTP", ... } ],
    [ { "name": "task_b", "type": "HTTP", ... } ],
    [ { "name": "task_c", "type": "HTTP", ... } ]
  ]
}
```

All three branches run simultaneously. Conductor waits at the JOIN gate until every branch completes.

## Dynamic Parallelism: FORK_JOIN_DYNAMIC

Use `FORK_JOIN_DYNAMIC` when the number of parallel tasks is determined at runtime — for example, one task per file in a list, or one task per item in an API response.

An INLINE task computes the task list and inputs, then passes them to the fork.

## Performance Impact

With 50 items:
- Sequential: ~50 × task_duration
- Parallel (FORK_JOIN_DYNAMIC): ~1 × task_duration

The difference becomes significant fast.
