---
title: "EGM: Google's New Way To Use Claude Code Is Insane"
description: "A presenter from AI LABS, a software company's channel, tests the Elephant-Goldfish Model, a free planning workflow from Google engineers for AI coding agents such as Claude Code."
date: "2026-10-25"
tags: ["ai-coding-workflow", "agent-trust-and-verification", "context-engineering", "agent-skills", "spec-driven-development", "subagents", "claude-code", "drift-detection"]
video_id: "xxf6D9jynFw"
aliases: ["videos/xxf6D9jynFw"]
publish: true
---

AI LABS · 2026-10-25 · 15:54 · [Watch on YouTube](https://www.youtube.com/watch?v=xxf6D9jynFw)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-egm-googles-new-way-to-use-claude-code-is-insane.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-egm-googles-new-way-to-use-claude-code-is-insane.md)

[![EGM: Google's New Way To Use Claude Code Is Insane](https://i.ytimg.com/vi/xxf6D9jynFw/hqdefault.jpg)](https://www.youtube.com/watch?v=xxf6D9jynFw)

## Özet

**Kısaca:** Bir yazılım şirketinin kanalı olan AI LABS'in sunucusu, Google mühendislerinin Claude Code gibi yapay zekâ kodlama agent'ları için hazırladığı ücretsiz planlama yöntemi Elephant-Goldfish Model'i deniyor. Projeyi baştan sona bilen bir agent sizinle ayrıntılı bir plan yazıyor, ardından sohbetinizi hiç görmemiş yeni agent'lar daha kod yazılmadan bu planda hata arıyor. Yöntem, demo mağaza uygulamalarında gerçek hatalar bulmuş; ama yavaş olduğu için yalnızca hatanın pahalıya patlayacağı büyük özelliklerde öneriyorlar.

1. **Plandaki boşluklar kodlama başlamadan bulunursa agent'ın tahmin etmesi gereken bir şey kalmaz.** ([0:00](https://www.youtube.com/watch?v=xxf6D9jynFw&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Yöntem, spec-driven development'ın bir türü: önce planın tamamı yazılır, agent da bu plana uyarak geliştirir. Dave Rensin'in bir makalesine dayanıyor ve Google'ın GitHub'ında ücretsiz.*
   2. Normalde agent siz ister istemez kodlamaya başlar, sorunları da ancak iş bittikten sonra görürsünüz.
   3. Planın yanında neyin yapılacağını ve nasıl test edileceğini gösteren bir kontrol listesi de çıkar; böylece özelliğin ne zaman tamamlandığını bilirsiniz.
2. **İş, her şeyi hatırlayan tek bir agent ile hiçbir şey hatırlamayan birkaç agent arasında bölünüyor.** ([1:44](https://www.youtube.com/watch?v=xxf6D9jynFw&t=104s)) <a id="ozet-2"></a>
   1. *Arka plan: "Elephant" (fil), projenin bütün geçmişini bilen agent. "Goldfish" (japon balığı) ise belleği boş başlayan ayrı yardımcı agent'lar, yani subagent'lar.*
   2. Elephant fikri sizinle tartışır, nerede aksayabileceğini araştırır ve plan dosyalarını yazar.
   3. Goldfish'ler yalnızca planı ve uygulamanın kodunu görür; sohbette söyledikleriniz onları etkileyemez.
   4. Her goldfish ayrı bir soruya bakar: Daha kolay yolu var mı, dışarıdan biri anlar mı, çok kullanıcıyı kaldırır mı, geliştiren tahmin yürütmek zorunda kalır mı?
3. **Planı yazıldığı sohbetin içinde kontrol eden agent, çoğunlukla kendi kendini onaylar.** ([3:04](https://www.youtube.com/watch?v=xxf6D9jynFw&t=184s)) <a id="ozet-3"></a>
   1. *Arka plan: Plan mode, kodlama agent'larındaki hazır bir ayar: agent kod yazmadan önce birkaç soru sorup bir plan çıkarır.*
   2. Google'a göre modellerin asıl sorunu, kendi yanlış fikirlerine tutunmaları ve sizin istediğinize uymaları.
   3. Üçüncü rol sizsiniz: İnceleyenler bilerek çok not çıkarır, siz işe yarayanları alıp gerisini geçersiniz.
   4. İnceleyenler planı yazılı kurallara göre puanlar; bir agent da raporları teke indirir, böylece ana agent'ın belleği dolmaz.
4. **Kurulumdan sonra agent'ın kendisi için yazdığı talimatları kontrol edin; ezberden yanlış bir şey eklemiş olabilir.** ([4:52](https://www.youtube.com/watch?v=xxf6D9jynFw&t=292s)) <a id="ozet-4"></a>
   1. *Arka plan: CLAUDE.md, Claude Code'un bir projede çalışmaya başlarken okuduğu kalıcı talimat dosyası.*
   2. Repo bağlantısını içeren kurulum prompt'unu herhangi bir agent'a yapıştırabilir ya da kendi agent'ınızın kurulum komutunu kullanabilirsiniz; ikincisinde bu çakışma yaşanmıyor.
   3. Prompt'la kurulumda Claude, CLAUDE.md'ye subagent'ların başka subagent başlatamayacağını yazmış; bu artık doğru değil ve raporların birleştirilmesini engelliyordu.
   4. Sorulunca Claude bu satırı hiçbir kurulum adımının istemediğini kabul etmiş, deneyip bunun mümkün olduğunu görmüş ve dosyayı düzeltmiş.
5. **Planlamadan önce uygulamanın kodu klasör klasör belgeleniyor, ama Claude'a bu dosyaları okumasını ayrıca söylemek gerekiyor.** ([7:07](https://www.youtube.com/watch?v=xxf6D9jynFw&t=427s)) <a id="ozet-5"></a>
   1. *Arka plan: Denenen uygulama bir moda pazaryeri; yeni özellik ise satıcılara hangi bedenlerin sattığını, hangilerinin tükendiğini ve ne zaman stok yenileyeceklerini gösteren bir sayfa. Hazırlık komutunun adı bootstrap.*
   2. Bootstrap, kod içeren her klasöre oradaki kodu ve kuralları anlatan bir README dosyası yazıyor; bu uygulamada 28 tane çıkmış.
   3. 15'ten fazla klasör varsa önce onay istiyor, çünkü iş çok sayıda subagent gerektiriyor.
   4. Agent'lar README'leri genelde açmaz; ya yanlarına onlara yönlendiren CLAUDE.md ekleyin, ya bootstrap'a doğrudan CLAUDE.md yazdırın, ya da ana CLAUDE.md'ye kural koyun.
6. **İlk adımda fikriniz netleşene kadar sorgulanıyor, sonra altı yeni inceleyici onda açık arıyor.** ([10:16](https://www.youtube.com/watch?v=xxf6D9jynFw&t=616s)) <a id="ozet-6"></a>
   1. *Arka plan: Bu adım brainstorm komutu. Sonucunda concept brief çıkıyor: özelliği, incelemede bulunanları ve öndeki engelleri anlatan bir dosya.*
   2. Ekibin bu sayfa için yazdığı eski planı bulmuş ve yaklaşık yarısının henüz var olmayan özelliklere dayandığını göstermiş.
   3. Uygulamanın yalnızca güncel stoku tuttuğunu, bu yüzden bir bedenin ne kadar süredir tükenmiş olduğunun bilinemeyeceğini de fark etmiş.
   4. Devam etmeden önce dosyada istediğiniz kadar değişiklik isteyebilirsiniz.
7. **Planın tamamı bölüm bölüm yazılıyor; böylece her bölümü, sonraki onun üzerine kurulmadan düzeltebiliyorsunuz.** ([11:31](https://www.youtube.com/watch?v=xxf6D9jynFw&t=691s)) <a id="ozet-7"></a>
   1. *Arka plan: Bu adım draft komutu; onaylanan brief'i bir tasarım belgesine dönüştürüyor.*
   2. İlk bölüm sorunu, özelliğin neyi yapıp neyi yapmayacağını ve test yazılabilsin diye kullanıcının izleyeceği ana yolları anlatıyor.
   3. Ardından teknik plan, artıları ve eksileriyle elenen seçenekler ve adım adım geliştirme planı geliyor.
   4. Sonuç, docs/designs klasörüne her özellik için tek dosya olarak kaydediliyor; agent daha sonra bu dosyadan geliştiriyor.
8. **Sohbeti hiç bilmeyen agent'ların beş turluk incelemesi, tasarım hatalarını düzeltmesi henüz ucuzken yakalıyor.** ([12:36](https://www.youtube.com/watch?v=xxf6D9jynFw&t=756s)) <a id="ozet-8"></a>
   1. *Arka plan: Planı, baştan beri kullanıcıya hak veren agent yazdı; review komutu bu yüzden planı onu ilk kez gören inceleyicilere veriyor.*
   2. İlk tur, daha kolay bir yol olup olmadığına ve uygulamada bu işi gören bir şeyin zaten bulunup bulunmadığına bakıyor.
   3. Bu turda, "M" bedeninin adını "Medium" yapmak gibi değişikliklerin hep reddedileceği ortaya çıkmış; oysa mevcut uygulamada bu çalışıyordu.
   4. Her turun sonunda bir rapor geliyor, düzeltme istiyor ya da devam ediyorsunuz; sonra yeni bir sohbet, biten dosyadan özelliği geliştirebiliyor.
9. **Uygulamayı sonradan kendi yazılı kurallarıyla karşılaştırmak yalnızca eskimiş belgeleri değil, gerçek hataları da ortaya çıkarıyor.** ([13:51](https://www.youtube.com/watch?v=xxf6D9jynFw&t=831s)) <a id="ozet-9"></a>
   1. *Arka plan: Uygulama sürekli değişir, belgeler ise aynı kalır. Drift report komutu ikisini karşılaştırıp uyuşmayan her yeri listeler; hangi tarafın düzeltileceğine siz karar verirsiniz.*
   2. Denemede 29 README'nin 17'si kodla tam örtüşmüyormuş; çoğunda sorun, belgeye yazılmamış ayrıntılarmış.
   3. Mağaza sahipleri satılmış ürünleri silebiliyormuş; oysa kurala göre bu ürünler yalnızca gizlenebilir.
   4. Ekrandaki raporda bir güvenlik açığı da var: kayıtlı parola verisi bozuksa sistem her parolayı kabul ediyor.
10. **Bu yöntemi hatanın pahalıya patlayacağı büyük özelliklerde kullanın, küçük düzeltmelerde kullanmayın.** ([14:34](https://www.youtube.com/watch?v=xxf6D9jynFw&t=874s)) <a id="ozet-10"></a>
    1. Ekibe göre yöntem, sıra dışı durumları denedikleri diğer planlama yöntemlerinden daha derin incelemiş.
    2. Google da agent'ın tek seferde yapabileceği küçük bir düzeltme için buna değmeyeceğini söylüyor; planlama ve inceleme işi yalnızca yavaşlatır.
    3. Baktıkları diğer yöntemlerin pek azında sohbeti görmeyen inceleyiciler var; çoğu da yalnızca tek bir özelliği, geliştirildikten hemen sonra kontrol ediyor.

## Summary

**In short:** A presenter from AI LABS, a software company's channel, tests the Elephant-Goldfish Model, a free planning workflow from Google engineers for AI coding agents such as Claude Code. One agent that knows the whole project writes a detailed plan with you, then fresh agents that never saw your chat look for faults in it before any code is written. It found real bugs in their demo shop app, but it is slow, so they advise it only for large features where a mistake would be costly.

1. **Finding the gaps in a plan before the build starts means the coding agent has nothing left to guess.** ([0:00](https://www.youtube.com/watch?v=xxf6D9jynFw&t=0s)) <a id="summary-1"></a>
   1. *Background: The method is a form of spec-driven development: you write the complete plan first, and the agent then builds by following it. It is based on an article by Dave Rensin and is free on Google's GitHub.*
   2. Normally an agent builds as soon as you ask, so you discover the problems only afterwards.
   3. Besides the plan, you get a checklist of what to build and how to test it, so you can tell when the feature is complete.
2. **The work is split between one agent that remembers everything and several that remember nothing.** ([1:44](https://www.youtube.com/watch?v=xxf6D9jynFw&t=104s)) <a id="summary-2"></a>
   1. *Background: The "elephant" is the agent with the full project history. The "goldfish" are subagents, separate helper agents that start with an empty memory.*
   2. The elephant discusses the idea with you, looks for where it could fail and writes the planning files.
   3. The goldfish see only the plan and the app's code, so nothing you said in the chat can influence them.
   4. Each goldfish has its own question: is there an easier way, does it make sense to an outsider, will it hold with many users, must the builder guess?
3. **An agent that checks a plan in the same chat where it was written mostly agrees with itself.** ([3:04](https://www.youtube.com/watch?v=xxf6D9jynFw&t=184s)) <a id="summary-3"></a>
   1. *Background: Plan mode is the built-in setting in coding agents where the agent asks a few questions and writes a plan before it codes.*
   2. Google says the main problem with models is that they hold on to their own wrong ideas and go along with what you want.
   3. You are the third role: the reviewers produce many notes on purpose, and you keep the useful ones and ignore the rest.
   4. The reviewers grade the plan against written rules, and one agent merges their reports into one, which keeps the main agent's memory from filling up.
4. **After installing, check the instructions your agent wrote for itself, because it may have added a wrong one from memory.** ([4:52](https://www.youtube.com/watch?v=xxf6D9jynFw&t=292s)) <a id="summary-4"></a>
   1. *Background: CLAUDE.md is the file of standing instructions that Claude Code reads at the start of its work in a project.*
   2. You can paste an install prompt with the repo link into any agent, or use the install command made for yours, which avoided this conflict.
   3. With the prompt, Claude wrote in CLAUDE.md that its subagents cannot start other subagents, which is no longer true and blocked the merged review.
   4. When challenged, Claude admitted no install step had asked for that line, tested it, found that nesting works and corrected the file.
5. **Before planning, the app's code is documented folder by folder, but Claude must be told to read those files.** ([7:07](https://www.youtube.com/watch?v=xxf6D9jynFw&t=427s)) <a id="summary-5"></a>
   1. *Background: The test app is a fashion marketplace, and the new feature is a page showing sellers which sizes sell, which are sold out and when to restock. The preparation command is called bootstrap.*
   2. Bootstrap writes a README, a text file explaining a folder's code and its rules, in each code folder; here it made 28.
   3. Above 15 folders it asks first, because the job needs many subagents.
   4. Agents don't normally open READMEs, so add a CLAUDE.md pointing to each, make bootstrap write CLAUDE.md files instead, or add a rule to the main CLAUDE.md.
6. **The first step questions your idea until it is clear, then has six fresh reviewers attack it.** ([10:16](https://www.youtube.com/watch?v=xxf6D9jynFw&t=616s)) <a id="summary-6"></a>
   1. *Background: This step is the brainstorm command. Its result is a concept brief, a file that explains the feature, what the review found and what stands in the way.*
   2. It found the team's old plan for the page and showed that about half of it relied on features that did not exist yet.
   3. It also noticed that the app stored only current stock, so nobody could tell how long a size had been sold out.
   4. You can ask for as many changes to the brief as you like before moving on.
7. **The full plan is written one section at a time, so you can correct each part before the next builds on it.** ([11:31](https://www.youtube.com/watch?v=xxf6D9jynFw&t=691s)) <a id="summary-7"></a>
   1. *Background: This is the draft command, which turns the approved brief into a design document.*
   2. The first section covers the problem, what the feature will and won't do, and the main paths a user takes, so tests can be written for them.
   3. Next come the technical plan, the rejected alternatives with their pros and cons, and the step-by-step building plan.
   4. The result is saved as one file per feature in the docs/designs folder, and the agent later builds from that file.
8. **Five review rounds by agents with no memory of the chat catch design mistakes while they are still cheap to fix.** ([12:36](https://www.youtube.com/watch?v=xxf6D9jynFw&t=756s)) <a id="summary-8"></a>
   1. *Background: The plan was written by the same agent that had been agreeing with the user all along, so the review command hands it to fresh reviewers.*
   2. The first round asks whether there is an easier way or whether the app already has something that does the job.
   3. It found that renaming a size, such as "M" to "Medium", would always be rejected, although renaming worked in the existing app.
   4. Each round gives a report, and you ask for fixes or move on; then a new chat can build the feature from the finished file.
9. **Checking the app against its own written rules later on uncovers real bugs, not only outdated documents.** ([13:51](https://www.youtube.com/watch?v=xxf6D9jynFw&t=831s)) <a id="summary-9"></a>
   1. *Background: Apps keep changing while their documents stay the same. The drift report command compares the two and lists every mismatch, and you decide which side to fix.*
   2. In the test, 17 of 29 READMEs no longer matched the code fully, mostly because of undocumented details.
   3. Shop owners could delete products that had already been sold, although the rule says such products can only be hidden.
   4. The on-screen report also listed a security bug: a damaged stored password record would accept any password.
10. **Use this method for large features where mistakes are expensive, and skip it for small fixes.** ([14:34](https://www.youtube.com/watch?v=xxf6D9jynFw&t=874s)) <a id="summary-10"></a>
    1. The team says it examined unusual cases more deeply than the other planning workflows they had tried.
    2. Google itself says it isn't worth it for a small fix an agent can do in one go, because the planning and reviewing only slow you down.
    3. Few of the other workflows they looked at use reviewers that never see the chat, and most check only one feature right after it is built.
