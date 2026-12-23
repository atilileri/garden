---
title: "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI"
description: "Lauren Tan (known as poteto) works on Grok Bot, SpaceXSI's desktop app for AI agents, and explains how the team lets AI coding agents write and merge most of its code."
date: "2026-11-14"
tags: ["agent-trust-and-verification"]
video_id: "O_zcc6Xl12g"
aliases: ["videos/O_zcc6Xl12g"]
publish: true
---

AI Engineer · 2026-11-14 · 17:31 · [Watch on YouTube](https://www.youtube.com/watch?v=O_zcc6Xl12g)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-all-code-is-slop-except-mine-lauren-tan-spacexsi.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-all-code-is-slop-except-mine-lauren-tan-spacexsi.md)

[![All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI](https://i.ytimg.com/vi/O_zcc6Xl12g/hqdefault.jpg)](https://www.youtube.com/watch?v=O_zcc6Xl12g)

## Özet

**Kısaca:** poteto adıyla da bilinen Lauren Tan, SpaceXSI'ın AI agent'lar için geliştirdiği masaüstü uygulaması Grok Bot'ta çalışıyor ve ekibin kodun çoğunu AI agent'lara nasıl yazdırıp birleştirttiğini anlatıyor. Ekip ekimde yaklaşık 11.000 pull request (kod değişikliği önerisi) birleştirdi; commit'lerin yalnızca %0,5 kadarı geri alındı. Ana sonuç: önce kod tabanını, otomatik kontrolleri ve testleri agent'ların işine güvenebilecek kadar sağlamlaştırın, otomasyona ancak ondan sonra geçin.

1. **Mühendisin işi artık kaliteyi düşürmeden üretimi artırmak; bu da agent'lara güvenilebilecek bir ortam kurmaya bağlı.** ([0:23](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=23s)) <a id="ozet-1"></a>
   1. *Arka plan: "Slop", çoğunlukla AI'ın yazdığı özensiz ve düşük kaliteli kod demek. Agent'lar ise kendi başına kod yazıp çalıştıran AI programları.*
   2. Bu ortam için altı ay uğraşan Tan'in kendi pull request sayısı martta 68'ken ekimde 3.127'ye çıktı.
   3. Çoğu kişi, agent'ın yazdığı her şeyi bir insanın kontrol ettiği düşük güven döngüsünde takılıyor; yüksek güven döngüsünde kontrolü de bir agent yapıyor.
   4. Emek önce kod tasarımına, sonra otomatik kontrollere, doğrulamaya ve yazılı talimatlara gitmeli; insan incelemesi en pahalısı olduğu için en sonda geliyor.
2. **Agent'lar mevcut kodda ne görürse onu kopyalıyor; bu yüzden temiz bir kod tabanı onları yazılı talimatlardan daha iyi yönlendiriyor.** ([2:58](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=178s)) <a id="ozet-2"></a>
   1. *Arka plan: Agent'ın çıktısı okuduklarına bağlı ve okuduğu en büyük kaynaklardan biri kod tabanı. Tan bunu, yeni kodun sizin kurduğunuz yapının etrafında büyüdüğü bir bahçeye benzetiyor.*
   2. Tek bir geçici çözüm ya da eskimiş kod parçası, sonraki agent'a kabul görmüş kalıp gibi göründüğü için yabani ot gibi yayılıyor.
   3. Agent'ı düzelttiğinizde bunu kodda otomatik bir kontrole dönüştürün; talimatlara eklenen bir satırın aksine her seferinde aynı şekilde çalışır.
   4. 2024'te önüne üç kadar pull request gelen mühendisin karşısında bugün 300 kadarı var; kötü kalıplar da çok daha hızlı yayılıyor.
3. **Hataya açık kalıpları tümden yasaklamak, bütün bir hata türünü ortadan kaldırıyor; kimsenin incelemede bunları araması gerekmiyor.** ([4:57](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=297s)) <a id="ozet-3"></a>
   1. *Arka plan: Dune, ekibin Electron uygulamaları (web teknolojisiyle yapılan masaüstü uygulamaları) için geliştirdiği framework. Bu uygulamalarda iş, ana süreç ile ekranı çizen renderer arasında bölünüyor.*
   2. Doğru kullanmak için incelik isteyen her şey slop'a yol açıyor, çünkü agent'lar incelikleri iyi yönetemiyor; çözüm daha basit bir API tasarlamak.
   3. React'in yanlış kullanılması kolay bir özelliği olan useEffect ürün kodunda yasak; yalnızca Dune'un içinde bazı yerlerde serbest.
   4. AI kod editörü Cursor'da agent'lar ana süreç ve renderer kodunu karıştırıp uygulamayı takıltıyordu; Dune bunları ayrı klasörlerde tutuyor, aralarındaki import'ları engelliyor.
4. **Agent'lar kestirme çözümlerini kod yorumlarıyla mazur gösteriyor; ekip bu yüzden yorumların neredeyse hepsini yasakladı ve kuralları otomatik kontrollerle uyguluyor.** ([6:55](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=415s)) <a id="ozet-4"></a>
   1. *Arka plan: Yorumlar, kodun içinde bilgisayarın dikkate almadığı notlar. Lint kuralı ise yasaklı bir kalıba uyan kodu reddeden otomatik kontrol.*
   2. Cursor'da agent'lar bir tasarım uyuşmazlığını timer'larla yamayıp yorumlarla savundu; kopyalar altı haftadan kısa sürede 183 timer'a ulaşıp uygulamayı yavaşlattı.
   3. Yorumlar eskiyor, insanlar pek okumuyor ve uyulmasını sağlayan bir şey yok; Grok Bot'ta sayıları 31 Temmuz'daki 65.824'ten 1.227'ye indi.
   4. Her düzeltme ya hata mesajıyla agent'ı kök nedeni çözmeye yönlendiren bir lint kuralına ya da tasarım değişikliğine dönüşüyor; sayı kasımda 167'ye ulaştı.
5. **Agent'lar uygulamayı çalıştırıp kendi işini kanıtlamalı; böylece insanlar kodu değil, kanıtı inceliyor.** ([9:39](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=579s)) <a id="ozet-5"></a>
   1. *Arka plan: Runtime verification, agent'ın programı çalıştırması ve Chrome'dakiler gibi, geliştiricilerin de kullandığı hata ayıklama araçlarından yararlanması demek.*
   2. Ekipte kod incelemesi artık büyük ölçüde agent'ın ürettiği videolara, ekran görüntülerine, diyagramlara ve formal doğrulamalara bakmak anlamına geliyor.
   3. Feature map her özelliği, kullanıcının ona nasıl ulaştığını ve çalıştığını neyin kanıtladığını listeliyor; "sol menüdeki şey" denince tahmin gerekmiyor.
   4. Hazır komut satırı araçlarıyla agent'lar gerçek uygulamada tıklıyor, inceliyor, ekran görüntüsü alıyor; tekrar kullanım token tasarrufu sağlıyor, araçların kendisi de test edilebiliyor.
6. **Matematiksel kontroller ve rastgele girdili testler, sıradan incelemenin kaçırdığı hataları buluyor; ama her derde deva değil, yalnızca ek bir katman.** ([10:50](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=650s)) <a id="ozet-6"></a>
   1. *Arka plan: Formal verification, bir sistemin kurallarına her zaman uyduğunu matematikle denetliyor. Property-based testing ise programa çok sayıda rastgele girdi verip belirli kuralların bozulup bozulmadığına bakıyor.*
   2. Bir sistemin girebileceği bütün durumları denetleyen TLA+, birden çok cihaza giden bildirimler gibi önemli kullanıcı akışlarında kullanılıyor.
   3. Kanıt yazma aracı Lean, ekibin kendi virtualization kütüphanesinde (uzun listelerin yalnızca görünen kısmını çizer) titreme ve sıçrama olmadığını denetliyor.
   4. Formal verification şimdiden epey hata buldu; arayüzlere property-based testing uygulayan Bombadil kütüphanesi de birkaç hata daha yakaladı.
7. **AI bütçesinin çoğu kod yazmaya değil kodu denetlemeye gitmeli; çünkü agent'lar kapsamlı testi karşılanabilir hale getirdi.** ([11:51](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=711s)) <a id="ozet-7"></a>
   1. *Arka plan: Token, AI modellerinin işlediği ve ücretlendirdiği metin birimi. Cindy Sridharan ise Tan'in paylaşımlarını örnek gösterdiği bir mühendis.*
   2. Sridharan mayısta AI'ın yazdığı pull request'lerdeki sinsi hataları düzeltmenin günler aldığından yakınıyordu; kasımda, kurduğu doğrulama süreciyle bu sorunlar kalmamıştı.
   3. Sridharan artık günlük token'larının %70'ini değişiklikleri doğrulamaya, %20-30'unu üretmeye harcıyor; Tan de benzer bir dağılım görüyor.
   4. Tekniklerin hiçbiri yeni değil, eskiden çok pahalıydılar. Kullanıcının ulaşabileceği her durumu gösteren state chart da ürünün davranışını incelemeyi kolaylaştırıyor.
8. **Ekibin üretimi katlanarak artarken geri alınan değişikliklerin oranı düştü ve uygulama çoğu ölçüde hızlandı.** ([13:19](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=799s)) <a id="ozet-8"></a>
   1. Birleştirilen pull request sayısı haziranda 809'ken ekimde 10.926'ya çıktı; o ay çoğu ara sıra katılan 227 kişi katkı verdi. Yaklaşık her gün kararlı sürüm çıkıyor.
   2. Geri alınan commit'lerin oranı haziranda %0,98'ken ekimde %0,47'ye indi.
   3. Mayıstan beri açılış %39, uzun sohbetlerde yazma %65 hızlandı; ama slayta göre boştaki CPU kullanımı iki katına, bellek kullanımı %12 yukarı çıktı.
9. **Otomasyona geçmeden önce kod yazma ve denetleme döngüsünü düzeltin; çünkü kötü bir döngüyü otomatikleştirmek yalnızca daha pahalıya daha çok kötü kod üretir.** ([15:02](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=902s)) <a id="ozet-9"></a>
   1. *Arka plan: Software factory, kodu otomatik olarak yazan, denetleyen ve yayınlayan bir düzen. Dış döngüsü ise agent'ları başlatan şey: hata bildirimi, Slack mesajı ya da zamanlanmış bir görev gibi.*
   2. Önce kötü kalıbın yeni örneklerini durduran bir lint kuralı yazın, sonra eskileri temizleyin, ardından doğrulamayı güçlendirin.
   3. Bu temeller varsa Grok Bot dış döngü görevini üstlenip Cursor'da yüzlerce, hatta binlerce bulut agent'ı başlatabiliyor.
   4. Her sürümde agent'lar uygulamayı gerçek kullanıcı gibi kullanıp hata arıyor, düzeltmeleri kendileri açıp birleştiriyor; ürün kodunun çoğu artık derin insan incelemesinden geçmiyor.

## Summary

**In short:** Lauren Tan (known as poteto) works on Grok Bot, SpaceXSI's desktop app for AI agents, and explains how the team lets AI coding agents write and merge most of its code. In October the team merged about 11,000 pull requests (proposed code changes), and only about 0.5% of commits had to be undone. The main conclusion: first make the codebase, the automatic checks and the testing strong enough to trust the agents' work, and only then automate.

1. **An engineer's job is now to raise output without losing quality, and that depends on building an environment in which agents can be trusted.** ([0:23](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=23s)) <a id="summary-1"></a>
   1. *Background: "Slop" is careless, low-quality code, often written by AI. Agents are AI programs that write and run code on their own.*
   2. After six months of work on this environment, Tan's own pull requests rose from 68 in March to 3,127 in October.
   3. Most people are stuck in a low-trust loop where a human checks everything the agent writes; in a high-trust loop, another agent does the checking.
   4. Effort should go first to code design, then automatic checks, then verification, then written instructions; human review comes last because it costs the most.
2. **Agents copy what they find in the existing code, so a clean codebase guides them better than written instructions do.** ([2:58](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=178s)) <a id="summary-2"></a>
   1. *Background: An agent's output depends on what it reads, and the codebase is one of the largest things it reads. Tan compares it to a garden, where new code grows around the structure you set up.*
   2. One workaround or piece of outdated code looks like the accepted pattern to the next agent, so it spreads like a weed.
   3. When you correct an agent, turn the correction into an automatic check in code; it works the same way every time, unlike another line of instructions.
   4. An engineer who reviewed about three pull requests at a time in 2024 now faces around 300, so bad patterns spread much faster.
3. **Banning error-prone patterns outright removes whole classes of mistakes, so nobody has to look for them in review.** ([4:57](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=297s)) <a id="summary-3"></a>
   1. *Background: Dune is the team's in-house framework for Electron apps, which are desktop apps built with web technology. Such apps split work between a main process and a renderer, which draws the screen.*
   2. Anything that needs nuance to use well tends to lead to slop, because agents handle nuance badly; designing a simpler API is the fix.
   3. useEffect, a React feature that is easy to misuse, is banned in product code and allowed only in some places inside Dune.
   4. In Cursor, an AI code editor, agents mixed main and renderer code and made the app stutter; Dune keeps them in separate folders and blocks imports between them.
4. **Agents use code comments to excuse shortcuts, so the team banned almost all comments and enforces its rules with automatic checks instead.** ([6:55](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=415s)) <a id="summary-4"></a>
   1. *Background: Comments are notes in the code that the computer ignores. A lint rule is an automatic check that rejects code matching a forbidden pattern.*
   2. In Cursor, agents patched a design clash with timers and wrote comments justifying them; copies grew to 183 timers in under six weeks and slowed the app.
   3. Comments go stale, people rarely read them and nothing enforces them; Grok Bot cut them from 65,824 on July 31 to 1,227.
   4. Each correction becomes a lint rule, whose error message tells the agent to fix the root cause, or a design change; the count reached 167 by November.
5. **Agents should run the app and prove their own work, so that people review the evidence instead of the code.** ([9:39](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=579s)) <a id="summary-5"></a>
   1. *Background: Runtime verification means letting the agent run the program and use the same debugging tools as human developers, such as those in Chrome.*
   2. Code review on the team now mostly means looking at videos, screenshots, diagrams and formal checks that the agent produced.
   3. A feature map lists every feature, how users reach it and what proves it works, so "the thingy in the left sidebar" needs no guessing.
   4. Ready-made command-line tools let agents click, inspect and take screenshots in the real app; reusing them saves tokens, and the tools themselves can be tested.
6. **Mathematical checks and tests with random input find bugs that ordinary review misses, but they are one more layer, not a cure-all.** ([10:50](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=650s)) <a id="summary-6"></a>
   1. *Background: Formal verification uses mathematics to check that a system always obeys its rules. Property-based testing feeds a program many random inputs and checks that certain rules still hold.*
   2. TLA+, a tool that checks every state a system can be in, is used on major user flows such as notifications across several devices.
   3. Lean, a tool for writing proofs, checks that the team's own virtualization library (it draws only the visible part of long lists) doesn't flicker or jitter.
   4. Formal verification has already found quite a few bugs, and Bombadil, a library for property-based testing of interfaces, has caught a few more.
7. **Most of the AI budget should go to checking code rather than writing it, because agents have made thorough testing affordable.** ([11:51](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=711s)) <a id="summary-7"></a>
   1. *Background: Tokens are the units of text that AI models process and charge for. Cindy Sridharan is an engineer whose posts Tan shows as an example.*
   2. In May Sridharan complained that subtle bugs in AI-written pull requests took days to fix; by November, with a verification process, those problems were gone.
   3. Sridharan now spends 70% of daily tokens on verifying changes and 20-30% on creating them; Tan sees a similar split.
   4. None of the techniques are new; they used to cost too much. A state chart, a diagram of every situation users can reach, also makes behaviour easier to review.
8. **The team's output grew many times over while the share of undone changes fell and the app mostly got faster.** ([13:19](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=799s)) <a id="summary-8"></a>
   1. Merged pull requests rose from 809 in June to 10,926 in October, when 227 people contributed, many of them occasional; a stable version ships about once a day.
   2. The share of commits reverted fell from 0.98% in June to 0.47% in October.
   3. Since May, startup is 39% faster and typing in long chats 65% faster, but the slide also shows idle CPU use doubled and memory up 12%.
9. **Fix the basic loop of writing and checking code before automating it, because automating a bad loop only produces more bad code at a higher cost.** ([15:02](https://www.youtube.com/watch?v=O_zcc6Xl12g&t=902s)) <a id="summary-9"></a>
   1. *Background: A software factory is a setup that writes, checks and ships code automatically. Its outer loop is whatever starts the agents, such as a bug report, a Slack message or a schedule.*
   2. Start with a lint rule that stops new cases of a bad pattern, clean up the old cases, then make verification strong.
   3. With those foundations, Grok Bot can act as the outer loop and start hundreds or thousands of cloud agents in Cursor.
   4. At each release, agents use the app like real users to find bugs, then open and merge fixes themselves; most product code no longer gets deep human review.
