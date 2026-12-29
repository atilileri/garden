---
title: "Getting the most out of Opus 5.5 in Claude and Claude Code"
description: "Addy Osmani, on the claude.dev blog, explains how to work with Opus 5.5, an Anthropic model that works longer on its own, reports plainly and thinks before every reply."
date: "2026-09-22"
tags: ["prompting", "claude-code", "claude", "ai-coding-workflow", "agent-delegation", "subagents", "long-running-agents", "verification"]
publish: true
---

Addy Osmani · claude.dev Blog · 2026-09-22 · [Read the page](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261229-web-getting-the-most-out-of-opus-5-5-in-claude-and.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261229-web-getting-the-most-out-of-opus-5-5-in-claude-and.md)

## Özet

**Kısaca:** Addy Osmani, claude.dev blogunda Opus 5.5 ile nasıl çalışılacağını anlatıyor: Anthropic'in bu modeli tek başına daha uzun süre çalışıyor, ne yaptığını açıkça söylüyor ve her yanıttan önce düşünüyor. Ana tavsiye şu: İşin tamamını net bir bitiş çizgisiyle ver, ne zaman durup sorması gerektiğini söyle, iş bitince de önce senden ne beklediğine bak. İddialar Anthropic'in kendi testlerine ve ilk deneyen kullanıcılara dayanıyor; yazıda neredeyse hiç rakam yok.

1. **İşin tamamını tek mesajda, net bir bitiş çizgisiyle ver; modele "iyi düşün" diyen satırları da sil.** <a id="ozet-1"></a>
   1. *Arka plan: Effort, modelin yanıt vermeden önce ne kadar düşüneceğini belirleyen Claude Code ayarı.*
   2. En büyük ilerlemesi çok adımlı işlerde; "testler geçiyor" gibi bir bitiş çizgisi, işin ne zaman bittiğini anlamasını sağlıyor.
   3. Zaten her seferinde düşünüyor ve miktarını kendisi ayarlıyor; bir sohbet ürünündeki testte "dikkatli düşün" satırı silinince yanıtlar daha erken başladı, kalitede belirgin düşüş olmadı.
   4. Unuttuğun bir şey olursa çalışırken yazıp ekle; işler artık daha uzun sürdüğü için baştan başlamak daha pahalı.
2. **Tasarım işlerinde istemediğin stilleri tek tek yaz; "sıradan görünmesin" gibi genel bir istek, bir varsayılanın yerine başka bir varsayılan getiriyor.** <a id="ozet-2"></a>
   1. Tasarım yönü verilmezse model birkaç varsayılan stile dönüyor.
   2. Örnek prompt krem rengi arka planı, başlıklardaki italik vurgu kelimelerini, "01 / 02 / 03" bölüm etiketlerini, monospace etiketleri ve hap biçimli butonları yasaklıyor.
   3. Bunların yerine ne seçtiğine bak; onu da beğenmezsen listeye ekleyip yeniden iste.
3. **Modelin ne zaman devam edeceğini, ne zaman durup soracağını yazılı hale getir; çünkü uzun işlerde bazen sırf rapor vermek için duruyor.** <a id="ozet-3"></a>
   1. *Arka plan: CLAUDE.md, Claude Code'un bir projede okuduğu kalıcı talimat dosyası.*
   2. Gereksiz duruşlara örnek: sıradaki adımı söyleyip atmayan bir özet, devam etme teklifi ya da işi engellemeyen bir seçenek listesi.
   3. Önerilen kural: Girdi gerekmiyorsa devam et; yalnızca tıkandığında ya da veri silmeden, force-push yapmadan veya repo dışında bir şey değiştirmeden önce dur.
   4. Yıkıcı komutlarda izin sorularını da açık tut; daha az duruş, riskli bir adımı yakalamak için daha az fırsat demek.
