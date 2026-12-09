---
layout: post
title: Knowing more is not predicting better
date: 2026-12-05
homepage_summary: The dimensionality of a customer profile tells us remarkably little about its predictive power.
description: An extra observation is worth what it removes from the uncertainty of a future outcome. A well-timed behavioral signal can beat a hundred correlated static attributes.
related:
  - /notes/2026/12/08/not-every-foundation-model-needs-language/
  - /notes/2026/10/26/your-synthetic-customer-should-have-a-past/
---

A publisher might have hundreds of attributes describing a reader. Where they live, what they read, what they buy.

But the dimensionality of a customer profile tells us remarkably little about its predictive power.

From an information-theoretic perspective, the predictive value of an additional observation lies in how much it reduces the conditional entropy of a future outcome, given everything we already know.

A hundred highly correlated attributes might tell us less than a single well-timed observation.

I suspect that the temporal structure of behavior often contains more incremental information than another hundred static attributes.

This changes how I think about data enrichment. We should not be optimizing for how much we know about someone, but for how much uncertainty we can remove about what they might do next.

The economics of data should follow the economics of uncertainty reduction.
