---
title: "BMAD vs. GSD: Which Is Better for Agentic Coding?"
description: "Sam Anthony of IBM compares two agentic coding methodologies."
date: "2026-12-14"
tags: ["context-engineering", "ai-coding-workflow", "agent-skills", "spec-driven-development", "subagents", "multi-agent", "skill-packs", "agent-delegation"]
video_id: "-Mip_TAht3M"
publish: true
---

IBM Technology · 2026-12-14 · 9:08 · [Watch on YouTube](https://www.youtube.com/watch?v=-Mip_TAht3M)

[![BMAD vs. GSD: Which Is Better for Agentic Coding?](https://i.ytimg.com/vi/-Mip_TAht3M/hqdefault.jpg)](https://www.youtube.com/watch?v=-Mip_TAht3M)

## Özet

IBM'den Sam Anthony, agentic kodlama için iki yöntemi karşılaştırıyor. Bunları LangChain, CrewAI ya da AutoGen gibi agent framework'leri olarak değil, yapılandırılmış prompt'lar, roller ve iş akışlarından oluşan metodolojiler olarak görüyor. BMAD (Breakthrough Method for Agile AI-Driven Development) planlamayı rol agent'larına dağıtıyor: analist, ürün yöneticisi, UX tasarımcısı, mimar, kıdemli mühendis ve test mimarı. Bu agent'lar kod yazılmadan önce tek doğru kaynak olarak PRD'ler, mimari dokümanlar ve uygulamaya hazır spec'ler üretiyor. GSD (Get Shit Done) da spec yazıyor, ama asıl derdi uygulama sırasındaki context rot. İşi sınırlı görevlere bölüp her birini temiz context'li bir subagent'a veriyor, böylece ana oturum sade kalıyor. Önerisi şu: karmaşık ya da belirsiz işlerde BMAD, yön netse ve zorluk uygulamadaysa GSD, küçük ve iyi anlaşılmış düzenlemelerde ise hiçbiri. Çünkü her artifact ve her devir ek yük getiriyor.

## Summary

Sam Anthony of IBM compares two agentic coding methodologies. He calls them sets of structured prompts, roles and workflows, not agent frameworks like LangChain, CrewAI or AutoGen. BMAD (Breakthrough Method for Agile AI-Driven Development) splits planning across role agents: analyst, product manager, UX designer, architect, senior engineer and test architect. These agents write PRDs, architecture docs and implementation-ready specs, which serve as a single source of truth before any code is written. GSD (Get Shit Done) also writes specs, but it targets context rot during execution. It splits the work into bounded tasks and hands each one to a subagent with a fresh context, so the main session stays clean. His rule: use BMAD for complex or ambiguous work, GSD when the direction is clear and execution is the hard part, and neither for small, well-understood edits, because every artifact and handoff adds overhead.
