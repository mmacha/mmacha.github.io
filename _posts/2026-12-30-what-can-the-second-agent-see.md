---
layout: post
title: "What can the second agent see?"
date: 2026-12-30
homepage_summary: How much additional information does a second agent bring?
description: I swapped two customers’ subscription statuses and every check passed. What would a second AI agent need to see to catch the error?
related:
  - /notes/2026/12/16/what-do-agents-need-to-agree-on/
  - /notes/2026/12/05/knowing-more-is-not-predicting-better/
---

I recently generated 10,000 synthetic subscriptions and deliberately introduced errors into the data to see which ones my checks would catch.

Renaming columns, dropping fields and introducing invalid values were fairly straightforward.

Then I swapped the subscription statuses of two customers.

Every check passed.

The distributions were identical, the row counts matched and the handful of accounts I was explicitly monitoring were doing just fine.

Now suppose I had an agent making renewal recommendations and another independently verifying them. Different models, different prompts, perhaps even different labs.

I could tell the second agent exactly which two accounts to look at.

How would it know I’d swapped them?

I was reminded of a fairly elementary observation from ensemble learning. The benefit of adding another predictor depends in part on how correlated its errors are with those of the existing predictors.

I wonder if we’re paying enough attention to where these correlations originate in multi-agent systems.

For this particular problem, I’d be considerably better off giving the same model access to an independently maintained billing ledger.

We spend a lot of time thinking about how much additional intelligence a second agent brings to a problem.

How much additional information does it bring?
