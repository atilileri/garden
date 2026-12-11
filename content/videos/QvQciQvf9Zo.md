---
title: "Claude Just Released the New Rules of How to Prompt it"
description: "Nate Herk walks through Anthropic's blog post on agent harness anti-patterns."
date: "2026-12-09"
tags: ["agent-skills", "agent-trust-and-verification", "model-and-harness-choice", "context-engineering", "harness-engineering", "prompting", "claude-code", "token-cost"]
video_id: "QvQciQvf9Zo"
publish: true
---

Nate Herk | AI Automation · 2026-12-09 · 14:05 · [Watch on YouTube](https://www.youtube.com/watch?v=QvQciQvf9Zo)

[![Claude Just Released the New Rules of How to Prompt it](https://i.ytimg.com/vi/QvQciQvf9Zo/hqdefault.jpg)](https://www.youtube.com/watch?v=QvQciQvf9Zo)

Nate Herk walks through Anthropic's blog post on agent harness anti-patterns. Its claim is that structure which helped older models now over-constrains newer ones, and that cutting it raises quality and lowers cost. On a toy support-desk benchmark, a "double check your work" verification ritual cost 23% more with no gain. Reviewing after every tool call cost 89% more. Forcing delegation to specialist sub-agents cost 55% more than letting one agent manage its own context with skills. Too small a token budget made Claude plan efficiently, but it resolved only 41% of tickets. Opus also responds to elapsed time when the harness shows it. Herk runs Anthropic's free prompt and harness audit skills on his own Claude Code setup. They flag forced sub-agents, 33 skill descriptions over 500 characters, and one-off lessons loaded into CLAUDE.md every session.
