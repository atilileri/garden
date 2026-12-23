---
title: "How I Shipped 2000 PRs Last Month — Trusting AI Agents｜Grok Bot｜Lauren Tan"
description: "Lauren Tan (@poteto), who worked on Cursor's AI code editor and now builds Grok Bot, an AI agent product at SpaceX AI, explains how she shipped about 2,000 pull requests (code changes) in one month."
date: "2026-09-22"
tags: ["agent-trust-and-verification"]
video_id: "NjoZoUm85x0"
aliases: ["videos/NjoZoUm85x0"]
publish: true
---

Raner · 2026-09-22 · 38:02 · [Watch on YouTube](https://www.youtube.com/watch?v=NjoZoUm85x0)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-how-i-shipped-2000-prs-last-month-trusting-ai.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-how-i-shipped-2000-prs-last-month-trusting-ai.md)

[![How I Shipped 2000 PRs Last Month — Trusting AI Agents｜Grok Bot｜Lauren Tan](https://i.ytimg.com/vi/NjoZoUm85x0/hqdefault.jpg)](https://www.youtube.com/watch?v=NjoZoUm85x0)

## Özet

**Kısaca:** Cursor'ın yapay zeka kod editöründe çalışmış, şimdi SpaceX AI'da bir yapay zeka ajan ürünü olan Grok Bot'u geliştiren Lauren Tan (@poteto), bir ayda yaklaşık 2.000 pull request'i (kod değişikliğini) nasıl yayına aldığını anlatıyor. Cevabı güven: kendi işini doğrulayabilen ajanlar, onlara iyi mühendisliği öğreten skill'ler ve ajan için kolay yolun doğru yol olduğu kadar katı bir kod tabanı. Ana tavsiyesi: bir ajanı her düzelttiğinizde sorunu önce kodda ya da otomatik kontrollerde çözün; yazılı kurallara ve insan incelemesine en son başvurun.

1. **Ajanların kendisi başında olmadan iyi iş çıkaracağına güvenebileceği kadar iyi bir ortam kurarak bir ayda yaklaşık 2.000 pull request yayına aldı.** ([0:00](https://www.youtube.com/watch?v=NjoZoUm85x0&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Pull request, incelenip ürüne eklenen önerilmiş bir kod değişikliğidir.*
   2. Tezi şu: iyi hazırlanmış bir ortam, ajanları eskisinden çok daha hızlı ve kaliteli kod üreten kişisel ya da ekip çapında bir "yazılım fabrikasına" dönüştürür.
   3. Fabrika yerine üst düzey bir restoran mutfağı benzetmesini tercih ediyor; çünkü ürün geliştirmek montaj hattında seri üretim değil, yaratıcı bir iş.
   4. Mühendis baş aşçıdır: her parçayı artık kendisi pişirmez, ama nihai tabaktan, aşçılardan, onların aletlerinden, eğitiminden ve aşçı-bulaşıkçı oranından o sorumludur.
2. **Verimi arttı, çünkü yavaş ve elle yapılan işten bıkınca kendi mühendislik bilgisini araç olarak ajanlara devretti; zira darboğaz kendisi olmuştu.** ([2:07](https://www.youtube.com/watch?v=NjoZoUm85x0&t=127s)) <a id="ozet-2"></a>
   1. *Arka plan: Cursor bir yapay zeka kod editörü yapıyor; Lauren altı ay önce, şirket henüz SpaceX AI'ın parçası olmadan, yeni agents penceresindeki hız sorunlarını çözmek için katıldı. Daha önce React ekibinde çalışmıştı.*
   2. Kod değişiklikleri o kadar hızlı geliyordu ki uygulamanın yavaşlayıp yavaşlamadığını bilemiyordu; zamanı Chrome geliştirici araçlarında elle trace ve bellek görüntüsü almakla geçiyordu.
   3. Fikri şuydu: ajan uygulamayı kendisi çalıştırsın, trace alsın, yavaş noktaları bulsun ve performansı adım adım kendi başına iyileştirsin.
   4. Bir slayt altı ayda 5.000'den fazla pull request gösteriyor: 2026 başına kadar düz, sonra ayda 2.000 civarına tırmanıyor; bu sayının hiçbir zaman hedef olmadığını söylüyor.
3. **En zor adım, birkaç ajandan çok sayıda ajana geçmektir; çünkü işlerine güven yoksa daha fazla ajan çalıştırmak sadece daha fazla kötü kod üretir.** ([5:14](https://www.youtube.com/watch?v=NjoZoUm85x0&t=314s)) <a id="ozet-3"></a>
   1. Grafiğinde güven yaklaşık 20 ajana kadar dik yükseliyor, sonra yüzlerce ve binlerce ajana doğru düzleşiyor.
   2. Bir ile beş ajan arasında her sohbete bebek bakıcılığı yapar, sürekli düzeltirsiniz; siz yokken işe yarar bir şey olmaz.
   3. Güven olmadan 100 ajan başlatmak özensiz pull request'ler, gerilemeler ve canlıya çıkan hatalar getirir; kimse bundan memnun kalmaz.
4. **Güvenin ilk kaynağı ajanların kendi işlerini doğrulayabilmesidir; iyi bir doğrulama skill'i, uygulamayı çalıştıran sabit bir komut satırı aracını uygulamanın özellik haritasıyla birleştirir.** ([6:47](https://www.youtube.com/watch?v=NjoZoUm85x0&t=407s)) <a id="ozet-4"></a>
   1. *Arka plan: Ajanlara daha çok güvenmenin üç yolunu sayıyor: doğrulama, iyi mühendisliği öğreten skill'ler ve ajan dostu mimari. Skill, ajanın bir iş için yüklediği talimat ve araç paketidir.*
   2. Doğrulama, uygulamayı Chrome DevTools Protocol ile çalıştıran skill'lerden Lean veya TLA+ gibi dillerle yapılan, az ekibin becerebildiği formal ispatlara kadar uzanıyor; skill'ler bile çok yol aldırıyor.
   3. Skill klasöründe duran bir komut satırı aracı, her ajanın her oturumda farklı bir script yazması yerine uygulamayı aynı şekilde çalıştırıp kanıt toplamasını sağlar.
   4. Özellik haritası her özelliğin ne yaptığını ve kullanıcının ona nasıl ulaştığını listeler; onunla ajanlar, üç soru işaretli minik bir ekran görüntüsü gibi belirsiz hata bildirimlerini anlayabildi.
5. **Doğrulama sadece bir özelliğin çalıştığını kanıtlar; bu yüzden ajanlara deneyimli mühendisler gibi hızlı ve temiz kod yazmayı öğreten skill'ler ekliyor.** ([12:32](https://www.youtube.com/watch?v=NjoZoUm85x0&t=752s)) <a id="ozet-5"></a>
   1. Doğruluk, ödeme düğmesinin sepeti gerçekten ödeyip ödemediğini sorar; hız ya da kod kalitesi hakkında bir şey söylemez.
   2. pstack adlı eklentisi, kendi hata ayıklama, özellik geliştirme ve prototipleme alışkanlıklarından çıkan rehberleri bir araya getiriyor; kıdemli mühendisler ekipleri için böyle bir skill kütüphanesi kurabilir.
   3. Doğrulamayla birleşince ajanlar gerçek performans ölçümleri topluyor; böylece işlerinin hem doğru hem iyi olduğu gösteriliyor.
6. **Bir ajanı düzelttiğinizde sorunun kaynağını en güçlü seviyede çözün: önce kodun kendisi, sonra otomatik kontroller, sonra yazılı kurallar ve skill'ler, stil rehberi ise en son.** ([14:50](https://www.youtube.com/watch?v=NjoZoUm85x0&t=890s)) <a id="ozet-6"></a>
   1. *Arka plan: Statik analiz; linter, derleyici hataları ve CI gibi otomatik kod kontrolleridir. Bugbot, Cursor'ın yapay zeka kod inceleyicisidir.*
   2. Kod tabanı en iyi hafızadır; çünkü ajanlar okudukları dosyalardaki kalıpları genişletir, her pull request'te yeniden düzenleme yapmaz.
   3. Tekrarlanan bir hata lint kuralına dönüşmeli; daha iyisi, onu "kategorik olarak imkânsız" kılan bir kod değişikliğidir.
   4. Kurallar, Bugbot ve skill'ler ajanın atlayabileceği rehberliktir; stil rehberi insan inceleyicilere dayanır ve bu hızda imkânsızdır, incelemeleri sadece eksikleri bulmak için kullanın.
7. **Ekibi, kolay kestirmenin her zaman doğru yol olduğu kadar katı bir framework kurdu; çünkü ajanlar gördükleri her şeyi, geçici çözümler dahil, kopyalar.** ([18:58](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1138s)) <a id="ozet-7"></a>
   1. *Arka plan: Dune, ekibinin Grok Bot masaüstü uygulamasının altındaki framework'tür; Cursor'da yaşadıkları performans sorunlarından doğdu.*
   2. Bu kadar kilitli kod insanları rahatsız eder ama az bağlamı olan ajanlara uyar; bu ajanları çoğu zaman mühendis değil tasarımcı, ürün yöneticisi ya da CEO yönetir.
   3. Küçük bir geçici çözüm ya da onu açıklayan bir yorum ajanlarca kopyalanır ve birkaç gün ya da hafta içinde her yerde varsayılan kalıp olur.
   4. Dune kod yorumlarını yasaklıyor; çünkü Cursor'da ajanlar yakındaki yorumları sorunu çözmek yerine üstünü yamamak için bahane olarak kullanıyordu.
8. **Her ekibin, kötü kalıpları ajanlar kod boyunca yaymadan önce erkenden temizleyen bir "bahçıvana" ihtiyacı var.** ([24:27](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1467s)) <a id="ozet-8"></a>
   1. Mevcut teknik borcu silin ve her iş için tek bir onaylı yol, yani "döşenmiş yol" tutun ki ajanlar tahmin etmek zorunda kalmasın.
   2. Kötü bir kalıp görünce önce ona karşı bir lint kuralı yazın: biri temizlemeden önce bile yayılmasını durdurur.
   3. Hedef, bir ajanın kopyalamasından memnun olacağınız durumda tutulan bir kod tabanıdır.
9. **Framework her kod parçasının nerede duracağını ve neyi import edebileceğini sabitliyor; böylece bir performans hatası türü tamamen ortadan kalkıyor.** ([26:42](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1602s)) <a id="ozet-9"></a>
   1. *Arka plan: Electron, web teknolojisiyle masaüstü uygulamaları yapar; ana süreç sistemle ilgilenir, ayrı bir renderer ise arayüzü çizer.*
   2. Uygulamalar beş sabit parçadan oluşur: özellik klasörleri, giriş noktaları (route gibi), transcript kartları, Grok Bot makinesinde çalışan bir host ve bir client.
   3. Cursor'da yavaş kod yanlışlıkla renderer'a import ediliyordu; oysa orada her iş saniyede 60 kare için 16 ms, 120 kare için 8 ms içinde bitmeli.
   4. Dune bunu import grafiğini denetleyerek yasaklıyor; yeni bir özellik ortak bir listeyi düzenlemek yerine sadece dosya ekliyor, böylece iki ajan paralel çalışabiliyor.
10. **En iyi mühendislerinizin inceleme bilgisini kodun içine taşımak kod tabanını ajanların hafızası yapar; böylece az bağlamı olan bir ajan bile iyi kod yazar.** ([29:22](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1762s)) <a id="ozet-10"></a>
    1. Eskiden stil rehberlerinde ve inceleme yorumlarında duran, ekibin yazılı olmayan bilgisi, artık framework'ün içine yerleştiriliyor.
    2. Kod tabanı, ajanların genişlettiği "somutlaşmış bir anlık görüntü"; kusursuz bir kod tabanı, sonraki ajanın da onu kusursuz tutmasını olası kılar.
    3. Mutfak diliyle: bir aşçı sürekli bir şeye takılıyorsa, başkası takılmasın diye onu düzeltirsiniz.
11. **Güven kurulduğunda, ekibin araçlarına bağlı bir bot olaylara tepki verip ajanları kendisi başlatabilir; bunun için ağır bir altyapı gerekmez.** ([32:32](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1952s)) <a id="ozet-11"></a>
    1. *Arka plan: Grok Bot; Slack, Datadog, Sentry ve PlanetScale gibi servislere bağlanıyor, Lauren buna dış döngü diyor. Cloud agent'lar uzak makinelerde çalışan ajanlardır.*
    2. Karmaşık bir "şirket beynine" gerek görmüyor: ajanlar araç kullanmakta iyi, araçları bağlamak yetiyor.
    3. Grok Bot rutinleri Slack thread'lerine ya da Sentry uyarılarına abone olup cloud agent başlatıyor; Cursor otomasyonları ve SDK'sı ile benzer botlar kurulabiliyor.
    4. Bir Slack örneğinde bir ajan istenmeyen bir tarayıcı açılır penceresini üç kez yeniden üretti, nedenini açıkladı ve düzeltecek ajana önce başarısız bir test yazmasını söyledi.
12. **Akılda kalması gereken tek şey: bir ajanı her düzelttiğinizde düzeltmeyi beş seviyenin en etkili olanına, sırayla koyun; ta ki ortama ajanları serbest bırakacak kadar güvenene dek.** ([35:15](https://www.youtube.com/watch?v=NjoZoUm85x0&t=2115s)) <a id="ozet-12"></a>
    1. Güven eğrisini tırmanmak işleri paralel yürütmeyi ve tüm ekibin aynı ajan altyapısı üzerine inşa etmesini sağlar.
    2. Sıra şöyle: hatayı mimari ve veri yapılarıyla imkânsız kılın, sonra statik analiz, sonra kurallar, Bugbot ve skill'ler.
    3. Bunun bir sır olmadığını, sadece "çok fazla emek" olduğunu söylüyor.

## Summary

**In short:** Lauren Tan (@poteto), who worked on Cursor's AI code editor and now builds Grok Bot, an AI agent product at SpaceX AI, explains how she shipped about 2,000 pull requests (code changes) in one month. Her answer is trust: agents that can check their own work, skills that teach them good engineering, and a codebase so strict that the easy path for an agent is the right one. Her main advice: whenever you correct an agent, fix the cause in the code or automatic checks first and rely on written rules or human review last.

1. **She shipped about 2,000 pull requests in one month by setting up her environment so well that she can trust agents to do good work without her watching.** ([0:00](https://www.youtube.com/watch?v=NjoZoUm85x0&t=0s)) <a id="summary-1"></a>
   1. *Background: A pull request is a proposed code change that gets reviewed and merged into the product.*
   2. Her thesis: a well-prepared environment turns agents into a personal or team "software factory" producing high-quality code much faster than before.
   3. She prefers the image of a top restaurant kitchen, because building products is creative work, not mass production on an assembly line.
   4. The engineer is the head chef: no longer cooking each part, but responsible for the final dish and for the cooks, their tools, training and the cook-to-dishwasher ratio.
2. **Her output rose because frustration with slow manual work pushed her to hand her own engineering knowledge to agents as tools, since she herself had become the bottleneck.** ([2:07](https://www.youtube.com/watch?v=NjoZoUm85x0&t=127s)) <a id="summary-2"></a>
   1. *Background: Cursor makes an AI code editor; she joined six months earlier, before it became part of SpaceX AI, to fix speed problems in its new agents window, having worked on the React team before.*
   2. Code changes landed so fast that she could not tell whether the app was getting slower, and she spent her time manually recording traces and memory snapshots in Chrome's developer tools.
   3. Her idea: let an agent run the app itself, take the traces, find the slow spots and improve performance step by step on its own.
   4. A slide shows over 5,000 pull requests in six months, flat until early 2026 then rising to around 2,000 a month; she says the number was never a goal.
3. **The hardest step is going from one to five agents to many, because without trust in their work, running more agents only produces more bad code.** ([5:14](https://www.youtube.com/watch?v=NjoZoUm85x0&t=314s)) <a id="summary-3"></a>
   1. Her chart shows trust rising steeply up to about 20 agents, then flattening out through hundreds and thousands.
   2. With one to five agents you babysit every chat and keep correcting; when you are away, nothing useful happens.
   3. Starting 100 agents without trust gives "slop" pull requests, regressions and shipped bugs that make no one happy.
4. **The first source of trust is letting agents verify their own work, and a good verification skill combines a fixed command-line tool to run the app with a map of the app's features.** ([6:47](https://www.youtube.com/watch?v=NjoZoUm85x0&t=407s)) <a id="summary-4"></a>
   1. *Background: She names three ways to trust agents more: verification, skills that teach good engineering, and agent-friendly architecture. A skill is a packaged set of instructions and tools an agent loads for a task.*
   2. Verification ranges from skills that run the app through the Chrome DevTools Protocol to formal proofs in languages like Lean or TLA+, which few teams can do; the skills already go far.
   3. A command-line tool kept in the skill folder makes every agent run the app and collect proof the same way, instead of writing a different script each session.
   4. A feature map lists what each feature does and how users reach it; with it, agents could finally understand vague bug reports like a tiny screenshot with three question marks.
5. **Verification only proves that a feature works, so she adds skills that teach agents to write fast, clean code the way experienced engineers do.** ([12:32](https://www.youtube.com/watch?v=NjoZoUm85x0&t=752s)) <a id="summary-5"></a>
   1. Correctness asks whether the checkout button actually checks out the cart; it says nothing about speed or code quality.
   2. Her plugin pstack bundles playbooks from her own debugging, feature-building and prototyping habits, and senior engineers can build such a skill library for their team.
   3. Paired with verification, agents collect real performance numbers, so their work is shown to be both correct and good.
6. **When you correct an agent, fix the cause at the strongest level: the code itself first, then automatic checks, then written rules and skills, and a style guide only last.** ([14:50](https://www.youtube.com/watch?v=NjoZoUm85x0&t=890s)) <a id="summary-6"></a>
   1. *Background: Static analysis means automatic code checks such as linters, compiler errors and CI; Bugbot is Cursor's AI code reviewer.*
   2. The codebase is the best memory, because agents extend the patterns in the files they read and will not refactor in every pull request.
   3. A repeated mistake becomes a lint rule, or better, a code change that makes it "categorically impossible".
   4. Rules, Bugbot and skills are guidance an agent may skip; a style guide relies on human reviewers, which is impossible at this rate, so use reviews only to spot what is missing.
7. **Her team built a framework so strict that the easy shortcut is always the right path, because agents copy whatever they see, including workarounds.** ([18:58](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1138s)) <a id="summary-7"></a>
   1. *Background: Dune is her team's framework behind the Grok Bot desktop app, shaped by the performance problems they had at Cursor.*
   2. Such locked-down code annoys humans but suits agents with little context, often steered by designers, product managers or CEOs rather than engineers.
   3. One small workaround, or a comment explaining one, gets copied by agents and within days or weeks becomes the default pattern everywhere.
   4. Dune bans code comments, because at Cursor agents used nearby comments as an excuse to patch over a problem instead of fixing it.
8. **Every team needs a "gardener" who removes bad patterns early, before agents spread them through the code.** ([24:27](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1467s)) <a id="summary-8"></a>
   1. Delete existing tech debt, and keep one "paved path", a single blessed way to do each thing, so agents never have to guess.
   2. On seeing a bad pattern, first write a lint rule against it: this stops it spreading even before anyone cleans it up.
   3. The aim is a codebase in a state you would be happy for an agent to copy.
9. **The framework fixes where each piece of code lives and what it may import, so a whole class of performance bugs cannot happen.** ([26:42](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1602s)) <a id="summary-9"></a>
   1. *Background: Electron builds desktop apps with web technology; a main process handles the system, while a separate renderer draws the interface.*
   2. Apps are built from five fixed parts: feature folders, entry points (like routes), transcript cards, a host running on the Grok Bot machine, and a client.
   3. At Cursor, slow code was accidentally imported into the renderer, yet each task there must finish in 16 ms for 60 frames a second, or 8 ms for 120.
   4. Dune checks the import graph to forbid that, and a new feature only adds files instead of editing a shared list, so two agents can work in parallel.
10. **Moving your best engineers' review knowledge into the code itself makes the codebase the agents' memory, so even an agent with little context writes good code.** ([29:22](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1762s)) <a id="summary-10"></a>
    1. What used to live in style guides and review comments, the team's unwritten know-how, gets built into the framework instead.
    2. The codebase is the "materialized snapshot" agents extend, so a pristine one makes the next agent likely to keep it pristine.
    3. In kitchen terms: if a cook keeps tripping over something, you fix it so nobody else trips.
11. **Once trust is in place, a bot connected to the team's tools can react to events and start agents on its own, without heavy infrastructure.** ([32:32](https://www.youtube.com/watch?v=NjoZoUm85x0&t=1952s)) <a id="summary-11"></a>
    1. *Background: Grok Bot connects to services like Slack, Datadog, Sentry and PlanetScale, which she calls the outer loop; cloud agents are agents that run on remote machines.*
    2. She sees no need for an elaborate "company brain": agents are good with tools, so connecting the tools is enough.
    3. Grok Bot routines subscribe to Slack threads or Sentry alerts and start cloud agents; Cursor automations and its SDK can build more such bots.
    4. In one Slack example an agent reproduced a stray browser pop-up three times, explained the cause and told the fixing agent to write a failing test first.
12. **Her one takeaway: each time you correct an agent, put the fix at the most effective of the five levels, in order, until you trust the setup enough to let agents run freely.** ([35:15](https://www.youtube.com/watch?v=NjoZoUm85x0&t=2115s)) <a id="summary-12"></a>
    1. Climbing the trust curve lets you run work in parallel and lets the whole team build on the same agent setup.
    2. The order: make the mistake impossible through architecture and data structures, then static analysis, then rules, Bugbot and skills.
    3. She calls it no secret, just "a lot of hard work".
