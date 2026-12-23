---
title: "Context Engineering for AI Agents: 4 Failure Modes to Avoid"
description: "Martin Keen of IBM explains why AI agents (AI programs that work through a task in many steps) get less reliable as their context window, the text the model can see at once, fills up."
date: "2026-10-15"
tags: ["context-engineering"]
video_id: "BwXremQ-i6I"
aliases: ["videos/BwXremQ-i6I"]
publish: true
---

IBM Technology · 2026-10-15 · 10:20 · [Watch on YouTube](https://www.youtube.com/watch?v=BwXremQ-i6I)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-context-engineering-for-ai-agents-4-failure-modes.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-context-engineering-for-ai-agents-4-failure-modes.md)

[![Context Engineering for AI Agents: 4 Failure Modes to Avoid](https://i.ytimg.com/vi/BwXremQ-i6I/hqdefault.jpg)](https://www.youtube.com/watch?v=BwXremQ-i6I)

## Özet

**Kısaca:** IBM'den Martin Keen, AI agent'ların (bir işi birçok adımda yürüten yapay zekâ programları) context window'u, yani modelin aynı anda görebildiği metin doldukça neden daha az güvenilir hale geldiğini anlatıyor. İşlerin ters gittiği dört durumu ve her birinin çözümünü sıralıyor. Vardığı sonuç: Agent'lar uzun işlerde daha az bilgi tuttuklarında daha başarılı oluyor, bu yüzden çözümlerin hepsi bir şeyleri atmaya dayanıyor.

1. **Modele daha fazla metin vermek onu daha güvenilir yapmıyor, tersine güvenilirliğini düşürüyor.** ([0:00](https://www.youtube.com/watch?v=BwXremQ-i6I&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Context window'lar birkaç bin token'dan (modelin okuduğu kelime parçaları) bir milyona ve ötesine çıktı; bu yüzden agent'ların uzun işlerde daha iyi olması bekleniyordu.*
   2. Önde gelen 18 modeli inceleyen yeni bir araştırmada, context büyüdükçe modellerin hepsinin güvenilirliği düştü.
   3. Araştırmacılar buna context rot (context çürümesi) diyor: Pencerede ne kadar çok token varsa, model her birini o kadar güvensiz kullanıyor.
   4. Context engineering bu soruna çözüm arıyor: Agent'ın her adımında pencereye neyin gireceğine karar vermek.
2. **Agent'ın tuttuğu bilginin çoğu yol boyunca kendi biriktirdikleridir ve hepsi modelin sınırlı dikkati için yarışır.** ([1:38](https://www.youtube.com/watch?v=BwXremQ-i6I&t=98s)) <a id="ozet-2"></a>
   1. *Arka plan: Video boyunca kullanılan örnek, eski bir kod tabanını yeni bir veritabanı sürücüsüne (programın veritabanıyla konuşmasını sağlayan yazılım) taşıyan bir agent.*
   2. Pencerenin başında genel talimatlar, birkaç satırlık görev, agents.md gibi proje talimatları ve her aracın açıklaması bulunur.
   3. Ardından atılan her adımın geçmişi ve muhtemelen en büyük kısım olan araç sonuçları gelir: dosya içerikleri, test çıktıları, hata logları, veritabanı şemaları.
   4. Model, veritabanının satır bulması gibi arama yapmaz; pencere bir milyon token alsa bile sınırlı bir dikkat bütçesi bütün token'lara dağılır.
3. **Agent'ı kendi geçmişi yanıltabilir: Yanlış notlarını gerçek sayar, uzun geçmiş de onu eski adımları tekrarlamaya iter.** ([4:34](https://www.youtube.com/watch?v=BwXremQ-i6I&t=274s)) <a id="ozet-3"></a>
   1. *Arka plan: Örnekteki agent, yeni sürücünün dokümanına üstünkörü bakıp sürücünün başarısız bağlantıları kendiliğinden yeniden denediğini, bu işi yapan eski kodun silinebileceğini not etti. Bu yanlıştı.*
   2. Context poisoning (zehirlenme), pencereye giren bir hatanın gerçek sayılmasıdır; burada agent, sağlam yeniden deneme kodunu dosya dosya siler.
   3. Context distraction (dikkat dağılması), geçmişin büyüklüğünün agent'ı yönlendirmesidir; çünkü dil modeli özünde örüntü devam ettiren bir makinedir.
   4. Yaklaşık bir saatlik çalışmadan sonra geçmiş adımlar eğitimde öğrenilenlere baskın çıkabilir; agent sırada ne olduğunu sormak yerine aynı şeyleri tekrarlar.
4. **Fazla araç agent'ın yanlış seçim yapmasına yol açar, çelişen bilgiler ise onu iki ayrı doğruyla baş başa bırakır.** ([6:00](https://www.youtube.com/watch?v=BwXremQ-i6I&t=360s)) <a id="ozet-4"></a>
   1. *Arka plan: Örnekteki agent; sürüm kontrolü (kod değişikliklerini izleyen sistem), veritabanı konsolu ve iş kaydı (ticket) sistemi gibi birçok araca bağlı.*
   2. Context confusion (kafa karışıklığı) araçlardan doğar: Kullanılsın kullanılmasın her aracın açıklaması pencerede durur ve doğru aracı seçmeyi zorlaştırır.
   3. Bir benchmark'ta model, 46 araç sunulduğunda başaramadığı görevi yalnızca 19 araçla başardı.
   4. Context clash (çatışma), pencerenin kendisiyle çelişmesidir: Agent yeniden deneme notunun yanlış olduğunu fark edip bunu yazar, ama eski not da yerinde kalır.
5. **Agent bir sonucu not etmeden önce onu doğrulayın, uzayan geçmişin yerine de kısa bir özet koyun.** ([7:22](https://www.youtube.com/watch?v=BwXremQ-i6I&t=442s)) <a id="ozet-5"></a>
   1. Zehirlenmeye karşı doğrulama (validate): Sonucu önce gerçek bir şeyle sınayın; hızlı bir bağlantı testi yanlış notu baştan önlerdi.
   2. Dikkat dağılmasına karşı sıkıştırma (compact): Agent uzun geçmişini özetler, tam kaydı atar ve özetten devam eder.
   3. Sıkıştırma bilgi kaybettirir, özetin özeti fotokopinin fotokopisi gibi bozulur; bu yüzden ayrıntıları kalıcı dosyalarda tutup yalnızca gerektiğinde yükleyin.
6. **Agent'a yalnızca işin gerektirdiği araçları verin ve geçerliliğini yitiren bilgiyi silin.** ([8:42](https://www.youtube.com/watch?v=BwXremQ-i6I&t=522s)) <a id="ozet-6"></a>
   1. Kafa karışıklığına karşı seçme (curate): Veritabanı taşımak için 46 araç gerekmez; birkaçını verin, agent gerekirse diğerlerini kendisi alsın.
   2. Çatışmaya karşı budama (prune): Bir bilginin yerine yenisi geldiğinde ikisini birden tutmak yerine eskisini silin.
   3. Daha köklü bir yol, yalnızca işin güncel ve düzeltilmiş durumunu yazarak yeni bir pencere açmak ve hatalı bilgiyi geride bırakmaktır.

## Summary

**In short:** Martin Keen of IBM explains why AI agents (AI programs that work through a task in many steps) get less reliable as their context window, the text the model can see at once, fills up. He describes four ways this goes wrong and one fix for each. His conclusion is that agents do long tasks better when they hold less, so every fix throws something away.

1. **Giving a model more text to work with makes it less reliable, not more.** ([0:00](https://www.youtube.com/watch?v=BwXremQ-i6I&t=0s)) <a id="summary-1"></a>
   1. *Background: Context windows have grown from a few thousand tokens (word pieces a model reads) to a million or more, so people expected agents to get better at long tasks.*
   2. A recent study of 18 leading models found that all of them became less reliable as the context got bigger.
   3. Researchers call this context rot: the more tokens in the window, the less reliably the model uses any of them.
   4. Context engineering is the answer to it: deciding what goes into the window at each step of an agent's run.
2. **Most of what an agent holds is material it piled up along the way, and all of it competes for the model's limited attention.** ([1:38](https://www.youtube.com/watch?v=BwXremQ-i6I&t=98s)) <a id="summary-2"></a>
   1. *Background: The running example is an agent that moves an old code base to a new database driver, the software that lets a program talk to its database.*
   2. The window starts with standing instructions, a task of a few lines, project instructions such as an agents.md file, and a description of every tool.
   3. Then come the history of every step and, probably largest, the tool results: file contents, test output, error logs and database structure listings.
   4. A model doesn't look things up like a database finding a row; a fixed attention budget is spread over every token, even in a million-token window.
3. **An agent's own past can mislead it: it treats its wrong notes as fact, and a long history pulls it into repeating old steps.** ([4:34](https://www.youtube.com/watch?v=BwXremQ-i6I&t=274s)) <a id="summary-3"></a>
   1. *Background: In the example, the agent skimmed the new driver's documentation and noted that the driver retries failed connections by itself, so the old code doing that could go. This was false.*
   2. Context poisoning is a mistake that gets into the window and is then taken as truth; here the agent deletes good retry code in file after file.
   3. Context distraction is when the sheer size of the history steers the agent, because a language model is at heart a machine that continues patterns.
   4. After about an hour of work, its past actions can outweigh what it learned in training, so it repeats them instead of asking what is needed next.
4. **Too many tools make an agent choose badly, and contradictory information leaves it with two versions of the truth.** ([6:00](https://www.youtube.com/watch?v=BwXremQ-i6I&t=360s)) <a id="summary-4"></a>
   1. *Background: The example agent is connected to several tools, such as version control (which tracks code changes), a database console and a ticketing system.*
   2. Context confusion comes from tools: every tool's description sits in the window whether it is used or not, which makes the right one harder to pick.
   3. In one benchmark, a model failed a task when offered 46 tools but passed the same task with only 19.
   4. Context clash is a window that disagrees with itself: the agent notices its retry note was wrong and records that, but the old note stays too.
5. **Check a conclusion before the agent writes it down, and replace a long history with a short summary.** ([7:22](https://www.youtube.com/watch?v=BwXremQ-i6I&t=442s)) <a id="summary-5"></a>
   1. Validate against poisoning: test a conclusion against something real first; one quick connection test would have stopped the false retry note.
   2. Compact against distraction: the agent summarizes its long history, throws away the full log and continues from the summary.
   3. Compacting loses detail, and summaries of summaries drift like a photocopy of a photocopy; so keep details in permanent files and load them only when needed.
6. **Give the agent only the tools the job needs, and delete information once it is out of date.** ([8:42](https://www.youtube.com/watch?v=BwXremQ-i6I&t=522s)) <a id="summary-6"></a>
   1. Curate against confusion: a database migration doesn't need 46 tools, so offer a handful and let the agent fetch others if it needs them.
   2. Prune against clash: when a fact is replaced, delete the old version instead of leaving both in the window.
   3. A stronger option is to open a fresh window that states only the current, corrected state of the job, leaving the bad information behind.
