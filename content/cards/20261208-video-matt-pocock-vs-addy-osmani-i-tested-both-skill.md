---
title: "Matt Pocock vs Addy Osmani: I Tested Both Skill Packs"
description: "The Gray Cat, a YouTube channel about AI coding, built the same app feature twice with Claude, using two public packs of skills (ready-made instruction files for AI coding agents) by the well-known w…"
date: "2026-08-27"
tags: ["agent-skills", "ai-coding-workflow", "agent-trust-and-verification", "skill-packs", "spec-driven-development", "token-cost", "code-review"]
video_id: "IDQs0VBL5UY"
aliases: ["videos/IDQs0VBL5UY"]
publish: true
---

The Gray Cat · 2026-08-27 · 14:33 · [Watch on YouTube](https://www.youtube.com/watch?v=IDQs0VBL5UY)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-matt-pocock-vs-addy-osmani-i-tested-both-skill.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-matt-pocock-vs-addy-osmani-i-tested-both-skill.md)

[![Matt Pocock vs Addy Osmani: I Tested Both Skill Packs](https://i.ytimg.com/vi/IDQs0VBL5UY/hqdefault.jpg)](https://www.youtube.com/watch?v=IDQs0VBL5UY)

## Özet

**Kısaca:** Yapay zekâyla kodlama üzerine bir YouTube kanalı olan The Gray Cat, aynı uygulama özelliğini Claude ile iki kez geliştiriyor; bunun için tanınmış web geliştiricileri Matt Pocock ile Addy Osmani'nin herkese açık skill paketlerini (yapay zekâ kodlama ajanları için hazır talimat dosyaları) kullanıyor. Pocock'un en ağır yolu emeği planlamaya, Osmani'ninki incelemeye harcıyor; yine de ikisinin de maliyeti yaklaşık 87 dolar ve ikisi de eksik bırakıyor. Sonuç: hiçbiri, işi küçük aşamalara bölüp her aşamadan sonra uygulamayı bizzat tıklayarak denemenin yerini tutmuyor.

1. **İki paket de aynı özelliği, aynı başlangıç kodunu ve aynı yapay zekâ modelini aldı; bu yüzden iki çalışma biçimi karşılaştırılabiliyor, ama birer deneme kesin bir ölçüm değil, yalnızca bir ipucu.** ([0:00](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Denemede kullanılan The Gray Cut, konuşma videolarındaki sessizlikleri ve kötü çekimleri kesen bir uygulama. Şimdiye kadar ne söylendiğini bilmek için yazılı metne ihtiyaç duyuyordu.*
   2. Yeni özellik metinsiz temizlikti: uygulama görüntüdeki konuşmayı yazıya dökecek ve hangi cümlelerin tekrar çekim olduğunu kendisi bulacaktı.
   3. İki denemede de orta efor düzeyinde Claude Opus 5, aynı dondurulmuş commit, aynı görüntüler ve aynı iş takip aracı (Beads) kullanıldı.
   4. Paketlerin yalnızca spesifikasyondan bitmiş koda giden kısmı denendi; ikisi de bundan çok daha fazlasını kapsıyor.
2. **Pocock'un en ağır yolu, kod yazılmadan önce bütün açık soruları çözüyor; Osmani'ninki ise bilindik aşamaları izliyor ve emeğin çoğunu incelemeye harcıyor.** ([1:45](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=105s)) <a id="ozet-2"></a>
   1. *Arka plan: Pocock'un en ağır yolu Wayfinder adlı bir skill; tek bir yapay zekâ oturumuna sığmayacak kadar büyük ve belirsiz işler için tasarlanmış. Sunucu onu bilerek seçti, sonradan da bu özellik için fazla ağır kaldığını söyledi.*
   2. Wayfinder çok sayıda soru soruyor, sonra yanıtları spesifikasyon yazan bir skill'e ve onu ticket'lara bölen bir başkasına devrediyor; kodlama ancak ondan sonra başlıyor.
   3. Osmani'nin paketi spec, plan, build, test, review ve ship aşamalarından geçiyor; her aşamanın bir komutu var.
   4. Pocock'un paketinde daha çok skill (24'e karşı 35) ve GitHub yıldızı (89 bine karşı yaklaşık 229 bin) var; Osmani'nin skill'leri ise daha uzun: ortalama 694 kelimeye karşı 1.947.
3. **Derin planlama, daha kod yazılmadan gerçek soruları ve gerçek hataları ortaya çıkardı.** ([3:22](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=202s)) <a id="ozet-3"></a>
   1. *Arka plan: Wayfinder'ın kendine özgü terimleri var. "Fog" (sis), geleceğini bildiğiniz ama henüz yanıtlayamadığınız sorular; "map" (harita) ise hedefi, alınan kararları ve kalan sisi tutan tek bir büyük iş kaydı.*
   2. Haritanın altındaki her ticket tek bir soru; yanıtlandıkça sis dağılıyor ve sonunda kodlamaya giden yol açılıyor.
   3. Wayfinder gerçek görüntüler istedi, ardından mevcut kodun nasıl çalıştığını ve metin olmadığında ne yapılacağını araştırmak için iki ajan görevlendirdi.
   4. Uygulamanın kelime listesini çevrimiçi yazıya dökme servisi ElevenLabs'e hiç iletmediğini, bu yüzden özel kelimelerin yanlış anlaşıldığını buldu.
4. **Buna rağmen 102 dakikalık ve 34,9 milyon token'lık planlama en bariz hatayı kaçırdı: RUN düğmesi çalışmıyordu.** ([4:54](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=294s)) <a id="ozet-4"></a>
   1. Bitmiş uygulamaya görüntüler bırakıldığında RUN gri kaldı; çünkü uygulama hâlâ bir metin bekliyordu, oysa özelliğin amacı tam da bu zorunluluğu kaldırmaktı.
   2. Sonraki değerlendirme, sekiz ticket'tan ikisinin kodu ve geçen testleri olduğu hâlde kullanıcının bunlara ulaşamadığını, yine de tamamlandı diye kapatıldıklarını gösterdi.
   3. Bunlardan biri transkript düzenlemeydi; uygulamada bunun için hiçbir ekran yoktu.
5. **Osmani'nin paketi yeni terimler öğrenmeyi gerektirmedi ve yaklaşık 66 dakikalık geliştirmenin ardından çalışan bir uygulama çıkardı; RUN düğmesi de baştan beri çalışıyordu.** ([5:59](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=359s)) <a id="ozet-5"></a>
   1. *Arka plan: Sunucu iki denemeye de kendi yöntemini ekledi: ana yapay zekâ oturumu orkestratör oldu ve ticket'ları subagent'lara, yani yan yana çalışabilen yardımcı oturumlara dağıttı. Paketler bunu önermiyor, ama zaman kazandırdı.*
   2. Baştaki soruları Pocock'unkilere çok benziyordu: tekrarlanan cümleler ne kadar sıkı ayıklansın, üretilen metin düzenlenebilir olsun mu gibi.
   3. Önce ölçüm yaptı: gerçek görüntüler üzerindeki bir tarama, tekrar çekimleri yakalama eşiğini belirledi; önceki tahmin üç tanesini kaçıracaktı.
   4. Bu noktada aynı sonuç çok daha kısa sürede alınmış gibiydi, ama iş akışının yalnızca yarısı çalıştırılmıştı.
6. **Sonrasında kodu denetlemek, yazmaktan daha pahalıya geldi: 42 milyona karşı yaklaşık 45 milyon token.** ([7:45](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=465s)) <a id="ozet-6"></a>
   1. *Arka plan: Geriye test, review ve ship aşamaları kalmıştı; ship, yayından önceki son kontrol.*
   2. Test aşaması 411.000 token harcayıp hiçbir şeyi değiştirmedi; çünkü koddan önce test yazmak için tasarlanmış, testleri ise build aşaması zaten yazmıştı.
   3. Review işi yaklaşık üç kez reddetti; pakette otomatik döngü olmadığı için sunucu düzeltmeleri elle istemek zorunda kaldı.
   4. Sunucuya göre hafif planlama Opus 5'e uygun; ancak ekranda gösterilen Anthropic rehberi, eklenen doğrulama talimatlarının modeli gereğinden fazla kontrole ve token israfına ittiğini de söylüyor.
7. **İki deneme neredeyse aynı fiyata çıktı (87,25 ve 86,46 dolar), ama bu parayla farklı şeyler alındı.** ([9:24](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=564s)) <a id="ozet-7"></a>
   1. *Arka plan: Fiyatlar, token'lar kullandıkça öde yöntemiyle alınsaydı ödenecek tutarı gösteriyor.*
   2. Pocock denemesi 107,7 milyon token, 13 subagent ve 290 aktif dakika harcadı, kısmen tek bir uzun konuşmayı tekrar tekrar okuduğu için; Osmani'ninki 93,8 milyon, 33 ve 198.
   3. Pocock sürümü daha çok şey kurdu ama bazılarını yarım bıraktı: söz verilen satır içi düzenleme yoktu, yanlış anlaşılan kelimeler düzeltilemiyordu.
   4. Osmani sürümü daha az şey kurup daha çok hata durumunu test etti, olası veri kaybını ve çökmeleri yakaladı; yine de elle incelenecek öğeler ekranda hiç görünmedi.
8. **Planlayıcılar, inceleyiciler ve birim testleri yalnızca koda bakıyor; birinin yine de uygulamayı tıklayarak gezmesi ve söz verilen her özelliğin yerinde olduğunu doğrulaması gerekiyor.** ([11:16](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=676s)) <a id="ozet-8"></a>
   1. Planlama, uygulamanın Python motoru ile Swift arayüzü arasındaki bağlantıyı denetlemedi; oradaki bir hata gözden kaçabilirdi.
   2. Tekrarlanan inceleme kodu daha güvenli kıldı ve birçok uç durumu yakaladı, ama her düğmenin çalıştığını gösteremez.
   3. Sunucuya göre her biri planlanıp geliştirilen ve sıradakine geçmeden denetlenen küçük adımlar daha iyi sonuç verir, metin düzenleyici de çalışırdı.
9. **Tek bir paket seçmek şart değil: günlük işlerde hafif planlama ile sıkı bir inceleme kullanın, ağır planlama yolunu büyük ve belirsiz özelliklere saklayın.** ([12:32](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=752s)) <a id="ozet-9"></a>
   1. *Arka plan: Sunucunun günlük tercihi, Pocock'un daha hafif skill'i grill-with-docs; burada yapay zekâ planı netleştirmek için sizi sorguya çekiyor ve bir yandan da belgeleri yazıyor. Bunu, OpenAI'ın kodlama ajanı Codex'in işte özellikle kusur aradığı bir incelemeyle birleştiriyor.*
   2. Wayfinder ancak büyük ve belirsiz bir özellik ile araştırmaya ayıracak zaman varsa değer; o zaman da iş, her biri doğrulanan aşamalara bölünmeli.
   3. Osmani'nin gücü öngörülebilir süreci: review ve ship aşamaları, mevcut metni sessizce silen hata gibi muhtemelen fark edilmeyecek kusurları buldu.
   4. Diğer öneriler: Pocock'un en önemli beş bulguyu web sayfası olarak sunan mimari incelemesi ve Osmani'nin çekişmeli kontrol ile güvenlik skill'leri.

## Summary

**In short:** The Gray Cat, a YouTube channel about AI coding, built the same app feature twice with Claude, using two public packs of skills (ready-made instruction files for AI coding agents) by the well-known web developers Matt Pocock and Addy Osmani. Pocock's heaviest route put its effort into planning and Osmani's put it into review, yet each run would cost about $87 and each left gaps. The conclusion: neither replaces splitting the work into small phases and clicking through the app yourself after each one.

1. **Both packs got the same feature, starting code and AI model, so the two ways of working can be compared, though one run each is evidence and not a benchmark.** ([0:00](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=0s)) <a id="summary-1"></a>
   1. *Background: The test app, The Gray Cut, cleans up talking-head videos by cutting silences and bad takes. Until now it needed the written script to know what was being said.*
   2. The new feature was cleanup without a script: the app must transcribe the footage and work out by itself which sentences are repeated takes.
   3. Both runs used Claude Opus 5 at medium effort, one frozen commit, the same footage and the same issue tracker, Beads.
   4. Only the part of each pack that goes from specification to finished code was tested; both packs cover much more.
2. **Pocock's heaviest route settles every open question before any code is written, while Osmani's follows the familiar stages and spends most of its effort on review.** ([1:45](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=105s)) <a id="summary-2"></a>
   1. *Background: Pocock's heaviest route is a skill called Wayfinder, meant for work too big and unclear for one AI session. The presenter picked it on purpose and later called it overkill for this feature.*
   2. Wayfinder asks many questions, then hands its answers to one skill that writes a spec and another that splits it into tickets; only then does coding start.
   3. Osmani's pack goes through spec, plan, build, test, review and ship, with one command for each stage.
   4. Pocock's pack has more skills (35 against 24) and GitHub stars (about 229K against 89K), but Osmani's skills are longer, averaging 1,947 words against 694.
3. **Deep planning did turn up real questions and real bugs before any code was written.** ([3:22](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=202s)) <a id="summary-3"></a>
   1. *Background: Wayfinder has its own vocabulary. "Fog" is the set of questions you know are coming but can't answer yet, and the "map" is one large issue that holds the goal, the decisions made and the fog that is left.*
   2. Each ticket under the map is one question, and answering it clears some fog until the path to coding is straight.
   3. Wayfinder asked for real footage, then sent two research agents to study how the existing code works and how to handle missing scripts.
   4. It found that the app never passed its vocabulary list to ElevenLabs, the online transcription service, so special words were misheard.
4. **Even so, 102 minutes and 34.9 million tokens of planning missed the most obvious fault: the RUN button did not work.** ([4:54](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=294s)) <a id="summary-4"></a>
   1. When footage was dropped into the finished app, RUN stayed greyed out because the app was still waiting for a script, the very thing the feature removed.
   2. A later evaluation found that two of eight tickets had code and passing tests but could not be reached by a user, yet were closed as done.
   3. One of them was transcript editing, which had no screen in the app at all.
5. **Osmani's pack needed no new vocabulary and produced a working app after about 66 minutes of building, with the RUN button fine from the start.** ([5:59](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=359s)) <a id="summary-5"></a>
   1. *Background: In both runs the presenter added their own method: one main AI session acted as orchestrator and handed tickets to subagents, which are helper sessions that can work side by side. Neither pack prescribes this, but it saved time.*
   2. Its early questions felt much like Pocock's, such as how aggressively to remove repeated sentences and whether the generated script should be editable.
   3. It measured first: a pass over the real footage set the threshold for spotting repeated takes, where the earlier guess would have missed three.
   4. At this point it looked like the same result for far less time, but only half of the workflow had been run.
6. **Checking the code then cost more than writing it: about 45 million tokens against 42 million.** ([7:45](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=465s)) <a id="summary-6"></a>
   1. *Background: The remaining stages were test, review and ship, where ship is a last check before release.*
   2. The test stage used 411,000 tokens and changed nothing, because it is meant for writing tests before code and the build had already written them.
   3. Review rejected the work about three times, and the presenter had to ask for fixes by hand because the pack has no automatic loop.
   4. The presenter thinks light planning suits Opus 5, but Anthropic's guide, shown on screen, also says added verification instructions make it over-check and waste tokens.
7. **The two runs ended at almost the same price, $87.25 and $86.46, but they bought different things.** ([9:24](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=564s)) <a id="summary-7"></a>
   1. *Background: The prices are what the tokens would cost if paid per use.*
   2. Pocock's run used 107.7 million tokens, 13 subagents and 290 active minutes, partly because it kept rereading one long conversation; Osmani's used 93.8 million, 33 and 198.
   3. Pocock's version built more but left parts unfinished: the promised inline editing was missing, so misheard words could not be corrected.
   4. Osmani's version built less and tested more failure cases, catching possible data loss and crashes, yet its items for manual review never appeared on screen.
8. **Planners, reviewers and unit tests only look at the code, so someone still has to click through the app and confirm that each promised feature is there.** ([11:16](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=676s)) <a id="summary-8"></a>
   1. Planning did not check the link between the app's Python engine and its Swift interface, so a fault there could go unseen.
   2. Repeated review made the code safer and caught many edge cases, but it cannot show that every button works.
   3. The presenter thinks smaller steps, each planned, built and checked before the next, would have worked better and delivered a working text editor.
9. **You don't have to choose one pack: use light planning plus a strict review for daily work, and keep the heavy planning route for large, vague features.** ([12:32](https://www.youtube.com/watch?v=IDQs0VBL5UY&t=752s)) <a id="summary-9"></a>
   1. *Background: The presenter's daily choice is Pocock's lighter skill, grill-with-docs, in which the AI interviews you to sharpen a plan and writes documentation as it goes. They pair it with a review by Codex, OpenAI's coding agent, which is told to look for faults in the work.*
   2. Wayfinder is worth it only with a big unclear feature and time for research, and then split into phases that are each verified.
   3. Osmani's strength is a predictable process whose review and ship stages found bugs likely to go unnoticed, such as one that silently deleted an existing script.
   4. Other picks: Pocock's architecture review, which lists its top five findings as a web page, and Osmani's skills for adversarial checks and security.
