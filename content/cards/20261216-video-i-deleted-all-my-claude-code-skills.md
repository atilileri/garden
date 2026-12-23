---
title: "I Deleted ALL My Claude Code Skills"
description: "Owain Lewis, an AI engineer who runs a consultancy, argues that developers install too many agent skills: instruction files that an AI coding agent loads when it thinks a task needs them."
date: "2026-12-15"
tags: ["agent-skills", "context-engineering", "ai-coding-workflow", "agent-trust-and-verification", "claude-code", "evals", "prompting", "software-factory", "minimum-effective-dose", "benchmarks"]
video_id: "xFBAekrNIPs"
aliases: ["videos/xFBAekrNIPs"]
publish: true
---

Owain Lewis - 100x  · 2026-12-15 · 23:01 · [Watch on YouTube](https://www.youtube.com/watch?v=xFBAekrNIPs)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261216-video-i-deleted-all-my-claude-code-skills.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261216-video-i-deleted-all-my-claude-code-skills.md)

[![I Deleted ALL My Claude Code Skills](https://i.ytimg.com/vi/xFBAekrNIPs/hqdefault.jpg)](https://www.youtube.com/watch?v=xFBAekrNIPs)

## Özet

**Kısaca:** Bir danışmanlık şirketi yöneten yapay zekâ mühendisi Owain Lewis, geliştiricilerin gereğinden fazla agent skill kurduğunu savunuyor; skill, kod yazan yapay zekâ agent'ının gerekli gördüğünde yüklediği talimat dosyası demek. Lewis kendi skill'lerinin neredeyse hepsini silmiş ve çok daha iyi sonuç aldığını söylüyor; Anthropic'in, Vercel'in ve akademik araştırmacıların testlerini de kanıt gösteriyor. Önerisi şu: sıfır skill'le başlayın, tek bir kısa iş akışı dosyası yazın, değişmeyen her adımı script'lere taşıyın ve bir skill'i ancak onunla ve onsuz yapılan test işe yaradığını gösterirse tutun.

1. **Skill'ler agent'ın kendi başına yapamadığı işlerde faydalı, ama fazlası kod yazan agent'ı kötüleştiriyor.** ([0:00](https://www.youtube.com/watch?v=xFBAekrNIPs&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Skill, agent'a bir işi her seferinde aynı şekilde nasıl yapacağını gösteren bir talimat dosyası (SKILL.md) ve bazen script'ler içeren bir klasördür.*
   2. Bazı skill'ler modelin zaten bildiğini anlatıyor, örneğin Git worktree'nin (bir reponun paralel çalışma kopyası) ne olduğunu; bu da yalnızca token, yani ücreti ödenen metin birimi harcıyor.
   3. Bazıları her adımı dikte ediyor; bu, yetenekli bir çalışanın tepesinde dikilmeye benziyor ve talimatı yazanın aklına gelmeyen çözümlerin önünü kesiyor.
   4. Skill'ler zamanla birikip eskiyor; birbirleriyle çelişiyor ya da silinmiş dosyaları gösteriyor, model de dikkatini bunları ayıklamaya harcıyor.
2. **İki araştırmaya göre, fazladan talimatların çoğu yeni modellerde maliyeti artırıyor ama sonucu iyileştirmiyor.** ([2:54](https://www.youtube.com/watch?v=xFBAekrNIPs&t=174s)) <a id="ozet-2"></a>
   1. *Arka plan: Anthropic, Claude modellerini ve kod agent'ı Claude Code'u geliştiren şirket; system prompt ise agent'ın her istekten önce okuduğu yerleşik metin. SWE-Skills-Bench, aynı kodlama görevlerini herkese açık 98 skill'le ve onlarsız çalıştıran akademik bir test.*
   2. Anthropic, yeni modelleri için Claude Code'un system prompt'unun %80'inden fazlasını sildi ve performans düşmedi; çünkü eski kurallar modeli fazla kısıtlıyor, çoğu zaman da birbiriyle çelişiyordu.
   3. Eski prompt alışkanlıkları doğruluğu artırmadan para harcatıyor: "yaptığını tekrar kontrol et" demek maliyeti %23, büyük harfli MUST veya CRITICAL gibi sözcükler %11 artırmış.
   4. SWE-Skills-Bench'te 98 skill'in 92'sinin istatistiksel olarak anlamlı bir etkisi çıkmadı; ortalama başarı oranı da yalnızca %76,6'dan %76,9'a yükseldi.
3. **Her zaman yüklenen bir dosyadaki talimatlar skill'lerden daha iyi sonuç veriyor, çünkü agent çoğu zaman skill'i hiç açmıyor.** ([5:04](https://www.youtube.com/watch?v=xFBAekrNIPs&t=304s)) <a id="ozet-3"></a>
   1. *Arka plan: AGENTS.md (Claude Code'da CLAUDE.md), agent'ın her adımda okuduğu, projenin içindeki bir metin dosyasıdır. Web framework'ü Next.js'in arkasındaki şirket Vercel, agent'lara yeni Next.js özelliklerini öğretmek için bu dosyayı bir skill'le karşılaştırdı.*
   2. Vercel'in testlerinin %56'sında agent skill'i hiç açmadı; başarı oranı da hiç doküman verilmeyen durumdaki gibi %53'te kaldı.
   3. Agent'a skill'i kullanmasını açıkça söylemek oranı %79'a çıkardı; AGENTS.md'ye konan kısa bir doküman dizini ise %100'e ulaştı.
   4. Dosyanın uzun olması gerekmiyor: "kod değiştirirken WORKFLOW.md'yi oku ve uygula" gibi tek satır yetiyor, modele de yükleyip yüklememe kararı kalmıyor.
4. **Birinci seviye: bütün skill'leri kaldırın, yalnızca gerekliliği görülenleri geri ekleyin ve talimat dosyalarınızda eskimiş ya da çelişen kural olup olmadığını düzenli olarak denetleyin.** ([7:32](https://www.youtube.com/watch?v=xFBAekrNIPs&t=452s)) <a id="ozet-4"></a>
   1. *Arka plan: Claude Code'da yüklenen bütün talimat dosyalarını okuyup sorunları raporlayan yerleşik bir denetim var: /doctor prompt-audit. Lewis bunu Go dilinden Rust'a yeniden yazılmış bir projesinde çalıştırdı.*
   2. Her yeni modelde sıfırdan başlamak mantıklı, çünkü daha zayıf modeller için yazılmış skill'lere artık ihtiyaç kalmamış olabilir.
   3. Denetim, Rust kodunda hâlâ Go komutları çalıştıran agent talimatları buldu; bu kontroller ya hata verecek ya da hiçbir şeyi test etmeden geçecekti.
   4. Çelişkiler de çıktı: bir dosya birleştirmeden önce pull request ve başarılı otomatik testler isterken, bir başkası doğrudan ana branch'e birleştiriyordu.
5. **İkinci seviye: bir klasör dolusu skill'in yerine, her kod değişikliğinin adımlarını sıralayan tek bir kısa dosya koyun.** ([9:52](https://www.youtube.com/watch?v=xFBAekrNIPs&t=592s)) <a id="ozet-5"></a>
   1. *Arka plan: Lewis eskiden kod yazma, inceleme, pull request (başkalarının inceleyebileceği değişiklik önerisi) açıklaması gibi her iş için ayrı bir skill kullanıyordu. Şimdi bunların yerinde WORKFLOW.md adlı dosyadaki altı satır var.*
   2. Altı adım şöyle: yeni branch aç, önce testi yazarak geliştir, kontrol script'ini çalıştır, yeni bir subagent'a incelet, şablonla pull request aç, otomatik testlerdeki hataları düzelt.
   3. İnceleme adımı bakılacak beş konuyu sayıyor: sınır değerler, güvenlik, geriye dönük uyumluluk, testlerin geçerliliği ve eşzamanlılık (aynı anda çalışan işlerin yarattığı sorunlar).
   4. Dosya ne yapılacağını söylüyor ama testin ya da branch'in nasıl yazılacağını anlatmıyor; böylece yanlış anlaşılacak pek bir şey kalmıyor ve her adım doğrulanabiliyor.
6. **Agent'ları sabit bir pipeline'dan geçirmek, kod incelemesi gibi adımları modelin hatırlamasına bırakmak yerine garantiye alıyor.** ([12:47](https://www.youtube.com/watch?v=xFBAekrNIPs&t=767s)) <a id="ozet-6"></a>
   1. *Arka plan: Böyle bir pipeline'a software factory deniyor; Lewis'in kurduğunun adı Machinist. Ekiplerin kodu test edip yayımlamak için zaten kullandığı otomatik sistemler gibi çalışıyor.*
   2. Kodu yalıtılmış bir container'a kopyalamak gibi sabit adımlar düz script'lerle yapılıyor; bu yüzden token harcamıyor ve her seferinde aynı şekilde çalışıyor.
   3. İnceleme her seferinde yapılıyor, çünkü onu model değil pipeline başlatıyor.
   4. Son adım riski derecelendiriyor: düşük riskli değişiklikler otomatik birleşebiliyor, testleri atlayan bir değişiklik gibi riskli olanlar ise bir insanın onayını bekliyor.
7. **Üçüncü seviye: değişmeyen bütün kontrolleri tek bir script'e koyun ve agent'a tek kural verin: bunu çalıştır, bulduklarını düzelt.** ([14:22](https://www.youtube.com/watch?v=xFBAekrNIPs&t=862s)) <a id="ozet-7"></a>
   1. Tek komut (Lewis'in projesinde just check) biçimlendirme, stil, tip, test ve güvenlik kontrollerini çalıştırıyor; her biri için yazılmış uzun talimatların yerini alıyor.
   2. Kod burada düzyazıdan daha güvenilir: script her seferinde aynı kontrolleri yapıyor, agent ise komutları tahmin edebiliyor ya da bazılarını atlayabiliyor.
   3. Demoda her şey geçti ama çıktıda güvenlik açığı olan iki bağımlılık göründü; düzeltmesi istenince agent, derleme aracı Vite'ı 8.2.2'den 8.4.2'ye yükseltti.
8. **Skill kullanmaya devam edecekseniz onlara kod gibi davranın: otomatik denetleyin, sürekli kısaltın ve aksayan yerleri agent'lara raporlatın.** ([16:25](https://www.youtube.com/watch?v=xFBAekrNIPs&t=985s)) <a id="ozet-8"></a>
   1. *Arka plan: Örnek, araç çağırma şirketi Uber: ortak kullanılan 5.000'den fazla skill'i var ve agent'lar bunları ayda bir milyondan fazla kez çalıştırıyor.*
   2. Uber'in otomatik denetimi numaralı adımlar istiyor; her adımın tek bir amacı, somut bir komutu ve sonraki adıma geçmeden yapılan bir sonuç kontrolü olmalı.
   3. Uber ayrıca kelimeleri ya da skill'in tamamını çıkarıp yanıtları karşılaştırıyor; grafiğindeki 11 skill'den dördü belirgin bir fark yaratmamış.
   4. Bir skill aksadığında agent, papercut denen kısa bir hata raporu açıyor; böylece skill düzeltilebiliyor ve zamanla iyileşiyor.
9. **Bir skill'in işe yarayıp yaramadığını anlamak için aynı işi onunla ve onsuz yaptırın, hangisinin hangisi olduğunu bilmeden iyi olanı seçin.** ([19:20](https://www.youtube.com/watch?v=xFBAekrNIPs&t=1160s)) <a id="ozet-9"></a>
   1. *Arka plan: Lewis bunun için, seçim yapılana kadar etiketleri gizleyen küçük bir araç geliştirmiş. Araç, kalitenin zor ölçüldüğü kapak görseli ve gönderi gibi yaratıcı işlere uygun.*
   2. Video kapak görsellerinde Lewis skill'le üretilen seti seçti; skill'siz set sıradan bir yapay zekâ işi gibi duruyordu.
   3. LinkedIn gönderisinde de beğendiği sürümün skill'le yazılan olduğu ortaya çıktı.
   4. Bir script, kapak görsellerinde yazının konumu ve en küçük başlık boyutu gibi nesnel kontroller yapıyor; böylece her şey zevke kalmıyor.
10. **Amaç skill'leri yasaklamak değil, kurulumu sürekli sadeleştirmek; çünkü eklenen her parça hataları anlamayı zorlaştırıyor.** ([21:41](https://www.youtube.com/watch?v=xFBAekrNIPs&t=1301s)) <a id="ozet-10"></a>
    1. Hiçbir şey olmadan başlayın; sonra tekrarlanan işler için bir iş akışı, agent'ın her zaman yapması gerekenler için de AGENTS.md'ye birkaç temel kural ekleyin.
    2. Ardından mümkün olduğunca çok şeyi koda ve pipeline'lara taşıyın; Lewis agent'larla kod yazarken bunları daha güvenilir bir temel olarak görüyor.
    3. Birbirine bağlı çok sayıda bilgisayardan oluşan büyük sistemlerdeki gibi, karmaşıklık arttıkça parçalar beklenmedik biçimde etkileşiyor; daha çok skill, kafası daha karışık bir model demek.

## Summary

**In short:** Owain Lewis, an AI engineer who runs a consultancy, argues that developers install too many agent skills: instruction files that an AI coding agent loads when it thinks a task needs them. Lewis deleted almost all of theirs and says results got much better, and cites tests by Anthropic, Vercel and academic researchers that point the same way. The advice is to start with no skills, write one short workflow file, move every fixed step into scripts, and keep a skill only if a with-and-without test shows it helps.

1. **Skills are useful for tasks an agent can't do on its own, but too many of them make a coding agent worse.** ([0:00](https://www.youtube.com/watch?v=xFBAekrNIPs&t=0s)) <a id="summary-1"></a>
   1. *Background: A skill is a folder with a text file of instructions (SKILL.md), sometimes with scripts, that shows an agent how to do one task the same way every time.*
   2. Some skills explain what the model already knows, such as how Git worktrees (parallel working copies of a repo) function, which only wastes tokens, the text units models are billed by.
   3. Others prescribe every step, which works like micromanaging a capable employee: it blocks solutions the author of the instructions didn't think of.
   4. Skills also pile up and go stale, so they contradict each other or point to deleted files, and the model spends attention on sorting that out.
2. **Two pieces of research suggest that most extra instructions add cost but no better results on modern models.** ([2:54](https://www.youtube.com/watch?v=xFBAekrNIPs&t=174s)) <a id="summary-2"></a>
   1. *Background: Anthropic makes the Claude models and the coding agent Claude Code, whose system prompt is the built-in text it reads before every request. SWE-Skills-Bench is an academic test that ran the same coding tasks with and without 98 public skills.*
   2. Anthropic removed over 80% of Claude Code's system prompt for its newer models and saw no loss in performance, because the old rules over-constrained the model and often conflicted.
   3. Old prompting habits cost money without improving accuracy: "double-check your work" added 23% to the cost, and words like MUST or CRITICAL in capitals added 11%.
   4. In SWE-Skills-Bench, 92 of 98 skills had no statistically significant effect, and the average pass rate only rose from 76.6% to 76.9%.
3. **Instructions in a file that is always loaded beat skills, because the agent often never opens a skill.** ([5:04](https://www.youtube.com/watch?v=xFBAekrNIPs&t=304s)) <a id="summary-3"></a>
   1. *Background: AGENTS.md (CLAUDE.md in Claude Code) is a text file in a project that the agent reads on every turn. Vercel, the company behind the web framework Next.js, tested it against a skill for teaching agents new Next.js features.*
   2. In 56% of Vercel's test cases the agent never opened the skill, so the pass rate stayed at 53%, the same as with no documentation.
   3. Telling the agent explicitly to use the skill raised the pass rate to 79%, while a short index of the documentation inside AGENTS.md reached 100%.
   4. The file can stay small: one line such as "when you change code, read WORKFLOW.md and follow it" is enough, and the model has no loading decision to make.
4. **Level one is to remove every skill, add back only what proves necessary, and regularly check your instruction files for stale or conflicting rules.** ([7:32](https://www.youtube.com/watch?v=xFBAekrNIPs&t=452s)) <a id="summary-4"></a>
   1. *Background: Claude Code has a built-in check, /doctor prompt-audit, that reads all the instruction files it loads and reports problems. Lewis ran it on a project that had been rewritten from the programming language Go to Rust.*
   2. A fresh start makes sense with each new model, because skills written for weaker models may no longer be needed.
   3. The audit found agent instructions that still ran Go commands on the Rust code, so those checks would fail or pass without testing anything.
   4. It also found conflicts: one file required a pull request and passing automated tests before merging, while another merged straight into the main branch.
5. **Level two is to replace a folder of skills with one short file that lists the steps of every code change.** ([9:52](https://www.youtube.com/watch?v=xFBAekrNIPs&t=592s)) <a id="summary-5"></a>
   1. *Background: Lewis used to have a separate skill for each part of the work, such as writing code, reviewing it and describing a pull request (a proposed change others can check). These are now six lines in a file called WORKFLOW.md.*
   2. The six steps are: new branch, implement with tests first, run the check script, review by a fresh subagent, open a pull request from a template, fix failing automated tests.
   3. The review step names five things to look for: boundary inputs, security, backwards compatibility, test validity and concurrency (problems when things run at the same time).
   4. The file says what must happen but not how to write a test or a branch, so there is little to misread and each step can be verified.
6. **Running agents through a fixed pipeline guarantees steps such as code review, instead of hoping the model remembers them.** ([12:47](https://www.youtube.com/watch?v=xFBAekrNIPs&t=767s)) <a id="summary-6"></a>
   1. *Background: People call such a pipeline a software factory; Lewis built one named Machinist. It works like the automated systems teams already use to test and release code.*
   2. Fixed steps, such as copying the code into an isolated container, are plain scripts, so they use no tokens and run the same way every time.
   3. The review always runs because the pipeline starts it, not the model.
   4. A last step rates the risk: low-risk changes can merge automatically, while a risky one, such as a change that skips tests, waits for a person.
7. **Level three is to put every fixed check into one script and give the agent a single rule: run it and fix what it finds.** ([14:22](https://www.youtube.com/watch?v=xFBAekrNIPs&t=862s)) <a id="summary-7"></a>
   1. One command (just check in Lewis's project) runs the formatter, style checks, type checks, tests and security scans, replacing long written instructions for each.
   2. Code is more reliable than prose here because the script runs the same checks every time, while an agent may guess commands or skip some.
   3. In the demo everything passed, but the output showed two vulnerable dependencies; asked to fix them, the agent updated the build tool Vite from 8.2.2 to 8.4.2.
8. **If you keep skills, treat them like code: check them automatically, keep cutting words, and let agents report what breaks.** ([16:25](https://www.youtube.com/watch?v=xFBAekrNIPs&t=985s)) <a id="summary-8"></a>
   1. *Background: The example is the ride-hailing company Uber, which has more than 5,000 shared skills that agents run over a million times a month.*
   2. Uber's automatic checks require numbered steps, each with one goal, a concrete command and a check of its result before the next step.
   3. Uber also removes words or whole skills and compares the answers; four of the 11 skills in its chart made no clear difference.
   4. When a skill fails, the agent files a short bug report called a papercut, so the skill can be fixed and improves over time.
9. **To learn whether a skill helps, run the same task with and without it and pick the better result without knowing which is which.** ([19:20](https://www.youtube.com/watch?v=xFBAekrNIPs&t=1160s)) <a id="summary-9"></a>
   1. *Background: Lewis built a small tool for this that hides the labels until a choice is made. It suits creative work such as thumbnails and posts, where quality is hard to measure.*
   2. For video thumbnails, Lewis picked the set made with the skill; the set without it looked like generic AI work.
   3. For a LinkedIn post, the preferred version also turned out to be the one written with the skill.
   4. A script adds objective checks on the thumbnails, such as text position and a minimum headline size, so not everything depends on taste.
10. **The point is not to ban skills but to keep simplifying your setup, because every added piece makes failures harder to understand.** ([21:41](https://www.youtube.com/watch?v=xFBAekrNIPs&t=1301s)) <a id="summary-10"></a>
    1. Start with nothing, then add a workflow for repeated work and a few basic rules in AGENTS.md for things the agent must always do.
    2. After that, move as much as possible into code and pipelines, which Lewis finds the more reliable base for coding with agents.
    3. As in large systems of many connected computers, parts interact in strange ways as complexity grows, so more installed skills mean a more confused model.
