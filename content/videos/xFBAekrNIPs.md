---
title: "I Deleted ALL My Claude Code Skills"
description: "Owain Lewis argues that piling up agent skills makes frontier coding agents worse: skills either explain what models already know (git worktrees, TDD) or carry outdated, contradictory rules that caus…"
date: "2026-12-15"
tags: ["agent-skills", "context-engineering", "ai-coding-workflow", "agent-trust-and-verification", "claude-code", "evals", "prompting", "software-factory", "minimum-effective-dose", "benchmarks"]
video_id: "xFBAekrNIPs"
publish: true
---

Owain Lewis - 100x  · 2026-12-15 · 23:01 · [Watch on YouTube](https://www.youtube.com/watch?v=xFBAekrNIPs)

[![I Deleted ALL My Claude Code Skills](https://i.ytimg.com/vi/xFBAekrNIPs/hqdefault.jpg)](https://www.youtube.com/watch?v=xFBAekrNIPs)

## Özet

Owain Lewis'e göre agent skill'lerini biriktirmek güçlü kodlama ajanlarını kötüleştiriyor. Skill'ler ya modelin zaten bildiği şeyleri anlatıyor (git worktree, TDD) ya da eskimiş, çelişkili kurallarla context rot'a yol açıyor. Üç kaynağa dayanıyor. Anthropic'in Claude 5 modelleri için context engineering yazısına göre Claude Code system prompt'unun %80'i kayıpsız atılabilmiş, "double check your work" ise hiçbir kazanç sağlamadan maliyeti %23 artırmış. SWE-Skills-Bench'te 98 skill'den 92'sinin anlamlı bir etkisi yok (geçme oranı yalnızca %76,6'dan %76,9'a çıkıyor). Vercel'in eval'lerinde skill'ler vakaların %56'sında hiç çağrılmamış, AGENTS.md'deki bir doküman dizini ise %100'e ulaşmış. Lewis üç seviye öneriyor: hiç skill olmadan başlayıp Claude Code'un prompt audit'ini çalıştırmak, tek bir altı adımlı WORKFLOW.md ya da Machinist pipeline'ı kullanmak ve kontrolleri tek bir deterministik script'e taşımak. Ayrıca Uber'in skill linting yaklaşımını, ablation'ı (bir review skill'i 72 satırdan 54'e iniyor) ve skill'li ile skill'siz çıktıların kör karşılaştırmasını anlatıyor.

## Summary

Owain Lewis argues that piling up agent skills makes frontier coding agents worse: skills either explain what models already know (git worktrees, TDD) or carry outdated, contradictory rules that cause context rot. He cites three sources. An Anthropic article on context engineering for Claude 5 models found 80% of Claude Code's system prompt could be cut with no loss, and that "double check your work" added 23% cost for no gain. In SWE-Skills-Bench, 92 of 98 skills had no significant effect (pass rate went from 76.6% to only 76.9%). In Vercel's evals, skills were never invoked in 56% of cases, while an AGENTS.md doc index reached 100%. He proposes three levels: start with zero skills and run Claude Code's prompt audit, use one six-step WORKFLOW.md or a Machinist pipeline, and move checks into one deterministic script. He also covers Uber's skill linting, ablation (a review skill cut from 72 to 54 lines) and blind with/without-skill evals.
