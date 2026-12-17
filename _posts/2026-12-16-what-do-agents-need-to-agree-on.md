---
layout: post
title: "What do agents need to agree on?"
date: 2026-12-16
homepage_summary: Today we give agents a shared language. What would it mean for them to share a representation of the evolving state of a problem?
description: What a team of agents working on mathematical proofs, our ML platform at ZeroToOne and behavioral foundation models have in common.
related:
  - /notes/2026/12/11/bureaucracy-without-humans/
  - /notes/2026/12/08/not-every-foundation-model-needs-language/
---

Four days after I wrote about [bureaucracy without humans](/notes/2026/12/11/bureaucracy-without-humans/), Anthropic [reported](https://www.anthropic.com/institute/scaling-agents) that one of their agent teams had generated 61,435 permission requests in a single day and recruited 11 additional agents to handle the paperwork.

Apparently, I was operating at a considerably smaller scale.

What interested me more was another team working on mathematical proofs that independently developed a shared queue of missing lemmas to coordinate its work.

We encountered something similar building our [ML platform at ZeroToOne](https://blog.platform.zerotoone.ai/blog/what-we-learned-building-our-ml-platform/). Once we explicitly represented the dependencies between features, cohorts, labels, datasets and models in a graph, several coordination problems became computational problems.

I wonder if there's a parallel here with foundation models.

For years we built independent models for related prediction problems, each rediscovering much of the same structure in the underlying data. Foundation models allow these tasks to share a learned representation.

What would the equivalent be for agents?

Today we give agents a shared language. What would it mean for them to share a representation of the evolving state of a problem, including what is known, what has been tried and what remains uncertain?

We spend a considerable amount of effort making agents better at communicating with each other.

Perhaps the larger opportunity is figuring out how much of that communication is unnecessary.
