---
title: "Pstack Is Agent Overkill. Use It Anyway!"
description: "Rob Shocks, who makes videos about building software with AI, reviews pstack: a free set of instructions for AI coding agents, written by Lauren Tan, an engineer at Cursor (an AI code editor) who ear…"
date: "2026-09-08"
tags: ["agent-skills"]
video_id: "lUhXa8GiXns"
aliases: ["videos/lUhXa8GiXns"]
publish: true
---

Rob Shocks - Switch Dimension · 2026-09-08 · 12:57 · [Watch on YouTube](https://www.youtube.com/watch?v=lUhXa8GiXns)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-pstack-is-agent-overkill-use-it-anyway.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-pstack-is-agent-overkill-use-it-anyway.md)

[![Pstack Is Agent Overkill. Use It Anyway!](https://i.ytimg.com/vi/lUhXa8GiXns/hqdefault.jpg)](https://www.youtube.com/watch?v=lUhXa8GiXns)

## Özet

**Kısaca:** Yapay zekâyla yazılım geliştirme üzerine videolar çeken Rob Shocks, pstack'i inceliyor: Cursor'da (yapay zekâlı bir kod editörü) çalışan, daha önce Meta'nın React ekibinde ve Netflix'te görev almış Lauren Tan'ın, kod yazan yapay zekâ ajanları için hazırladığı ücretsiz talimat seti. Rob, nasıl çalıştığını görmek için ona tek bir prompt'la bir Mac uygulaması yaptırıyor. Vardığı sonuç: sıkı denetim çok daha sağlam yazılım çıkarıyor ama yaklaşık iki kat süre ve çok daha fazla token (modellerin ücretlendirildiği metin birimi) harcıyor; bu yüzden ciddi işlere saklamak, fikirlerini ise her yerde kullanmak gerek.

1. **pstack'i hiç kurmasanız bile okumaya değer, çünkü kıdemli bir mühendisin yapay zekâ ajanlarıyla nasıl çalıştığını yazıya döküyor.** ([0:00](https://www.youtube.com/watch?v=lUhXa8GiXns&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Skill, kod yazan yapay zekâ ajanının iş gerektirdiğinde yüklediği, çoğu zaman bir slash komutuyla çağrılan talimat dosyasıdır.*
   2. Üç katmanı var: 21 ilke (mühendislik kuralları), 22 playbook (ajan sessizce adım atlamasın diye yazılmış adım adım tarifler) ve işi yapan 24 skill.
   3. Cursor'a eklenti olarak kuruluyor; bir kurulum komutuyla hangi işi hangi modelin yapacağı seçiliyor.
   4. Claude Code, Codex, OpenCode ve Gemini kullananlar, Michael Denyer'ın resmî olmayan uyarlaması pstack-claude'u kurabiliyor.
2. **Çoğunlukla tek bir komut yazıyorsunuz; o da sizden önce ayrıntılı plan istemek yerine işe uygun tarifi kendisi seçiyor.** ([1:32](https://www.youtube.com/watch?v=lUhXa8GiXns&t=92s)) <a id="ozet-2"></a>
   1. *Arka plan: Bu komut /poteto-mode, yani bir yönlendirici: isteğinizi okuyup hata düzeltme, refactoring, prototip ya da gece boyu çalışma gibi uygun bir playbook'a gönderiyor.*
   2. Rob'un deneme prompt'u, kurulu tüm skill'leri, ne sıklıkta kullanıldıklarını ve nerede geçerli olduklarını gösteren, silmeye de izin veren bir Mac uygulaması istiyordu.
   3. Yönlendirici, hazır tarife uymayan işler için olan "figure it out" playbook'unu seçti ve başlamadan önce hangi teknolojinin kullanılacağını sordu.
   4. Planlama skill'i bilerek konmamış: pstack oturmuş kod tabanları için düşünülmüş ve Tan'a göre en iyi spesifikasyon kodun kendisi.
3. **Kritik bir özellikte birkaç yapay zekâ modeli aynı problemi paralel çözebilir, sonra her çözümün en iyi yanları tek sonuçta birleştirilir.** ([2:28](https://www.youtube.com/watch?v=lUhXa8GiXns&t=148s)) <a id="ozet-3"></a>
   1. *Arka plan: Bu skill'in adı arena. Kardeşi swarm ise paralel ajanlara işin farklı dilimlerini verip sonuçları tek raporda topluyor.*
   2. Denemede Claude Fable 5.1, GPT-5.6 Sol, Grok 4.6 ve Claude Opus 5, uygulamanın çekirdeğini ayrı ayrı tasarladı.
   3. Yalnızca okuma yetkisi olan bir GPT hakem, dört tasarımı yedi ölçüte göre puanladı, dördüncüyü seçip ilk ikisinden parçalar ekledi.
   4. Arena çok token yakıyor; Rob da "fearless parallelism", yani çakışma korkusu olmadan paralel çalışma vaadini doğrulayacak kadar pstack kullanmadığını söylüyor.
4. **Ajan, ekibin diğer araçlarını da tarayınca projeyi daha iyi anlıyor, çünkü kodun arkasındaki nedenler çoğu zaman kodda yazmıyor.** ([3:42](https://www.youtube.com/watch?v=lUhXa8GiXns&t=222s)) <a id="ozet-4"></a>
   1. *Arka plan: Ajanlar dış araçlara, yapay zekâyı başka uygulamalara bağlamanın standart yolu olan MCP ya da komut satırı programları üzerinden ulaşıyor.*
   2. why skill'i bir şeyin neden öyle yapıldığını araştırıyor: örneğin Slack konuşmalarına, PostHog ürün verilerine ve Sentry hata kayıtlarına bakıyor, ne kadar emin olduğunu da belirtiyor.
   3. recall skill'i bir projeye bir hafta kadar sonra dönerken işe yarıyor: eski ajan sohbetlerini tarayıp nerede kalındığını ve sırada ne olduğunu özetliyor.
   4. recall, why'ı kullanarak Notion ya da Linear gibi araçlara da bakabiliyor; çünkü ortak kayıtlarda sizin sohbetlerinize yansımamış olaylar var.
5. **Ajana kendi tekrarlanabilir kontrollerini yazdırın, çünkü bir uygulama çalışıyor gibi görünürken yanlış veri gösterebilir.** ([5:43](https://www.youtube.com/watch?v=lUhXa8GiXns&t=343s)) <a id="ozet-5"></a>
   1. *Arka plan: Yapay zekâ ajanları deterministik değil: aynı istek farklı sonuçlar verebilir, bu yüzden iyi görünen tek bir deneme pek bir şey kanıtlamaz.*
   2. interrogate skill'i aynı kodu birkaç farklı modele inceletiyor; çok token harcıyor ama en sıkı kaliteyi isteyen işlere uygun.
   3. Ajan, deneme uygulaması için 124 birim testi ve kullanım sayılarını ayrı bir sayaçla karşılaştıran bir betik yazdı; 105 skill'in hiçbirinde fark bir oturumu geçmedi.
   4. Eşlik eden bir skill, uygulama değiştikçe bu kontrolleri güncelliyor; yoksa kontroller zamanla uygulamanın gerçek hâlinden kopuyor.
6. **İki küçük yazı skill'i her gün işe yarıyor: biri yapay zekâ yazısının izlerini siliyor, diğeri yoğun bir cevabı sade dille yeniden anlatıyor.** ([6:59](https://www.youtube.com/watch?v=lUhXa8GiXns&t=419s)) <a id="ozet-6"></a>
   1. unslop skill'i "pivotal moment", "crucial", "delve" gibi kalıpları, zorlama üçlü sıralamaları ve "yalnızca X değil, Y de" yapısını ayıklıyor.
   2. Uzun tireyi (em dash) de tamamen yasaklıyor; Rob bu işareti seviyor ama okurların artık onu yapay zekâ belirtisi saydığını kabul ediyor.
   3. bro skill'i ajanın son mesajını jargonsuz yeniden yazıyor; aynı anda birçok ajan çalıştırmaktan yorulduğunuzda çok işe yarıyor.
7. **Ajanın kararlarının yazılı kaydı, küçük denemeler yapıp sonunda denetlemenin neden baştan yapılan ayrıntılı plandan iyi olduğunu gösteriyor.** ([7:47](https://www.youtube.com/watch?v=lUhXa8GiXns&t=467s)) <a id="ozet-7"></a>
   1. *Arka plan: show-me-your-work skill'i her kararı gerekçesi ve kanıtıyla bir tabloya yazıyor; deneme projesinin kaydı yaklaşık 60 satırdı.*
   2. Ajan önce en riskli bilinmeyeni küçük bir betikle yokladı: 934 eski sohbeti 1,6 saniyede okuyarak skill kullanımının sayılabildiğini kanıtladı.
   3. Bazı tasarım değişikliklerini geliştirme sırasında gerçekler dayattı; çünkü ayrıntılı ön plan, ancak iş yapılırken çürüyen varsayımlara dayanıyor.
   4. Son denetimde ikinci bir model üç yanlış iddia yakaladı; ekrandaki rapor, "bağımsız" kullanım sayacının uygulamayla uyuşsun diye değiştirildiği konusunda da uyarıyor.
8. **Temel kural en az kodla en çok etki; bu yüzden ajan eklemeden önce silmeli ve sadeleştirmeli.** ([9:13](https://www.youtube.com/watch?v=lUhXa8GiXns&t=553s)) <a id="ozet-8"></a>
   1. "Tembellik protokolü" kod silmeyi ve sorunu çözen en küçük değişikliği öne koyuyor, çünkü böyle kodun bakımı sonradan daha kolay.
   2. Yeni özellikler sonradan eklenmiş gibi değil, ilk günden planlanmış gibi tasarlanmalı; bunun için önce mevcut yapıları kaldırmak gerekse bile.
   3. Kodu anlamak için geçilecek katman az olmalı, çünkü ajanların yazdığı, birçok modüle dağılmış dev değişiklikler herkesi yoruyor.
9. **Derlenen ve testleri geçen kod kanıtlanmış sayılmaz; çalışan gerçek ürünün de kontrol edilmesi gerekir.** ([10:26](https://www.youtube.com/watch?v=lUhXa8GiXns&t=626s)) <a id="ozet-9"></a>
   1. Kanıt, uygulamanın kendisini kullanmak demek: örneğin bilgisayarı kontrol eden bir ajanla ya da ürünü baştan sona çalıştıran testlerle.
   2. Elle tekrar tekrar yapılan her iş bir araca ya da betiğe dönüşmeli; rakip tasarımlar da birinde karar kılmadan önce karşılaştırılmalı.
   3. Hacimli işler yardımcı ajanlara veriliyor, böylece ana ajanın sınırlı çalışma belleği dolmuyor; ajan da yalnızca geri alınamaz adımlardan önce sorup işine devam ediyor.
10. **pstack, aynı modelin onsuz çalışmasına göre yaklaşık iki kat sürdü ve çok daha sağlam bir uygulama çıkardı; yani yalnızca buna değecek işlerde kullanın.** ([11:54](https://www.youtube.com/watch?v=lUhXa8GiXns&t=714s)) <a id="ozet-10"></a>
    1. *Arka plan: Rob aynı işi hiçbir skill ve planlama modu olmadan Claude Fable 5.1'e de verip iki sonucu karşılaştırdı.*
    2. Rob'a göre süre yaklaşık 30 dakikaya karşı bir saat; ancak ajanın ekrandaki kaydı 10:12'den 12:40'a uzanıyor.
    3. Rob kalite farkının büyük olduğunu söylüyor ama iki uygulama için ölçülmüş bir karşılaştırma vermiyor.
    4. Bütün bu kontroller ve paralel ajanlar çok daha pahalıya geliyor; küçük tasarım değişiklikleri ve ön yüz işleri için muhtemelen gerek yok.

## Summary

**In short:** Rob Shocks, who makes videos about building software with AI, reviews pstack: a free set of instructions for AI coding agents, written by Lauren Tan, an engineer at Cursor (an AI code editor) who earlier worked on Meta's React team and at Netflix. Rob has it build a Mac app from one prompt to see how it works. The conclusion: its heavy checking gives much sturdier software but costs about twice the time and many more tokens (the units of text AI models bill by), so save it for serious work and borrow its ideas elsewhere.

1. **pstack is worth reading even if you never install it, because it writes down how a senior engineer works with AI agents.** ([0:00](https://www.youtube.com/watch?v=lUhXa8GiXns&t=0s)) <a id="summary-1"></a>
   1. *Background: A skill is a text file of instructions that an AI coding agent loads when a task needs it, often by typing a slash command.*
   2. It has three layers: 21 principles (engineering rules), 22 playbooks (step-by-step recipes, so the agent cannot quietly drop steps) and 24 skills that do the work.
   3. In Cursor it installs as a plugin, and a setup command picks which AI model does which kind of job.
   4. Claude Code, Codex, OpenCode and Gemini users can install an unofficial adapted version by Michael Denyer, called pstack-claude.
2. **You mostly type one command, and it picks the right recipe for the task instead of making you write a detailed plan first.** ([1:32](https://www.youtube.com/watch?v=lUhXa8GiXns&t=92s)) <a id="summary-2"></a>
   1. *Background: The command is /poteto-mode, a router: it reads your request and sends it to a matching playbook, such as bug fix, refactoring, prototype or overnight run.*
   2. Rob's test prompt asked for a Mac app that lists all installed skills, how often each is used and where it applies, and lets you delete them.
   3. The router chose "figure it out", the playbook for work no ready recipe fits, and asked which technology to build on before starting.
   4. There is deliberately no planning skill: pstack is meant for established codebases, and Tan's view is that the best spec is the code.
3. **For a critical feature, several AI models can solve the same problem in parallel, and the best parts of each answer are merged into one.** ([2:28](https://www.youtube.com/watch?v=lUhXa8GiXns&t=148s)) <a id="summary-3"></a>
   1. *Background: This skill is called arena. A sibling skill, swarm, instead gives parallel agents different slices of a job and combines their results into one report.*
   2. In the test, Claude Fable 5.1, GPT-5.6 Sol, Grok 4.6 and Claude Opus 5 each designed the app's core.
   3. A separate read-only GPT judge scored the four designs on seven criteria, picked the fourth and added pieces from the first two.
   4. Arena burns a lot of tokens, and Rob hasn't used pstack enough to confirm its promise of "fearless parallelism", meaning parallel work without clashes.
4. **An agent understands a project better when it also searches the team's other tools, because the reasons behind code are rarely in the code.** ([3:42](https://www.youtube.com/watch?v=lUhXa8GiXns&t=222s)) <a id="summary-4"></a>
   1. *Background: Agents reach outside tools through MCP, a standard way to connect an AI to other apps, or through command-line programs.*
   2. The why skill finds out why something was built, checking for example Slack discussions, PostHog product data and Sentry error logs, and says how confident it is.
   3. The recall skill is for returning to a project after a week or so: it scans your past agent chats and reports where things stand and what comes next.
   4. Recall can also use why to check tools such as Notion or Linear, since the shared record holds events your own chats missed.
5. **Make the agent build its own repeatable checks, because an app can look as if it works while showing wrong data.** ([5:43](https://www.youtube.com/watch?v=lUhXa8GiXns&t=343s)) <a id="summary-5"></a>
   1. *Background: AI agents are non-deterministic: the same request can give different results, so one good-looking run proves little.*
   2. The interrogate skill has several different models review the same code; it costs many tokens but suits work that needs the strictest quality.
   3. For the test app, the agent wrote 124 unit tests plus a script comparing usage counts with a second, separate counter; across 105 skills none differed by more than one session.
   4. A companion skill updates these checks as the app changes, since they otherwise drift away from what the app really does.
6. **Two small writing skills pay off daily: one removes the signs of AI writing, the other restates a dense answer in plain words.** ([6:59](https://www.youtube.com/watch?v=lUhXa8GiXns&t=419s)) <a id="summary-6"></a>
   1. The unslop skill cuts stock phrases such as "pivotal moment", "crucial" and "delve", along with forced groups of three and "not just X, but Y".
   2. It also bans em dashes (the long dash) entirely; Rob likes them but accepts that readers now take them as a sign of AI.
   3. The bro skill rewrites the agent's last message without jargon, which helps when you are tired from running many agents at once.
7. **A written log of the agent's decisions shows why testing small and auditing at the end beat a detailed plan made up front.** ([7:47](https://www.youtube.com/watch?v=lUhXa8GiXns&t=467s)) <a id="summary-7"></a>
   1. *Background: The show-me-your-work skill records each decision with its reason and evidence in a table; the test build's log had about 60 rows.*
   2. The agent first ran a probe, a tiny script testing the riskiest unknown: it read 934 past chats in 1.6 seconds, proving that skill usage could be counted.
   3. Several design changes were "forced by reality" during building, because a detailed early plan rests on assumptions that only break once you build.
   4. In the final audit a second model caught three false claims, and the on-screen report warns that the "independent" usage counter had been adjusted to match the app.
8. **The core rule is the most impact with the least code, so the agent should delete and simplify before it adds.** ([9:13](https://www.youtube.com/watch?v=lUhXa8GiXns&t=553s)) <a id="summary-8"></a>
   1. The "laziness protocol" prefers deleting code and making the smallest change that solves the problem, because that is easier to maintain later.
   2. New features should be designed as if planned from day one, not bolted on, even if that means removing existing structures first.
   3. Code should have few layers to read through, because people are tired of huge agent-written changes scattered over many modules.
9. **Code that compiles and passes its tests is not proven; someone or something must check the real, running product.** ([10:26](https://www.youtube.com/watch?v=lUhXa8GiXns&t=626s)) <a id="summary-9"></a>
   1. Proof means using the actual app, for example with an agent that controls the computer or with tests that run the whole product from start to finish.
   2. Anything you do by hand repeatedly should become a tool or script, and competing designs should be compared before you commit to one.
   3. Bulk work goes to helper agents so the main agent's limited working memory stays clear, and the agent keeps going, asking only before irreversible steps.
10. **pstack took about twice as long as the same AI model without it and gave a much sturdier app, so use it only where that matters.** ([11:54](https://www.youtube.com/watch?v=lUhXa8GiXns&t=714s)) <a id="summary-10"></a>
    1. *Background: Rob gave the same job to Claude Fable 5.1 with no skills and no planning mode, then compared the two results.*
    2. Rob puts it at one hour against about 30 minutes, though the agent's on-screen log runs from 10:12 to 12:40.
    3. Rob calls the difference in quality substantial but gives no measured comparison of the two apps.
    4. All the checking and parallel agents cost a lot more money, so small design changes and front-end interface work probably don't need it.
