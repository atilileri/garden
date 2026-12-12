---
title: "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI"
description: "Lauren Tan at AI Engineer Code Summit: the engineer's job is to keep quality while throughput explodes, and that is about trust."
date: "2026-11-14"
tags: ["agent-trust-and-verification"]
video_id: "O_zcc6Xl12g"
publish: true
---

AI Engineer · 2026-11-14 · 17:31 · [Watch on YouTube](https://www.youtube.com/watch?v=O_zcc6Xl12g)

[![All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI](https://i.ytimg.com/vi/O_zcc6Xl12g/hqdefault.jpg)](https://www.youtube.com/watch?v=O_zcc6Xl12g)

## Özet

Lauren Tan, AI Engineer Code Summit'te şunu anlatıyor: üretilen kod miktarı patlarken mühendisin işi kaliteyi korumak, bunun özü de güven. Tan'ın "poteto piramidi" güven kaynaklarını sıraya diziyor: codebase, static analysis, verification, yazılı açıklamalar ve insan incelemesi. Agent hata yaptığında ona yeni bir kural yazmak yerine deterministik bir kontrol eklemek gerekiyor. Kod bir tür hafıza: kopyalanan her örnek, bir sonrakinin de aynı şekilde yazılma ihtimalini artırıyor. Bu yüzden Dune, ince ayrıntı isteyen API'leri yasaklıyor ve yorum satırlarını lint kurallarına çeviriyor. Token'ların büyük kısmı verification'a gidiyor. Sonuç olarak 11.000 PR açılmış, bunların yalnızca %0,5'i geri alınmış.

## Summary

Lauren Tan at AI Engineer Code Summit: the engineer's job is to keep quality while throughput explodes, and that is about trust. Her poteto pyramid ranks codebase, static analysis, verification, prose and human review; correct the agent with a deterministic check, not another rule. Code is memory, each copy makes the next more likely, Dune bans nuance-heavy APIs, comments become lint rules, verification gets most of the tokens, and 11,000 PRs came with a 0.5% revert rate.
