---
title: "Choosing a TMS without letting the weights decide"
client: "Own product, public build"
role: "Method design and build"
timeframe: "2026"
date: 2026-09-16
tools: [React, Vite]
tags: [vendor-selection, TMS, regulated]
outcome: "A TMS shortlist now comes with its own stress test: hard requirements disqualify outright, and 500 re-rankings show whether the winner survives disagreement about the weights."
---

## Context

A translation management system is a multi-year commitment, and switching later means migrating translation memories, termbases, workflows and integrations. The usual selection document is a feature grid with a total at the bottom.

Who is buying changes the answer. A medical device manufacturer and a game studio need different things from the same platform, so the same grid cannot serve both.

## Problem

Two things go wrong with a feature grid.

A high average can hide a failure on a requirement the buyer cannot live without. And the total is only as honest as the weighting behind it, which is usually invisible and tends to produce the answer someone already wanted.

## What I built

The [TMS Evaluation Scorecard](https://tms-scorecard.vercel.app/): 67 criteria in 10 categories, scored 0 to 5 per platform. The code is [on GitHub](https://github.com/zirafinjezik/tms-scorecard).

- **Must-have gating.** Criteria marked as non-negotiable disqualify a platform that scores below the threshold on any of them, however high its average. A disqualified platform never ranks above an eligible one.
- **Buyer profiles.** Seven weighting presets. Four are weighted from first-hand experience across medical device, automotive, gaming and enterprise IT. The regulated profile ranks administration, security and compliance first, then quality, then TM and terminology.
- **Evidence per score.** A 5 read in a brochure is recorded differently from a 5 verified in a trial.
- **Sensitivity analysis.** Every category weight is perturbed by up to 30% and the platforms are re-ranked 500 times. The random generator is seeded, so two people running the same evaluation get the same figure.
- **Decision memo.** The evaluation leaves the tool as one A4 page: the recommendation, the full ranking with every disqualification, the weighting behind it, and the caveats. The tool writes the caveats from the data, for example how many criteria are still unassessed and how many scores rest on vendor claims alone.

Unassessed criteria are left out of the average instead of counting as zero, and coverage is reported next to the total. The scoring engine is a set of pure functions, tested separately from the interface.

## Outcome

The tool ships with three invented platforms, so it demonstrates the method and ranks no real vendor.

On that sample data, the enterprise consolidation profile produces a winner that holds in 84% of the re-rankings, and the panel names the single category that would flip the result. That is what a steering committee needs from a recommendation: how sure it is, and what would change it.

With the regulated profile and one must-have set, the sample shows the case a feature grid hides: the platform with the highest total fails the must-have, and the memo recommends the second one.
