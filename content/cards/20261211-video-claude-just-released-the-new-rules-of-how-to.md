---
title: "Claude Just Released the New Rules of How to Prompt it"
description: "Nate Herk, who makes videos about AI automation, walks through an Anthropic article about the harness: everything wrapped around an AI model, such as instructions, tools, helper agents and limits."
date: "2026-12-09"
tags: ["agent-skills", "agent-trust-and-verification", "model-and-harness-choice", "context-engineering", "harness-engineering", "prompting", "claude-code", "token-cost"]
video_id: "QvQciQvf9Zo"
aliases: ["videos/QvQciQvf9Zo"]
publish: true
---

Nate Herk | AI Automation · 2026-12-09 · 14:05 · [Watch on YouTube](https://www.youtube.com/watch?v=QvQciQvf9Zo)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261211-video-claude-just-released-the-new-rules-of-how-to.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261211-video-claude-just-released-the-new-rules-of-how-to.md)

[![Claude Just Released the New Rules of How to Prompt it](https://i.ytimg.com/vi/QvQciQvf9Zo/hqdefault.jpg)](https://www.youtube.com/watch?v=QvQciQvf9Zo)

## Özet

**Kısaca:** Yapay zekâ otomasyonu üzerine videolar çeken Nate Herk, Anthropic'in harness hakkındaki yazısını anlatıyor. Harness, modelin etrafına kurulan her şey demek: talimatlar, araçlar, yardımcı agent'lar ve sınırlar. Ana sonuç şu: Bu yapının çoğu eski ve daha zayıf modeller için kuruldu, bugün ise sonucu iyileştirmeden Claude'u pahalılaştırıyor. Öneri, Claude'a hedefi, nedenlerini ve işin ne zaman bitmiş sayılacağını söyleyip gerisinin çoğunu silmek.

1. **Model ne kadar akıllıysa o kadar az talimata ihtiyaç duyar; eski modele yarayan bir kurulum yenisini frenleyebilir.** ([0:00](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Anthropic'in kodlama agent'ı Claude Code bir harness'tır; Opus veya Sonnet gibi modeller de onun içindeki motordur. İnsanlar harness'a, modelin zayıf yanlarını kapatmak için kurallar ekler.*
   2. Her modelin tam kararında bir yapı miktarı var: Azı zayıflıkları açıkta bırakır, fazlası modeli kısıtlar. Yeni modellerde bu nokta daha aşağıda.
   3. Anthropic, Claude Code'un kendi yerleşik talimatlarının %80'inden fazlasını sildi ve kodlama testlerinde ölçülebilir bir kayıp görmedi.
   4. Nate her yeni model çıktığında skill'lerini (bir iş için yazılmış, tekrar kullanılan talimat dosyaları) onunla yeniden çalıştırıp sonuçları karşılaştırıyor ve gerekeni düzeltiyor.
2. **Her adımdan sonraki kontrolleri kaldırın, sonda tek ve net bir kontrol bırakın; çünkü yeni Claude modelleri kendi işini zaten kontrol ediyor.** ([2:05](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=125s)) <a id="ozet-2"></a>
   1. *Arka plan: Anthropic bu videodaki maliyetleri, Claude'un müşteri destek taleplerini yanıtladığı küçük ve yapay bir testte ölçtü. Rakamlar yön gösterir; her kurulumda aynısı çıkmaz.*
   2. Claude'a her iade veya üst birime aktarma sonrasında siparişe yeniden bakmasını söylemek, talep başına maliyeti yaklaşık %23 artırdı; sonuçlar iyileşmedi.
   3. Her işlemi ikinci bir modele denetletmek maliyeti yaklaşık %89 artırdı, doğruluğu ise yükseltmedi.
   4. Nate yine de kendi net ölçütlerinize göre son bir kontrolü koruyor, çünkü Claude standardınızı bilemez. "Tekrar kontrol et" gibi muğlak sözler ise sadece token harcatır.
3. **Adımları sıralamak yerine Claude'a ne istediğinizi ve nedenini söyleyin; çoğu zaman daha kısa yolu kendisi bulur.** ([4:31](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=271s)) <a id="ozet-3"></a>
   1. İşe yarayan bağlam şudur: sorun ne, sizin için neden önemli, iyi sonuç neye benzer ve asla ne olmamalı.
   2. Beş adımlı eski bir skill'e yalnızca hedefini vermeyi deneyin: Sabit adımlar artık daha yavaş olabilir ve daha kötü sonuç verebilir; ama bu her skill için geçerli değil.
   3. Claude'dan düşünme sürecini yazmasını istemek de eskidi: Artık işlemler arasında kendiliğinden düşünüyor, Opus 5.5 böyle istekleri reddedebiliyor bile.
4. **Kurulumlar zamanla gereksiz yükle dolar; Anthropic'in ücretsiz denetim komutları eskiyen kısımları sizin için bulur.** ([6:17](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=377s)) <a id="ozet-4"></a>
   1. *Arka plan: Claude Code'da, claude update ile güncelledikten sonra kullanılan komut /doctor prompt-audit. Kendi yazdığınız agent'lar için /claude-api prompt-audit ve /claude-api harness-audit var.*
   2. Anthropic destek testine sekiz kötü kalıp yerleştirdi; denetimlerden sonra talep başına maliyet yaklaşık %23 düştü, doğruluk %99,1'den %99,9'a çıktı.
   3. Nate'in kurulumunda yaklaşık 33 skill açıklaması 500 karakteri aşıyordu; bazı skill'lerin Claude'a hiç görünmemesinin nedeni muhtemelen bu.
   4. Denetim, her oturumda yüklenen talimat dosyası CLAUDE.md'de 100 tek seferlik ders de buldu. Bunların yeri ilgili skill ya da otomatik bir kontrol.
5. **Claude'a yardımcı agent'lar ve genel amaçlı araçlar sunun, ama ne zaman ve nasıl kullanacağına kendisi karar versin.** ([8:21](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=501s)) <a id="ozet-5"></a>
   1. *Arka plan: Sub-agent, ana agent'ın işin bir kısmını devrettiği ve kendi ayrı bağlamıyla çalışan yardımcıdır.*
   2. Bilgi toplama işini uzman bir yardımcıya devretmeye zorlamak talep başına maliyeti yaklaşık %55 artırdı, çünkü Claude çoğu zaman aynı siparişe kendisi de baktı.
   3. Birkaç şirket projesinde, gerektikçe skill kullanan tek bir agent, çoğu zaman önceden belirlenmiş uzman ekibinden daha iyi sonuç verdi.
   4. Büyük bir matematik ispatında 1.000 agent'a mesajlaşma aracı yerine sade, ortak bir veritabanı verildi; Claude görev ve not tablolarını kendisi kurdu.
6. **Claude'a gerçek süre ve token sınırlarını gösterin ama bunları yeterince geniş tutun; planını onlara göre yapıyor ve sınır dar görünürse işi erken bırakıyor.** ([9:17](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=557s)) <a id="ozet-6"></a>
   1. *Arka plan: Token, yapay zekâ kullanımının ölçüldüğü ve ücretlendirildiği küçük metin parçasıdır. Eski modele yeten bir bütçe, daha çok düşünen yeni modele az gelebilir.*
   2. 12 talep için 6.000 token'lık geri sayımla Claude son beş talebin yalnızca %41'ini çözdü; 40.000 token'la hepsini çözdü.
   3. Küçük sınırı zorla uygulayan bir şey yoktu: Claude kendiliğinden durdu ve kimsenin devralmadığı devir notları yazdı.
   4. Geçen süreyi gören Opus 5.5 temposunu ayarlıyor, erken bitirmek için daha çok yardımcıyı paralel çalıştırıyor. Nate'e göre hız, maliyeti artırabilir veya kaliteyi düşürebilir.
7. **Sonuç yüzeysel görünüyorsa yeni talimat veya büyük harfli uyarı eklemeden önce modelin effort ayarını yükseltin.** ([10:50](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=650s)) <a id="ozet-7"></a>
   1. *Arka plan: Effort, Claude'un bir iş için ne kadar çaba harcayacağını belirleyen, orta veya yüksek gibi değerler alan ayardır.*
   2. IMPORTANT, MUST, CRITICAL gibi sözler, talimatlara daha az uyan eski modellerde işe yarıyordu; bugün Claude'u ölçüsüz biçimde fazladan işe itiyor.
   3. "Her talepte ekstra dikkatli ol" cümlesi, Claude'a fazladan bir iade geçmişi kontrolü yaptırdı ve maliyeti yaklaşık %11 artırdı.
   4. Nate'in alışkanlığı önce talimat eklemekti; şimdi iki yolu da birkaç kez deneyip maliyet, hız ve kaliteyi karşılaştırmayı öneriyor.
8. **Adımları yalnızca sıraları gerçekten önemliyse yazın; süreç hiç değişmiyorsa basit bir script, agent'tan daha iyi iş görebilir.** ([12:31](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=751s)) <a id="ozet-8"></a>
   1. Hedefi, nedenlerini ve tamamlanma ölçütlerini verin; Claude bunları karşılayana kadar çalıştığı için ölçütler kontrol görevi de görür.
   2. Tamamen öngörülebilir bir süreçte yapay zekâya serbestlik gerekmez: Bir Python script'i yazın, Claude yalnızca onu çalıştırsın.
   3. Eskiyen kuralları silin; tuttuğunuz her kural için ne zaman ve neden geçerli olduğunu yazın.

## Summary

**In short:** Nate Herk, who makes videos about AI automation, walks through an Anthropic article about the harness: everything wrapped around an AI model, such as instructions, tools, helper agents and limits. The main conclusion is that much of this was built for older, weaker models and now makes Claude cost more without better results. The advice is to give Claude the goal, the reasons and a clear definition of done, and delete most of the rest.

1. **The smarter the model, the less instruction it needs, so a setup that helped an older model can hold a newer one back.** ([0:00](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=0s)) <a id="summary-1"></a>
   1. *Background: Claude Code, Anthropic's coding agent, is a harness, and models such as Opus or Sonnet are the engine inside it. People add rules to a harness to patch a model's weaknesses.*
   2. Each model has a just-right amount of structure: too little leaves its weaknesses unpatched, too much restricts it, and that point moves lower with newer models.
   3. Anthropic removed over 80% of Claude Code's own built-in instructions and measured no loss on its coding tests.
   4. Whenever a new model comes out, Nate reruns his skills (reusable instruction files for a task) on it, compares the results and adjusts them.
2. **Drop the checks after every step and keep one specific check at the end, because newer Claude models already check their own work.** ([2:05](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=125s)) <a id="summary-2"></a>
   1. *Background: Anthropic measured the costs in this video on a small made-up test where Claude handles customer support tickets. The figures show a direction, not what every setup will see.*
   2. Telling Claude to look up an order again after each refund or escalation raised the cost per ticket by about 23%, with no better results.
   3. A second model reviewing every single action raised the cost by about 89% and did not improve accuracy.
   4. Nate would still keep a final check against your own exact criteria, because Claude can't know your standard; vague lines like "double check" just burn tokens.
3. **Tell Claude what you want and why, instead of listing the steps, because it can often find a shorter path by itself.** ([4:31](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=271s)) <a id="summary-3"></a>
   1. Useful context is the problem, why it matters to you, what a good result looks like and what must never happen.
   2. Try giving an old five-step skill only its goal: the fixed steps may now be slower and give a worse result, though not for every skill.
   3. Asking Claude to write out its reasoning is also outdated: it now thinks between actions by itself, and Opus 5.5 may even decline such requests.
4. **Setups collect clutter over time, and Anthropic offers free audit commands that find the outdated parts for you.** ([6:17](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=377s)) <a id="summary-4"></a>
   1. *Background: In Claude Code the command is /doctor prompt-audit, after updating with claude update. For custom-built agents there are /claude-api prompt-audit and /claude-api harness-audit.*
   2. Anthropic planted eight bad patterns in its support test; after the audits, cost per ticket fell about 23% and accuracy rose from 99.1% to 99.9%.
   3. In Nate's setup, about 33 skill descriptions were over 500 characters, which probably explains why some skills were not visible to Claude at all.
   4. It also found 100 one-off lessons in CLAUDE.md, the instruction file loaded every session; these belong in the relevant skill or an automatic check.
5. **Offer Claude helper agents and general tools, but let it decide when and how to use them.** ([8:21](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=501s)) <a id="summary-5"></a>
   1. *Background: A sub-agent is a helper that the main agent hands part of a job to, and it works with its own separate context.*
   2. Forcing Claude to send fact-finding to a specialist helper raised cost per ticket by about 55%, because Claude often looked up the same order anyway.
   3. In several company projects, one agent that loaded skills as needed often did better than a fixed team of specialists.
   4. For a large maths proof, 1,000 agents got a plain shared database instead of a messaging tool, and Claude set up its own tables for assignments and notes.
6. **Show Claude its real time and token limits, but make them big enough, because it plans around them and quits early when they look too small.** ([9:17](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=557s)) <a id="summary-6"></a>
   1. *Background: Tokens are the small pieces of text that AI use is measured and billed in. A budget that fit an older model can be too small for a newer one that thinks more.*
   2. With a 6,000-token countdown for 12 tickets, Claude solved only 41% of the last five; with 40,000 tokens it solved all of them.
   3. Nothing enforced the small limit: Claude stopped by itself and wrote hand-off notes that nobody picked up.
   4. When shown elapsed time, Opus 5.5 paces itself and runs more helpers in parallel to finish sooner, though Nate warns that speed can cost money or quality.
7. **If the work looks shallow, turn up the model's effort setting before you add more instructions or words in capitals.** ([10:50](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=650s)) <a id="summary-7"></a>
   1. *Background: Effort is a setting in Claude, such as medium or high, that controls how hard it works on a task.*
   2. Words like IMPORTANT, MUST or CRITICAL helped older models that followed instructions less well; now they just push Claude into extra work you can't measure.
   3. Adding "be extra careful on every ticket" made Claude run an extra refund-history check and raised the cost by about 11%.
   4. Nate's own habit was to add instructions first; he now suggests running both options a few times and comparing cost, speed and quality.
8. **Prescribe steps only when their order really matters, and if a process never changes, a simple script may do it better than an agent.** ([12:31](https://www.youtube.com/watch?v=QvQciQvf9Zo&t=751s)) <a id="summary-8"></a>
   1. Give the goal, the reasons and completion criteria; the criteria also serve as the check, since Claude keeps working until it meets them.
   2. A fully predictable process needs no AI freedom: write a Python script and let Claude just run it.
   3. Delete outdated rules, and for each one you keep, say when it applies and why.