4. **Büyük denetim ve taşıma işlerini yardımcı ajanlara böldür, getirdikleri kanıtları kontrol ettir ve görev listesini bir dosyada tuttur.** <a id="ozet-4"></a>
   1. *Arka plan: Subagent, ana ajanın işin bir parçası için başlattığı ayrı bir yardımcı ajan. Context window ise modelin aynı anda tutabildiği sınırlı metin miktarı.*
   2. Örnekte her servis ayrı bir subagent'a veriliyor, her raporun kanıtı kontrol ediliyor ve iş tek tabloyla bitiyor: servis, etkilenmiş mi, kanıt.
   3. İlk deneyenler, uzun denetim ve taşıma işlerinde paralel subagent'ları çok az gözetimle modele yönettirdi.
   4. Context window dolunca Claude Code eski mesajları özetliyor; TASKS.md içindeki liste bundan etkilenmiyor ve geriye ne kaldığını gösteriyor.
5. **İş bitince önce senden ne beklediğini oku; sonra kodu ona incelet ve doğrulayamadığı şeyleri işaretlemesini iste.** <a id="ozet-5"></a>
   1. Özetin biçimini kalıcı bir talimatla belirleyebilirsin; örneğin üç başlık: "Blocked on me, Changed, Found."
   2. İlk deneyenlerden biri, en düşük effort'ta bile yüksek effort'taki Opus 5'ten daha çok hata yakaladığını ve daha az yanlış alarm verdiğini söyledi.
   3. İncelemede yalnızca merge'ü durduracak sorunları iste; her biri için dosya ve satır, neden yanlış olduğu ve hatanın nasıl gösterileceği yazılsın.
6. **Claude uygulamalarında görselin kendisini ekle, taslak yerine bitmiş dosyayı iste ve uzun belgelerdeki çelişkileri ona buldur.** <a id="ozet-6"></a>
   1. Grafik, diyagram ve ekran görüntülerini Opus 5'ten daha doğru okuyor; bir okun hangi kutuları bağladığı gibi konuma bağlı anlamlar da buna dahil.
   2. Anthropic'in testlerinde, bir planlama yazışmasında yanlış güne denk gelen bir tarihi ve bir sunumdaki sayılarla uyuşmayan bir grafiği yakaladı.
   3. Uzun sohbette takip soruları yavaşlarsa proje talimatına önceki yanıtların kesinleştiğini yaz; sonraki adımların hata gösterebileceği uzun analizlerde bunu yapma.
7. **Güvenlik kontrolleri sohbetini bazen yanlışlıkla eski bir modele geçirebiliyor; geri dönebilir ya da önce sana sorulmasını seçebilirsin.** <a id="ozet-7"></a>
   1. *Arka plan: Opus 5.5, biyolojik ve siber kötüye kullanıma karşı Anthropic'in Fable modelleri düzeyindeki sıkı önlemlerle çıkan ilk Opus modeli.*
   2. Kontrol, dosyalar ve arama sonuçları dahil tüm konuşmayı kapsıyor; bu yüzden uygulamalarda yeni sohbet açmak yeniden işaretlenmeyi önlüyor.
   3. Model seçiciyle ya da /model ile geri dönülüyor; önce sorulup sorulmayacağını "Switch models when a message is flagged" ayarı belirliyor.
   4. İç muhakemesini yanıtta aynen yazmasını istersen reddedebilir; bunun yerine seçiminin kısa bir açıklamasını iste.
8. **Daha hızlı yanıta yalnızca her yanıtı okuyup sonrakini yazdığın işlerde para ver; uzun işlerden önce de kısa bir kontrol listesinden geç.** <a id="ozet-8"></a>
   1. *Arka plan: Fast mode, /fast ile açılan ve aynı modelin metnini daha erken getiren bir Claude Code seçeneği.*
   2. Fast mode token başına standart moddan pahalı, ek kullanımın açık olmasını gerektiriyor ve Opus 5.5 için research preview olarak sunuldu.
   3. Sondaki kontrol listesi yazının tavsiyelerini dört grupta topluyor: istek yazma, Claude Code'da uzun işler, kontrol ve işaretlenen mesajlar.

## Summary

**In short:** Addy Osmani, on the claude.dev blog, explains how to work with Opus 5.5, an Anthropic model that works longer on its own, reports plainly and thinks before every reply. The main advice: hand over the whole task with a clear finish line, say when it should stop and ask, and read what it needs from you first when it ends. The claims come from Anthropic's own testing and early testers, and the page gives almost no figures.

