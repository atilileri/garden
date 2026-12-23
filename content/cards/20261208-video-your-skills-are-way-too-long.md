---
title: "Your skills are WAY TOO LONG"
description: "Matt Pocock, who teaches developers to work with AI, talks about skills: files of written instructions that an AI agent loads to do a certain kind of task."
date: "2026-10-13"
tags: ["agent-skills"]
video_id: "y81cjELJMI0"
aliases: ["videos/y81cjELJMI0"]
publish: true
---

Matt Pocock · 2026-10-13 · 1:34 · [Watch on YouTube](https://www.youtube.com/watch?v=y81cjELJMI0)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-your-skills-are-way-too-long.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-your-skills-are-way-too-long.md)

[![Your skills are WAY TOO LONG](https://i.ytimg.com/vi/y81cjELJMI0/hqdefault.jpg)](https://www.youtube.com/watch?v=y81cjELJMI0)

## Özet

**Kısaca:** Geliştiricilere yapay zekâyla çalışmayı öğreten Matt Pocock, skill'leri anlatıyor: bir yapay zekâ agent'ının belli bir işi yapmak için yüklediği yazılı talimat dosyaları. Ona göre çoğu kişi bunları fazlasıyla uzun yazıyor, çünkü sürekli ekleme yapıyor ama silmeye çekiniyor. Vardığı sonuç: skill'leri acımasızca kısaltın, agent daha iyi sonuç verir.

1. **Çok uzun bir skill'in asıl zararı, artık kimsenin onu doğru dürüst denetleyememesi ve güncel tutamamasıdır.** ([0:00](https://www.youtube.com/watch?v=y81cjELJMI0&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Context window, bir yapay zekâ modelinin aynı anda işleyebildiği sınırlı metin miktarıdır; yüklenen her skill bunun bir kısmını doldurur.*
   2. Büyük bir skill context window'da da daha çok yer kaplar, ama ona göre bu daha küçük sorun.
   3. Uzun skill'lerde zamanla eski kalıntılar ve tekrarlar birikir; bu da gözden geçirmeyi ve bakımı zorlaştırır.
2. **Skill'ler uzadıkça uzuyor, çünkü insanlar başkasının yazdığını silmekten çekiniyor; oysa düz metni değiştirmek de kod değiştirmek kadar kolay.** ([0:23](https://www.youtube.com/watch?v=y81cjELJMI0&t=23s)) <a id="ozet-2"></a>
   1. Çalışmayan kodu herkes rahatça düzeltir; metinde ise yazanın sözcükleriyle gurur duyduğu ya da o ifadenin sihirli bir etkisi olduğu düşünülür.
   2. Bu yüzden eski bir satır kritik çıkabilir korkusuyla hiçbir şey silinmez, hep sona ekleme yapılır.
   3. Ona göre metni rahatça silip sıkıştırabilirsiniz; bir skill'i olabildiğince kısaltmak, ne düşündüğünüzü ne kadar netleştirdiğinizin gerçek bir sınavıdır.
3. **İyi bir skill, agent'ın çalıştıracağı uzun bir program değil, nasıl davranması gerektiğini ve çıktıda neyin önemli olduğunu söyleyen kısa bir talimattır.** ([0:57](https://www.youtube.com/watch?v=y81cjELJMI0&t=57s)) <a id="ozet-3"></a>
   1. Küçük skill'leri birbiriyle birleştirmek, güvenlik açısından denetlemek ve güncel tutmak daha kolaydır.
   2. Modelden ne istediğiniz de daha net anlaşılır; acımasızca kısaltmanın daha iyi sonuç vereceğine bu yüzden söz veriyor.

## Summary

**In short:** Matt Pocock, who teaches developers to work with AI, talks about skills: files of written instructions that an AI agent loads to do a certain kind of task. He says most people make them far too long, because they add text but are afraid to delete any. His conclusion: edit them ruthlessly and keep them short, and the agent will give better results.

1. **The main harm of a very long skill is that people can no longer check it or keep it up to date.** ([0:00](https://www.youtube.com/watch?v=y81cjELJMI0&t=0s)) <a id="summary-1"></a>
   1. *Background: The context window is the limited amount of text an AI model can take in at once; a loaded skill uses up part of it.*
   2. A bigger skill also takes more of the context window, but he considers that the smaller problem.
   3. Long skills often collect old leftovers and say the same thing more than once, which makes them harder to review and maintain.
2. **Skills keep growing because people are afraid to delete someone else's words, though English is as easy to change as code.** ([0:23](https://www.youtube.com/watch?v=y81cjELJMI0&t=23s)) <a id="summary-2"></a>
   1. People readily edit code that doesn't work, but with text they fear the author is proud of it or that the exact wording has some magic effect.
   2. So they only add to the end, in case an old line turns out to be essential.
   3. He says you can delete and condense freely, and that making a skill as concise as possible is a real test of your own thinking.
3. **A good skill is a short statement of how the agent should behave and what matters in its output, not a long program for it to execute.** ([0:57](https://www.youtube.com/watch?v=y81cjELJMI0&t=57s)) <a id="summary-3"></a>
   1. Small skills are easier to combine with each other, to check for security problems and to maintain.
   2. They also make it clearer what you want the model to do, which is why he promises better results from ruthless editing.
