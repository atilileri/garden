---
title: "Pstack: How a Cursor Engineer Ships Code With AI"
description: "Eric, a former Amazon and Microsoft engineer who makes videos on AI coding, reviews pstack: a free pack of skills (instruction files an AI coding agent loads when needed) by Lauren Tan, an engineer a…"
date: "2026-10-15"
tags: ["agent-skills", "ai-coding-workflow"]
video_id: "4wBVuj2an8E"
aliases: ["videos/4wBVuj2an8E"]
publish: true
---

Eric Tech · 2026-10-15 · 14:56 · [Watch on YouTube](https://www.youtube.com/watch?v=4wBVuj2an8E)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-pstack-how-a-cursor-engineer-ships-code-with-ai.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-pstack-how-a-cursor-engineer-ships-code-with-ai.md)

[![Pstack: How a Cursor Engineer Ships Code With AI](https://i.ytimg.com/vi/4wBVuj2an8E/hqdefault.jpg)](https://www.youtube.com/watch?v=4wBVuj2an8E)

## Özet

**Kısaca:** Amazon ve Microsoft'ta çalışmış, yapay zekâyla kodlama videoları çeken Eric, pstack'i inceliyor: SpaceX ve Cursor mühendisi, React çekirdek ekibi üyesi Lauren Tan'in ücretsiz skill paketi (skill: kodlama ajanının gerektiğinde yüklediği talimat dosyası). Eric'e göre paket mevcut kodu iyileştirmede, birkaç modelin tasarımını karşılaştırmada ve uygulamanın çalıştığını kanıtlamada güçlü. Sıfırdan proje planlamada zayıf, yayın sonrası için ise hiçbir şey sunmuyor; bu yüzden Eric kendi iş akışına yalnızca birkaç fikrini alıyor.

1. **Pstack, kıdemli bir mühendisin planlamadan merge'e kadar bütün çalışma biçimini bir yapay zekâ ajanının izleyebileceği hâle getiriyor.** ([0:00](https://www.youtube.com/watch?v=4wBVuj2an8E&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Pstack, yapay zekâlı kod editörü Cursor için bir eklenti olarak çıktı; Claude Code için ayrı bir uyarlaması da var.*
   2. Üç katmanı var: iş akışları (adımların sırası), skill'ler (tek tek görevler) ve ilkeler (kod yazma kuralları).
   3. Eric, skill'leri yazılım işinin altı aşamasına ayırıyor: planlama, tasarım, geliştirme, test, yayına alma ve bakım.
2. **Planlama skill'leri mevcut kodu anlamaya ve değiştirmeye yarıyor, ama sıfırdan uygulama geliştirmeye pek uygun değil.** ([0:57](https://www.youtube.com/watch?v=4wBVuj2an8E&t=57s)) <a id="ozet-2"></a>
   1. how kodun nasıl çalıştığını anlatıyor, why neden öyle yazıldığını kodun geçmişinde arıyor, teach ise ikisini sade bir anlatımda birleştiriyor.
   2. Büyük geçişler gibi işlerde figure-it-out küçük görevlere bölünmüş özel bir plan çıkarıyor, show-me-your-work da her kararı bir dosyaya yazıyor.
   3. Ne yapmak istediğinizi soran bir skill yok; Eric bu yüzden yeni projelerde iki başka paketi, Matt Pocock'ınkini ve Superpowers'ı tercih ediyor.
3. **Kod yazılmadan önce birkaç yapay zekâ modeli ayrı ayrı tasarım öneriyor, en iyi yanları tek tasarımda birleştiriliyor.** ([2:10](https://www.youtube.com/watch?v=4wBVuj2an8E&t=130s)) <a id="ozet-3"></a>
   1. architect önce tipleri, yani verinin ve fonksiyonların biçimini taslak olarak çıkarıyor; bu sırada kod dosyası hâlâ boş.
   2. Ardından arena, Opus, GPT veya Grok gibi farklı modellere rakip sürümler hazırlatıyor; interrogate da bunları modellere değerlendirtip tek raporda topluyor.
   3. Eric'e göre incelediği diğer paketlerden asıl farkı bu; onlar çoğunlukla tek bir modele dayanıyor.
4. **Pstack'in önce testi yazma yöntemi hızlı hata düzeltmelerine uygun; yeni özelliklerde ve katı ekiplerde başka paketler daha iyi.** ([3:16](https://www.youtube.com/watch?v=4wBVuj2an8E&t=196s)) <a id="ozet-4"></a>
   1. *Arka plan: Test güdümlü geliştirme (TDD), önce başarısız olan bir test, sonra da onu geçirmeye yetecek kadar kod yazmak demek.*
   2. Pstack'in tdd skill'i tek bir başarısız test yazıp hatayı düzeltiyor; test kötü olacaksa atlıyor, bu da test etmesi zor eski kodlara uyuyor.
   3. Eric genelde Matt Pocock'ın sürümünü en iyi buluyor, çünkü nerenin test edileceğini önce sizinle kararlaştırıyor; istisna tanımayan Superpowers ise katı ekiplere uygun.
   4. Ayrı bir skill katı TypeScript (tipli JavaScript) kuralları uyguluyor; böylece yapay zekâ her şeye denetimi kapatan any tipini veremiyor.
5. **Yapay zekânın yazdığı kodu kaydetmeden önce temizleyin ve gereksiz yorumları silin; çünkü yapay zekâ kodun kendisi yerine yoruma inanabiliyor.** ([4:15](https://www.youtube.com/watch?v=4wBVuj2an8E&t=255s)) <a id="ozet-5"></a>
   1. *Arka plan: Diff, üzerinde çalıştığınız kod ile ana sürüm arasındaki değişikliklerin listesi.*
   2. deslop, diff'te yapay zekâya özgü kalabalığı arıyor: fazladan yorumlar, tuhaf hata yakalama blokları, eksik tipler ve iç içe geçmiş koşullar.
   3. Kodun davranışını aynı tutması gerekiyor; sonunda da bir ila üç cümlelik bir özet veriyor.
   4. Yorum fonksiyonun A döndürdüğünü söylerken kod B döndürüyorsa yapay zekâ yoruma uyabiliyor; no-comments bu riski ortadan kaldırıyor.
6. **Uygulamanın gerçekten çalıştığını kanıtlamak için ajana onu başlatmayı, kullanıcı gibi kullanmayı ve kanıt toplamayı bir kez öğretin.** ([5:33](https://www.youtube.com/watch?v=4wBVuj2an8E&t=333s)) <a id="ozet-6"></a>
   1. *Arka plan: Tek tek fonksiyonların testi uygulamanın bütününün çalıştığını göstermez; uçtan uca testler gösterir, ama çalışan bir sunucu, veritabanı ve sonrasında temizlik ister.*
   2. create-verification-skill projeyi okuyup başlatma, sorun teşhisi, kullanıcı adımları, ekran görüntüsü ve video gibi kanıtlar ile temizliği kapsayan, tekrar kullanılabilir bir skill yazıyor.
   3. Her özellik için ayrı dosya tutuyor ve işlediklerini görmek için kendi adımlarını baştan sona bir kez çalıştırıyor.
   4. Ardından swarm, kontrolü örneğin sayfa sayfa birçok ajana paralel dağıtıyor ve sonuçları tek raporda birleştiriyor.
7. **Merge etmeden önce değişikliğinizi birkaç yapay zekâ modeline bozdurmaya çalışın, sonra daha sade koda zorlayan sert bir inceleme yapın.** ([7:23](https://www.youtube.com/watch?v=4wBVuj2an8E&t=443s)) <a id="ozet-7"></a>
   1. Tasarım aşamasında da kullanılan interrogate, diff'i farklı modellere verip hangi durumlarda bozulacağını bulmalarını istiyor.
   2. thermo-nuclear-code-quality-review, örneğin 1.000 satırı aşıp büyümeye devam eden dosyalara bakarak yapıyı denetliyor ve büyük sadeleştirmeler arıyor.
   3. İki skill yalnızca haritada görünüyor: blast-radius bir değişikliğin neleri bozabileceğini buluyor, benchmark-checklist hız ölçümlerinin mantıklı olup olmadığını denetliyor.
8. **Pstack bir değişikliğe merge edilene kadar eşlik ediyor, sonra duruyor: yayına alma, geri alma ve izleme için hiçbir şeyi yok.** ([8:18](https://www.youtube.com/watch?v=4wBVuj2an8E&t=498s)) <a id="ozet-8"></a>
   1. *Arka plan: Pull request, ana sürüme eklenmeden önce başkalarının incelediği kod değişikliği önerisi.*
   2. Skill'leri pull request'i inceleyenler için düzenliyor, merge edilene kadar izliyor, çakışmaları çözüyor, inceleme yorumlarını listeliyor ve başarısız otomatik kontrolleri düzeltiyor.
   3. Eric, her ekibin kendi tarzı olduğu için pull request skill'ini kendinize göre uyarlamanızı öneriyor.
   4. Bakım için kendi paketi Super Board'u kullanıyor; oradaki super-collect hata raporlarını, kullanıcı kayıplarını ve GitHub issue'larını yeni görevlere çeviriyor.
9. **Kodlama kurallarını yalnızca gerektiğinde yüklenen ayrı dosyalarda tutun; tek büyük talimat dosyası her mesajda token harcar.** ([11:52](https://www.youtube.com/watch?v=4wBVuj2an8E&t=712s)) <a id="ozet-9"></a>
   1. *Arka plan: Sistem prompt'u, yapay zekânın her mesajla birlikte okuduğu sabit metin; token ise işlediği ve ücretini ödediğiniz metin birimi.*
   2. Pstack her ilkeyi ayrı bir skill yapıyor, bir dizin de hangisinin ne zaman kullanılacağını söylüyor; böylece ilgisiz kurallar araya girmiyor.
   3. Hangi skill'in gerektiğini bilmiyorsanız sorunu poteto-mode'a anlatıyorsunuz, doğru olanı o seçiyor.
   4. Eric en çok, projeler arasında geçiş yapınca nerede kaldığınızı toparlayan recall'u seviyor; diğer yardımcılar kurulum, yazı ve pstack'in kendisini geliştirmek için.
10. **Art arda düzeltmeler işe yaramıyorsa durup arkalarındaki varsayımı sorgulayın; veriyi de imkânsız durumlar oluşamayacak biçimde tanımlayın.** ([13:08](https://www.youtube.com/watch?v=4wBVuj2an8E&t=788s)) <a id="ozet-10"></a>
    1. *Arka plan: Eric'in kendi paketi Super Board'a ekleyeceği iki pstack ilkesi bunlar.*
    2. attack-the-premise, aynı varsayıma dayanan iki düzeltme başarısız olunca devreye giriyor; ajanın doğru yolda olup olmadığını sorarak döngüyü kırıyor.
    3. type-system-discipline, kodu denetleyen derleyicinin çelişkileri reddetmesini sağlıyor; örneğin bir ödeme aynı anda hem ödenmiş hem beklemede olamıyor.

## Summary

**In short:** Eric, a former Amazon and Microsoft engineer who makes videos on AI coding, reviews pstack: a free pack of skills (instruction files an AI coding agent loads when needed) by Lauren Tan, an engineer at SpaceX and Cursor and a React core team member. He finds it strong at improving existing code, comparing designs from several AI models and proving that an app works. It is weak at planning new projects and has nothing for the time after release, so he takes only a few of its ideas into his own workflow.

1. **Pstack packages one senior engineer's whole way of working, from planning to merging, so that an AI agent can follow it.** ([0:00](https://www.youtube.com/watch?v=4wBVuj2an8E&t=0s)) <a id="summary-1"></a>
   1. *Background: Pstack began as a plugin for Cursor, an AI code editor; a separate port exists for Claude Code.*
   2. It has three layers: workflows (the order of steps), skills (single tasks) and principles (rules for writing code).
   3. Eric sorts the skills into six stages of software work: plan, design, build, test, deploy and maintain.
2. **The planning skills help you understand and change existing code, but they are a poor fit for starting an app from scratch.** ([0:57](https://www.youtube.com/watch?v=4wBVuj2an8E&t=57s)) <a id="summary-2"></a>
   1. how explains how code works, why searches its history for the reason it was written that way, and teach combines both into a simple explanation.
   2. For big jobs such as migrations, figure-it-out makes a custom plan split into smaller tasks, and show-me-your-work logs every decision in a file.
   3. No skill interviews you about what to build, so for new projects Eric prefers two other skill packs, Matt Pocock's and Superpowers.
3. **Before any code is written, several AI models each propose a design, and the best parts are merged into one.** ([2:10](https://www.youtube.com/watch?v=4wBVuj2an8E&t=130s)) <a id="summary-3"></a>
   1. architect first sketches the types, meaning the shape of the data and of the functions, while the code file is still empty.
   2. arena then has different models, such as Opus, GPT or Grok, build rival versions, and interrogate has models judge them into one report.
   3. Eric sees this as the main difference from other packs he has reviewed, which mostly rely on a single model.
4. **Pstack's way of writing the test before the code suits quick bug fixes, while other packs do better on new features and strict teams.** ([3:16](https://www.youtube.com/watch?v=4wBVuj2an8E&t=196s)) <a id="summary-4"></a>
   1. *Background: Test-driven development (TDD) means writing a test that fails first, then just enough code to make it pass.*
   2. Pstack's tdd skill writes one failing test and fixes the bug, but skips the test if it would be a bad one, which also suits old, hard-to-test code.
   3. Eric rates Matt Pocock's version best overall because it agrees with you where to test first; Superpowers allows no exceptions, which fits strict teams.
   4. A separate skill enforces strict TypeScript (JavaScript with types) rules, so the AI can't label everything any, the type that switches checking off.
5. **Clean up AI-written code before saving it, and delete needless comments, because an AI may believe a comment over the code itself.** ([4:15](https://www.youtube.com/watch?v=4wBVuj2an8E&t=255s)) <a id="summary-5"></a>
   1. *Background: A diff is the list of changes between your working copy of the code and the main version.*
   2. deslop scans the diff for typical AI clutter: extra comments, odd error handling, missing types and deeply nested conditions.
   3. It must keep the code's behavior the same, and it ends with a summary of one to three sentences.
   4. If a comment says a function returns A but the code returns B, the AI may go by the comment; no-comments removes that risk.
6. **To prove an app really works, teach the agent once how to start it, use it like a user and collect evidence.** ([5:33](https://www.youtube.com/watch?v=4wBVuj2an8E&t=333s)) <a id="summary-6"></a>
   1. *Background: Tests of single functions don't show that the whole app works; end-to-end tests do, but they need a running server, a database and cleanup afterwards.*
   2. create-verification-skill reads the project and writes a reusable skill covering launch, diagnosis, user actions, evidence such as screenshots and video, and cleanup.
   3. It keeps one file per feature and runs its own steps once from start to finish to check that they work.
   4. swarm then splits the checking among many agents in parallel, for example by page, and merges their results into one report.
7. **Before merging, have several AI models try to break your change, then run a harsh review that pushes for simpler code.** ([7:23](https://www.youtube.com/watch?v=4wBVuj2an8E&t=443s)) <a id="summary-7"></a>
   1. interrogate, the same skill used in the design stage, gives the diff to different models and asks them to find ways it fails.
   2. thermo-nuclear-code-quality-review audits the structure, for example files that keep growing past 1,000 lines, and looks for big simplifications.
   3. Two more skills appear only on the map: blast-radius finds what a change could break, and benchmark-checklist sanity-checks speed numbers.
8. **Pstack guides a change until it is merged, then stops: it has nothing for release, rollback or monitoring.** ([8:18](https://www.youtube.com/watch?v=4wBVuj2an8E&t=498s)) <a id="summary-8"></a>
   1. *Background: A pull request is a proposed code change that others review before it is merged into the main version.*
   2. Its skills tidy the pull request for reviewers, watch it until it merges, resolve conflicts with teammates' changes, list review comments and fix failing automatic checks.
   3. Eric advises adapting the pull request skill, since every team has its own style.
   4. For maintenance he uses his own pack, Super Board, whose super-collect skill turns error reports, user drop-offs and GitHub issues into new tasks.
9. **Keep coding rules in separate files that load only when needed, because one big instruction file costs tokens on every message.** ([11:52](https://www.youtube.com/watch?v=4wBVuj2an8E&t=712s)) <a id="summary-9"></a>
   1. *Background: A system prompt is the standing text an AI reads with every message; tokens are the units of text it processes and you pay for.*
   2. Pstack makes each principle its own skill, with an index that says when to use it, so irrelevant rules stay out of the way.
   3. If you don't know which skill you need, describe the problem to poteto-mode and it picks the right one.
   4. Eric especially likes recall, which rebuilds what you were doing after you switch between projects; other helpers cover setup, writing and improving pstack itself.
10. **When repeated fixes fail, stop fixing and question the assumption behind them; and define data so that impossible states can't exist.** ([13:08](https://www.youtube.com/watch?v=4wBVuj2an8E&t=788s)) <a id="summary-10"></a>
    1. *Background: These are the two pstack principles Eric is adding to his own Super Board pack.*
    2. attack-the-premise applies once two fixes built on the same assumption have failed; it breaks the loop by asking whether the agent is on the right track.
    3. type-system-discipline makes the compiler, the tool that checks the code, reject contradictions, such as a payment that is both paid and pending.
