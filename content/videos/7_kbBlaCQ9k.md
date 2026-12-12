---
title: "Software factories, the future of engineering, and mindset with Lauren Tan"
description: "Lauren Tan (poteto) and Matt Palmer, who both work on Grok Build and Grok Bot, argue that \"software factory\" is a vague name for an automated trigger that starts an agent loop."
date: "2026-12-11"
tags: ["agent-trust-and-verification", "ai-coding-workflow", "agent-skills", "software-factory", "verification", "token-cost", "cloud-agents", "harness-engineering", "developer-experience"]
video_id: "7_kbBlaCQ9k"
publish: true
---

Matt Palmer · 2026-12-11 · 1:32:41 · [Watch on YouTube](https://www.youtube.com/watch?v=7_kbBlaCQ9k)

[![Software factories, the future of engineering, and mindset with Lauren Tan](https://i.ytimg.com/vi/7_kbBlaCQ9k/hqdefault.jpg)](https://www.youtube.com/watch?v=7_kbBlaCQ9k)

## Özet

İkisi de Grok Build ve Grok Bot üzerinde çalışan Lauren Tan (poteto) ve Matt Palmer'a göre "software factory", bir agent döngüsünü başlatan otomatik tetikleyiciye verilmiş muğlak bir isim. Tan'in kuralı net: kötü bir döngüyü otomatikleştirme. Önce agent'lar iyi kod yazıp kendi işini doğrulayabilmeli, tetikleyiciler sonra gelmeli. Poteto piramidinin ikinci sürümü, kontrolleri kod tabanına, statik analize ve doğrulamaya taşımayı öneriyor. Çünkü en pahalı katmanlar skill'ler, kurallar ve insan incelemesi: skill açıklamaları her konuşmaya yükleniyor, eval'lerin de her yeni modelde tekrarlanması gerekiyor. Doğrulama için sürüm öncesinde agent'larla fuzzing'i ve Bombadil ile property-based arayüz testlerini öneriyorlar. İkisi de artık agent'ları neredeyse tamamen bulutta çalıştırıyor. Ürün geliştirenlere tavsiyeleri ise işi %85 hazırken yayınlamak, kullanıcı ve geri bildirim toplamak, hız gerçekten darboğaz olana kadar da "factory" kelimesini sessize almak.

## Summary

Lauren Tan (poteto) and Matt Palmer, who both work on Grok Build and Grok Bot, argue that "software factory" is a vague name for an automated trigger that starts an agent loop. Tan's rule is not to automate a bad loop: first reach the point where agents write good code and verify it themselves, then add triggers. The poteto pyramid v2 pushes checks into the codebase, static analysis and verification, because skills, rules and human review cost the most: skill descriptions load into every conversation, and evals should be rerun for each new model. For verification they suggest agent fuzzing before releases and property-based UI tests with Bombadil. Both now run agents almost entirely in the cloud. Their advice to builders is to ship at about 85%, get users and feedback, and mute the word "factory" until velocity becomes the bottleneck.
