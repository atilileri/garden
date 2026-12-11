---
title: "Engineer Your Coding Agents Like Any Other System — Zach Lloyd, Warp"
description: "Zach Lloyd (Warp CEO, former Google Docs engineering lead) argues that running coding agents locally and prompting each one by hand caps throughput, makes cost hard to control and leaves security and…"
date: "2026-11-20"
tags: ["agent-trust-and-verification", "ai-coding-workflow", "model-and-harness-choice", "software-factory", "evals", "cloud-agents", "benchmarks"]
video_id: "0LeT996Hz3E"
publish: true
---

AI Engineer · 2026-11-20 · 18:30 · [Watch on YouTube](https://www.youtube.com/watch?v=0LeT996Hz3E)

[![Engineer Your Coding Agents Like Any Other System — Zach Lloyd, Warp](https://i.ytimg.com/vi/0LeT996Hz3E/hqdefault.jpg)](https://www.youtube.com/watch?v=0LeT996Hz3E)

Zach Lloyd (Warp CEO, former Google Docs engineering lead) argues that running coding agents locally and prompting each one by hand caps throughput, makes cost hard to control and leaves security and governance gaps. He defines a software factory as "a code-defined closed loop system for continuously measuring and improving cloud coding agents". It is not a loose set of automations, AI teammates, shared skills and MCPs, or personal agent swarms. His stack, from the bottom up: the factory as Terraform-style code, a record of every agent run, sandboxed compute, swappable models and harnesses (Claude Code, Codex, your own), orchestration, and an API/MCP-first surface. The new skills he names are evals, self-improvement loops, benchmarks and A/B tests on your own data, measured instead of judged on vibes. In the demo, an online eval flags redundant tests, and agents propose fixes as PRs against the factory definition.