1. **Give the whole task in one message with a clear finish line, and drop the lines that tell the model to think hard.** <a id="summary-1"></a>
   1. *Background: Effort is the Claude Code setting for how much the model thinks before it answers.*
   2. Its biggest gains are on multi-step work, and a finish line such as "the test suite passes" tells it when it is done.
   3. It always thinks and decides how much; in a chat product test, removing "think carefully" made replies start sooner with no clear quality drop.
   4. If you forget something, type it while it works, because runs are longer now and a restart costs more.
2. **For design work, list the exact styles you don't want, because a general request like "avoid a generic look" only swaps one default for another.** <a id="summary-2"></a>
   1. Without design direction, the model falls back on a few default styles.
   2. The example prompt bans cream backgrounds, italic accent words in headings, "01 / 02 / 03" section labels, monospace labels and pill-shaped buttons.
   3. Look at what it chose instead; if you don't like that either, add it to the list and ask again.
3. **Write down when the model should keep going and when it must stop and ask, because on long tasks it sometimes stops just to report.** <a id="summary-3"></a>
   1. *Background: CLAUDE.md is the file of standing instructions that Claude Code reads in a project.*
   2. Needless stops include a summary that names the next step without taking it, an offer to continue, or choices that don't block the work.
   3. The suggested rule: keep going when no input is needed; stop only when stuck or before deleting data, force-pushing or changing anything outside the repository.
   4. Keep permission prompts on for destructive commands too, because fewer stops also means fewer chances to catch a risky step.
4. **Split big audits and migrations across helper agents whose evidence gets checked, and keep the task list in a file.** <a id="summary-4"></a>
   1. *Background: A subagent is a separate helper agent that the main one starts for one part of the work. The context window is the limited amount of text a model can hold at once.*
   2. The example gives each service its own subagent, checks the evidence behind every report, and ends with one table: service, affected or not, evidence.
   3. Early testers had the model coordinate parallel subagents on long audits and migrations with little oversight.
   4. When the context window fills, Claude Code summarizes older turns; a checklist in TASKS.md survives that and shows what is left.
5. **When a run ends, read what it needs from you first, then have it review the code and mark what it couldn't confirm.** <a id="summary-5"></a>
   1. You can fix the summary's format with a standing instruction, for example three headings: "Blocked on me, Changed, Found."
   2. One early tester said its lowest effort caught more bugs than Opus 5 at high effort, with fewer false alarms.
   3. Ask the review for merge-blocking problems only, each with file and line, why it's wrong and how to show it fails.
6. **In the Claude apps, attach the image itself, ask for the finished file, and have long documents checked for contradictions.** <a id="summary-6"></a>
   1. It reads charts, diagrams and screenshots more accurately than Opus 5, including meaning that depends on position, such as which boxes an arrow connects.
   2. In Anthropic's testing it caught a date on the wrong weekday in a planning thread and a chart that didn't match a deck's numbers.
   3. If follow-ups in a long chat feel slow, tell the project that earlier answers are settled, except for long analysis where later steps can expose mistakes.
7. **Safety checks can move your chat to an older model, sometimes by mistake, and you can switch back or choose to be asked first.** <a id="summary-7"></a>
   1. *Background: Opus 5.5 is the first Opus model launched with stricter safeguards against biological and cyber misuse, at the level of Anthropic's Fable models.*
   2. The check covers the whole conversation, including files and search results, so in the apps a new chat avoids being flagged again.
   3. Switch back with the model picker or /model; the setting "Switch models when a message is flagged" controls whether you are asked first.
   4. Asking it to reproduce its internal reasoning can be declined, so ask for a short explanation of the choice instead.
8. **Pay for faster replies only when you read each one before sending the next, and run a short checklist before long tasks.** <a id="summary-8"></a>
   1. *Background: Fast mode is a Claude Code option, turned on with /fast, that delivers the same model's text sooner.*
   2. Fast mode costs more per token than standard mode, needs extra usage turned on, and launched for Opus 5.5 as a research preview.
   3. The closing checklist repeats the page's advice in four groups: asking, long runs in Claude Code, checking, and flags.
