---
title: "Matt Pocock's 3 New Skills Close the AI Coding Loop"
description: "Eric, a former Amazon and Microsoft engineer who runs the Eric Tech channel, explains version 1.3 of Matt Pocock's skills: ready-made instruction files that give AI coding agents such as Claude Code…"
date: "2026-10-20"
tags: ["ai-coding-workflow", "agent-skills"]
video_id: "1MNSJhCGMLY"
aliases: ["videos/1MNSJhCGMLY"]
publish: true
---

Eric Tech · 2026-10-20 · 11:18 · [Watch on YouTube](https://www.youtube.com/watch?v=1MNSJhCGMLY)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-matt-pococks-3-new-skills-close-the-ai-coding-loop.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-matt-pococks-3-new-skills-close-the-ai-coding-loop.md)

[![Matt Pocock's 3 New Skills Close the AI Coding Loop](https://i.ytimg.com/vi/1MNSJhCGMLY/hqdefault.jpg)](https://www.youtube.com/watch?v=1MNSJhCGMLY)

## Özet

**Kısaca:** Eskiden Amazon ve Microsoft'ta mühendislik yapan, Eric Tech kanalının sahibi Eric, Matt Pocock'un skill'lerinin 1.3 sürümünü anlatıyor: bunlar Claude Code gibi yapay zekâ kodlama agent'larına belli bir çalışma düzeni veren hazır talimat dosyaları. Üç yeni komut bu akıştaki boşlukları dolduruyor: /implement-spec bütün bir planı aynı anda çalışan birkaç agent'la kodluyor, /pr değişikliği bir insanın hızla inceleyebileceği şekilde yazıyor, /retro ise geçmiş oturuma bakıp tekrarlanan hataları önlemeye çalışıyor. Vardığı sonuç şu: akış artık fikirden çıkarılan derslere kadar tam bir döngü, ama riskli değişiklikleri ve /retro'nun her önerisini yine bir insan onaylamalı.

1. **Mevcut skill'ler, daha kod yazılmadan belirsiz bir fikri ayrı ayrı test edilebilen küçük işlere dönüştürüyor; çünkü bağlamı daha iyi bilen agent daha az hata yapıyor.** ([0:22](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=22s)) <a id="ozet-1"></a>
   1. *Arka plan: Her skill sırayla çalıştırılan bir komut: /grill-me, /to-spec, /to-tickets, /implement, /code-review. Spec, ne yapılacağını anlatan yazılı plan; ticket ise bu plandan çıkarılan tek bir küçük iş.*
   2. /grill-me size sorular sorarak bağlamı topluyor; /to-spec üzerinde anlaşılanları kod koymadan yazıyor, çünkü plandaki kod proje değiştikçe eskiyor.
   3. /to-tickets planı teknik katmanlara göre değil özelliklere göre (giriş, sepet, ödeme) bölüyor, böylece her parça test edilebiliyor; ticket başına tek agent da çalışma belleğini küçük tutuyor.
   4. /implement önce başarısız olan testi, sonra kodu yazıyor; /code-review ise sonucu temiz bir oturumda, Martin Fowler'ın refactoring kitabından alınan 12 adlandırılmış kod sorununa göre inceliyor.
2. **/implement-spec, işleri agent'a tek tek verme zahmetini ortadan kaldırıyor: yönetici bir agent bunları aynı anda çalışan birkaç yardımcıya dağıtıyor.** ([2:29](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=149s)) <a id="ozet-2"></a>
   1. *Arka plan: Şimdiye kadar plan ticket'lara bölündükten sonra her ticket için ayrı ayrı prompt yazmak, beklemek, kontrol etmek ve oturumu temizlemek gerekiyordu.*
   2. Yönetici agent, bitmemiş başka bir işe bağlı olmayan ticket'ları seçiyor; önü açılan yenilerini de hemen başlatıyor.
   3. Her yardımcı, projenin ayrı bir çalışma kopyası olan kendi worktree'sinde önce testi yazarak ilerliyor; böylece paralel agent'lar birbirinin işini ezmiyor.
   4. Bütün işler tek bir branch'te birleştiriliyor, /code-review ile bir kez inceleniyor, düzeltiliyor ve insan incelemesine hazır hâle getiriliyor.
3. **Eskiden yavaş olan kısım kod yazmaktı; şimdi insan incelemesi, çünkü yapay zekâ dakikalar içinde yığınla değişiklik üretiyor ama bunların çalıştığını göstermiyor.** ([3:38](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=218s)) <a id="ozet-3"></a>
   1. *Arka plan: Pull request, bir özelliğin geliştirilip test edildiği ayrı kod kopyasını canlı sürümle birleştirme isteği. Neyin, neden değiştiğini ve nelere bakılması gerektiğini listeliyor.*
   2. İnceleme hâlâ önemli, çünkü son savunma hattı: buradan kaçan bir hata gerçek müşterilere ulaşıyor.
   3. Yapay zekâ varsayılan olarak yalnızca kısa bir özet ve "Test the login flow" (giriş akışını test et) gibi kutuları işaretlenmemiş bir test planı yazıyor.
   4. Bu yüzden inceleyen kişinin elinde özelliğin çalıştığına dair kanıt olmuyor; birleştirmeden önce uygulamayı açıp kendisi denemek zorunda kalıyor.
4. **/pr üç şeyi göstererek bir değişikliği hızla değerlendirmeyi sağlıyor: neyin değiştiğinin şeması, çalıştığının kanıtı ve bozulursa ne kadar zarar vereceği.** ([5:48](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=348s)) <a id="ozet-4"></a>
   1. Özet, uzun metin yerine bir diyagram; kanıt da somut: geçen testler, bir ekran görüntüsü ya da giriş süresinin 2,4 saniyeden 0,8 saniyeye inmesi gibi bir ölçüm.
   2. "Merge Danger" (birleştirme riski) bölümü, değişikliğin geri alınıp alınamayacağını ve etki alanını yazıyor; küçük ve geri alınabilir olanlar geçebilir, büyük ya da geri alması zor olanlara insan bakmalı.
   3. Skill'i ekibe göre uyarlamak gerekiyor: teknik bilgisi az bir ekip için giriş kodu ve istek sınırı terimleri yerine "ön kapıya bir bekçi koy" gibi sade bir dil kullanılabilir.
5. **/retro bütün oturumu baştan sona okuyup agent'ın çalışma ortamı için değişiklikler öneriyor; böylece agent aynı hataya tekrar tekrar emek harcamıyor.** ([7:24](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=444s)) <a id="ozet-5"></a>
   1. *Arka plan: Yüzlerce ticket'lık uzun bir çalışmada agent aynı soruna defalarca takılıp size haber vermeden token (modelin işlediği, ücreti ödenen metin birimi) tüketebiliyor. AGENTS.md, agent'ın her seferinde yüklediği proje talimat dosyası.*
   2. Bağlam tarafında agent'ın doğru dosyaları ne kadar kolay bulduğuna bakıyor; çok aradıysa AGENTS.md'ye önemli dosyaların ve yerlerinin listesi ekleniyor.
   3. AGENTS.md'de fazla uzun ya da hiçbir şeyi değiştirmeyen bölümleri de arıyor, çünkü bunlar her oturumda agent'ın sınırlı belleğinde yer kaplıyor.
   4. Kurallar tarafında, yasaklı çağrılar ya da yanlış klasör gibi kesin kurallar commit'i (değişikliğin kaydedilmesini) engelleyen otomatik kontrollere dönüşüyor; zevk meselesi olanlar yazılı kod standartlarına giriyor.
6. **/retro'yu ara ara çalıştırın ve her öneriyi kendiniz onaylayın; otomatiğe bağlanırsa projeyi özellik geliştirmekten uzaklaştırıyor.** ([9:23](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=563s)) <a id="ozet-6"></a>
   1. Otomatikleştirmeye karşı uyaran Matt Pocock'un kendisi, çünkü o zaman agent baktığı her şeyde kusur aramaya başlıyor.
   2. İş de özellik geliştirmekten çıkıp projenin kendi düzenini durmadan iyileştirmeye kayıyor.
   3. Her öneri, örneğin AGENTS.md'ye önemli dosyaların yerini eklemek, sizin uygulayacağınız ya da geçeceğiniz bir seçenek.
7. **Skill'ler birlikte bir döngü oluşturuyor: bir oturumdan öğrenilenler sonrakini hızlandırıyor; ancak test, yayına alma ve izleme tarafı hâlâ zayıf.** ([9:52](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=592s)) <a id="ozet-7"></a>
   1. Sıra artık şöyle: /grill-me, /to-spec, /to-tickets, /implement-spec, /code-review, /pr, /retro; sonraki oturum iyileştirilmiş AGENTS.md ile başlıyor.
   2. Eric'in video açıklamasında bağlantısını verdiği ücretsiz web haritası, her skill'i planlamadan bakıma altı aşamaya yerleştiriyor; ne zaman kullanılacağını ve nasıl çalıştığını anlatıyor.
   3. Harita boşlukları da gösteriyor: tarayıcı ya da uçtan uca test, otomatik yayına alma ve canlı uygulamayı izleme için ayrı bir skill yok.

## Summary

**In short:** Eric, a former Amazon and Microsoft engineer who runs the Eric Tech channel, explains version 1.3 of Matt Pocock's skills: ready-made instruction files that give AI coding agents such as Claude Code a fixed way of working. Three new commands fill the gaps in that workflow: /implement-spec builds a whole plan with several agents at once, /pr writes up a change so a human can review it fast, and /retro looks back at a session to stop repeated mistakes. His conclusion is that the workflow is now a full loop from idea to lessons learned, but a human should still approve risky changes and every /retro proposal.

1. **The existing skills turn a vague idea into small, separately testable tasks before any code is written, because an agent with more context makes fewer mistakes.** ([0:22](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=22s)) <a id="summary-1"></a>
   1. *Background: Each skill is a command you run in order: /grill-me, /to-spec, /to-tickets, /implement, /code-review. A spec is a written plan of what to build; a ticket is one small task cut from it.*
   2. /grill-me questions you to collect context, and /to-spec writes down what was agreed, without code, because code in a plan goes stale as the project changes.
   3. /to-tickets splits the plan by feature (login, cart, payment), not by technical layer, so each piece can be tested; one agent per ticket keeps its working memory small.
   4. /implement writes a failing test before the code, then /code-review checks the result in a fresh session, using 12 named code problems from Martin Fowler's refactoring book.
2. **/implement-spec removes the chore of feeding tasks to the agent one by one: a lead agent hands them to several helpers working at the same time.** ([2:29](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=149s)) <a id="summary-2"></a>
   1. *Background: Until now, after the plan was split into tickets, you had to type a prompt, wait, check and clear the session for every single ticket.*
   2. The lead agent picks tickets that don't depend on unfinished ones, and starts the next ones as soon as they are unblocked.
   3. Each helper builds test-first in its own worktree, a separate working copy of the project, so parallel agents don't overwrite each other.
   4. All work is merged into one branch, reviewed once with /code-review, fixed, and left as a change ready for human review.
3. **Writing code used to be the slow part; now human review is, because AI produces big batches of changes in minutes without showing that they work.** ([3:38](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=218s)) <a id="summary-3"></a>
   1. *Background: A pull request is a request to merge a separate copy of the code, where a feature was built and tested, into the live version. It lists what changed, why, and what to check.*
   2. Review still matters because it is the last line of defence: a bug that gets past it reaches real customers.
   3. By default, AI writes only a short summary and a test plan whose boxes are left unticked, such as "Test the login flow".
   4. So the reviewer has no evidence the feature works and must run the app and test it by hand before merging.
4. **/pr makes a change quick to judge by showing three things: a picture of what changed, proof that it works, and how bad it would be if it broke.** ([5:48](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=348s)) <a id="summary-4"></a>
   1. The summary is a diagram instead of blocks of text, and the evidence is concrete: passing tests, a screenshot, or a measurement such as login time falling from 2.4 to 0.8 seconds.
   2. The "Merge Danger" section says whether the change can be undone and how much it would affect; small, reversible changes can go through, big or hard-to-undo ones need a human check.
   3. The skill is meant to be adapted: a less technical team can have it say "put a guard at the front door" instead of naming the login code and request limits.
5. **/retro reads back through a whole session and proposes changes to the agent's setup, so it stops wasting effort on the same mistake.** ([7:24](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=444s)) <a id="summary-5"></a>
   1. *Background: On a long run with hundreds of tickets, an agent can hit the same problem again and again, using up paid tokens (the units of text a model processes) without telling you. AGENTS.md is the project instruction file an agent loads every time.*
   2. For context, it checks how easily the agent found the right files; if it searched a lot, a list of key files and their locations goes into AGENTS.md.
   3. It also looks for parts of AGENTS.md that are too long or change nothing, since they take up the agent's limited memory in every session.
   4. For guardrails, fixed rules such as banned calls or wrong folders become automatic checks that block a commit (saving the change); matters of taste go into written coding standards.
6. **Run /retro from time to time and approve each proposal yourself; left on autopilot, it pulls the project away from building features.** ([9:23](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=563s)) <a id="summary-6"></a>
   1. Matt Pocock himself warns against automating it, because the agent then starts nitpicking everything it looks at.
   2. The work then shifts from building features to endlessly improving the project's own setup.
   3. Each proposal, such as adding key-file pointers to AGENTS.md, is a choice for you to apply or skip.
7. **Together the skills form a loop: what one session teaches makes the next one faster, though testing, release and monitoring are still only thinly covered.** ([9:52](https://www.youtube.com/watch?v=1MNSJhCGMLY&t=592s)) <a id="summary-7"></a>
   1. The order is now /grill-me, /to-spec, /to-tickets, /implement-spec, /code-review, /pr, /retro; the next session starts with the improved AGENTS.md.
   2. Eric's free web map, linked in the video description, places every skill in six stages from planning to maintenance, with when to use each and how it works.
   3. The map also marks gaps: no separate skill for browser or end-to-end testing, for automated release, or for monitoring the live app.
