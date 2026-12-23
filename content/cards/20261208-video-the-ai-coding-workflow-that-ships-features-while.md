---
title: "The AI Coding Workflow That Ships Features While You Sleep | Matt Pocock"
description: "A narrator from the channel Hyperautomation Labs sums up a 90-minute workshop by Matt Pocock, a developer and teacher, on getting AI agents to build software features while you are away."
date: "2026-04-27"
tags: ["ai-coding-workflow", "context-engineering"]
video_id: "lbRggFJWhn4"
aliases: ["videos/lbRggFJWhn4"]
publish: true
---

Hyperautomation Labs · 2026-04-27 · 6:46 · [Watch on YouTube](https://www.youtube.com/watch?v=lbRggFJWhn4)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-the-ai-coding-workflow-that-ships-features-while.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-the-ai-coding-workflow-that-ships-features-while.md)

[![The AI Coding Workflow That Ships Features While You Sleep | Matt Pocock](https://i.ytimg.com/vi/lbRggFJWhn4/hqdefault.jpg)](https://www.youtube.com/watch?v=lbRggFJWhn4)

## Özet

**Kısaca:** Hyperautomation Labs kanalının anlatıcısı, yazılımcı ve eğitmen Matt Pocock'un 90 dakikalık workshop'unu özetliyor; konu, siz başında değilken AI agent'lara yazılım özelliği geliştirtmek. Planlamayı gündüz insan yapıyor: fikri sorularla netleştiriyor, sonra her biri test edilebilen küçük işlere bölüyor. Ardından agent'lar bu işleri kendi başlarına, her birini yeni bir oturumda yapıyor; çünkü konuşma uzadıkça AI modellerinin performansı düşüyor.

1. **AI'a verdiğiniz her işi küçük tutun; çünkü model en iyi konuşmanın başında çalışır, konuşma uzadıkça kötüleşir.** ([0:35](https://www.youtube.com/watch?v=lbRggFJWhn4&t=35s)) <a id="ozet-1"></a>
   1. *Arka plan: Modeller metni token denen küçük kelime parçaları hâlinde okur. Context ise modelin o an önünde duran her şeydir: konuşma, kod ve kendi yanıtları.*
   2. Pocock kabaca ilk 100.000 token'a "smart zone" (akıllı bölge) diyor; bu sınırdan sonra eklenen her konuşma ve kod modeli giderek aptallaştırıyor.
   3. Bunun nedeni, modelin her token'ı diğerleriyle birlikte tartması; sürekli yeni takım eklenen bir futbol ligindeki maçlar gibi, bağlantılar hızla çoğalıyor.
   4. Bu yüzden o bölgenin dışına kayan tek bir uzun konuşma yerine, her biri tek işe odaklanan çok sayıda kısa oturum açın.
2. **İnsanın işi planlamak: fikri netleştirmek, sonra da agent'ların kendi başına alıp yapabileceği, çalışan küçük parçalara bölmek.** ([1:37](https://www.youtube.com/watch?v=lbRggFJWhn4&t=97s)) <a id="ozet-2"></a>
   1. *Arka plan: Pocock bu planlama aşamasına "day shift" (gündüz vardiyası) diyor. İlk çıktısı PRD: neyin, kimin için yapılacağını ve neyin başarı sayılacağını anlatan belge.*
   2. Bir Claude Code skill'i (tekrar kullanılabilen talimat seti) sizi kapsam, kullanıcı, başarı ölçütü ve uç durumlar hakkında sıkıştırıyor; böylece daha kod yazılmadan net düşünmek zorunda kalıyorsunuz.
   3. AI önce bütün veritabanını, sonra API'yi, sonra ekranları yapmaya meyilli, yani sona kadar hiçbir şey test edilemiyor; bunun yerine her katmandan geçen ince dilimler isteyin.
   4. Her dilim, kabul kriterleri ve beklemesi gereken işlerle birlikte panoda bir markdown dosyası oluyor; önü açık işleri birden fazla agent aynı anda alabiliyor.
3. **Agent'ların başında kimse olmadan çalışabilmesi için, her işten sonra kendi yaptıklarını otomatik testlerle kontrol edebilmesi gerekir.** ([2:58](https://www.youtube.com/watch?v=lbRggFJWhn4&t=178s)) <a id="ozet-3"></a>
   1. *Arka plan: Pocock bu aşamaya "night shift" (gece vardiyası) ya da AFK modu (klavye başında değilken) diyor. Temelinde test-driven development var: önce testi yazmak, sonra test geçene kadar kodlamak.*
   2. Agent bir döngüde çalışıyor: neyin bittiğini görmek için bütün iş dosyalarını ve son beş commit'i (kaydedilmiş kod değişikliği) okuyor, sonra önü açık ilk işi seçiyor.
   3. Testi yazıyor, test geçene kadar kodluyor, commit edip sıradaki işe geçiyor; test başarısız olursa devam etmeden önce düzeltiyor.
   4. Her işin test edilebilir bir dilim olması bu yüzden önemli: test edecek bir şey yoksa agent kör gibi kod yazıyor.
4. **Her iş için yeni bir oturum açın; çünkü önceki işlerden kalanlar modeli yanıltır.** ([4:06](https://www.youtube.com/watch?v=lbRggFJWhn4&t=246s)) <a id="ozet-4"></a>
   1. Pocock bu kalıntılara "sediment" (tortu) diyor: konuşmada kalan eski context, yanlış yaklaşımlar ve vazgeçilmiş fikirler yüzünden model artık geçersiz olan kararlara dönüp duruyor.
   2. Her oturuma yalnızca iş dosyası veriliyor; agent kodu sıfırdan inceliyor, geliştiriyor, test ediyor, commit ediyor ve oturum kapanıyor.
   3. Ayrı işlerden oluşan bir panonun, çok aşamalı bir planı izleyen tek bir uzun konuşmadan daha iyi sonuç vermesinin nedeni bu.
5. **Kodunuzu agent'ların rahat çalışacağı hâle getirmeye biraz zaman ayırın; çünkü sonraki her oturum bundan yararlanır.** ([5:05](https://www.youtube.com/watch?v=lbRggFJWhn4&t=305s)) <a id="ozet-5"></a>
   1. Servisler arasındaki sınırlar net, adlandırma tutarlı, dosyalar küçük ve tek konulu olduğunda ve testleri kendileri kolayca çalıştırabildiklerinde agent'lar daha iyi iş çıkarıyor.
   2. Claude Code'un projede okuduğu talimat dosyası CLAUDE.md düzenli olmalı ve mimariyi anlatmalı; Pocock'un improve-codebase-architecture skill'i de kodu tarayıp değişiklik öneriyor.
   3. İddiaya göre buna ayrılan 30 dakika, sonraki her oturumu 10 kat verimli kılıyor; video bu sayıyı destekleyen bir ölçüm vermiyor.

## Summary

**In short:** A narrator from the channel Hyperautomation Labs sums up a 90-minute workshop by Matt Pocock, a developer and teacher, on getting AI agents to build software features while you are away. The human plans by day: question the idea, then cut it into small tasks that can each be tested. Agents then work through the tasks alone, each in a fresh session, because AI models get worse as a conversation grows.

1. **Keep each AI task small, because a model works best early in a conversation and gets worse as the conversation grows.** ([0:35](https://www.youtube.com/watch?v=lbRggFJWhn4&t=35s)) <a id="summary-1"></a>
   1. *Background: Models read text in tokens, small pieces of words. The context is everything the model has in front of it: the conversation, the code and its own replies.*
   2. Pocock calls roughly the first 100,000 tokens the "smart zone"; beyond that, added conversation and code make the model progressively dumber.
   3. The reason is that the model weighs each token against the others, so connections pile up fast, like matches in a football league that keeps adding teams.
   4. So replace one long conversation that drifts out of that zone with many short sessions, each focused on one task.
2. **The human's job is planning: make the idea precise, then cut it into small working pieces that agents can pick up on their own.** ([1:37](https://www.youtube.com/watch?v=lbRggFJWhn4&t=97s)) <a id="summary-2"></a>
   1. *Background: Pocock calls this planning phase the "day shift". Its first product is a PRD, a document that says what to build, for whom and what counts as success.*
   2. A Claude Code skill (a reusable set of instructions) questions you hard about scope, users, success and edge cases, which forces you to think clearly before any code exists.
   3. AI tends to build all the database first, then the API, then the screens, so nothing can be tested until the end; ask for thin slices through every layer instead.
   4. Each slice becomes a markdown file on a task board, with acceptance criteria and the tasks it must wait for; several agents can take unblocked ones at once.
3. **Agents can work unattended only if automatic tests let them check their own work after every task.** ([2:58](https://www.youtube.com/watch?v=lbRggFJWhn4&t=178s)) <a id="summary-3"></a>
   1. *Background: Pocock calls this phase the "night shift", or AFK mode (away from keyboard). It relies on test-driven development: writing the test first, then code until the test passes.*
   2. The agent runs a loop: read all the task files and the last five commits (saved code changes), so it knows what is done, then pick the next unblocked task.
   3. It writes a test, codes until the test passes, commits and moves on; if tests fail, it fixes them before continuing.
   4. This is why each task must be a testable slice: without something to test, the agent is "coding blind".
4. **Start a new session for every task, because leftovers from earlier work mislead the model.** ([4:06](https://www.youtube.com/watch?v=lbRggFJWhn4&t=246s)) <a id="summary-4"></a>
   1. Pocock calls these leftovers "sediment": old context, wrong approaches and abandoned ideas that stay in the conversation, so the model keeps returning to decisions that no longer apply.
   2. Each session gets only the task file, then explores the code fresh, implements, tests, commits and ends.
   3. This is why a board of separate tasks works better than one long conversation that follows a plan with many phases.
5. **Spend a little time making your code easy for agents to work in, because every later session benefits.** ([5:05](https://www.youtube.com/watch?v=lbRggFJWhn4&t=305s)) <a id="summary-5"></a>
   1. Agents do better with clear boundaries between services, consistent names, small focused files and tests they can easily run themselves.
   2. A well-structured CLAUDE.md, the instructions file Claude Code reads in a project, should explain the architecture; Pocock's improve-codebase-architecture skill scans the code and suggests changes.
   3. The claim is that 30 minutes of this work makes every future session 10 times more productive; the video gives no measurement behind the number.
