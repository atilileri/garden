---
title: "Why Software Fundamentals Still Matter |  Matt Pocock | Total TypeScript & AI Hero Author"
description: "Matt Pocock argues that \"code is cheap\" is wrong: code is the agent's main prompt and environment, so a healthy codebase gets better agent output."
date: "2026-11-13"
tags: ["agent-trust-and-verification", "ai-coding-workflow", "domain-language", "agent-skills", "code-review", "software-factory", "verification", "subagents", "frontend", "testing"]
video_id: "Jijr_peax0g"
publish: true
---

Tech Leadership by GitNation · 2026-11-13 · 20:36 · [Watch on YouTube](https://www.youtube.com/watch?v=Jijr_peax0g)

[![Why Software Fundamentals Still Matter |  Matt Pocock | Total TypeScript & AI Hero Author](https://i.ytimg.com/vi/Jijr_peax0g/hqdefault.jpg)](https://www.youtube.com/watch?v=Jijr_peax0g)

## Özet

Matt Pocock "kod ucuz" fikrine karşı çıkıyor: kod, ajanın asıl prompt'u ve çalıştığı ortamdır, sağlıklı bir codebase ajandan daha iyi çıktı alır. Bir software factory'nin hızlandırıcıların yanında frenlere de ihtiyacı var. Üç fren sayıyor: automated checks, automated review ve human review. Kontroller için lint kurallarını sonuna kadar açmayı öneriyor (OXLint, React Doctor, React Compiler kuralları, özel kurallar). Üç tür kötü teste dikkat çekiyor: tautological testler, yapıya fazla bağlı testler ve hiç başarısız olamayan mock'lar. Deep module'ler (Ousterhout) ve reducer'a ya da state machine'e taşınmış state, testlerin hile yapmasını zorlaştırıyor. Coding standards, implementer'ın AGENTS.md dosyasına değil, coding-standards.md'yi okuyan ayrı bir sub-agent reviewer'a verilmeli. Bugbot ya da CodeRabbit gibi genel araçlara da bırakılmamalı. Aynı review yorumu iki kez yazılmamalı: "retro" skill'i yorumları check'lere ve standartlara dönüştürüyor. "Error boundary" gibi kısa "leading words" de ajanı doğru yola sokuyor.

## Summary

Matt Pocock argues that "code is cheap" is wrong: code is the agent's main prompt and environment, so a healthy codebase gets better agent output. A software factory needs brakes as well as accelerators, and he names three: automated checks, automated review and human review. For checks, he says to max out lint rules (OXLint, React Doctor, React Compiler rules, custom rules) and watch for three kinds of bad tests: tautological, too sensitive to structure, and mocks that can't fail. Deep modules (Ousterhout) and state moved into reducers or state machines make tests harder to cheat. Coding standards belong in a separate sub-agent reviewer that reads coding-standards.md, not in AGENTS.md for the implementer, and not in tools like Bugbot or CodeRabbit. A human review comment should never be written twice: a "retro" skill turns comments into checks and standards, and short "leading words" such as error boundary steer the agent.
