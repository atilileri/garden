---
title: "Anthropic Engineer Just Revealed How To 100x Claude Code"
description: "The AI LABS channel walks through an article by Addy Osmani, an engineer at Anthropic, about coding agents: AI tools such as Claude Code that write and run code on their own."
date: "2026-12-10"
tags: ["ai-coding-workflow", "agent-trust-and-verification", "claude-code", "prompting", "agent-delegation", "verification"]
video_id: "0niAU07t8cc"
aliases: ["videos/0niAU07t8cc"]
publish: true
---

AI LABS · 2026-12-10 · 13:27 · [Watch on YouTube](https://www.youtube.com/watch?v=0niAU07t8cc)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261211-video-anthropic-engineer-just-revealed-how-to-100x.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261211-video-anthropic-engineer-just-revealed-how-to-100x.md)

[![Anthropic Engineer Just Revealed How To 100x Claude Code](https://i.ytimg.com/vi/0niAU07t8cc/hqdefault.jpg)](https://www.youtube.com/watch?v=0niAU07t8cc)

## Özet

**Kısaca:** AI LABS kanalı, Anthropic mühendisi Addy Osmani'nin kodlama agent'ları (Claude Code gibi, kodu kendi başına yazıp çalıştıran yapay zekâ araçları) üzerine yazısını anlatıyor. Osmani'ye göre sınırı çoğu zaman modelin gücü değil, bizim küçük istekler vermemiz belirliyor. Çözüm çok daha büyük işler istemek, ama önce agent'a kendi işini güvenilir biçimde kontrol edebileceği bir yol vermek gerekiyor.

1. **Agent'lara küçük işler veriyoruz, çünkü modeller insan hızına göre plan yapıyor, biz de onları daha büyük işlerde hiç denemiyoruz.** ([0:00](https://www.youtube.com/watch?v=0niAU07t8cc&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Model var olan metinlerden öğrenir. O metinlerdeki proje planlarını da kodu elle yazan insanlar, yine insanlar için hazırlamıştı.*
   2. Plan istendiğinde agent işi çoğu zaman haftalar süren aşamalara bölüyor, oysa aynı işi artık günler içinde yapabilir.
   3. Agent'lar kolay işleri iyi yaptığı için hep kolay iş veriyoruz, sonra da denemeden daha fazlasını yapamayacaklarını varsayıyoruz.
   4. Osmani, eskiden agent'la birlikte üç ay sürecek işin artık yaklaşık iki haftada bittiğini söylüyor.
2. **Agent'larla çalışmanın dört seviyesi var ve her seviyede işi daha az yapıp daha çok değerlendiriyorsunuz.** ([2:18](https://www.youtube.com/watch?v=0niAU07t8cc&t=138s)) <a id="ozet-2"></a>
   1. *Arka plan: Seviyelerin adı, geliştirmenin ne kadar hızlanıp kolaylaştığına göre 2x, 5x, 10x ve 100x. Her biri önce kendine özgü bir hazırlık istiyor.*
   2. 2x'te agent, dış araç bağlantıları (MCP) ve tekrar kullanılabilir talimatlarla (skill) tek tek küçük işler yapıyor, siz inceliyorsunuz; çoğu kişi burada ama kendini 10x'te sanıyor.
   3. 5x'te birkaç agent aynı anda çalışıyor ve siz onları koordine ediyorsunuz; 10x'te özellikleri topluca verip hepsinin çalıştığını kontrol ediyorsunuz.
   4. 100x'te soru "nasıl daha hızlı yaparız"dan "aslında ne var olmalı"ya dönüyor; size düşen muhakeme ve zevk.
3. **Güvenli gelenin çok ötesini isteyin ve agent'a büyük düşünebileceğini açıkça söyleyin.** ([4:12](https://www.youtube.com/watch?v=0niAU07t8cc&t=252s)) <a id="ozet-3"></a>
   1. *Arka plan: Agent'a sırada ne yapılacağını sorduğunuzda, kendi hâline kalırsa karanlık mod gibi küçük ve bildik şeyler öneriyor.*
   2. Mühendis Lauren Tan'a göre prompt'lar biraz hayalperest gelmeli; örneğin hiçbir şeyi bozmadan kod tabanının yarısını silmesini istemek gibi.
   3. "Be bold" (cesur ol) gibi kısa ifadeler işe yarıyor, çünkü eğitim verisi modele büyük denemeleri mantıksız gösteriyor.
   4. Osmani'nin prompt'unda agent, müşterilerinize göz diken iki kişilik yeni bir startup oluyor: nereden başlar, neyi yapmaz, kullanıcıyı hangi dertten kurtarır, iki haftada ne çıkarır?
4. **Her süre tahminini 30'a bölün ve buna yetişmek için nelerin doğru olması gerektiğini sorun; sizi asıl yavaşlatan şey böyle ortaya çıkıyor.** ([5:55](https://www.youtube.com/watch?v=0niAU07t8cc&t=355s)) <a id="ozet-4"></a>
   1. *Arka plan: Bu, Osmani'nin ikinci prompt'u. Yol haritanızı ve bekleyen işleri veriyor, geliştirmenin 10 kat ucuzladığını ama inceleme kapasitenizin ve kullanıcı ilgisinin aynı kaldığını söylüyorsunuz.*
   2. Üç ay yaklaşık üç güne iniyor; agent'a da cevabı bugünkü temponuza uydurmak için yumuşatmaması söyleniyor.
   3. Agent engelleri üç gruba ayırıyor. İlk ikisi, ne yapılsa zaman alan gerçek kısıtlar ve yalnızca geliştirme eskiden yavaş olduğu için var olan miras kısıtlar.
   4. Üçüncü grup doğrulama boşlukları: işin, henüz kimsenin kontrol edemediği kısımları.
5. **Çok kısa tarih, tutulması gereken bir söz değil, zamanın nereye gittiğini bulmanın bir yolu.** ([6:48](https://www.youtube.com/watch?v=0niAU07t8cc&t=408s)) <a id="ozet-5"></a>
   1. *Arka plan: Osmani'nin örneği, kurumsal müşterilerin iş hesabıyla giriş yapabilmesi. Üç ay olarak planlanan bu proje 30'a bölününce üç güne iniyor.*
   2. Güvenlik incelemesi ve müşterilerin BT ekiplerini sürece katmak yine zaman alıyor, ama iki onay isteyen planlama belgesinden vazgeçilebilir.
   3. Asıl sorun, giriş sayfasının iyi görünüp görünmediğini söyleyecek bir testin olmaması; agent işi iyi yapıp yapmadığını bilemiyor.
   4. İş üç gün yerine iki hafta sürebilir, ama ürün yine de gerçek kullanıcılara daha erken ulaşır ve neyin kalıp neyin gideceği daha erken anlaşılır.
6. **Büyük bir iş vermeden önce "bitti"nin ne demek olduğunu, agent'ın kendi kendine kontrol edebileceği biçimde yazın.** ([9:05](https://www.youtube.com/watch?v=0niAU07t8cc&t=545s)) <a id="ozet-6"></a>
   1. *Arka plan: Agent'lar bozuk özellikleri de çalışanlar kadar hızlı üretiyor. Yazılı bir tanım yoksa bittiğine kendileri karar verdikleri anda duruyorlar.*
   2. Bir dosyaya "kayıt mobilde çalışıyor", "testler geçiyor" gibi kontrol edilebilir koşullar yazın; her madde net biçimde ya geçer ya kalır.
   3. Bir özelliğin bütün testlerini önceden yazan ayrı bir agent kurun; geliştiren agent da hepsi geçene kadar çalışsın.
   4. Agent'ın yazdığı testler çoğu zaman bazı hataları kaçırıyor. Kendi işini kontrol etmek için neyin eksik olduğunu sorun ve onu sağlayın: tarayıcı, test verisi ya da deneme hesabı.
7. **Görünümü ölçecek bir testin olmadığı tasarım işlerinde önce hızlı bir taslağı onaylayın, sonra agent'tan onu birebir tutturmasını isteyin.** ([9:59](https://www.youtube.com/watch?v=0niAU07t8cc&t=599s)) <a id="ozet-7"></a>
   1. Tekrar kullanılabilir bir talimat dosyası (skill), agent'a tek sayfalık basit bir HTML sürümü yaptırıyor; bunu değiştirmek bitmiş uygulamayı değiştirmekten çok daha hızlı.
   2. Taslak içinize sindiğinde piksel piksel tutturulacak hedef oluyor; farklar da iş size gelmeden yakalanıyor.
8. **Agent'ın işini ne sıklıkla geri aldığınız ya da düzelttiğiniz, kontrollerinizin daha fazlasını istemeye yetip yetmediğini gösteriyor.** ([10:32](https://www.youtube.com/watch?v=0niAU07t8cc&t=632s)) <a id="ozet-8"></a>
   1. *Arka plan: Testler yalnızca yazıldıkları şeyi yakalar, bu yüzden bazı sorunlar gözden kaçar. Osmani geri alınan işlerin oranına "slop meter" diyor; slop, özensiz yapay zekâ çıktısı demek.*
   2. learnings.md adlı bir dosya tutun; ilk satırı, her geri alma ya da düzeltme isteğinizde agent'a ne öğrendiğini yazmasını söylesin.
   3. Dosyayı her oturumun başında okunan CLAUDE.md'de (başka araçlarda AGENTS.md) belirtin, çünkü agent onu kendiliğinden açmıyor.
   4. Haftada bir uzunluğuna bakın; büyüyorsa daha büyük bir iş istemeden önce kontrolleri sıkılaştırın.
9. **Testler sağlamsa bütün özellikleri tek seferde verin; rakip fikirleri de tartışmak yerine yaptırıp deneyin.** ([11:29](https://www.youtube.com/watch?v=0niAU07t8cc&t=689s)) <a id="ozet-9"></a>
   1. Agent, kalite çıtanıza ulaşana kadar saatlerce çalışabiliyor; tek seferde, özellikleri tek tek vermeye göre çok daha fazla iş çıkıyor.
   2. Agent'lar her fikrin hızlı bir sürümünü yapıp hangisinin işe yaradığını gösterebilir. Kural şu: yapmak planlamaktan kısa sürüyorsa planlamayı atlayın.
10. **Agent'ın başaramadığı işlerin listesini tutun ve her yeni modelde yeniden deneyin, çünkü başarısızlıkların çoğu modelin sınırından kaynaklanmıyor.** ([12:02](https://www.youtube.com/watch?v=0niAU07t8cc&t=722s)) <a id="ozet-10"></a>
    1. *Arka plan: Liste, projede duran IMPOSSIBLE.md adlı bir dosya. CLAUDE.md'de de belirtiliyor ki agent bir iş başarısız olduğunda oraya kendisi eklesin.*
    2. Her kayıtta ne istendiği, neyin ters gittiği ve üç nedenden biri yazıyor: belirsiz istek, işi kontrol etmenin yolu olmaması ya da modelin henüz yapamaması.
    3. En sık görülenler ilk iki neden. Bu da Osmani'nin, agent'ları küçük ya da belirsiz isteklerin tuttuğu görüşünü destekliyor.
    4. Yeniden denemeden önce isteği netleştirin ve daha iyi bir kontrol ekleyin; sonra bu kez işe yarayanlara göre hedefinizi büyütün.

## Summary

**In short:** The AI LABS channel walks through an article by Addy Osmani, an engineer at Anthropic, about coding agents: AI tools such as Claude Code that write and run code on their own. His point is that the limit is usually how small our requests are, not what the model can do. The way out is to ask for much bigger things, but only after giving the agent a reliable way to check its own work.

1. **We give agents small jobs because the models plan at human speed and because we never test them on anything bigger.** ([0:00](https://www.youtube.com/watch?v=0niAU07t8cc&t=0s)) <a id="summary-1"></a>
   1. *Background: A model learns from existing text, and the project plans in that text were made by people, for people writing code by hand.*
   2. Asked to plan a build, an agent often splits it into phases lasting weeks, though it could now do the same work in days.
   3. Agents do easy tasks well, so we keep giving them easy tasks and then assume, without evidence, that they can't handle more.
   4. Osmani says work that would have taken him and the agent three months now takes about two weeks.
2. **There are four levels of working with agents, and at each one you do less of the work and more of the judging.** ([2:18](https://www.youtube.com/watch?v=0niAU07t8cc&t=138s)) <a id="summary-2"></a>
   1. *Background: The levels are called 2x, 5x, 10x and 100x, after how much faster and easier building gets. Each one needs its own setup first.*
   2. At 2x the agent does one small task at a time, using connections to outside tools (MCPs) and reusable instructions (skills), and you review; most people are here but believe they are at 10x.
   3. At 5x several agents work in parallel and you coordinate them; at 10x you hand over whole sets of features and check that everything works.
   4. At 100x the question changes from how to build faster to what should exist at all, so your part is judgment and taste.
3. **Ask for far more than feels safe, and tell the agent plainly that it may go big.** ([4:12](https://www.youtube.com/watch?v=0niAU07t8cc&t=252s)) <a id="summary-3"></a>
   1. *Background: Left alone, agents asked what to build next suggest small, familiar things such as a dark mode.*
   2. Engineer Lauren Tan says prompts "should feel a little delusional", for example asking to delete half the codebase without breaking anything.
   3. Short phrases such as "be bold" or "we can definitely do our own thing" help, because the model's training data makes big attempts look unreasonable.
   4. Osmani's prompt has the agent act as a new two-person startup after your customers: where it would start, what it would skip, which user annoyances it would remove, and what could be built in two weeks.
4. **Divide every time estimate by 30 and ask what would have to be true to hit it, because that shows what really slows you down.** ([5:55](https://www.youtube.com/watch?v=0niAU07t8cc&t=355s)) <a id="summary-4"></a>
   1. *Background: This is Osmani's second prompt. You paste in your roadmap and backlog, and tell the agent that building is now 10 times cheaper while your review time and users' attention are unchanged.*
   2. Three months becomes about three days, and the agent is told not to water down its answer to fit your current pace.
   3. It sorts the obstacles into three groups: real constraints that take time regardless, and inherited constraints, meaning steps that exist only because building used to be slow.
   4. The third group is verification gaps: parts of the work that nobody has a way to check yet.
5. **The very short deadline is a way to find where time goes, not a promise you must keep.** ([6:48](https://www.youtube.com/watch?v=0niAU07t8cc&t=408s)) <a id="summary-5"></a>
   1. *Background: Osmani's example is letting business customers sign in with their work account, a project planned at three months that becomes three days when divided by 30.*
   2. The security review and getting the customers' IT teams on board still take time, but a planning document that needs two approvals can be dropped.
   3. The real problem is that no test can say whether the sign-in page looks good, so the agent can't know if it did well.
   4. The result may be two weeks instead of three days, which still puts the product in front of real users sooner, so you learn earlier what to keep or drop.
6. **Before handing over anything big, write down what "done" means in a form the agent can check by itself.** ([9:05](https://www.youtube.com/watch?v=0niAU07t8cc&t=545s)) <a id="summary-6"></a>
   1. *Background: Agents build broken features as fast as working ones, and without a written definition they stop whenever they decide they are finished.*
   2. List checkable conditions in a file, such as "signup works on mobile" and "tests pass", so every item is a clear pass or fail.
   3. Set up a separate agent that writes all the tests for a feature first; the building agent then continues until every test passes.
   4. Agent-written tests often miss ways things can break, so ask what it is missing to check its own work, then provide it: a browser, test data or a sandbox account.
7. **For design, where no test can judge the look, approve a quick mock-up first and have the agent match it exactly.** ([9:59](https://www.youtube.com/watch?v=0niAU07t8cc&t=599s)) <a id="summary-7"></a>
   1. A reusable instruction file (a skill) makes the agent build a simple one-page HTML version, which is much faster to change than a finished app.
   2. Once it looks right to you, it becomes the pixel-perfect target, so mismatches are caught before the work reaches your review.
8. **How often you undo or fix the agent's work tells you whether your checks are good enough to ask for more.** ([10:32](https://www.youtube.com/watch?v=0niAU07t8cc&t=632s)) <a id="summary-8"></a>
   1. *Background: Tests only catch what they were written for, so some problems slip through. Osmani calls the rate of undone work the "slop meter", slop being careless AI output.*
   2. Keep a file called learnings.md whose first line tells the agent to write down what it learned each time you ask for an undo or a fix.
   3. Mention it in CLAUDE.md (or AGENTS.md in other tools), the file read at the start of every session, because the agent won't open it by itself.
   4. Look at its length once a week; if it is growing, tighten the checks before asking for anything bigger.
9. **Once the tests hold up, hand over all the features at once and build rival ideas instead of debating them.** ([11:29](https://www.youtube.com/watch?v=0niAU07t8cc&t=689s)) <a id="summary-9"></a>
   1. The agent can work for hours until it meets your quality bar, so one run delivers much more than going feature by feature.
   2. Agents can make a quick version of each idea to show which one works; the rule is to skip planning when building takes less time than planning.
10. **Keep a list of the tasks the agent failed at and retry them with every new model, because most failures were not the model's limit.** ([12:02](https://www.youtube.com/watch?v=0niAU07t8cc&t=722s)) <a id="summary-10"></a>
    1. *Background: The list is a file in the project called IMPOSSIBLE.md, also mentioned in CLAUDE.md so that the agent adds to it whenever a task fails.*
    2. Each entry records what you asked, what went wrong and one of three reasons: an unclear request, no way to check the work, or something the model can't do yet.
    3. The first two reasons are the most common, which supports Osmani's point that small or unclear requests hold agents back.
    4. Before a retry, make the request clearer and add a better check; then let your ambition grow with whatever works this time.
