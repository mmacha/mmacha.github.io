---
layout: post
title: Not every foundation model needs language
date: 2026-12-08
homepage_summary: A language model knows that two coffee shops are similar. A behavioral model might learn that the people who visit them behave very differently.
description: Meta's GEM and LLaTTE borrow the architecture and scaling of language models without language. Behavioral sequences hold structure that words can't describe.
related:
  - /notes/2026/10/26/your-synthetic-customer-should-have-a-past/
  - /notes/2026/10/05/an-audience-is-not-a-model/
  - /notes/2026/11/23/price-the-prediction-before-you-pick-the-model/
citations:
  - name: "Generative Ads Model (GEM): Scaling Frontier Ads AI"
    url: "https://engineering.fb.com/2026/10/13/ml-applications/generative-ads-model-gem-scaling-frontier-ads-ai/"
  - name: "LLaTTE (arXiv:2601.20083)"
    url: "https://arxiv.org/abs/2601.20083"
---

A language model knows that two coffee shops are similar. A behavioral model might learn that the people who visit them behave very differently.

I was reminded of this distinction while reading Meta's recent work on [GEM](https://engineering.fb.com/2026/10/13/ml-applications/generative-ads-model-gem-scaling-frontier-ads-ai/) and [LLaTTE](https://arxiv.org/abs/2601.20083). Both borrow the architecture and scaling principles of language models without needing language as their foundation.

What interests me is how much structure exists in behavioral sequences that language alone can't describe: where people go, in what order, how often, and what they do in between.

Could a model learn that a physical visit, a digital interaction and a purchase are different expressions of the same underlying intent? Could it then make useful predictions when one of those signals disappears?

Perhaps the most interesting thing language models have taught us is how to model things other than language.
