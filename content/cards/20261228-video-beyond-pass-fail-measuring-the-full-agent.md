---
title: "Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify"
description: "Sean Roberts, who leads applied AI at the web hosting company Netlify, explains how to test whether AI agents can really work with your product, for example through an MCP server (a connector that gi…"
date: "2026-12-10"
tags: ["evals", "mcp", "verification", "agent-skills", "model-and-harness-choice", "developer-experience", "agent-experience"]
video_id: "3wXJbjV6YAE"
aliases: ["videos/3wXJbjV6YAE"]
publish: true
---

Agentic AI Foundation · 2026-12-10 · 28:18 · [Watch on YouTube](https://www.youtube.com/watch?v=3wXJbjV6YAE)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261228-video-beyond-pass-fail-measuring-the-full-agent.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261228-video-beyond-pass-fail-measuring-the-full-agent.md)

[![Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify](https://i.ytimg.com/vi/3wXJbjV6YAE/hqdefault.jpg)](https://www.youtube.com/watch?v=3wXJbjV6YAE)

## Özet

**Kısaca:** Web barındırma şirketi Netlify'da uygulamalı yapay zekâ ekibini yöneten Sean Roberts, AI agent'ların ürününüzle gerçekten iyi çalışıp çalışmadığının nasıl ölçüleceğini anlatıyor; örneğin bir MCP server (agent'a bir servisin araçlarını sunan bağlantı) üzerinden. Eval denen alışılmış otomatik agent testleri yalnızca "geçti" ya da "kaldı" der; boşa giden adımları, hiç kullanılmayan araçları ve hatanın kimden kaynaklandığını gizler. Önerisi, agent'ın izlediği yolun tamamını puanlamak, tek bir şeyi değiştirerek kurulumları karşılaştırmak ve neyin düzeltileceğine bu sonuçlara göre karar vermek; Netlify'ın ücretsiz aracı AXIS bunu yapıyor.

1. **Agent'lar artık ürünleri insanlar adına kullanıyor; bu yüzden bir agent'ın ürününüzle ne kadar rahat çalıştığı ayrıca ele alınmalı.** ([0:26](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=26s)) <a id="ozet-1"></a>
   1. *Arka plan: Roberts buna agent experience (AX) diyor. Kullanıcı deneyiminin (ürünü kullanan insanlar) ve geliştirici deneyiminin (ürünün üzerine yazılım geliştirenler) yanında durur, ikisinin de yerini almaz.*
   2. Restoranın kuryeye hizmet etmesi gibi: yemeği kurye alır, ama asıl müşteri onu gönderen kişidir.
   3. MCP server mı, skill mi (agent'lar için paketlenmiş talimatlar) diye sormak yanlış, çünkü ikisi de iyi bir agent deneyiminin yalnızca araçları.
   4. Komut satırı araçları (CLI), API'ler, dokümanlar, repo düzeni ve web araması da bu deneyimi belirler; aynı ölçüm yöntemi doküman, skill ve CLI için de geçerli.
2. **"Geçti" ya da "kaldı" sonucu, agent'ın oraya nasıl vardığını ve başarısızlıkta düzeltmenin kime düştüğünü göstermez.** ([4:44](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=284s)) <a id="ozet-2"></a>
   1. *Arka plan: Bir agent çalışması aşamalardan oluşur: görevi anlamak, araçları keşfetmek, birini seçmek, çağırmak, hatadan toparlanmak ve işi bitirmek. Eval genellikle yalnızca son aşamaya bakar.*
   2. Testi geçen bir örnekte 14 turun 11'i build hatalarına gitti, ardından agent doğrudan web API'sini çağırdı.
   3. O çalışmada MCP server hazırdı ama hiç kullanılmadı; yeşil onay işareti bunu belli etmedi.
   4. Aynı başarısızlığın nedeni sunucu hatası, ortamdaki eksik izinler ya da belirsiz ad ve açıklamalar yüzünden yanlış araç seçimi olabilir.
3. **Gerçekçi görevlerle tekrarlanabilir testler yoksa ekipler agent araçlarını sezgiyle değiştirir ve bir şeyin iyileşip iyileşmediğini bilemez.** ([7:14](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=434s)) <a id="ozet-3"></a>
   1. *Arka plan: Sentetik test, gerçek kullanıcıları izlemek yerine hazır bir senaryoyu kontrollü koşullarda tekrar tekrar çalıştırır.*
   2. Netlify eskiden odada sesi en çok çıkana uyuyor ya da bir iki deneme yapıp "daha iyi görünüyor" diyerek karar veriyordu.
   3. Konu şirket için ticari açıdan da önemli: Netlify'da kayıtların ödeyen müşteriye en yüksek oranda dönüştüğü kanal MCP.
   4. İşe yarar bir ölçüm için her çağrının ve kararın kaydı gerekir; ayrıca genel bir sıralama yerine kendi senaryolarınız, puanlama ölçütleriniz, agent'larınız ve sunucu ayarlarınız.
4. **Hedefi, ortamı, servisi ve agent'ı ayrı ayrı puanlamak, başarıyla biten bir çalışmada bile neyin kötü gittiğini gösterir.** ([9:45](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=585s)) <a id="ozet-4"></a>
   1. *Arka plan: AXIS, Netlify'ın ücretsiz ve açık kaynaklı komut satırı aracı. Gerçek agent'lara bir görev yaptırır, her çalışmaya 0-100 arası puan verir ve nedenini bir raporla açıklar.*
   2. Hedefe ulaşmak puanın %40'ı; sorunsuz bir ortam, güvenilir bir servis ve agent'ın yerinde araç seçimi %20'şer.
   3. Her araç çağrısı da puanlanır: en ağır ölçüt gerekli olup olmadığı (%40), ardından ilgililik ve boyut (%20'şer), sonra başarı ve hız (%10'ar).
   4. Örnek bir çalışma hedeften 92, servisten 86 aldı; ama ortamdan yalnızca 41, agent'tan 47.
5. **Bir tasarım sorusunu yanıtlamak için birkaç agent'a aynı görevi verip tek bir şeyi değiştirin; bu denemede daha çok araç sunmak zarar vermedi.** ([13:58](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=838s)) <a id="ozet-5"></a>
   1. *Arka plan: AXIS'te senaryo küçük bir dosyadır: gerçekçi bir prompt, değerlendirici için kontroller ve kurulumun tek noktada ayrışan sürümleri, yani varyantlar. Goose ve Codex de Claude Code gibi kod yazan agent'lar.*
   2. Kontroller çıktının yanı sıra izlenen yolu da kapsayabilir; örneğin sunucunun kendi deploy aracının diğer yöntemlerden önce çağrılmış olması.
   3. Az sayıda araç, her API endpoint'i için bir araç ve MCP'siz kurulum; Claude Code, Codex ve Goose üzerinde toplam dokuz çalışmayla karşılaştırıldı.
   4. Tüm araçlar 96-97, az araç 94-96, MCP'siz kurulum 82-91 puan aldı; bağlam boyutu (agent'ın aklında tutması gereken metin) neredeyse değişmedi.
6. **Agent'ın adımlarının kaydı belirli düzeltmelere işaret eder; çok araçla alınan iyi sonuç ise sizin araçlarınızın anlaşılır olduğunu kanıtlamaz.** ([17:35](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1055s)) <a id="ozet-6"></a>
   1. *Arka plan: OpenAPI spec, bir web API'sinin makinenin okuyabildiği tarifidir. Bazı araçlar bundan otomatik olarak MCP araçları üretebilir.*
   2. İlk yararlı çağrıdan önceki çok sayıda çağrı belirsiz ad ve açıklamalara, girdiyi değiştirerek tekrarlanan çağrılar zayıf girdi tanımlarına ya da hata mesajlarına işaret eder.
   3. Önce benzer ama yanlış aracın seçilmesi daha az ve daha net araç gerektirir; agent MCP'yi bırakıyorsa en kolay yol MCP olmalıdır.
   4. Netlify'ın otomatik üretilen sunucusu agent'ları şaşırttı, çünkü yalnızca "account" denen alanlar kullanıcı, ekip ya da başka bir şey anlamına gelebiliyordu.
7. **İnsanların gerçekten kullandığı agent'ları sık sık test edin, çünkü agent'lar içlerindeki modellerden daha hızlı değişiyor.** ([19:21](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1161s)) <a id="ozet-7"></a>
   1. *Arka plan: Agent, modelin etrafındaki programdır; hangi aracın nasıl kullanılacağını o belirler. Bu yüzden aynı model, agent güncellenince farklı davranabilir.*
   2. Agent geliştiricileri haftada yüzlerce değişiklik yayımlıyor; yalnızca modeli test etmek hem az şey söyler hem de geç kalır.
   3. Agent'lar artık doküman linki verilse bile çoğu zaman sayfayı açmadan önce web'de arama yapıyor; aramada çıkmayan içerik gözden kaçabilir.
   4. Geliştiriciler için iyi olan araç agent'ı yine de zorlayabilir: iş sırasında kendini güncelleyen bir CLI insana yarar, tek başına çalışan agent'ın akışını bozar.
8. **İyi bir sonucu referans olarak saklayın, testleri düzenli tekrarlayın; kimin harekete geçeceğini düşen puan göstersin.** ([21:19](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1279s)) <a id="ozet-8"></a>
   1. *Arka plan: Netlify, AXIS'i CI içinde, yani kod değişikliklerinde çalışan otomatik kontrollerde kullanıyor. Olağan dalgalanmayı aşan bir düşüş değişikliği durdurabiliyor.*
   2. Bu testler masraflı; her commit yerine belirli aralıklarla ve riskli değişikliklerde çalıştırın.
   3. Servis puanı düşerse iş sunucunun sahiplerine, ortam puanı düşerse platform ya da repo sahiplerine gider; agent puanındaki düşüş araç adlarına ve açıklamalarına işaret eder.
   4. Çözümünün agent'lara yaradığını söyleyen satıcılar haklı olabilir; ama iddiayı önce AXIS ya da benzeri bir araçla sınayın.
9. **Yayından önceki testler bir değişikliğin işe yarayıp yaramadığını, gerçek kullanımdan gelen sinyaller ise sırada neye bakılacağını gösterir.** ([24:41](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1481s)) <a id="ozet-9"></a>
   1. *Arka plan: Dinleyicilerden biri, bu hazır testlerin (offline eval) agent'ları gerçek kullanımda izlemekle (online eval) nasıl birleştiğini sordu. Roberts, konuşmanın esas olarak ilk türle ilgili olduğunu söyledi.*
   2. Roberts gerçek kullanım için agent'ların hata bildirebileceği bir araç, zaman aşımı gibi olağan izleme verileri ve kullanıcı geri bildirimi öneriyor.
   3. Adım adım test, bir keresinde her şeyin belli bir noktaya kadar çalışıp yalnızca Codex'te bozulduğunu gösterdi; Netlify da konuyu OpenAI'a iletebildi.

## Summary

**In short:** Sean Roberts, who leads applied AI at the web hosting company Netlify, explains how to test whether AI agents can really work with your product, for example through an MCP server (a connector that gives agents tools for a service). The usual automated tests of agents, called evals, only say pass or fail, so they hide wasted steps, ignored tools and whose fault a failure was. The advice is to score the agent's whole path, compare setups with one thing changed, and use the results to decide what to fix; Netlify's free tool AXIS does this.

1. **Agents now use products on behalf of people, so how easily an agent can work with your product deserves its own attention.** ([0:26](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=26s)) <a id="summary-1"></a>
   1. *Background: Roberts calls this agent experience (AX). It sits next to user experience (people using the product) and developer experience (developers building on it), and replaces neither.*
   2. It is like a restaurant serving a delivery courier: the courier picks up the food, but the real customer is the person who sent them.
   3. Whether MCP servers or skills (packaged instructions for agents) are better is the wrong question, because both are only means to a good agent experience.
   4. Command-line tools (CLIs), APIs, docs, repo layout and web search also shape that experience, and the same way of measuring works for docs, skills and CLIs.
2. **A pass or fail result hides how the agent got there and, when it fails, who has to fix it.** ([4:44](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=284s)) <a id="summary-2"></a>
   1. *Background: An agent's run has stages: understand the task, discover the tools, choose one, call it, recover from errors and finish. An eval usually checks only the last stage.*
   2. In one example that passed, 11 of 14 turns were lost to build failures, and the agent then called the web API directly.
   3. The MCP server was available in that run but never used, and the green check did not flag it.
   4. The same fail can mean a server error, missing permissions in the environment, or a wrong tool choice caused by unclear names and descriptions.
3. **Without repeatable tests of realistic tasks, teams change their agent tools on hunches and cannot tell whether anything improved.** ([7:14](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=434s)) <a id="summary-3"></a>
   1. *Background: A synthetic test runs a prepared scenario again and again under controlled conditions, instead of watching real users.*
   2. Netlify used to follow the loudest person in the room, or try something once or twice and decide it looked better.
   3. This matters to its business: MCP is the channel where the largest share of Netlify's sign-ups become paying customers.
   4. Useful measurement needs a record of every call and decision, plus your own scenarios, scoring rules, agents and server settings rather than a public leaderboard.
4. **Scoring the goal, the environment, the service and the agent separately shows what went badly even in a run that succeeded.** ([9:45](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=585s)) <a id="summary-4"></a>
   1. *Background: AXIS is Netlify's free, open source command-line tool. It has real agents do a task and gives each run a score from 0 to 100, with a report explaining it.*
   2. Reaching the goal counts for 40%; a clean environment, a reliable service and sensible tool choices by the agent count for 20% each.
   3. Each tool call is also rated: whether it was necessary weighs most (40%), then relevance and size (20% each), then success and speed (10% each).
   4. One illustrative run scored 92 on the goal and 86 on the service, but only 41 on the environment and 47 on the agent.
5. **To answer a design question, give several agents the same task and change only one thing; here, offering more tools did not hurt.** ([13:58](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=838s)) <a id="summary-5"></a>
   1. *Background: In AXIS a scenario is a small file with a realistic prompt, checks for a judge, and variants, meaning versions of the setup that differ in one thing. Goose and Codex are coding agents, like Claude Code.*
   2. The checks can cover the path as well as the output, for example that the server's own deploy tool was called before any other method.
   3. The test compared a few tools, one tool per API endpoint, and no MCP at all, on Claude Code, Codex and Goose: nine runs.
   4. All tools scored 96 to 97, a few tools 94 to 96 and no MCP 82 to 91, while the context size (text the agent must hold) barely changed.
6. **The record of an agent's steps points to specific fixes, and a good result for many tools does not prove that your own tools are clear.** ([17:35](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1055s)) <a id="summary-6"></a>
   1. *Background: An OpenAPI spec is a machine-readable description of a web API. Generators can turn one into MCP tools automatically.*
   2. Many calls before the first useful one suggest unclear names and descriptions; repeated calls with tweaked inputs suggest poor input definitions or error messages.
   3. Picking a wrong, similar tool first calls for fewer, clearer tools; giving up on MCP means the MCP route must become the easiest one.
   4. Netlify's own generated server confused agents, because fields simply called "account" could mean a user, a team or something else.
7. **Test the agents people actually use, and test them often, because agents change faster than the models inside them.** ([19:21](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1161s)) <a id="summary-7"></a>
   1. *Background: An agent is the program around a model: it decides which tools to use and how. The same model can therefore behave differently after an agent update.*
   2. Agent makers ship changes hundreds of times a week, so testing only the model tells you too little, too late.
   3. Agents now often search the web before opening a page, even when given a docs link, so content that search cannot find may be missed.
   4. A tool that is good for developers can still fail agents: a CLI that updates itself mid-task helps people but breaks an agent working alone.
8. **Save a good result as the reference, repeat the tests regularly, and let the score that dropped tell you who should act.** ([21:19](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1279s)) <a id="summary-8"></a>
   1. *Background: Netlify runs AXIS in CI, the automatic checks that run on code changes. A drop larger than normal variation can then block a change.*
   2. These tests cost money, so run them on a schedule and for risky changes rather than on every commit.
   3. A lower service score goes to the server's owners, a lower environment score to the platform or repo owners; a lower agent score points to tool names and descriptions.
   4. Vendors may be right that their solution helps agents, but test the claim first, with AXIS or a similar tool.
9. **Tests run before release show whether a change helps, while signals from real use show what to look at next.** ([24:41](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1481s)) <a id="summary-9"></a>
   1. *Background: An audience member asked how such prepared tests (offline evals) connect to monitoring agents in real use (online evals). Roberts said the talk is mainly about the first kind.*
   2. For real use, Roberts suggests a tool agents can call to report errors, normal monitoring such as timeouts, and feedback from users.
   3. Step-by-step testing once showed that everything worked up to one point and then failed only in Codex, so Netlify could take it to OpenAI.
