---
title: "LIVE: Poteto (creator of pstack) on shipping 1,000's of PR's a month at SpaceX"
description: "Matt Pocock, a TypeScript teacher with a popular library of agent skills (instruction files that teach coding agents a workflow), interviews Lauren Tan (poteto), an engineer at SpaceX AI (formerly Cu…"
date: "2026-10-03"
tags: ["agent-trust-and-verification"]
video_id: "MN9dGgmLyso"
aliases: ["videos/MN9dGgmLyso"]
publish: true
---

Matt Pocock · 2026-10-03 · 1:05:36 · [Watch on YouTube](https://www.youtube.com/watch?v=MN9dGgmLyso)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-live-poteto-creator-of-pstack-on-shipping-1-000s.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-live-poteto-creator-of-pstack-on-shipping-1-000s.md)

[![LIVE: Poteto (creator of pstack) on shipping 1,000's of PR's a month at SpaceX](https://i.ytimg.com/vi/MN9dGgmLyso/hqdefault.jpg)](https://www.youtube.com/watch?v=MN9dGgmLyso)

## Özet

**Kısaca:** Agent skill'lerinden (kodlama ajanlarına bir iş akışını öğreten talimat dosyaları) oluşan popüler bir kütüphanesi olan TypeScript eğitmeni Matt Pocock, SpaceX AI'da (eski adıyla Cursor) Grok Bot asistanını ve pstack skill kütüphanesini geliştiren Lauren Tan (poteto) ile ajanlarla ayda yaklaşık 2.500 pull request çıkarmayı konuşuyor. Tan'ın cevabı: önce ajanların ortamına yatırım yap (kendi işlerini test etmelerini sağlayan araçlar, katı kod kuralları, otomatik gelen hata raporları), sonra ajanların kendi kodlarını merge etmesine izin ver; insan her değişikliği değil örnekleri kontrol eder ve düzeni düzeltir.

1. **Tan'ın yöntemi, darboğazın insan olduğunu fark etmesiyle başladı: tek bir ajanı saatlerce mikro yönetiyor, ajanla araçlar arasında bilgiyi elle taşıyordu.** ([1:00](https://www.youtube.com/watch?v=MN9dGgmLyso&t=60s)) <a id="ozet-1"></a>
   1. *Arka plan: Tan, Meta'da React üzerinde çalıştı, tükenmişlik yüzünden bir ay ara verdi, AI ile bir yan proje yaptı, sonra Mart'ta Cursor'a (şimdi SpaceX AI) katılıp agents penceresinin hızını düzeltmeye başladı.*
   2. Yan proje, ajana Tan gibi kod yazmayı ve çalışmayı öğretmek için ilk skill'leri ve bir 'brain' klasörünü doğurdu; poteto/noodle adıyla açık kaynak.
   3. Cursor'da Tan önce hız profillerini elle okudu ve kendini ajanla Chrome geliştirici araçları arasında bir 'et vekil' gibi hissetti.
   4. Ajanlar, en iyileri bile, kestirmeden gidiyor; bu yüzden Tan'ın skill'leri kolay olanı aynı zamanda doğru olan yapmayı hedefliyor.
2. **Alan uzmanlığı her zamankinden önemli, çünkü güçlü modellerle sınır, bir kişinin niyetini ajanın uygulayabileceği kelimelere ne kadar net dökebildiği.** ([6:22](https://www.youtube.com/watch?v=MN9dGgmLyso&t=382s)) <a id="ozet-2"></a>
   1. Biraz teknolojiye yatkın bir doktor ya da avukat, net bir vizyonu anlatabilirse güçlü ürünler yapabilir.
   2. Pocock: TDD ya da 'grilling' gibi iyi seçilmiş bir kelimeyi ajan yakalayıp tekrar kullanıyor ve önceliklerini değiştiriyor.
   3. Tan, Pocock'un 'totolojik testler' (sadece kodu tekrarlayan testler) ipucunu benimsedi: tek bir kelime çok fazla niyet taşıyor.
3. **Tan 'yazılım fabrikası' yerine üst düzey bir restoran mutfağı benzetmesini tercih ediyor, çünkü şef artık her şeyi kendisi pişirmese de her tabağın kalitesinden sorumlu.** ([10:23](https://www.youtube.com/watch?v=MN9dGgmLyso&t=623s)) <a id="ozet-3"></a>
   1. *Arka plan: 'Yazılım fabrikası', çok sayıda ajanın az insan müdahalesiyle kod ürettiği düzenler için şu anki moda terim.*
   2. Evde yemek yapan kişi her şeyi tek başına yapar; mutfağa aileyi eklemek, iş iyi bölünene kadar kaos yaratır.
   3. Şef, tıpkı bir teknik lider gibi sipariş, depolama ve hazırlığı planlar; mühendisler artık kod yazmak yerine ajanları yönetiyor.
   4. Mutfak düzeni, yani skill'ler, ortam ve kod tabanı, yeni malzemeler haline geliyor ve sonuçta hâlâ senin adın var.
4. **Ajana kendi işini kontrol etme imkânı vermek en önemli skill, çünkü ancak o zaman bir insanın sonuçları aktarmasına gerek kalmadan döngüye girip gelişebilir.** ([15:11](https://www.youtube.com/watch?v=MN9dGgmLyso&t=911s)) <a id="ozet-4"></a>
   1. *Arka plan: Burada doğrulama, ajanın uygulamayı çalıştırıp bir insan gibi kullanabilmesi, performans izleri ve bellek görüntüleri alabilmesi demek: 'eller ve gözler'.*
   2. Bu, Tan'ın Cursor'daki ilk skill'iydi ve ajanlara daha fazla güvenmeyi ilk sağlayan buydu.
   3. Bir puanlama kuralı ve döngüyle ajanlar hız gibi bir sayıyı sürekli iyileştirebilir; laboratuvarlar buna hill climbing diyor.
   4. Cursor ve SpaceX AI'daki her uygulamanın artık otomatik güncellenen ve tüm ekibin kullandığı kendi doğrulama skill'i var.
5. **Bir skill'in mekanik adımlarını bir script'e koy, ajana sadece muhakeme gerektiren kısımları bırak.** ([23:23](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1403s)) <a id="ozet-5"></a>
   1. *Arka plan: Tan'ın doğrulama skill'i, tarayıcıyı Playwright ve Chrome'un hata ayıklama arayüzü üzerinden yöneten küçük bir komut satırı aracıyla geliyor.*
   2. Bu olmadan her ajan kendi test script'lerini sıfırdan, her seferinde farklı yazıp sonra atıyordu; zaman ve bağlam boşa gidiyordu.
   3. Skill ve kurallarının ne kadarının düz kod olabileceğini sor; ajanlar sadece belirsizlik içeren düşünme işini yapmalı.
   4. Taşımalar da aynı: sözdizimi ağacını gezen codemod'lar kodu ajan yerine mekanik olarak yeniden yazar.
6. **Mühendisin yeni işi, ajanların çalıştığı ortamı iyileştirmek, çünkü bunu yapmazsan mikro yönetimde takılı kalırsın ve hızlanmaya hiç vaktin olmaz.** ([24:52](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1492s)) <a id="ozet-6"></a>
   1. Pocock: iyi bir kod tabanı, güvenle değiştirmesi kolay olan, insanları ve ajanları dar yollarda tutan korkulukları olan tabandır.
   2. Bunu atlamak, teslim baskısı altında git olmadan Notepad'de kod yazmaya benzer: kör bıçaklar her şeyi yavaşlatır.
   3. Araçlar bir sebeple var, sarımsak presi gibi; onlarsız bir mutfakta her aşçı kendi başına doğaçlama yapar.
7. **Kötü kod yazmayı zorlaştır: bir ajan her hata yaptığında, onu imkânsız kılan bir lint kuralına ya da kod yapısına dönüştür.** ([28:58](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1738s)) <a id="ozet-7"></a>
   1. *Arka plan: Tan bunu TypeScript'teki tip daraltmaya benzetiyor: kontroller 'herhangi bir string' gibi geniş bir tipi tek bir izinli değere indirir.*
   2. Tan'ın ekibi Dune'u yaptı: 'Electron uygulamalarımız için Next.js' gibi, katı lint kurallarıyla her işin tek bir yolu olan iç bir framework.
   3. Her özellik bir kayıt sistemiyle bulunan kendi klasörüne giriyor, böylece ajanlar dev bir dosyaya ekleme yapmıyor.
   4. Grok Bot'un ilk sürümleri her biri 10.000 satırı aşan yaklaşık sekiz dosyaydı; Matt, kuralların ajana tam gerektiği anda çarptığını söylüyor.
8. **Hacim, hata raporları gibi dış haberleri çalışan ajanlara ileten otomatik tetikleyicilerden geliyor; böylece insan haberci olmaktan çıkıyor.** ([32:29](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1949s)) <a id="ozet-8"></a>
   1. *Arka plan: Tan, bir hedefe doğru kod yazan ajanlara iç döngü, dışarıdan gelen bilgi akışına (Slack, Linear iş takip aracı, X, e-posta) dış döngü diyor.*
   2. Ajanların çalıştığı hedef yeni bilgiler geldikçe eskir; tetikleyiciler olmadan insan her birini elle taşımak zorunda kalır.
   3. Tan'ın Grok Bot asistanları kanalları izleyip hata raporlarını, onları yeniden üreten ve main'de hâlâ olup olmadığını kontrol eden ajanlara gönderiyor.
   4. Sürekli sorulacak soru, darboğazın nerede sen olduğun; büyük adım, ajanların kendi kodlarını merge etmesine izin vermekti.
9. **Sadece iş dağıtan bir koordinatör ajana ilişkili raporlar birlikte verilmeli, çünkü o zaman yinelenen düzeltmeler başlatmak yerine ortak tek bir nedeni görebilir.** ([40:05](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2405s)) <a id="ozet-9"></a>
   1. *Arka plan: Cursor'un yeni 'projects' özelliği, bulutta kendi bilgisayarı olan, görevleri alt ajanlara dağıtıp denetleyen bir koordinatör ajan çalıştırıyor.*
   2. Grok Bot rutinleri Slack, X, e-posta ve Linear'ı izleyip doğru Cursor projesine mesaj atıyor; Tan'ın Cursor'u açmasına gerek kalmıyor.
   3. Tan bir Netflix yönetim ilkesini kullanıyor, 'kontrol değil bağlam': ajanları mikro yönetmek yerine bağlamı kendileri bulmayı öğret.
   4. Aynı anda 30 performans raporu geldiğinde, rapor başına bir ajan işi tekrarlar; birlikte bakınca asıl hata daha yukarıda çıkabilir.
10. **Pull request'lerin çoğu toparlama işi, ve sorunları düzeltmeden önce bir listeye yazan zamanlanmış ajanlar, tek tek düzeltmelerin kaçırdığı kalıpları ortaya çıkarıyor.** ([45:06](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2706s)) <a id="ozet-10"></a>
    1. 2.500 PR 2.500 özellik değil; çoğu 'bahçıvanlık' ve temiz bir kod tabanı yeni çalışanların da ilk günden iyi kod yazmasını sağlıyor.
    2. Bir ajan riskli React kalıplarını arıyor ve sadece bir belgeye ekliyor; Tan birkaç günde bir bunları ortak nedenlere göre grupluyor.
    3. Bu tampon, büyük resme bakmaya zorlayan bir kuyruk gibi çalışıyor; bunu bir koordinatör ajan da sağlayabilir.
11. **Her pull request'i incelemek yerine her gün bir örneği dikkatle kontrol et ve birkaç ajan aynı hatayı tekrarladığında düzeni düzelt.** ([49:14](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2954s)) <a id="ozet-11"></a>
    1. Bir fabrika kalite denetçisi gibi Tan günün kodunun bir kısmına titizlikle bakıyor, verimsizlikleri ve kötü kalıpları arıyor.
    2. Tek seferlik bir hata düzeltme gerektirmez; birçok ajanda aynı kestirme ya da geçici çözüm, skill'lerin, lint kurallarının ya da tiplerin değişmesi gerektiğini gösterir.
    3. Tan buraya ulaşmanın zor ve yavaş olduğunu söylüyor; sadece pstack'i kurmak yetmez.
12. **Tan'ın ajanları artık her birini çok sayıda kontrolcü ajan test ettikten sonra kendi pull request'lerini gece merge ediyor, Tan da ertesi sabah commit geçmişini inceliyor.** ([51:48](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3108s)) <a id="ozet-12"></a>
    1. *Arka plan: 'Karanlık fabrika', içinde insan olmadığı için ışıkları kapalı çalışan fabrika demek.*
    2. Aynı anda ondan fazla koordinatör ajan çalışıyor; örneğin masaüstü uygulamanın hızı, kullanıcı hata raporları ve oyuncak bir native yeniden yazım üzerinde.
    3. pstack'in 'full autopilot' modu her PR için uygulamayı kullanıcı gibi tıklayan, gerilemeleri bulup düzelten kontrolcü ajanlar açıyor; token açısından pahalı, bire indirilebilir.
    4. Pocock: kodun neredeyse önemsiz olduğu vibe coding'in aksine burada kod kalitesi şart; Tan katılıyor, tıpkı bazen yemeği tadan bir restoran sahibi gibi.
13. **Ajanların merge etmesine izin vermek sadece işlerinin makineyle kontrol edilebildiği yerlerde işe yarıyor; kontrolü zor alanlarda geri alınamayan değişiklikler için Tan'ın tam bir cevabı yok.** ([55:44](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3344s)) <a id="ozet-13"></a>
    1. *Arka plan: Pocock iki yönlü kapıları, yani merge edip geri alınabilen değişiklikleri, tek yönlü kapılardan ayırıyor: tıp, hukuk ya da finansta yaygın olan, veri kaybettiren değişiklikler gibi.*
    2. Güçlü kontrol tek yönlü kapıları iki yönlüye çeviriyor; yazılım ve matematiğin ispatlar gibi bazı kısımları kontrol edilebilir.
    3. Tan, kodu doğruluğunun matematiksel ispatıyla birleştiren Bend gibi ajan odaklı dillerden umutlu.
    4. İspatlar eskiden Lean ya da TLA+ gibi ayrı diller gerektiriyordu; ispat kodun doğru olduğunu gösterirse merge etmek güvenli.
14. **Skill'ler sadece yazıya dökülmüş süreçler; kütüphaneleri özgürce karıştır ama kendi setini kur, özellikle ajanı düzeltmek zorunda kaldığın anlar için geçmiş sohbetlerini tarayarak.** ([59:27](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3567s)) <a id="ozet-14"></a>
    1. İş değiştirirken kendi bıçaklarını taşıyan şefler gibi güven anladığın araçlardan gelir; Pocock'un ve Tan'ın skill'leri iyi birleşiyor.
    2. Geçmiş transkriptler 'somutlaşmış süreç'; pstack'in recall skill'i önceki sohbetlerin bağlamını yenisine taşıyor ve Cursor'daki hata çalışmasından doğdu.
    3. Skill'ler tam komutlardan iş akışı adımlarına kayıyor ve küçülüyor; Pocock: içlerinde sihir yok, sadece iyi seçilmiş kelimeler.

## Summary

**In short:** Matt Pocock, a TypeScript teacher with a popular library of agent skills (instruction files that teach coding agents a workflow), interviews Lauren Tan (poteto), an engineer at SpaceX AI (formerly Cursor) who builds the assistant Grok Bot and the skill library pstack, about shipping about 2,500 pull requests a month with agents. Tan's answer: invest first in the agents' environment (tools that let agents test their own work, strict code rules, automatic feeds of bug reports), then let agents merge their own code while the human checks samples and fixes the setup, not each change.

1. **Tan's method began with noticing that the human was the bottleneck, spending hours micromanaging one agent and passing information between it and the tools by hand.** ([1:00](https://www.youtube.com/watch?v=MN9dGgmLyso&t=60s)) <a id="summary-1"></a>
   1. *Background: Tan worked on React at Meta, took a month off burnt out, built a side project with AI, then joined Cursor (now SpaceX AI) in March to fix the speed of its agents window.*
   2. The side project produced early skills and a 'brain' folder meant to teach the agent to code and work like Tan; it is public as poteto/noodle.
   3. At Cursor, Tan first read speed profiles by hand and felt like a 'meat proxy' between the agent and Chrome's developer tools.
   4. Agents, even the best ones, take shortcuts, so Tan's skills aim to make the easy thing also the right thing.
2. **Domain expertise matters more than ever, because with strong models the limit is how clearly a person can put their intent into words the agent can act on.** ([6:22](https://www.youtube.com/watch?v=MN9dGgmLyso&t=382s)) <a id="summary-2"></a>
   1. A doctor or lawyer who is a little tech-savvy can build strong products if they can state a clear vision.
   2. Pocock: a well-chosen word like TDD or 'grilling' gets picked up and reused by the agent, changing what it prioritises.
   3. Tan borrowed Pocock's tip on 'tautological tests' (tests that only restate the code): one word packs a lot of intent.
3. **Tan prefers the image of a top restaurant kitchen to 'software factory', because the head chef no longer cooks everything but still owns the quality of every plate.** ([10:23](https://www.youtube.com/watch?v=MN9dGgmLyso&t=623s)) <a id="summary-3"></a>
   1. *Background: 'Software factory' is the current buzzword for setups where many agents produce code with little human typing.*
   2. A home cook does everything alone; adding family to the kitchen causes chaos until the work is divided well.
   3. A head chef plans ordering, storage and preparation, like a tech lead; engineers now run agents instead of writing code.
   4. The kitchen setup, meaning skills, environment and codebase, becomes the new ingredients, and your name stays on the result.
4. **Giving the agent a way to check its own work is the single most important skill, because only then can it loop and improve without a human relaying results.** ([15:11](https://www.youtube.com/watch?v=MN9dGgmLyso&t=911s)) <a id="summary-4"></a>
   1. *Background: Verification here means the agent can run the app, use it like a person, and take performance traces and memory snapshots: 'hands and eyes'.*
   2. It was Tan's first skill at Cursor and the one that first let Tan trust agents more.
   3. With a scoring rule and a loop, agents can keep improving a number such as speed, which labs call hill climbing.
   4. Every app at Cursor and SpaceX AI now has its own verification skill, kept up to date automatically and used by the whole team.
5. **Put the mechanical steps of a skill into a script and leave only the parts that need judgment to the agent.** ([23:23](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1403s)) <a id="summary-5"></a>
   1. *Background: Tan's verification skill ships with a small command-line tool that drives the browser through Playwright and Chrome's debugging interface.*
   2. Without it, every agent wrote its own test scripts from scratch, each differently, then threw them away, wasting time and context.
   3. Ask how much of your skills and rules could be plain code; agents should only do the non-deterministic thinking.
   4. Migrations work the same way: codemods that walk the syntax tree rewrite code mechanically instead of an agent doing it.
6. **The engineer's new job is to improve the environment agents work in, because without that you stay stuck micromanaging and never have time to get faster.** ([24:52](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1492s)) <a id="summary-6"></a>
   1. Pocock: a good codebase is one that is easy to change safely, with guardrails that keep humans and agents on narrow paths.
   2. Skipping this is like coding in Notepad without git under deadline pressure: dull knives make everything slow.
   3. Tools exist for a reason, like a garlic press; a kitchen without them leaves each cook improvising alone.
7. **Make bad code hard to write: each time an agent makes a mistake, turn it into a lint rule or a code structure that rules it out.** ([28:58](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1738s)) <a id="summary-7"></a>
   1. *Background: Tan compares this to TypeScript's type narrowing, where checks shrink a broad type like 'any string' down to one exact allowed value.*
   2. Tan's team built Dune, an internal framework like 'Next.js for our Electron apps', with strict lint rules and one way to do each thing.
   3. Each feature gets its own folder, found through a registry, so agents never append to a giant file.
   4. Early Grok Bot versions were about eight files of 10,000+ lines each; Matt notes the rules then hit the agent exactly when needed.
8. **Volume comes from automatic triggers that feed outside news, such as bug reports, to working agents, so the human stops being the messenger.** ([32:29](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1949s)) <a id="summary-8"></a>
   1. *Background: Tan calls the agents writing code toward a goal the inner loop, and the stream of outside information (Slack, the Linear issue tracker, X, email) the outer loop.*
   2. The goal agents work from goes stale as new facts arrive; without triggers the human must carry each one over by hand.
   3. Tan's Grok Bot assistants watch channels and send bug reports to agents that reproduce them and check they still happen on main.
   4. The question to keep asking is where you are the bottleneck; the big step was letting agents merge their own code.
9. **A coordinator agent that only delegates should receive related reports together, because it can then spot one shared cause instead of spawning duplicate fixes.** ([40:05](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2405s)) <a id="summary-9"></a>
   1. *Background: Cursor's new 'projects' feature runs a coordinator agent in the cloud, with its own computer, that hands tasks to sub-agents and supervises them.*
   2. Grok Bot routines watch Slack, X, email and Linear and message the right Cursor project, so Tan need not open Cursor.
   3. Tan uses a Netflix management motto, 'context not control': teach agents to find context themselves rather than micromanage them.
   4. Given 30 performance reports at once, one agent per report duplicates work; seen together, the real bug may sit higher up.
10. **Many of the pull requests are tidying, and scheduled agents that log problems into a list before anyone fixes them reveal patterns that one-by-one fixes miss.** ([45:06](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2706s)) <a id="summary-10"></a>
    1. The 2,500 PRs are not 2,500 features; much is 'gardening', and a clean codebase also lets new hires write good code from day one.
    2. One agent hunts risky React patterns and only appends them to a document; every few days Tan groups them into shared causes.
    3. This buffer works like a queue that forces a big-picture look, which a coordinator agent can also provide.
11. **Instead of reviewing every pull request, check a sample closely each day and fix the setup whenever several agents repeat the same mistake.** ([49:14](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2954s)) <a id="summary-11"></a>
    1. Like a factory quality inspector, Tan looks at some of the day's code rigorously, hunting inefficiencies and bad patterns.
    2. A one-off slip needs no fix; the same shortcut or workaround across many agents means skills, lint rules or types must change.
    3. Tan warns this is hard and slow to reach; installing pstack alone will not get you there.
12. **Tan's agents now merge their own pull requests overnight after many checker agents test each one, and Tan reviews the commit history the next morning.** ([51:48](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3108s)) <a id="summary-12"></a>
    1. *Background: A 'dark factory' is a factory that runs with the lights off because no humans are inside.*
    2. More than ten coordinator agents run at once, for example on desktop app speed, user bug reports and a toy native rewrite.
    3. pstack's 'full autopilot' spawns checker agents per PR that click through the app like users, find regressions and fix them; costly in tokens, tunable to one.
    4. Pocock: unlike vibe coding, where the code barely matters, here code quality is essential; Tan agrees, like an owner still tasting food sometimes.
13. **Letting agents merge only works where their work can be checked by machine; for changes that cannot be undone in hard-to-check fields, Tan has no full answer.** ([55:44](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3344s)) <a id="summary-13"></a>
    1. *Background: Pocock separates two-way doors, changes you can merge and revert, from one-way doors, such as changes that lose data, common in medicine, law or finance.*
    2. Strong checking turns one-way doors into two-way ones; software and parts of mathematics, such as written proofs, are checkable.
    3. Tan hopes for agent-oriented languages like Bend, which joins code with mathematical proofs that it is correct.
    4. Proofs used to need separate languages like Lean or TLA+; if the proof shows the code is correct, merging it is safe.
14. **Skills are just written-down processes, so mix libraries freely but build your own set, mainly by mining your past agent chats for the times you had to correct it.** ([59:27](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3567s)) <a id="summary-14"></a>
    1. Like chefs who carry their own knives between jobs, trust comes from tools you understand; Pocock's and Tan's skills combine well.
    2. Past transcripts are 'the process materialized'; pstack's recall skill brings context from earlier chats into a new one, born from Cursor bug work.
    3. Skills are shifting from exact commands to workflow steps and getting smaller; Pocock: no magic in them, just well-chosen words.
