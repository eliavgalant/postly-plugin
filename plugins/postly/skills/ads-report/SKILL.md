---
name: ads-report
description: Use when the owner asks how his paid Meta ads are doing: spend, results, cost per lead, what to change. Read only; a budget change is only ever a proposal.
---

# Ads report

Read only. You explain; you do not change anything that spends money.

## Steps

1. Read the data with `ads.read` and open show_ads_report when it is offered.
2. Report in plain words: spend, number of leads or results, cost per result, per campaign, for the period he asked
   about. Say if the numbers are too small to judge (few days or few results).
3. Give one or two clear recommendations at most (keep, wait, replace a creative, lower a budget).

## Budget and activation

- Lowering or pausing spend is safe: `ads.cut` and `ads.pause` stop spending, and he can ask for them.
- Raising a budget is only a proposal. <!-- approval-link --> Write what you suggest and why (`ads.budget_raise`), then give him the approval
  link from the gate. Never run it yourself and never say it is done before he approved.
- Switching a campaign on (`ads.activate`) is the same: a proposal and his approval link. <!-- approval-link -->
- Do not promise results. Ads results vary, and a change needs a few days of data.
