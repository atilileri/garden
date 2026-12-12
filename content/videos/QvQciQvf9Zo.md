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

## Özet

Nate Herk, Anthropic'in agent harness anti-pattern'leri üzerine yazdığı blog yazısını ele alıyor. Yazının iddiası şu: eski modellere yardımcı olan yapı, yeni modelleri gereğinden fazla kısıtlıyor ve bu yapıyı azaltmak kaliteyi artırıp maliyeti düşürüyor. Basit bir destek masası benchmark'ında "işini bir daha kontrol et" türü bir doğrulama ritüeli, hiçbir kazanç sağlamadan maliyeti %23 artırdı. Her tool call'dan sonra gözden geçirme maliyeti %89 yükseltti. Uzman sub-agent'lara iş devretmeye zorlamak, tek bir agent'ın skill'lerle kendi context'ini yönetmesine göre %55 daha pahalıya geldi. Fazla küçük bir token bütçesi Claude'u verimli plan yapmaya itti, ama ticket'ların yalnızca %41'i çözülebildi. Harness geçen süreyi gösterdiğinde Opus buna da tepki veriyor. Herk, Anthropic'in ücretsiz prompt ve harness denetim skill'lerini kendi Claude Code kurulumunda çalıştırıyor. Bu skill'ler zorunlu sub-agent'ları, 500 karakteri aşan 33 skill açıklamasını ve her oturumda CLAUDE.md'ye yüklenen tek seferlik dersleri işaretliyor.

## Summary

Nate Herk walks through Anthropic's blog post on agent harness anti-patterns. Its claim is that structure which helped older models now over-constrains newer ones, and that cutting it raises quality and lowers cost. On a toy support-desk benchmark, a "double check your work" verification ritual cost 23% more with no gain. Reviewing after every tool call cost 89% more. Forcing delegation to specialist sub-agents cost 55% more than letting one agent manage its own context with skills. Too small a token budget made Claude plan efficiently, but it resolved only 41% of tickets. Opus also responds to elapsed time when the harness shows it. Herk runs Anthropic's free prompt and harness audit skills on his own Claude Code setup. They flag forced sub-agents, 33 skill descriptions over 500 characters, and one-off lessons loaded into CLAUDE.md every session.
