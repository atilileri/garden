---
title: "Hill climbing with Claude Code"
description: "Anthropic's Claude channel shows how to hill climb an eval score with Claude Code without fooling yourself."
date: "2026-12-15"
tags: ["agent-trust-and-verification", "agent-skills", "evals", "claude-code", "reward-hacking", "benchmarks", "prompting", "verification"]
video_id: "rjI-Xieb9v8"
publish: true
---

Claude · 2026-12-15 · 5:58 · [Watch on YouTube](https://www.youtube.com/watch?v=rjI-Xieb9v8)

[![Hill climbing with Claude Code](https://i.ytimg.com/vi/rjI-Xieb9v8/hqdefault.jpg)](https://www.youtube.com/watch?v=rjI-Xieb9v8)

## Özet

Anthropic'in Claude kanalı, Claude Code ile bir eval skorunu hill climbing yöntemiyle kendini kandırmadan nasıl yükselteceğini gösteriyor. Bir mağazanın destek asistanı %62'den %91'e çıkıyor ama yanıtları kötüleşiyor: teslim tarihi ilk cümleden üçüncü paragrafa kayıyor, çünkü grader uzun yanıtları daha iyi sayıyor. Video, Claude API kullanan uygulamalar için yazılmış bir Claude Code skill'iyle beş sorunu düzeltiyor. Belirsiz "kapsamlı ve yardımcı" kontrolünün yerine "müşterinin ihtiyacıyla mı başlıyor" kontrolü geliyor; FAQ'tan uydurulmuş girdiler yerine kişisel bilgileri temizlenmiş gerçek destek sohbetleri kullanılıyor. Tekrarlanan çalıştırmalarla gürültü ölçülüyor (%70 civarında yaklaşık 4 puanlık fark); overfitting'i yakalamak için girdiler train ve test setlerine bölünüyor ve test skoru 70'ten 85'e çıkıyor. Maliyeti düşüren turda effort seviyesi azaltılıp daha ucuz bir modele geçilirken 81'lik bir taban, trade-off'ları sınırlıyor.

## Summary

Anthropic's Claude channel shows how to hill climb an eval score with Claude Code without fooling yourself. A store support assistant climbs from 62% to 91%, yet its replies get worse: the delivery date moves from the first sentence into the third paragraph, because the grader takes longer replies to be better ones. The video fixes five problems with a Claude Code skill for apps on the Claude API. It swaps the vague "thorough and helpful" check for "leads with what the customer needs" and replaces made-up FAQ inputs with real support chats, personal details removed. It measures noise by repeating runs (about a 4-point spread around 70%) and splits the inputs into train and test sets to catch overfitting; test rises from 70 to 85. A floor of 81 limits trade-offs while a cost-cutting climb lowers effort and moves to a cheaper model.
