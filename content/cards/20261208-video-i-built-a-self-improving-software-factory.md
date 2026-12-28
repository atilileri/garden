---
title: "I Built a Self-Improving Software Factory"
description: "Eric Tech, a former senior engineer at Amazon and Microsoft, shows super-board, his free open-source pack of skills (instruction files that AI coding agents such as Claude Code or Codex follow)."
date: "2026-10-07"
tags: ["ai-coding-workflow"]
video_id: "aggJvNZxfKA"
aliases: ["videos/aggJvNZxfKA"]
publish: true
---

Eric Tech · 2026-10-07 · 12:37 · [Watch on YouTube](https://www.youtube.com/watch?v=aggJvNZxfKA)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-i-built-a-self-improving-software-factory.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-i-built-a-self-improving-software-factory.md)

[![I Built a Self-Improving Software Factory](https://i.ytimg.com/vi/aggJvNZxfKA/hqdefault.jpg)](https://www.youtube.com/watch?v=aggJvNZxfKA)

## Özet

**Kısaca:** Amazon ve Microsoft'ta kıdemli mühendislik yapmış olan Eric Tech, ücretsiz ve açık kaynaklı skill paketi super-board'u tanıtıyor (skill: Claude Code veya Codex gibi kod yazan AI agent'larının uyduğu talimat dosyası). Paket, hata raporlarını ve kullanıcı verilerini GitHub'daki bir görev panosunda ticket'a çeviriyor; her ticket'ı ayrı AI agent'ları geliştiriyor, test ediyor ve inceliyor. Ana fikri şu: Her aşamanın kendi uzmanı, denenmiş skill'leri ve kesin güvenlik sınırları varsa agent'lar bir uygulamayı büyük ölçüde kendi başına iyileştirebilir.

1. **Bir uygulamanın hata ve kullanım verileri ticket'lara dönüşür, bir AI agent ekibi de bunları döngü halinde işlerse uygulama kendini sürekli iyileştirebilir.** ([0:00](https://www.youtube.com/watch?v=aggJvNZxfKA&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Sentry bir uygulamadaki hataları, PostHog ise insanların uygulamayı nasıl kullandığını kaydeden bir servis. Pull request, ana koda eklenmeden önce kontrolden geçmeyi bekleyen kod değişikliği önerisi.*
   2. Roller gerçek bir yazılım ekibini taklit ediyor: geliştiren, test eden (QA) ve inceleyen; testi geçemeyen iş geliştirene geri dönüyor.
   3. Agent'lar raporlarını ticket'ın GitHub issue'suna yazıyor; böylece neyin yapıldığını ve nasıl kanıtlandığını herkes görebiliyor.
   4. Bir örnekte aynı satış iki sayfada farklı getiri gösteriyordu; test agent'ı düzeltmenin +%20 verdiğini, eski hesabın ise +%233,33 verdiğini doğruladı.
2. **Kontrol merkezi görev panosu: Agent'lar ticket'ları buradan tek tek alıyor, insan kararı gerektirenler ise size ayrılıyor.** ([2:25](https://www.youtube.com/watch?v=aggJvNZxfKA&t=145s)) <a id="ozet-2"></a>
   1. *Arka plan: Pano, her aşama için bir sütunu olan bir GitHub proje panosu: Backlog, Ready, Building, QA, Review, Done ve Blocked.*
   2. Tüm ilerleme panoda tutuluyor; istediğiniz an durdurabiliyorsunuz, sonraki çalıştırma her kartın bulunduğu sütundan devam ediyor.
   3. İnsan onayı gereken ticket Blocked'a geçiyor; ekranda görünen kendi uygulamasının panosunda 137 ticket birleştirilmiş, bekleyen yok.
   4. Önce ucuz bir model ticket'ı kolay, orta veya zor diye sınıflıyor, sonra uygun model işi yapıyor: varsayılan olarak kolaya Sonnet 5.5, ortaya Opus 5.5.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-33c43ca13ac4433b): Automate the software factory on GitHub Projects: a timer runs the Claude CLI and picks up issues
3. **Geliştirici agent kod yazmadan önce o koda gerçekten ihtiyaç olup olmadığına bakıyor ve kullanacağı araçların gerçek dokümantasyonunu okuyor.** ([3:42](https://www.youtube.com/watch?v=aggJvNZxfKA&t=222s)) <a id="ozet-3"></a>
   1. *Arka plan: Ponytail, agent'ı olabildiğince az kod yazan "tembel bir kıdemli geliştirici" gibi davrandıran popüler bir skill. Context7 ise kod kütüphanelerinin güncel dokümantasyonunu getiren bir skill.*
   2. Agent'lar aynı kodu tekrar tekrar yazmaya yatkın; bu hem dosyaları şişiriyor hem de her fazla satır daha çok token (AI modellerinin ücretlendirdiği metin birimi) harcıyor.
   3. Ponytail sırayla yedi soru soruyor ve ilk uygun cevapta duruyor: Buna gerek var mı, projede zaten var mı, tek satırda olur mu?
   4. Uygulamalar React veya Stripe gibi birçok dış kütüphaneye dayanıyor; önce dokümantasyonu okuyan agent bunları doğru kullanmayı biliyor.
4. **Geliştirici agent yeni özellik, hata düzeltme ve kod iyileştirme için ayrı yöntemler izliyor, işi devretmeden önce de kendi çalışmasını kontrol ediyor.** ([6:03](https://www.youtube.com/watch?v=aggJvNZxfKA&t=363s)) <a id="ozet-4"></a>
   1. *Arka plan: Bu yöntemler, geliştirici Matt Pocock'un skill paketinden geliyor. Konuşmacı bu paketi kanalında GSD, GStack ve Superpowers gibi rakipleriyle karşılaştırmış.*
   2. Pocock'un paketini hafif olduğu, iyi uygulamalara uyduğu ve modelin zaten sahip olduğu yeteneklerden iyi yararlandığı için seçmiş.
   3. Yeni özellikler için "implement", hatalar için "diagnosing-bugs", kod iyileştirmeleri için "codebase-design" skill'i kullanılıyor.
   4. Ardından sonucu doğruluyor, kodu inceliyor, humanizer adlı skill ile anlaşılması zor AI dilini sadeleştiriyor ve yapılanları GitHub issue'suna işliyor.
5. **Ardından ayrı agent'lar değişikliği test edip inceliyor; testler en küçük parçalardan başlıyor, çünkü daha büyük her şey onlara dayanıyor.** ([7:05](https://www.youtube.com/watch?v=aggJvNZxfKA&t=425s)) <a id="ozet-5"></a>
   1. *Arka plan: Unit testler tek tek fonksiyonları, integration ve component testleri parçaların birlikte çalışmasını, end-to-end testler ise uygulamayı tarayıcıda bir kullanıcı gibi gezerek dener.*
   2. Testi en önemli aşama sayıyor: Milyonların kullandığı bir üründe küçük bir özellikteki tek hata bile ciddi bedel ödetebilir.
   3. Playwright gibi araçlarla yapılan tarayıcı testi en son adım, çünkü ekrandaki bileşenler önceden sağlam çalışması gereken fonksiyonları çağırıyor.
   4. Test agent'ı her ticket için doğru test aracını seçiyor; inceleyen agent da birleştirmeden önce kod sorunlarına, gereksiz koda ve yapı bozukluklarına bakıyor.
6. **Bir toplayıcı düzenli aralıklarla yeni sorunlar buluyor ve kaydetmeden önce her birini doğruluyor, ama neyin yapılacağına yine insan karar veriyor.** ([8:59](https://www.youtube.com/watch?v=aggJvNZxfKA&t=539s)) <a id="ozet-6"></a>
   1. *Arka plan: super-collect adlı bu skill döngüyü tamamlıyor ve sistemi "kendini iyileştiren" hale getiriyor.*
   2. Sentry'yi, PostHog'u, GitHub issue'larını, birleştirilmiş pull request'leri ve kodun mimarisini tarıyor; varsayılan olarak son 14 güne bakıyor.
   3. Her bulgu önce doğrulanıyor, sonra sizin onayınızdan geçiyor, ancak ondan sonra Backlog'a ekleniyor; toplayıcı hiçbir kartı kendisi Ready'ye taşımıyor.
   4. Yeni özellik fikirleri de bir beyin fırtınası skill'iyle GitHub issue'suna çevrildikten sonra aynı yoldan girebiliyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-33c43ca13ac4433b): Automate the software factory on GitHub Projects: a timer runs the Claude CLI and picks up issues
7. **Sıradan görünen bir sayfa, tasarım yönünde anlaştıktan sonra bir agent'ın onu birkaç tur boyunca eleştirip düzeltmesiyle iyileştirilebilir.** ([9:22](https://www.youtube.com/watch?v=aggJvNZxfKA&t=562s)) <a id="ozet-7"></a>
   1. *Arka plan: Bu ayrı skill'in adı ui-refine-loop. AI ile yapılan sayfaların yavan ve birbirine benzeyen görünümünü önlemek için hazırlanmış impeccable adlı tasarım skill'ine dayanıyor.*
   2. Sayfayı ve düşük kontrast ya da sıkışık boşluklar gibi gördüğünüz sorunları söylüyorsunuz; o da minimal mi, cesur mu, nasıl bir yön istediğinizi soruyor.
   3. Her tur sorunları buluyor, düzeltiyor, stili ve hareketi ayarlıyor, son rötuşu en sonda yapıyor, ardından kalan sorun var mı diye yeniden bakıyor.
   4. Varsayılan olarak 5 tur çalışıyor; üst üste iki kontrolde ciddi sorun çıkmazsa erken duruyor.
8. **Tek başına çalışan agent'lara dikkatli olmalarını söylemek yetmez; tehlikeli işlemleri engelleyen otomatik güvenlik kontrolleri de gerekir.** ([10:34](https://www.youtube.com/watch?v=aggJvNZxfKA&t=634s)) <a id="ozet-8"></a>
   1. *Arka plan: Bu kontroller birer hook, yani agent bir işlem yapmaya kalktığında kendiliğinden çalışan küçük script'ler.*
   2. Parola dosyalarını okumayı, gizli anahtarları koda yazmayı ve izinli alan dışında dosya silmeyi engelliyorlar; ana branch'e doğrudan push'u engellemek ise isteğe bağlı.
   3. git-sync adlı yardımcı, merge conflict'leri çözüyor, anlaşılır commit mesajları yazıyor ve başkalarının işini ezmeden push ediyor.
   4. Başka hook'lar da projenin README'sini (ana yardım sayfasını) değişikliklere göre güncel tutuyor.
9. **Kurulum üç adım: Paketi yükleyin, kurulum sorularını yanıtlayın, sonra çalıştırıp agent'ların Ready sütununu boşaltmasını bekleyin.** ([11:00](https://www.youtube.com/watch?v=aggJvNZxfKA&t=660s)) <a id="ozet-9"></a>
   1. Kurulum komutu gerekli araçları kontrol ediyor, GitHub'ı ve panoyu bağlıyor, branch'i ve agent'ların tek başına neler yapabileceğini soruyor; Enter önerilen cevabı seçiyor.
   2. Çalıştırınca en fazla üç kadar agent paralel başlıyor ve Ready'deki ticket'ları sırayla bitiriyor.
   3. Uzmanlık içeren skill'lerle çalışan modelin tek başına modelden daha isabetli olduğunu söylüyor, ama bunu gösterdiği grafikte hiç sayı yok.

## Summary

**In short:** Eric Tech, a former senior engineer at Amazon and Microsoft, shows super-board, his free open-source pack of skills (instruction files that AI coding agents such as Claude Code or Codex follow). It turns error reports and user data into tickets on a GitHub task board, and separate AI agents build, test and review each one. His main point is that agents can improve an app largely on their own if each stage has its own specialist, tested skills and hard safety limits.

1. **An app can keep improving itself when its own error and usage data creates the tickets and a team of AI agents works through them in a loop.** ([0:00](https://www.youtube.com/watch?v=aggJvNZxfKA&t=0s)) <a id="summary-1"></a>
   1. *Background: Sentry is a service that records an app's errors, and PostHog records how people use it. A pull request is a proposed code change that waits for checks before it joins the main code.*
   2. The roles copy a real software team: a builder, a tester (QA) and a reviewer; work that fails testing goes back to the builder.
   3. Agents post reports on the ticket's GitHub issue, so any person or agent can see what was done and how it was proven.
   4. In one example, two pages showed different returns for the same sale; the tester confirmed the fix gave +20%, where the old calculation gave +233.33%.
2. **The task board is the control centre: agents pull tickets from it one by one, and anything that needs a human decision is set aside for you.** ([2:25](https://www.youtube.com/watch?v=aggJvNZxfKA&t=145s)) <a id="summary-2"></a>
   1. *Background: The board is a GitHub project board with one column per stage: Backlog, Ready, Building, QA, Review, Done and Blocked.*
   2. The board holds all the progress, so you can stop at any time and the next run continues from each card's column.
   3. A ticket that needs human approval moves to Blocked; the board of his own app shown on screen has 137 merged tickets and none blocked.
   4. A cheap model first grades each ticket easy, medium or hard, then a fitting model does it: by default Sonnet 5.5 for easy, Opus 5.5 for medium.
3. **Before writing any code, the builder agent checks whether the code is needed at all and reads the real documentation of the tools it will use.** ([3:42](https://www.youtube.com/watch?v=aggJvNZxfKA&t=222s)) <a id="summary-3"></a>
   1. *Background: Ponytail is a popular skill that makes the agent act like a "lazy senior developer" who writes as little as possible. Context7 is a skill that fetches up-to-date documentation for code libraries.*
   2. Agents tend to duplicate code, which bloats files and also costs more, because every extra line uses more tokens (the text units AI models charge for).
   3. Ponytail asks seven questions in order and stops at the first yes, such as: is it needed, does it already exist here, can it be one line?
   4. Apps depend on many outside libraries such as React or Stripe, so reading their documentation first means the agent knows how to use them correctly.
4. **The builder follows a different method for new features, bug fixes and code clean-ups, then checks its own work before handing it on.** ([6:03](https://www.youtube.com/watch?v=aggJvNZxfKA&t=363s)) <a id="summary-4"></a>
   1. *Background: The methods come from a skill pack by the developer Matt Pocock. The speaker has compared it on his channel with rival packs such as GSD, GStack and Superpowers.*
   2. He chose Pocock's pack because it is lightweight, follows best practice and makes good use of what the model can already do.
   3. Features use the "implement" skill, bugs use "diagnosing-bugs" and clean-ups use "codebase-design".
   4. It then verifies the result, reviews the code, simplifies hard-to-read AI wording with a skill called humanizer, and records the work on the GitHub issue.
5. **Separate agents then test and review the change, and testing starts with the smallest pieces because everything larger depends on them.** ([7:05](https://www.youtube.com/watch?v=aggJvNZxfKA&t=425s)) <a id="summary-5"></a>
   1. *Background: Unit tests check single functions, integration and component tests check parts working together, and end-to-end tests click through the app in a browser like a user would.*
   2. He calls testing the most important stage: in a product used by millions, one bug in a small feature can have a real cost.
   3. Browser testing with tools like Playwright is the last step, since screen components call functions that must already work.
   4. The tester picks the right testing tool for each ticket; the reviewer then looks for code problems, needless code and poor structure before merging.
6. **A collector finds new problems on a schedule and checks each one before filing it, but a person still decides what gets built.** ([8:59](https://www.youtube.com/watch?v=aggJvNZxfKA&t=539s)) <a id="summary-6"></a>
   1. *Background: This skill is called super-collect, and it is what closes the loop and makes the system "self-improving".*
   2. It reads Sentry, PostHog, GitHub issues, merged pull requests and the code's architecture, covering the last 14 days by default.
   3. Each finding is verified, then confirmed by you, and only then added to the Backlog; the collector never moves a card to Ready itself.
   4. New feature ideas can enter the same way, after a brainstorming skill has turned them into GitHub issues.
7. **A generic-looking page can be improved by having an agent critique it and fix it over several rounds, once you agree on a design direction.** ([9:22](https://www.youtube.com/watch?v=aggJvNZxfKA&t=562s)) <a id="summary-7"></a>
   1. *Background: This separate skill is called ui-refine-loop. It relies on impeccable, a design skill made to avoid the bland, samey look of AI-made pages.*
   2. You name the page and the problems you see, such as low contrast or cramped spacing, and it asks which direction you want, such as minimal or bold.
   3. Each round diagnoses problems, fixes them, adjusts style and motion, and polishes last, then checks again for anything left.
   4. It runs 5 rounds by default and stops early after two checks in a row find no serious problems.
8. **Agents that work alone need automatic safety checks that block dangerous actions, not just instructions asking them to be careful.** ([10:34](https://www.youtube.com/watch?v=aggJvNZxfKA&t=634s)) <a id="summary-8"></a>
   1. *Background: These checks are hooks: small scripts that run by themselves whenever the agent tries to do something.*
   2. They block reading password files, writing secret keys into code and deleting files outside the permitted area; blocking direct pushes to the main branch is optional.
   3. A helper called git-sync resolves merge conflicts, writes clear commit messages and pushes without overwriting others' work.
   4. Other hooks keep the project's README (its main help page) up to date as things change.
9. **Setup takes three steps: install the pack, answer the setup questions, then start the run and let agents empty the Ready column.** ([11:00](https://www.youtube.com/watch?v=aggJvNZxfKA&t=660s)) <a id="summary-9"></a>
   1. The setup command checks the needed tools, connects GitHub and the board, and asks which branch to use and what agents may do alone; Enter accepts the recommended answer.
   2. A run starts several agents in parallel, about three at most, which work through the tickets in Ready.
   3. He says a model with packaged expert skills is more accurate than the model alone, but his chart for this shows no numbers.
