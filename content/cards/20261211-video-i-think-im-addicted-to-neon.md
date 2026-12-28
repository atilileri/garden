---
title: "I think I'm addicted to Neon"
description: "Theo, a developer and YouTuber who builds T3 Code (an app for working with AI coding agents), explains why Google's Gemini 4 Neon model now writes much of the code he merges."
date: "2026-12-09"
tags: ["model-and-harness-choice", "agent-trust-and-verification", "context-engineering", "gemini", "performance-optimization", "long-running-agents", "t3-code"]
video_id: "fpjDwg-1ATA"
aliases: ["videos/fpjDwg-1ATA"]
publish: true
---

Theo - t3․gg · 2026-12-09 · 13:30 · [Watch on YouTube](https://www.youtube.com/watch?v=fpjDwg-1ATA)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261211-video-i-think-im-addicted-to-neon.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261211-video-i-think-im-addicted-to-neon.md)

[![I think I'm addicted to Neon](https://i.ytimg.com/vi/fpjDwg-1ATA/hqdefault.jpg)](https://www.youtube.com/watch?v=fpjDwg-1ATA)

## Özet

**Kısaca:** AI kodlama agent'larıyla çalışmaya yarayan T3 Code uygulamasını geliştiren yazılımcı ve YouTuber Theo, birleştirdiği kodun büyük bölümünü neden artık Google'ın Gemini 4 Neon modelinin yazdığını anlatıyor. Vardığı ana sonuç şu: Neon, yazılımı hızlandırmaya yönelik uzun ve inat isteyen işlerde Anthropic'in Claude modellerini, yani Opus ve Fable'ı geçiyor. Zayıf yanları ise daha özensiz kod yazması, yavaş yanıt vermesi ve araya başka iş girince dikkatinin dağılması.

1. **Theo önceki Gemini modellerini kodlamada büyük ölçüde işe yaramaz buluyordu, ama artık her hafta birleştirdiği kod değişikliklerinin yarısından fazlasını Neon yazıyor.** ([0:00](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Pull request, projeye eklenmeden önce incelenen bir kod değişikliği önerisidir.*
   2. T3 Code grafiğine göre Neon, kullanmaya başlamasının üzerinden üç hafta bile geçmeden son haftada birleştirilen pull request'lerin %52,9'una ulaşmış.
   3. Ruby on Rails web framework'ünün yaratıcısı DHH, aylık 200 dolarlık Gemini aboneliğine bir milyon dolar değer biçiyor; bu, 4-5 programcının yıllık maliyeti.
   4. DHH ekranda görünen bir paylaşımında zayıf yanları da sayıyor: Neon arayüz tasarımında Fable'dan çok daha kötü ve worktree (projenin ayrı çalışma kopyaları) kullanmayı bilmiyor.
2. **Neon, çıktığından beri T3 Code'a diğer bütün modellerin toplamından daha fazla kod ekledi.** ([2:43](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=163s)) <a id="ozet-2"></a>
   1. 18 Kasım-7 Aralık arasında Neon'un birleştirilen kodu yaklaşık 87.000 satır; Fable'ınki yaklaşık 30.000, Opus'unki 13.000.
   2. Bu dönemde modellerin T3 Code için ürettiği metnin %78,4'ü Neon'dan geldi; birleştirilen pull request'lerdeki payı ise %41,7, çünkü değişiklikleri çok daha büyük.
   3. Theo'ya göre Neon çoğu işte Opus ve Fable'dan biraz iyi ya da biraz kötü; asıl farkı performans işlerinde yaratıyor.
3. **Uygulamanın ağ üzerinden alıp gönderdiği veriyi yarıya indirmesi istenen Neon, bunu yaklaşık üç saatte %69 azalttı.** ([3:12](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=192s)) <a id="ozet-3"></a>
   1. *Arka plan: Theo tek bir talimat verdi: swarm (paralel çalışan çok sayıda AI agent) kullan, trafiği %50 azaltmayı hedefle ve ilerledikçe pull request aç.*
   2. Azalma, sıkıştırılmış uzak oturumlarda %69,1 (352,5 KB'den 109,1 KB'ye), sıkıştırılmamış masaüstü oturumlarında %76,9 oldu.
   3. Gerekirse hepsini kolayca reddedebilsin diye ortak etiketli 16 pull request açtı; Theo biraz düzeltmeden sonra işi birleştirdi ve uygulama artık daha hızlı hissettiriyor.
   4. Üstelik Neon yavaş yanıt veriyor ve cache'i (önceden işlenmiş metnin yeniden kullanılması) OpenAI ve Anthropic modellerine göre 100 kata kadar daha sık ıskalıyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-WAgDpy3XecM-7): While planning, ai-flow finds a goal it can measure and sets a target that sounds impossible

4. **Kazanç, koda dokunmadan önce verinin gerçekte nereye gittiğini ölçmekten geldi.** ([5:14](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=314s)) <a id="ozet-4"></a>
   1. Agent'lar önce bütün ağ yollarını çıkarıp bir skor tablosu kurdu; sıkıştırılmış uzak trafiğin %73,6'sının konuşmaları açmaktan ve sayfalar arasında gezinmekten geldiği görüldü.
   2. Asıl kazanç israfı kesmekten geldi: Uygulama, ekranda zaten gizlenen içeriği gönderiyor, akan yanıtın her yeni parçasında da bütün metni baştan yolluyordu.
   3. Theo, Neon'un raporlarını açık ve özlü buluyor: Neyin, nerede, ne etkiyle değiştiğini, Claude ve OpenAI modellerinde gördüğü laf kalabalığı ve gösterişli kelimeler olmadan yazıyor.
5. **Neon tek bir sorun üzerinde sabaha kadar çalışabiliyor, ama aynı konuşmaya başka istekler karışınca işi erken bırakma ihtimali artıyor.** ([6:48](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=408s)) <a id="ozet-5"></a>
   1. Bu pull request'lere gelen inceleme yorumlarını düzelttiği bir çalışma akşam 10 civarında başladı ve sabah 5'ten sonra hâlâ sürüyordu.
   2. Theo'nun çözümü, ana konuşmayı tek işe ayırmak; ölçümleri ve kod incelemelerini ayrı konuşmalarda yapıp buraya yalnızca geri bildirimi taşımak.
   3. Trafik işini bir Claude modelinin de başarabileceğini kabul ediyor; bu tür optimizasyonda Neon'a daha çok güvendiği için hiç denememiş.
6. **Claude modelleri hesap limitlerini neredeyse tükettikten sonra, işe yaramayan otomatik testlerin dev temizliğini Neon tamamladı.** ([8:32](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=512s)) <a id="ozet-6"></a>
   1. *Arka plan: Otomatik testler kodun hâlâ çalıştığını denetler. Değersiz olanlar gerçek hata yakalamadan her sürümü yavaşlatır ve rastgele başarısız olur.*
   2. Ekimdeki ilk temizlikte yaklaşık 259.000 satır silinmişti; katkı verenler zayıf testler eklemeyi sürdürünce bu ikincisinde yaklaşık 424.000 satır silindi.
   3. İşe Fable başladı, üç saat sonra Opus agent'ları devreye girdi; ama yedi Claude hesabının limiti bir günden kısa sürede neredeyse bitince Theo Neon'a geçti.
   4. Neon işi yaklaşık bir buçuk saatte bitirdi; Theo onu daha hızlı, daha titiz ve token açısından daha tutumlu buluyor, ancak gerçek hata yakalayan dokuz test geri eklendi.
7. **Mobil uygulamada konuşmaların daha hızlı açılması işinde Opus %8'de, Fable %30'da kalırken Neon %86'ya ulaştı.** ([10:42](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=642s)) <a id="ozet-7"></a>
   1. Hedef %50'ydi. Fable yaklaşık %20'ye, daha cesur olması istenince %30'a ulaştı ve fazlasının mümkün olmadığını söyledi; Neon ise 12 saat çalıştı.
   2. Önce uygulamayı ölçebileceği bir ortam kurdu, sonra 20 milisaniyeden uzun süren her şeyin üzerine gitti; ekrandaki ölçümler iPhone, iPad ve Android'de %56-83 azalma gösteriyor.
   3. Ortaya yaklaşık 38.000 satırlık tek bir değişiklik çıktı; Neon bunu küçük parçalara bölüyor ve bir kısmı için yeni uygulama sürümü gerekiyor.
8. **Neon'a uçuk bir hız hedefi verin, sonra yazdığı kodu başka bir modele temizletin.** ([12:10](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=730s)) <a id="ozet-8"></a>
   1. Kod kalitesi Anthropic'in gerisinde, ama çalışan bir sürüm kanıttır: "Mümkün değil" diyen modele bunu gösterip daha temiz ve güvenilir halini isteyebilirsiniz.
   2. Önerisi, önem verdiğiniz bir kod tabanını açıp Neon'a %50 ya da 20 kat hızlanma gibi keyfi bir hedefe ulaşana kadar durmamasını söylemek.
   3. Kullanıcıları hızı az da olsa önemseyen herkesin Gemini aboneliği alması ya da token'a para vermesi gerektiğini düşünüyor; gerçek kodda böyle kazançları başka hiçbir modelde görmemiş.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-WAgDpy3XecM-7): While planning, ai-flow finds a goal it can measure and sets a target that sounds impossible

## Summary

**In short:** Theo, a developer and YouTuber who builds T3 Code (an app for working with AI coding agents), explains why Google's Gemini 4 Neon model now writes much of the code he merges. His main conclusion is that Neon beats Anthropic's Claude models, Opus and Fable, at long, stubborn work on making software faster. Its weak spots are sloppier code, slow responses and losing focus when interrupted.

1. **Theo found earlier Gemini models mostly useless for coding, but Neon now writes over half of the code changes he merges each week.** ([0:00](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=0s)) <a id="summary-1"></a>
   1. *Background: A pull request is a proposed code change that gets reviewed before it is merged into a project.*
   2. His chart for T3 Code shows Neon at 52.9% of merged pull requests in the latest week, less than three weeks after he started using it.
   3. DHH, the creator of the Ruby on Rails web framework, values his $200-a-month Gemini plan at a million dollars, the yearly cost of 4 to 5 programmers.
   4. DHH also lists weaknesses in a post shown on screen: Neon is much worse than Fable at interface design and doesn't know how to use worktrees (separate working copies of a project).
2. **Since its release, Neon has added more code to T3 Code than all the other models combined.** ([2:43](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=163s)) <a id="summary-2"></a>
   1. From Nov 18 to Dec 7 it added about 87,000 merged lines, against about 30,000 from Fable and 13,000 from Opus.
   2. Neon produced 78.4% of the text his models generated for T3 Code in that period, but 41.7% of merged pull requests, because its changes are much larger.
   3. He rates it slightly better or slightly worse than Opus and Fable at most tasks; performance work is where it stands out.
3. **Asked to halve the data his app sends and receives over the network, Neon cut it by 69% in about three hours.** ([3:12](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=192s)) <a id="summary-3"></a>
   1. *Background: Theo gave one instruction: use a swarm (many AI agents working in parallel), aim for 50% less traffic, and open pull requests along the way.*
   2. The cut was 69.1% on compressed remote sessions (352.5 KB to 109.1 KB) and 76.9% on uncompressed desktop sessions.
   3. It opened 16 pull requests with a shared label so he could easily reject them all; after some refinement he merged the work, and the app feels faster.
   4. It managed this although it responds slowly and misses its cache (reuse of text it already processed) up to 100 times more often than OpenAI and Anthropic models.
4. **The savings came from measuring where the data really went before changing any code.** ([5:14](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=314s)) <a id="summary-4"></a>
   1. Agents first mapped every network path and built a scoreboard, which showed that opening and paging through conversations caused 73.6% of compressed remote traffic.
   2. The big wins were removing waste: the app sent content the screen hides anyway, and resent the whole text with every new piece of a streaming reply.
   3. Theo finds Neon's reports clear and concise, listing what changed, where and with what effect, without the padding or showy vocabulary he sees in Claude and OpenAI models.
5. **Neon can work through the night on one problem, but side requests in the same conversation make it more likely to stop early.** ([6:48](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=408s)) <a id="summary-5"></a>
   1. One follow-up run, fixing review comments on those pull requests, started around 10 p.m. and was still going after 5 a.m.
   2. His workaround is to keep the main conversation on a single task and do benchmarks and code reviews in separate ones, passing only the feedback back.
   3. He admits a Claude model might also have managed the traffic work: he never tried one, because he trusts Neon more for this kind of optimization.
6. **Neon finished a huge cleanup of useless automated tests after the Claude models had nearly used up his account limits.** ([8:32](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=512s)) <a id="summary-6"></a>
   1. *Background: Automated tests check that code still works. Low-value ones slow every release and fail at random without catching real bugs.*
   2. A first purge in October deleted about 259,000 lines; new contributors kept adding weak tests, so this second one deleted about 424,000.
   3. Fable started the job and Opus agents joined after three hours, but it nearly drained his seven Claude accounts in under a day, so he switched to Neon.
   4. Neon finished in about an hour and a half; he calls it faster, more thorough and cheaper in tokens, though nine tests that caught real bugs had to be restored.
7. **On making the mobile app open conversations faster, Neon reached 86% where Opus stopped at 8% and Fable at 30%.** ([10:42](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=642s)) <a id="summary-7"></a>
   1. The goal was 50%. Fable got about 20%, reached 30% when told to be bolder, then said more wasn't feasible; Neon ran for 12 hours.
   2. It first built a setup that could measure the app, then went after anything slower than 20 milliseconds; on-screen benchmarks show 56% to 83% cuts across iPhone, iPad and Android.
   3. The result was one change of about 38,000 lines, so Neon is splitting it into smaller ones, and part of it still needs a new app release.
8. **Give Neon an extreme speed target, then let another model clean up the code it writes.** ([12:10](https://www.youtube.com/watch?v=fpjDwg-1ATA&t=730s)) <a id="summary-8"></a>
   1. Its code quality is below Anthropic's, but a working version is proof: show it to a model that says "not possible" and ask for a cleaner, more reliable one.
   2. He advises opening a codebase that matters and telling Neon not to stop until it hits an arbitrary number, such as 50% or 20 times faster.
   3. He thinks anyone whose users notice speed even slightly should get a Gemini plan or pay for tokens, as no other model has given him such gains in real code.
