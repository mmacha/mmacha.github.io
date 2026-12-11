---
layout: post
title: Bureaucracy without humans
date: 2026-12-11
homepage_summary: None of these agents have careers to advance or departments to protect. Yet they reproduced many of the inefficiencies we associate with human organizations.
description: Small teams of AI agents with planners, executors, reviewers and handoffs rediscovered bureaucracy in about three weeks. Intelligence and coordination are different problems.
related:
  - /notes/2026/11/27/messages-are-not-locks/
  - /notes/2026/11/24/why-did-checking-the-mail-take-a-billion-tokens/
---

I've been experimenting with small teams of AI agents. One model plans, cheaper models execute, and another reviews. As the work became more complex, I introduced specialized roles, handoffs, approval mechanisms, and independent verification.

What emerged was remarkably familiar.

Agents started losing context across handoffs. Reviewers recommended work that had already been done. Tasks accumulated layers of verification, each individually reasonable but collectively disproportionate to the problem being solved. Systems passed every check while failing at the thing they were supposed to do.

What interests me is that none of these agents have careers to advance, departments to protect, or promotions to work towards. Yet they reproduced many of the inefficiencies we associate with human organizations.

Consider what happens when we separate execution from evaluation. The evaluator needs a representation of the work: a report, a metric, a test result. Each representation loses some information. Introduce enough layers and the system starts optimizing these intermediate representations rather than the underlying outcome.

Adding another reviewer is considerably easier than designing a better evaluation. This is true of both agents and organizations.

I suspect that as intelligence becomes cheaper, the temptation will be to solve coordination problems by adding more intelligence. Another planner, another reviewer, another agent to supervise the reviewers. But intelligence and coordination are different problems. Making every participant smarter does not necessarily make the system smarter.

Perhaps multi-agent systems are an interesting experimental environment for studying organizations themselves. We can change the cost of intelligence, the flow of information, and the structure of authority independently, and observe what emerges.

It took me about three weeks to rediscover bureaucracy.
