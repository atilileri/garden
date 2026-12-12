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

## Özet

Warp'ın CEO'su ve Google Docs'un eski mühendislik lideri Zach Lloyd'a göre coding agent'ları yerelde çalıştırıp her birine tek tek prompt yazmak verimi sınırlıyor. Maliyeti kontrol etmek zorlaşıyor, güvenlik ve yönetişim tarafında da boşluklar kalıyor. Lloyd'un önerdiği "software factory", cloud coding agent'larını sürekli ölçüp iyileştiren, kodla tanımlanmış kapalı döngü bir sistem. Dağınık otomasyonlar, AI takım arkadaşları, ortak skill'ler ve MCP'ler ya da kişisel agent sürüleri bu tanıma girmiyor. Lloyd'un katmanları alttan üste şöyle sıralanıyor: Terraform tarzı kodla tanımlanan fabrika, her agent çalışmasının kaydı, sandbox'lı compute, değiştirilebilir model ve harness'lar (Claude Code, Codex ya da kendi yazdığınız), orkestrasyon ve API/MCP öncelikli bir arayüz. Bu düzende gereken yeni beceriler eval'lar, kendini iyileştiren döngüler, benchmark'lar ve kendi verinizle yapılan A/B testleri. Kararlar sezgiyle değil ölçümle veriliyor. Demoda bir online eval gereksiz testleri yakalıyor, agent'lar da düzeltmeleri fabrika tanımına PR olarak gönderiyor.

## Summary

Zach Lloyd (Warp CEO, former Google Docs engineering lead) argues that running coding agents locally and prompting each one by hand caps throughput, makes cost hard to control and leaves security and governance gaps. He defines a software factory as "a code-defined closed loop system for continuously measuring and improving cloud coding agents". It is not a loose set of automations, AI teammates, shared skills and MCPs, or personal agent swarms. His stack, from the bottom up: the factory as Terraform-style code, a record of every agent run, sandboxed compute, swappable models and harnesses (Claude Code, Codex, your own), orchestration, and an API/MCP-first surface. The new skills he names are evals, self-improvement loops, benchmarks and A/B tests on your own data, measured instead of judged on vibes. In the demo, an online eval flags redundant tests, and agents propose fixes as PRs against the factory definition.
