---
title: "String QA as a merge gate"
client: "Own product, public build"
role: "Design and build"
timeframe: "July 2026"
date: 2026-07-07
tools: [GitHub Actions, Node.js, Python]
tags: [automation, pipeline, QA]
outcome: "Translations that drop placeholders or overflow character limits now fail the build before merge. The gate caught a real overflow on its first run."
---

## Context

I maintain four open localization tools: a string QA checker, an MQM error scorer, a TMX locale converter, and an LQA training game. Each solves one problem, and each has the same limitation: someone has to remember to run it.

Game strings don't hold still. Live-ops titles ship text weekly, and a string table that passed QA in March gets edited in April by someone who never saw the QA report.

## Problem

String QA is usually a one-time event before delivery. After that, every edit is a chance to drop a `{0}`, blow past a character limit, or orphan a key, and nothing catches it until a player does.

The checks themselves were already automated in my QA checker. The running of the checks wasn't.

## What I built

[loc-qa-pipeline](https://github.com/zirafinjezik/loc-qa-pipeline): a repo where string tables are treated like code. The English source table carries a per-key character limit. Target locales (German and Croatian in the demo) are plain key-to-string JSON files.

A GitHub Actions workflow runs on every push and pull request:

- The QA gate checks each target against the source, string by string: placeholder and tag parity, character limits counted in code points, key coverage in both directions, punctuation, whitespace, and number consistency. The rules are the same module my [LQA Checker](https://lqa.zirafinjezik.hr) uses in the browser.
- Errors fail the build and block the merge. Warnings pass but land in the report, because a punctuation mismatch is a review item, not a release blocker.
- A pseudo-localization pass generates an accented, expanded variant of every source string with placeholders untouched, ready for UI overflow testing.
- The QA report ships as a build artifact in Markdown and JSON.

Adding a locale means adding one JSON file. The gate picks it up by filename.

## Outcome

The gate earned its keep on day one. My first content commit rewrote a German string to "Drücke START, um das Spiel zu beginnen.", 39 characters against a limit of 32. [The build failed](https://github.com/zirafinjezik/loc-qa-pipeline/actions/runs/28871564397) with `Length: 39/32 chars, overflow by 7` before the change could merge. I raised the limit deliberately, in a reviewed commit, and the run went green.

A limit violation is now a decision someone makes on purpose, with a log entry, instead of a surprise in a build three weeks later.
