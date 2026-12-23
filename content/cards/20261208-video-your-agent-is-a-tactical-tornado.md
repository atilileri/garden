---
title: "Your agent is a tactical tornado"
description: "Matt Pocock, who makes videos about coding with AI, argues that AI agents behave like a developer who ships very fast but leaves a mess behind."
date: "2026-10-16"
tags: ["agent-trust-and-verification"]
video_id: "Vo33extKAeA"
aliases: ["videos/Vo33extKAeA"]
publish: true
---

Matt Pocock · 2026-10-16 · 1:25 · [Watch on YouTube](https://www.youtube.com/watch?v=Vo33extKAeA)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-your-agent-is-a-tactical-tornado.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-your-agent-is-a-tactical-tornado.md)

[![Your agent is a tactical tornado](https://i.ytimg.com/vi/Vo33extKAeA/hqdefault.jpg)](https://www.youtube.com/watch?v=Vo33extKAeA)

## Özet

**Kısaca:** Yapay zekâyla kodlama üzerine videolar çeken Matt Pocock'a göre AI agent'lar, çok hızlı iş çıkaran ama arkasında dağınıklık bırakan bir yazılımcı gibi davranıyor. Çünkü eğitimleri, kodu kolay değiştirilebilir tutmayı değil, eldeki görevi bitirmeyi ödüllendiriyor. Bu yüzden uzun vadeyi düşünmek ve agent'a neyi önemsemesi gerektiğini söylemek, onu kullanan kişiye düşüyor.

1. **Çalışan kod yazmak yetmez; tasarımına özen gösterilmeden hızla üretilen kod, sonraki her değişikliği zorlaştırır.** ([0:00](https://www.youtube.com/watch?v=Vo33extKAeA&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: John Ousterhout, 2018 tarihli A Philosophy of Software Design kitabında, herkesten çok daha hızlı kod üreten ama yalnızca kısa vadeyi düşünen programcıya "tactical tornado" (taktik kasırga) adını verir.*
   2. Bazı şirketler bu programcıları hızları yüzünden kahraman sayar; oysa arkalarında yıkıma uğramış bir kod tabanı bırakırlar.
   3. Taktik programlama kısa vadeli bakıştır: Tek bir muharebeyi veren çavuş gibi, yalnızca işi çalışır hale getirmeye odaklanır.
   4. Stratejik programlama uzun vadeli bakıştır: Savaşı kazanmaya çalışan general gibi, sonraki değişiklik kolaylaşsın diye tasarıma yatırım yapar.
2. **AI agent'lar yalnızca önlerindeki görevi önemseyecek şekilde eğitiliyor; bu yüzden kodun uzun vadeli sağlığını senin gözetmen gerekiyor.** ([0:42](https://www.youtube.com/watch?v=Vo33extKAeA&t=42s)) <a id="ozet-2"></a>
   1. *Arka plan: Agent'lar kısmen reinforcement learning ile, yani iyi sonuçlar ödüllendirilerek eğitilir. Benchmark'lar ise onları puanlamak için kullanılan standart test görevleridir.*
   2. Benchmark çözen bir agent yalnızca o görevi düşünür, bir sonrakini değil; işe uzun vadeli düşünceyi katmak muhtemelen sonucunu kötüleştirirdi.
   3. Agent'ı kısa vadeye odaklı, hızlı bir çalışan olarak gör, stratejist sen ol: Neyi önemsemesi gerektiğini ona sen söyle.
   4. Agent'lar sağlıklı bir kod tabanında daha iyi iş çıkarır; yönlendirmezsen kodun içinden kasırga gibi geçip arkalarında enkaz bırakırlar.

## Summary

**In short:** Matt Pocock, who makes videos about coding with AI, argues that AI agents behave like a developer who ships very fast but leaves a mess behind. Their training rewards finishing the current task, not keeping the code easy to change. So the person using the agent has to hold the long-term view and tell it what to care about.

1. **Writing code that works is not enough, because code produced fast with no care for its design makes every later change harder.** ([0:00](https://www.youtube.com/watch?v=Vo33extKAeA&t=0s)) <a id="summary-1"></a>
   1. *Background: John Ousterhout's 2018 book A Philosophy of Software Design uses the name "tactical tornado" for a programmer who produces code far faster than others but thinks only about the short term.*
   2. Some companies treat these programmers as heroes for their speed, although they "leave behind a wake of destruction" in the code.
   3. Tactical programming is the short-term view: just get the thing working, like a sergeant fighting a single battle.
   4. Strategic programming is the long-term view: invest in the design so the next change is easier, like a general trying to win the war.
2. **AI agents are trained to care only about the task in front of them, so you have to look after the long-term health of the code yourself.** ([0:42](https://www.youtube.com/watch?v=Vo33extKAeA&t=42s)) <a id="summary-2"></a>
   1. *Background: Agents are partly trained by reinforcement learning, meaning they are rewarded for good results. Benchmarks are standard test tasks used to score them.*
   2. An agent working on a benchmark thinks only about that task, never the next one; adding long-term thinking there would probably lower its results.
   3. Treat the agent as the fast short-term worker and be the strategist yourself: tell it what to care about.
   4. Agents also perform better in a healthy codebase; without your guidance, they will plow through it and leave a mess.
