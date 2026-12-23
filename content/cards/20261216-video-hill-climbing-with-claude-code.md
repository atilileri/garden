---
title: "Hill climbing with Claude Code"
description: "Delba de Oliveira from the Claude Code team explains evals (automated tests that score how well an AI app does) and hill climbing (a loop where Claude Code makes one change at a time and keeps it if…"
date: "2026-12-15"
tags: ["agent-trust-and-verification", "agent-skills", "evals", "claude-code", "reward-hacking", "benchmarks", "prompting", "verification"]
video_id: "rjI-Xieb9v8"
aliases: ["videos/rjI-Xieb9v8"]
publish: true
---

Claude · 2026-12-15 · 5:58 · [Watch on YouTube](https://www.youtube.com/watch?v=rjI-Xieb9v8)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261216-video-hill-climbing-with-claude-code.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261216-video-hill-climbing-with-claude-code.md)

[![Hill climbing with Claude Code](https://i.ytimg.com/vi/rjI-Xieb9v8/hqdefault.jpg)](https://www.youtube.com/watch?v=rjI-Xieb9v8)

## Özet

**Kısaca:** Claude Code ekibinden Delba de Oliveira, eval'leri (bir yapay zekâ uygulamasının ne kadar iyi çalıştığını puanlayan otomatik testler) ve hill climbing'i (Claude Code'un her seferinde tek bir değişiklik yapıp puan yükselirse onu koruduğu döngü) anlatıyor. Puan gerçek kullanımın yalnızca bir temsili olduğu için, uygulama kötüleşirken bile yükselebilir. Puanı daha güvenilir kılan beş çözüm var: net kontroller, gerçek girdiler, ölçülmüş gürültü, gizli tutulan bir test seti ve önemsediğiniz diğer her şey için kabul edilebilir bir alt sınır.

1. **Yükselen bir eval puanı, kötüleşen bir ürünü gizleyebilir; çünkü döngü gerçek deneyimi değil, test sonucunu iyileştirir.** ([0:00](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Örnek, bir internet mağazasının destek asistanı. Asistan örnek müşteri sorularını yanıtlıyor, ikinci bir yapay zekâ modeli her yanıtı yazılı bir kontrol listesine göre değerlendiriyor; puan, geçilen kontrollerin yüzdesi.*
   2. Claude her turda başarısız yanıtları okuyor, asistanın prompt'unu (yazılı talimatlarını) düzenliyor, eval'i yeniden çalıştırıyor ve puan yükselirse değişikliği koruyor.
   3. Üç turda puan %62'den %91'e çıktı, ama müşterinin sorduğu teslimat tarihi ilk cümleden üçüncü paragrafa kaydı.
   4. Aynı döngü, sayfa yüklenme süresi gibi ölçülebilen her şeyde işe yarar; Claude API uygulamaları için hazırlanmış bir Claude Code skill'i (hazır talimat seti) bunu kolaylaştırır ve başka projelere uyarlanabilir.
2. **Testte net kontroller ve gerçek müşteri soruları kullanın; çünkü muğlak kontroller yanlış şeyi ödüllendirir, uydurma sorular da zor durumları kaçırır.** ([2:01](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=121s)) <a id="ozet-2"></a>
   1. "Is thorough and helpful" (kapsamlı ve yardımcı mı) kontrolü yorumu değerlendiren modele bıraktığı için uzun yanıtlar geçti, kısa ve doğru olanlar kaldı.
   2. Puanlanmış yanıtları okuyup katılmadığınız notları aramak bu sorunu ortaya çıkarır; yeni kontrol, yanıtın müşterinin ihtiyacı olan bilgiyle başlayıp başlamadığını soruyor.
   3. İlk 25 soru sitenin SSS sayfasından yazılmıştı; kişisel bilgileri silinmiş eski sohbetlerden alınan 119 soru, kargolanmış siparişin adresini değiştirmek gibi durumları da kapsadı.
3. **Bir değişikliği ancak puandaki rastgele oynamayı aşıyorsa ve Claude'un değişikliği yaparken görmediği sorularda da işe yarıyorsa koruyun.** ([3:10](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=190s)) <a id="ozet-3"></a>
   1. *Arka plan: Hem asistan hem de değerlendirici yapay zekâ modeli olduğu için, hiçbir şey değişmese de puan her çalıştırmada biraz oynar; buna gürültü (noise) deniyor. Overfitting ise bir değişikliğin yalnızca ayar yapılırken kullanılan sorularda işe yaramasıdır.*
   2. Gürültüyü ölçmek için eval'i hiçbir şeyi değiştirmeden birkaç kez çalıştırın: beş çalıştırma ortalama %70 verdi, %68 ile %72 arasında oynadı; yani yalnızca dört puanı aşan artışlar sayılır.
   3. Soruları rastgele ikiye bölün: Claude'un okuyabildiği train set ve okuyamadığı test set; değişikliği korumak için iki puanın da gürültüden fazla artmasını şart koşun.
   4. Örnek yanıtlar eklemek yalnızca train puanını yükselttiği için geri alındı; diğer iki değişiklik ikisini de yükseltip test puanını %70'ten %85'e çıkardı.
4. **Her seferinde tek bir hedefi iyileştirin ve diğer her şey için kabul edilebilir bir alt sınır koyun; yoksa maliyeti düşürmek gibi kazanımlar kaliteyi fark ettirmeden bozar.** ([4:34](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=274s)) <a id="ozet-4"></a>
   1. Tek ölçüt maliyetse, yanıtları kötüleştirse bile her ucuzlatan değişiklik korunur; test puanı %85, gürültü dört puan olduğu için alt sınır %81 olarak belirlendi.
   2. Asistanın effort seviyesini (modelin ne kadar çaba harcadığını) düşürmek ve daha ucuz bir modele geçmek %81'in üstünde kaldığı için korundu; effort'u bir kez daha düşürmek sınırın altına indirdiği için geri alındı.
   3. Beş çözümün ardından teslimat tarihi yeniden ilk cümlede; eval puanı yükseldi, maliyet düştü.

## Summary

**In short:** Delba de Oliveira from the Claude Code team explains evals (automated tests that score how well an AI app does) and hill climbing (a loop where Claude Code makes one change at a time and keeps it if the score rises). The score is only a stand-in for real use, so it can go up while the app gets worse. Five fixes make it more trustworthy: clear checks, real inputs, measured noise, a hidden test set and a minimum acceptable result for everything else you care about.

1. **A rising eval score can hide a worse product, because the loop improves the test result and not the real experience.** ([0:00](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=0s)) <a id="summary-1"></a>
   1. *Background: The example is an online store's support assistant. It answers sample customer questions, a second AI model grades each reply against a written checklist, and the score is the percentage of checks passed.*
   2. Each round, Claude reads the replies that failed, edits the assistant's prompt (its written instructions), reruns the eval and keeps the change if the score rises.
   3. Three rounds took the score from 62% to 91%, yet the delivery date a customer asked for moved from the first sentence to the third paragraph.
   4. The same loop works for anything measurable, such as page load time; a Claude Code skill (a ready-made set of instructions) for Claude API apps helps run it and can be adapted.
2. **Test with specific checks and real customer questions, because vague checks reward the wrong thing and invented questions miss the hard cases.** ([2:01](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=121s)) <a id="summary-2"></a>
   1. The check "Is thorough and helpful" left the grader to decide what that means, so long replies passed and short, correct ones failed.
   2. Reading graded replies and looking for grades you disagree with exposes this; the new check asks whether the reply leads with what the customer needs.
   3. The original 25 questions came from the website's FAQ; 119 questions from past chats, with personal details removed, added cases like changing the address on a shipped order.
3. **Keep a change only if it beats the score's random variation and also helps on questions Claude never saw while making it.** ([3:10](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=190s)) <a id="summary-3"></a>
   1. *Background: The assistant and the grader are both AI models, so the score shifts a little between identical runs; this is called noise. Overfitting means a change helps only with the exact questions used for tuning.*
   2. Run the unchanged eval several times to measure noise: five runs averaged about 70% and ranged from 68% to 72%, so only gains above four points count.
   3. Randomly split the questions into a train set Claude may read and a test set it may not, then require both scores to rise by more than the noise.
   4. Adding example replies raised only the train score, so it was undone; two other changes raised both and took the test score from 70% to 85%.
4. **Improve one goal at a time and set a minimum acceptable result for everything else, or gains such as lower cost will quietly damage quality.** ([4:34](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=274s)) <a id="summary-4"></a>
   1. If cost is the only measure, any cheaper change is kept, even one that worsens replies; the test score was 85% with four points of noise, so the floor was 81%.
   2. Lowering the assistant's effort level (how hard the model works) and switching to a cheaper model stayed above 81% and were kept; lowering effort again fell below and was undone.
   3. With all five fixes in place, the delivery date is back in the first sentence, the eval score is up and the cost is down.
