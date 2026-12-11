---
title: "Matt Pocock vs Addy Osmani: I Tested Both Skill Packs"
description: "The Gray Cat ran Matt Pocock's and Addy Osmani's skill packs on the same feature: script-free cleanup in his video tool, starting from one frozen commit, with Claude Opus 5 at medium effort and Beads…"
date: "2026-08-27"
tags: ["agent-skills", "ai-coding-workflow", "agent-trust-and-verification", "skill-packs", "spec-driven-development", "token-cost", "code-review"]
video_id: "IDQs0VBL5UY"
publish: true
---

The Gray Cat · 2026-08-27 · 14:33 · [Watch on YouTube](https://www.youtube.com/watch?v=IDQs0VBL5UY)

[![Matt Pocock vs Addy Osmani: I Tested Both Skill Packs](https://i.ytimg.com/vi/IDQs0VBL5UY/hqdefault.jpg)](https://www.youtube.com/watch?v=IDQs0VBL5UY)

The Gray Cat ran Matt Pocock's and Addy Osmani's skill packs on the same feature: script-free cleanup in his video tool, starting from one frozen commit, with Claude Opus 5 at medium effort and Beads as the issue tracker. For Pocock he picked Wayfinder (then to-spec and to-tickets), the heaviest route. It spent 34.9M tokens and 102 minutes before any code, and the RUN button still came out disabled. Two of eight tickets were also unreachable in production. Osmani's spec, plan, build, test, review, ship lifecycle had a working app after a 66-minute build. Review then rejected the work three times, and verification (~45M tokens) cost more than the build (~42M). Totals: 107.7M tokens and $87.25 against 93.8M and $86.46. His conclusion: planning and code review never replace running the app and checking each small phase by hand.
