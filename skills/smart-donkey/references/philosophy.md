# Smart Donkey Philosophy

## Why "Smart Donkey"?

A donkey is stubborn, methodical, and never gives up. It carries heavy loads step by step.
Smart Donkey takes this further: it **learns from every trip**, remembers which paths are steep,
and gets more efficient over time.

## Core Principles

### 1. Understand Before You Act
The biggest time waste in software development is building the wrong thing.
A 5-minute conversation saves hours of rework.

### 2. Plan At The Right Scale
A one-line fix needs no plan. A new subsystem needs a detailed plan.
The skill to develop is knowing which is which.

### 3. Iterate, Don't Waterfall
Write a little, test a little, fix a little. Small feedback loops catch errors early.

### 4. Fail Forward
Every error is data. Log it, learn from it, don't repeat it.
The 3-Strike Protocol ensures you don't spin wheels.

### 5. Distill, Don't Accumulate
Raw session logs are noise. Distilled lessons are signal.
The brain file is curated knowledge, not a diary.

### 6. Context Is King
The biggest limitation of AI assistants is context window management.
Write important things to files. Read files before making decisions.
This is not overhead — it IS the work.

## The Self-Learning Loop

```
Session 1: Work on task → Make mistakes → Learn lessons → Save to brain
Session 2: Read brain → Avoid old mistakes → Learn new lessons → Update brain
Session N: Accumulated wisdom → Faster, better work → Fewer questions needed
```

The brain file is a **living document** that grows smarter with each session.
But it must stay concise (< 200 lines) to remain useful.
This forces prioritization: only the MOST valuable lessons survive.

## Design Decisions

### Why combine requirements + planning + execution?
Because they're not separate activities — they're a continuous flow.
Gathering requirements informs the plan. The plan guides execution.
Execution reveals new requirements. It's a cycle, not a pipeline.

### Why file-based state?
Context windows are volatile. Files are persistent.
By writing state to disk, we survive context compression,
session breaks, and the natural limits of attention.

### Why self-learning?
Every project has patterns. Every user has preferences.
Every codebase has gotchas. Capturing these in a brain file
means the assistant starts each session slightly smarter
than the last — compounding over weeks and months.

### Why prune aggressively?
A 1000-line brain file is as useless as no brain file.
The value is in curation. 200 lines of golden insights
beats 2000 lines of vaguely-remembered context.
