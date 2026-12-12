---
title: "Matt Pocock vs Addy Osmani: I Tested Both Skill Packs"
description: "The Gray Cat ran Matt Pocock's and Addy Osmani's skill packs on the same feature: script-free cleanup in his video tool, starting from one frozen commit, with Claude Opus 5 at medium effort and Beads…"
date: "2026-08-27"
tags: ["agent-skills", "ai-coding-workflow", "agent-trust-and-verification", "skill-packs", "spec-driven-development", "token-cost", "code-review"]
video_id: "IDQs0VBL5UY"
publish: true
---

The Gray Cat · 2026-08-27 · 14:33 · [Watch on YouTube](https://www.youtube.com/watch?v=IDQs0VBL5UY)

[![Matt Pocock vs Addy Osmani: I Tested Both Skill Packs](https://i.ytimg.com/vi/IDQs0VBL5UY/hqdefault.jpg)](https://www.youtube.com/watch?v=IDQs0VBL5UY)

## Özet

The Gray Cat, Matt Pocock ve Addy Osmani'nin skill pack'lerini aynı özellik üzerinde denedi: kendi video aracında script gerektirmeyen bir temizlik özelliği. İki deneme de aynı dondurulmuş commit'ten başladı. Model olarak medium effort'ta Claude Opus 5, issue tracker olarak da Beads kullanıldı. Pocock tarafında en ağır yol olan Wayfinder'ı, ardından to-spec ve to-tickets adımlarını seçti. Bu yol daha tek satır kod yazılmadan 34.9M token ve 102 dakika harcadı. Sonunda RUN butonu yine devre dışı çıktı, sekiz ticket'ın ikisine de production'da ulaşılamıyordu. Osmani'nin spec, plan, build, test, review, ship döngüsü 66 dakikalık bir build'den sonra çalışan bir uygulama verdi. Ancak review işi üç kez reddetti ve doğrulama (~45M token) build'den (~42M) daha pahalıya geldi. Toplamda 107.7M token ve $87.25'e karşılık 93.8M token ve $86.46 harcandı. Vardığı sonuç şu: planlama ve code review, uygulamayı çalıştırıp her küçük aşamayı elle kontrol etmenin yerini tutmuyor.

## Summary

The Gray Cat ran Matt Pocock's and Addy Osmani's skill packs on the same feature: script-free cleanup in his video tool, starting from one frozen commit, with Claude Opus 5 at medium effort and Beads as the issue tracker. For Pocock he picked Wayfinder (then to-spec and to-tickets), the heaviest route. It spent 34.9M tokens and 102 minutes before any code, and the RUN button still came out disabled. Two of eight tickets were also unreachable in production. Osmani's spec, plan, build, test, review, ship lifecycle had a working app after a 66-minute build. Review then rejected the work three times, and verification (~45M tokens) cost more than the build (~42M). Totals: 107.7M tokens and $87.25 against 93.8M and $86.46. His conclusion: planning and code review never replace running the app and checking each small phase by hand.
