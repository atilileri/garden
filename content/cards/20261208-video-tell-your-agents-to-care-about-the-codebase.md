---
title: "Tell your agents to CARE about the codebase"
description: "Matt Pocock, a developer who teaches AI-assisted coding, explains why AI coding agents solve the task in front of them well but ignore the long-term health of the code."
date: "2026-10-13"
tags: ["agent-trust-and-verification"]
video_id: "9uSygtI-6lw"
aliases: ["videos/9uSygtI-6lw"]
publish: true
---

Matt Pocock · 2026-10-13 · 2:06 · [Watch on YouTube](https://www.youtube.com/watch?v=9uSygtI-6lw)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-tell-your-agents-to-care-about-the-codebase.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-tell-your-agents-to-care-about-the-codebase.md)

[![Tell your agents to CARE about the codebase](https://i.ytimg.com/vi/9uSygtI-6lw/hqdefault.jpg)](https://www.youtube.com/watch?v=9uSygtI-6lw)

## Özet

**Kısaca:** Yapay zekâ destekli kodlama eğitimleri veren yazılımcı Matt Pocock, kodlama agent'larının önlerindeki işi iyi çözerken kodun uzun vadeli sağlığını neden göz ardı ettiğini anlatıyor. Vardığı sonuç: Bu bir yetenek değil, eğitim meselesi; agent'a kod tabanının zamanla iyileşmesini istediğinizi söylerseniz bu işi de iyi yapıyor.

1. **Agent'lar eldeki sorunu iyi çözüyor ama uzun vadeyi ihmal ediyor, çünkü eğitimleri yalnızca ilkini ödüllendiriyor.** ([0:00](https://www.youtube.com/watch?v=9uSygtI-6lw&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Pocock, eldeki sorunu çözmeye taktik programlama, kodun geleceğini planlamaya ise stratejik programlama diyor; ikincisi, savaşın bütününü düşünen bir generalin işine benziyor. Refactoring, kodun yaptığı işi değiştirmeden yapısını düzenlemek demek.*
   2. Agent'lar benchmark görevlerini, yani kısa ve kendi içinde kapalı problemleri çözdükçe ödüllendirilerek öğreniyor; uzun vadeli düşünmeyi öğreten bir şey yok.
   3. Uzun vadeli düşünmek, ürün yöneticisine “önce refactor edelim, dağınık kodun üstüne eklemeye devam edersek yavaşlarız” diyen sinir bozucu yazılımcı gibi davranmaktır.
   4. Agent'lar pek çok farklı işe yarasın diye geliştiriliyor; bu yüzden modelin etrafındaki araçları yapanların da böyle itirazları teşvik etmesi pek mantıklı değil.
2. **Stratejik düşünme işini siz üstlenmeli, agent'ı uzun vadeli iyileştirmelere siz yönlendirmelisiniz.** ([0:51](https://www.youtube.com/watch?v=9uSygtI-6lw&t=51s)) <a id="ozet-2"></a>
   1. Yeni işe başlamadan önce kodun refactor edilmesi gerekebileceğini söyleyen o sinir bozucu kişi siz olun.
   2. Bunun için sürekli koda bakmanız ya da ayrıntılarına hâkim olmanız gerekmiyor; uzun vadeli kaliteyi önemsemeniz yeterli.
3. **Kod tabanının zamanla iyileşmesini istediğinizi söylediğinizde agent'lar da bunu önemsiyor ve bu işte gerçekten çok iyi çıkıyor.** ([1:15](https://www.youtube.com/watch?v=9uSygtI-6lw&t=75s)) <a id="ozet-3"></a>
   1. *Arka plan: Skill, agent'ın belirli bir iş türü için yükleyebildiği, tekrar kullanılabilir talimatlar bütünüdür. Pocock'ın, kod tabanının mimarisini iyileştirmek için yazdığı bir skill var.*
   2. Benchmark'lar agent'lara yalnızca eldeki görevin önemli olduğunu öğretiyor; önceliğinizi söylemeniz, eğitimde eksik kalan hedefi tamamlıyor.
   3. Pocock'ın mimari skill'ini kullanan agent'lar kodu baştan sona tarayıp test kapsamının, yani testlerle denetlenen kod oranının artırılabileceği yerleri buluyor.
   4. Ayrıca “module deepening” adaylarını, yani basit bir arayüzün arkasında daha çok iş yapacak şekilde yeniden düzenlenebilecek kod parçalarını buluyorlar.

## Summary

**In short:** Matt Pocock, a developer who teaches AI-assisted coding, explains why AI coding agents solve the task in front of them well but ignore the long-term health of the code. His conclusion: this is a matter of training, not ability, so tell the agent that you want the codebase to improve over time and it will do that work well.

1. **Agents fix the immediate problem well but neglect the long view, because their training rewards only the first.** ([0:00](https://www.youtube.com/watch?v=9uSygtI-6lw&t=0s)) <a id="summary-1"></a>
   1. *Background: Pocock calls solving the problem at hand tactical programming, and planning for the code's future strategic programming, like a general thinking about the whole war. Refactoring means restructuring code without changing what it does.*
   2. Agents learn by being rewarded for solving benchmark tasks, which are short, self-contained problems, so nothing teaches them to think long term.
   3. Long-term thinking looks like the annoying developer who tells the product manager to refactor first, because piling onto messy code will slow the team down.
   4. Agents are built to be useful for many purposes, so even the makers of the tools around the model have little reason to encourage such pushback.
2. **You have to do the strategic thinking yourself and push the agent towards long-term improvements.** ([0:51](https://www.youtube.com/watch?v=9uSygtI-6lw&t=51s)) <a id="summary-2"></a>
   1. Be the annoying one who says the code may need refactoring before the new work begins.
   2. This doesn't require reading the code all the time or knowing it in depth; it requires treating long-term quality as important.
3. **Once you tell agents that you want the codebase to get better over time, they care about it too and turn out to be very good at it.** ([1:15](https://www.youtube.com/watch?v=9uSygtI-6lw&t=75s)) <a id="summary-3"></a>
   1. *Background: A skill is a set of reusable instructions an agent can load for a certain kind of job. Pocock has written one for improving a codebase's architecture.*
   2. Benchmarks teach agents that only the immediate task matters, so your stated priority supplies the goal their training left out.
   3. With his architecture skill, agents plow through the code and find places where test coverage, the share of code checked by tests, can improve.
   4. They also find candidates for "module deepening": reshaping parts of the code so that each hides more work behind a simple interface.
