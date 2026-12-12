---
title: "I think I'm addicted to Neon"
description: "Theo (t3.gg) reports that Gemini 4 Neon now writes over half of the pull requests he merges into T3 Code: about 87K merged lines since launch, against 30K for Fable and 13K for Opus."
date: "2026-12-09"
tags: ["model-and-harness-choice", "agent-trust-and-verification", "context-engineering", "gemini", "performance-optimization", "long-running-agents", "t3-code"]
video_id: "fpjDwg-1ATA"
publish: true
---

Theo - t3․gg · 2026-12-09 · 13:30 · [Watch on YouTube](https://www.youtube.com/watch?v=fpjDwg-1ATA)

[![I think I'm addicted to Neon](https://i.ytimg.com/vi/fpjDwg-1ATA/hqdefault.jpg)](https://www.youtube.com/watch?v=fpjDwg-1ATA)

## Özet

Theo (t3.gg), T3 Code'a merge ettiği pull request'lerin yarıdan fazlasını artık Gemini 4 Neon'un yazdığını söylüyor. Çıkışından bu yana Neon'un merge edilen satır sayısı yaklaşık 87K. Bu rakam Fable'da 30K, Opus'ta 13K. Theo'ya göre Neon'un asıl gücü uzun soluklu, inatçı performans çalışmaları. DeepMind'ın bir prompt'uyla wire byte'ları %50 azaltmayı hedefledi. Neon 3 saatte 16 PR açtı, hepsi merge edildi. Toplam wire byte'lar %69,1, sıkıştırılmamış masaüstü oturumlarında ise %77'ye kadar düştü. Üstelik yanıtları yavaştı ve OpenAI ile Anthropic modellerine göre 100 kata kadar daha sık cache miss yaşadı. Fable ile başlayan bir test temizliği birkaç hesabın limitini tüketince işi Neon bitirdi ve çok daha fazla kod sildi (toplam 423.992 satır). Mobilde Fable en fazla %30 hızlanma sağlarken Neon 12 saat çalışıp %86'ya ulaştı. Theo'nun önerileri şöyle: Neon erken durmasın diye context'i temiz tutun, reviewer'ları ayrı thread'lere koyun, Neon'un kaba kodunu da hızlanmanın mümkün olduğunun kanıtı olarak kullanıp daha temiz modellere yeniden yazdırın.

## Summary

Theo (t3.gg) reports that Gemini 4 Neon now writes over half of the pull requests he merges into T3 Code: about 87K merged lines since launch, against 30K for Fable and 13K for Opus. He says its real strength is long, persistent performance work. He used a DeepMind prompt to cut wire bytes by 50%, and in 3 hours Neon opened 16 PRs (all merged) that cut total wire bytes by 69.1%, and by up to 77% for uncompressed desktop sessions. It did this despite slow responses and cache misses up to 100x more often than OpenAI or Anthropic models. A test-cleanup run that started on Fable burned through several accounts' limits, so he finished it on Neon, which deleted far more (423,992 lines in total). On mobile, Fable topped out at a 30% speedup, while Neon ran for 12 hours and reached 86%. His tips: keep the context clean so it doesn't stop early, put reviewers in separate threads, and use Neon's rough code as proof that a speedup is possible for cleaner models to rewrite.
