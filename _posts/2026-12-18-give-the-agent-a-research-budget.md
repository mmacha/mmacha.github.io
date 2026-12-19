---
layout: post
title: Give the agent a research budget
date: 2026-12-18
homepage_summary: I could have given the agent the article, the benchmark and a budget up front.
description: A robotics paper, a visit prediction model, and what an agent might do with the rest of a research budget.
related:
  - /notes/2026/11/23/price-the-prediction-before-you-pick-the-model/
  - /notes/2026/12/08/not-every-foundation-model-needs-language/
citations:
  - name: "H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning"
    url: "https://arxiv.org/abs/2610.06805"
---

A [recent article](https://venturebeat.com/ai/h-jepa-teaches-world-models-to-plan-at-multiple-levels-of-abstraction) sent me to the [H-JEPA paper](https://arxiv.org/abs/2610.06805), which is about how robots plan.

It trains a stack of predictors, each looking farther ahead than the one below it. For visit data, that means predicting the next visit and also a summary of the next four.

An agent wired the idea into our existing pipeline. We also gave a flat model the same four future visits to learn from. That let us ask how much the hierarchy itself bought us.

About $40 in compute later, we had an answer on a million devices. Our existing model ranked future visits better and cost less to retrain. The new models were cheaper to refresh. At one retrain a week and one refresh a day, the existing model still came out ahead.

I picked the paper and approved the runs. I could have given the agent the article, the benchmark and a budget up front.
