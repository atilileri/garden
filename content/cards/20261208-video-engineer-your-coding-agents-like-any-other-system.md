---
title: "Engineer Your Coding Agents Like Any Other System — Zach Lloyd, Warp"
description: "Zach Lloyd, founder of Warp (a company that sells a platform for running coding agents, AI programs that write software) and former engineering lead of Google Docs, explains how to run such agents at…"
date: "2026-11-20"
tags: ["agent-trust-and-verification", "ai-coding-workflow", "model-and-harness-choice", "software-factory", "evals", "cloud-agents", "benchmarks"]
video_id: "0LeT996Hz3E"
aliases: ["videos/0LeT996Hz3E"]
publish: true
---

AI Engineer · 2026-11-20 · 18:30 · [Watch on YouTube](https://www.youtube.com/watch?v=0LeT996Hz3E)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-engineer-your-coding-agents-like-any-other-system.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-engineer-your-coding-agents-like-any-other-system.md)

[![Engineer Your Coding Agents Like Any Other System — Zach Lloyd, Warp](https://i.ytimg.com/vi/0LeT996Hz3E/hqdefault.jpg)](https://www.youtube.com/watch?v=0LeT996Hz3E)

## Özet

**Kısaca:** Warp'ın kurucusu ve Google Docs'un eski mühendislik lideri Zach Lloyd, coding agent'ların (yazılım yazan yapay zekâ programları) şirket ölçeğinde nasıl çalıştırılacağını anlatıyor; Warp da bu iş için bir platform satıyor. Önerisi bir "software factory": bulutta çalışan, kod dosyalarıyla tanımlanan, agent'ları çalıştırıp işlerini kaydeden, puanlayan ve kendini sürekli iyileştiren bir sistem. Vardığı sonuç, agent'lara sadece prompt yazmanın yetmediği, onları kendi verinizle ölçerek bir mühendislik sistemi gibi kurmak gerektiği; Warp bu yolla tamamlanan kod değişikliği başına maliyetini yaklaşık 55 dolardan 18 dolara indirdiğini söylüyor.

1. **Her geliştirici kendi bilgisayarında agent'lara elle prompt yazdığında iş bir yerde tıkanıyor, çünkü her agent bir insanın ilgisini bekliyor.** ([1:08](https://www.youtube.com/watch?v=0LeT996Hz3E&t=68s)) <a id="ozet-1"></a>
   1. *Arka plan: Konuştuğu geliştiricilerin çoğu hâlâ böyle çalışıyor, çoğu zaman aynı anda birkaç agent açık oluyor.*
   2. Her agent birinin bir şey yazmasını bekliyorsa iş otomatikleşemiyor, yani üretimi insanın dikkati sınırlıyor.
   3. Herkes kendi modelini ve skill'lerini (agent'lar için tekrar kullanılabilir talimatlar) seçtiği için şirket, parasının ve zamanının verimli harcanıp harcanmadığını göremiyor.
   4. Her makinede ayrı ayrı kurulan agent'ların güvenliğini sağlamak ve onları denetlemek de zor.
2. **Gerçek bir software factory tamamen kod dosyalarıyla tanımlanır ve agent'lar çalıştıkça verimi artan bir döngü olarak işler.** ([3:05](https://www.youtube.com/watch?v=0LeT996Hz3E&t=185s)) <a id="ozet-2"></a>
   1. *Arka plan: Dağınık otomasyonların, "yapay zekâ ekip arkadaşlarının", ortak skill'lerin ve kişisel agent gruplarının işe yarar parçalar olduğunu ama asıl hedef olmadığını söylüyor.*
   2. Dosyalarda hangi agent'ların olduğu, onları neyin tetiklediği, işin hangi adımlardan geçtiği, hangi araçları kullanabildikleri ve nerede çalıştıkları yazıyor.
   3. Örnek aldığı araç Terraform: sunucuları elle kurmak yerine metin dosyalarında tarif etmeyi sağlıyor.
   4. Döngü; talebi ayıklama, spec yazma, kodlama, doğrulama, yayına alma ve izlemeden oluşuyor; slaytında spec'i, kodu ve ürünü insanlar inceliyor.
3. **Ürünü üreten sistemi iyileştirmek temel bir mühendislik becerisine dönüşüyor ve bu, sezgiye değil ölçüme dayanıyor.** ([5:16](https://www.youtube.com/watch?v=0LeT996Hz3E&t=316s)) <a id="ozet-3"></a>
   1. *Arka plan: Agent'ları yeni bir mühendislik yapı taşı olarak görüyor; dolayısıyla bilinen mühendislik alışkanlıkları onlar için de geçerli.*
   2. Ölçüm yoksa agent'lardan en iyi kaliteyi, maliyeti ve iş hacmini alıp almadığınızı bilemezsiniz.
   3. Eskiden iyi mühendisi debugger ve profiler (hata ve yavaş kod bulma araçları) ayırıyordu; şimdi eval'ler (otomatik kalite puanlaması), A/B testleri, benchmark'lar ve kendini iyileştirme döngüleri ayırıyor.
   4. Mühendis üründen de sorumlu olmaya devam ediyor: çıkan iş müşterinin gerçek bir sorununu çözüyor mu?
4. **Bu sistem birkaç katmandan oluşuyor; iyileşme için en önemli ikisi, kodla yapılan tanım ve agent'ların yaptığı her şeyin eksiksiz kaydı.** ([8:05](https://www.youtube.com/watch?v=0LeT996Hz3E&t=485s)) <a id="ozet-4"></a>
   1. *Arka plan: Bunu, hazır alsanız da kendiniz kursanız da hedeflenecek bir altyapı olarak sunuyor. Üst katmanlar işi adımlar arasında taşıyor ve Slack, Linear, Jira, GitHub gibi araçlara bağlanıyor.*
   2. Kurulum kodda olunca farklı sürümler denenebiliyor, geri dönülebiliyor ve agent'lar da değişiklik önerebiliyor.
   3. Konuşmalar, videolar, ekran görüntüleri ve diğer çıktılar saklanmalı, çünkü sonraki iyileştirmelerin ham maddesi bunlar.
   4. Agent'lar güvenlik ve tekrarlanabilirlik için sandbox'larda (yalıtılmış ortamlarda) çalışıyor; modeller ve Claude Code, Codex gibi agent programları da karşılaştırılabilsin diye değiştirilebilir kalıyor.
5. **Bütün agent'ların işi tek yerde kaydedilince ekip olup biteni canlı izleyebiliyor, işin gerçekte ne kadar otomatik, hızlı ve pahalı olduğunu görebiliyor.** ([10:40](https://www.youtube.com/watch?v=0LeT996Hz3E&t=640s)) <a id="ozet-5"></a>
   1. *Arka plan: Burada Warp'ın kendi kullandığı bir factory'nin demosu var. PR (pull request), ürüne eklenmeden önce incelenmeyi bekleyen kod değişikliği önerisi demek.*
   2. Ekipteki herkes bir iş arkadaşının çalışan agent'ını açıp konuşmasını, PR'larını ve ekran görüntülerini görebiliyor; paylaşılan bir Google Doc gibi.
   3. Gösterilen haftada bir PR'a ortalama 19,5 insan müdahalesi düşmüş; başlangıçtan merge'e kadar geçen medyan süre 5,7 saat, bunun 2,5 saati ilk insan incelemesini beklemekle geçmiş.
   4. Bir PR ortalama 10,68 dolara mal olmuş, en büyük pay da genelde model kullanımının; bu veriler yoksa önünüzü görmeden uçuyorsunuz diyor.
6. **Biten agent işlerine ikinci bir agent otomatik not verebiliyor; böylece sistemin nerede aksadığı ve neyin değişmesi gerektiği görülüyor.** ([13:22](https://www.youtube.com/watch?v=0LeT996Hz3E&t=802s)) <a id="ozet-6"></a>
   1. *Arka plan: Bunlara online eval diyor: her biri, kaydedilmiş gerçek çalışmaları tek bir kalite ölçütüne göre denetliyor.*
   2. Denetimlerden biri gereksiz testleri arıyor, çünkü coding agent'lar bazen kimsenin ihtiyaç duymadığı testler yazıyor; gösterilen haftada çalışmaların %82'si geçmiş.
   3. Puanlar çok değişken: prosedüre uyma denetimini çalışmaların yalnızca %35'i geçerken, verimsiz Git komutu denetiminden hepsi geçmiş.
   4. Düşük puan asıl soruyu sorduruyor: bu neden oluyor ve factory'de neyi değiştirirsek düzelir?
7. **Agent'lar kendi hatalarını inceleyip sisteme düzeltme de önerebiliyor; bu önerileri insanlar onaylıyor ya da reddediyor.** ([15:00](https://www.youtube.com/watch?v=0LeT996Hz3E&t=900s)) <a id="ozet-7"></a>
   1. *Arka plan: Bunu mümkün kılan, factory'nin kodla tanımlı olması: düzeltme de sıradan bir PR, yalnızca bu kez factory'nin kendi dosyalarına açılıyor.*
   2. Bir agent düşük puan alan çalışmalarda ortak örüntüler arıyor, sonra sorunu ve olası çözümü yazıyor.
   3. Bir örnekte agent'lar yanlışlıkla GitHub erişimleri olmadığını bildirmiş; 12 başarısız çalışmanın ardından bir agent, önce neyin gerçekten çalıştığını denetleyen yeni talimatlar önermiş.
   4. İnsan incelemesi hâlâ önemli: ekranında 43 öneriden yalnızca 1'i onaylanmıştı, yarısından fazlası reddedilmiş, kalanı bekliyordu.
8. **Hangi modelin ya da kurulumun size en uygun olduğunu bilmenin tek güvenilir yolu, kendi geçmiş işlerinizi her seçenekle yeniden çalıştırmak.** ([15:51](https://www.youtube.com/watch?v=0LeT996Hz3E&t=951s)) <a id="ozet-8"></a>
   1. *Arka plan: Benchmark, seçenekleri karşılaştırmak için kullanılan sabit bir görev seti. Warp, kendi gerçek agent işlerinden 29 görevlik bir set oluşturmuş.*
   2. Beş modelin denendiği bir çalışmada en doğru sonucu %95 ile gpt-5.6-sol vermiş, görev başına yaklaşık 6 dolara.
   3. glm 5.3 flash yaklaşık 2 dolara %93 ile ona yaklaşmış, claude opus 5 ise yaklaşık 14 dolara %91 almış; yani pahalı olan daha iyi sonuç vermemiş.
   4. Aynı yöntemle başka tercihler de sınanabiliyor, örneğin bazı skill'leri kaldırmanın factory'yi iyileştirip iyileştirmediği.
9. **Warp bu yaklaşımla üretimini artırdığını, hem maliyetini hem de geri almak zorunda kaldığı değişikliklerin oranını düşürdüğünü söylüyor.** ([17:15](https://www.youtube.com/watch?v=0LeT996Hz3E&t=1035s)) <a id="ozet-9"></a>
   1. *Arka plan: Bunlar şirketin kendi öncesi-sonrası rakamları, bir slaytta gösteriliyor.*
   2. Yedi haftalık öncesi-sonrası karşılaştırmasında merge edilen PR sayısı %40 artarak 1.682'den 2.362'ye çıkmış; 14 gün içinde geri alınanların oranı %0,80'den %0,24'e inmiş.
   3. İzlenen adımlar: başlangıç ölçümü almak, zayıf olduğundan şüphelenilen yerleri puanlamak, modelleri ve agent'lar arası iş bölümünü benchmark'la karşılaştırmak, bulguları factory'nin koduna işlemek.
   4. Mühendis olmak için heyecan verici bir dönem olduğunu düşünüyor: artık kodu kendisi yazmıyor ama öğrendiği bütün mühendislik becerilerini kullanıyor.

## Summary

**In short:** Zach Lloyd, founder of Warp (a company that sells a platform for running coding agents, AI programs that write software) and former engineering lead of Google Docs, explains how to run such agents at company scale. He argues for a "software factory": a system in the cloud, described in code files, that runs the agents, records and scores their work, and keeps improving itself. His conclusion is that agents should be engineered with measurements on your own data, not just prompted; Warp says this cut its cost per finished code change from about $55 to $18.

1. **Developers who each prompt agents by hand on their own laptop hit a ceiling, because every agent then needs a person's attention.** ([1:08](https://www.youtube.com/watch?v=0LeT996Hz3E&t=68s)) <a id="summary-1"></a>
   1. *Background: Most developers he talks to still work this way, often with several agents open at once.*
   2. Work can't be automated if every agent waits for someone to type to it, so human attention limits the output.
   3. Everyone picks their own models and skills (reusable instructions for agents), so a company can't tell whether its money and time are well spent.
   4. Agents set up separately on each machine are also hard to secure and govern.
2. **A real software factory is fully described in code files and runs as a loop that gets more efficient the more its agents work.** ([3:05](https://www.youtube.com/watch?v=0LeT996Hz3E&t=185s)) <a id="summary-2"></a>
   1. *Background: He says loose automations, "AI teammates", shared skills and personal groups of agents are useful parts, but not the goal.*
   2. The files state which agents exist, what triggers them, which steps work goes through, which tools they can use and where they run.
   3. The model is Terraform, a tool where you describe servers in text files instead of setting them up by hand.
   4. The loop covers sorting a request, writing a spec, coding, checking, shipping and monitoring; on his slide, people review the spec, the code and the product.
3. **Improving the system that builds the product is becoming a core engineering skill, and it rests on measurement instead of gut feeling.** ([5:16](https://www.youtube.com/watch?v=0LeT996Hz3E&t=316s)) <a id="summary-3"></a>
   1. *Background: He treats agents as a new engineering building block, so the usual engineering habits apply to them.*
   2. Without measurements you can't know whether you are getting the best quality, cost and throughput from your agents.
   3. Debuggers and profilers (tools for finding bugs and slow code) once set the best engineers apart; now it is evals (automatic quality scoring), A/B tests, benchmarks and self-improvement loops.
   4. Engineers still own the product side too: whether what they ship solves a real customer problem.
4. **The system needs several layers, and two matter most for improvement: the definition in code and a full record of everything the agents do.** ([8:05](https://www.youtube.com/watch?v=0LeT996Hz3E&t=485s)) <a id="summary-4"></a>
   1. *Background: He presents this as a stack to aim for whether you buy it or build it yourself. The top layers move work between steps and connect to tools such as Slack, Linear, Jira and GitHub.*
   2. With the setup in code you can try variants, roll back, and let agents themselves propose changes to it.
   3. Conversations, videos, screenshots and other output must all be saved, because they are the raw material for later improvements.
   4. Agents run in sandboxes (isolated environments) for safety and repeatability, and models and agent programs such as Claude Code or Codex stay swappable for comparison.
5. **When every agent's work is recorded in one place, a team can watch it live and see how automated, fast and expensive it really is.** ([10:40](https://www.youtube.com/watch?v=0LeT996Hz3E&t=640s)) <a id="summary-5"></a>
   1. *Background: This is a demo of a factory Warp uses itself. A PR (pull request) is a proposed code change that waits for review before it is merged into the product.*
   2. Anyone on the team can open a colleague's run and see its conversation, PRs and screenshots, much like a shared Google Doc.
   3. In the week shown, a PR took 19.5 human interactions and a median of 5.7 hours from start to merge, including 2.5 hours waiting for the first human review.
   4. The average PR cost $10.68, with use of the AI models usually the largest part; without such data, he says, you are flying blind.
6. **A second agent can grade finished agent work automatically, which shows where the system fails and should be changed.** ([13:22](https://www.youtube.com/watch?v=0LeT996Hz3E&t=802s)) <a id="summary-6"></a>
   1. *Background: He calls these online evals: each one checks real recorded runs for one specific quality.*
   2. One check looks for redundant tests, because coding agents sometimes write tests nobody needs; 82% of runs passed it in the week shown.
   3. Scores vary widely: only 35% of runs passed the check on following procedure, while the check for inefficient Git commands passed every time.
   4. A low score leads to the useful question: why does this happen, and what in the factory could be changed to fix it?
7. **Agents can also study their own failures and propose fixes to the system, which people then approve or reject.** ([15:00](https://www.youtube.com/watch?v=0LeT996Hz3E&t=900s)) <a id="summary-7"></a>
   1. *Background: This works because the factory is defined in code: a fix is just another PR, this time against the factory's own files.*
   2. An agent looks for patterns in the runs that scored badly, then writes up the problem and a possible solution.
   3. In one example, agents wrongly reported having no GitHub access; after 12 failed runs, an agent proposed new instructions to check what actually works first.
   4. Human review still matters: his screen showed only 1 of 43 proposals approved, with more than half rejected and the rest waiting.
8. **The only reliable way to know which AI model or setup is best for you is to replay your own past tasks against each option.** ([15:51](https://www.youtube.com/watch?v=0LeT996Hz3E&t=951s)) <a id="summary-8"></a>
   1. *Background: A benchmark is a fixed set of tasks used to compare options. Warp built one of 29 tasks from its own real agent work.*
   2. In one run of five models, gpt-5.6-sol was the most correct at 95%, for about $6 per task.
   3. glm 5.3 flash came close at 93% for about $2, while claude opus 5 scored 91% at about $14, so a higher price didn't mean better results.
   4. The same method can test other choices, such as whether removing some skills makes the factory better or worse.
9. **Warp says this approach raised its own output while lowering both its costs and the share of changes it had to undo.** ([17:15](https://www.youtube.com/watch?v=0LeT996Hz3E&t=1035s)) <a id="summary-9"></a>
   1. *Background: These are the company's own before-and-after figures, shown on a slide.*
   2. Merged PRs rose 40%, from 1,682 to 2,362, across a seven-week before-and-after comparison, and explicit reverts within 14 days fell from 0.80% to 0.24%.
   3. The steps were: take a baseline, score suspected weak spots, benchmark models and ways of splitting work between agents, then put the findings into the factory's code.
   4. He finds this an exciting time to be an engineer: he no longer writes the code, but still uses all the engineering skills he learned.
