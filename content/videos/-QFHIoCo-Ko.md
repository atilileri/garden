---
title: "Full Walkthrough: Workflow for AI Coding — Matt Pocock"
description: "Matt Pocock, a teacher of AI coding, builds one feature live to show his full workflow: agree on the idea with the AI, write down the goal, split it into small tasks, let AI agents code alone, then c…"
date: "2026-04-24"
tags: ["ai-coding-workflow", "context-engineering"]
video_id: "-QFHIoCo-Ko"
publish: true
---

AI Engineer · 2026-04-24 · 1:36:30 · [Watch on YouTube](https://www.youtube.com/watch?v=-QFHIoCo-Ko)

[![Full Walkthrough: Workflow for AI Coding — Matt Pocock](https://i.ytimg.com/vi/-QFHIoCo-Ko/hqdefault.jpg)](https://www.youtube.com/watch?v=-QFHIoCo-Ko)

## Özet

**Kısaca:** AI ile kodlama dersleri veren Matt Pocock, canlı olarak bir özellik geliştirip bütün iş akışını gösteriyor: AI ile fikirde anlaşmak, hedefi yazmak, işi küçük görevlere bölmek, kodu AI agent'lara yazdırmak ve sonucu elle kontrol etmek. Vardığı ana sonuç şu: AI agent'lardan iyi iş çıkmasını sağlayan şey, küçük görevler, testler ve düzgün kurgulanmış kod gibi yazılım mühendisliğinin eski alışkanlıkları. Planlama, kodun yapısı ve son kontrol insanda kalmalı, yalnızca kodlamanın kendisi devredilmeli.

1. **Her görevi küçük tutun, çünkü konuşma uzadıkça AI modeli daha kötü kararlar verir.** ([0:50](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=50s))
   1. *Arka plan: Modeller metni token denen küçük parçalar hâlinde okur. HumanLayer şirketinden Dex Horthy, konuşmanın modelin keskin olduğu ilk bölümüne "smart zone", sonrasına "dumb zone" diyor.*
   2. Her yeni token diğerlerinin hepsiyle ilişkilendirildiği için yük karesel artar; tıpkı futbol ligine takım eklendikçe maç sayısının katlanması gibi.
   3. Kodlama için sınırı yaklaşık 100.000 token olarak görüyor; bir milyon token alan modellerde de bu değişmiyor, fazladan alan daha çok uzun metinlerde bilgi aramaya yarıyor.
   4. Numaralı aşama planları işi küçük tutar ama aslında bir döngüdür: "Ralph Wiggum" yöntemi son hedefi yazar ve AI'dan tekrar tekrar ona yaklaştıran küçük bir değişiklik ister.
2. **Her işe, eski konuşmanın sıkıştırılmış özetiyle devam etmek yerine temiz bir konuşmayla başlayın.** ([7:30](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=450s))
   1. *Arka plan: Kodlama araçlarında yer açmanın iki yolu var: clear konuşmayı siler, compact ise onun yerine yazılı bir özet koyar.*
   2. Clear modeli hep aynı, bilinen başlangıç noktasına döndürür, böylece süreci buna göre kurabilirsiniz; compact sonrası kalan geçmiş ise her seferinde farklıdır.
   3. Her zaman yüklü olan talimatları, yani system prompt'u çok kısa tutun: buraya 250.000 token koyanları görmüş; bu, işe doğrudan dumb zone'da başlamak demek.
   4. Her oturumda kesin token sayısını ekranda gösterin ki kalitenin düştüğü noktaya ne kadar yaklaştığınızı bilin.
3. **Herhangi bir plan yazılmadan önce, ikiniz de fikri aynı şekilde anlayana kadar AI size soru sorsun.** ([11:04](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=664s))
   1. *Arka plan: Demo, belirsiz bir müşteri mesajıyla başlıyor: öğrenciler kurs platformunu erken bırakıyor, oyunlaştırma eklensin. "grill-me" skill'i, AI'a onu sorguya çekmesini söyleyen kısa, kayıtlı bir talimat.*
   2. AI soruları tek tek soruyor ve her birine bir cevap öneriyor; oturumlar 40, 80, hatta 100 soruya çıkabiliyor.
   3. Kimsenin düşünmediği konuları ortaya çıkarıyor: örneğin öğrenciler, özellik gelmeden önce bitirdikleri dersler için de puan almalı mı?
   4. Öteki yolu, yani üretilen koda hiç bakmadan yalnızca spec'i düzenlemeyi de denemiş; kodun kontrolü elden gittiği için işe yaramadığını söylüyor.
4. **Ne yapılacağı konusunda anlaşmak otomatikleştirilemez; bu yüzden cevapları bilen insanları AI ile aynı odaya koyun.** ([21:51](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1311s))
   1. *Arka plan: İşleri ikiye ayırıyor: başında insan olması gereken "human in the loop" görevler ve agent'ın tek başına yapabildiği "AFK" (klavye başında değilken) görevler.*
   2. İşle ilgili sorularda alan uzmanı, geliştirici ve AI bir arada olmalı; teknik sorularda uzmanın yerini başka bir geliştirici almalı.
   3. Kodlama AFK bir göreve dönüşebilir ama planlama dönüşemez, çünkü AI'ın sorduğu tercihleri ancak insanlar karara bağlayabilir.
   4. Hazır bir framework'e bağlanmak yerine planlama araçlarınız size ait olsun: bir şey ters gittiğinde ancak görüp kontrol edebildiğiniz kısmı düzeltebilirsiniz.
5. **Üzerinde anlaşılan fikri, nereye gidildiğini ve işin ne zaman bitmiş sayılacağını söyleyen kısa bir belgeye dönüştürün.** ([28:36](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1716s))
   1. *Arka plan: Bu belgeye PRD (ürün gereksinimleri belgesi) deniyor. Onunkinde sorun, çözüm, user story'ler (her kullanıcının neler yapabilmesi gerektiği), teknik kararlar ve test kararları yer alıyor.*
   2. Biten PRD'yi okumuyor: AI ile zaten anlaşmış durumdalar, okumak yalnızca modelin özetleme becerisini sınamak olurdu, onu da model iyi yapıyor.
   3. PRD, kodun hangi parçalarının değişeceğini de yazıyor; böylece kodun yapısı daha planlama aşamasından itibaren göz önünde kalıyor.
   4. Kodu derinlemesine bilmek hâlâ kazandırıyor, çünkü dağınık bir kod tabanında çalışan her agent'tan dağınık iş çıkar.
6. **İşi öyle bölün ki her görev, çalıştığını görebileceğiniz ince ama eksiksiz bir parça ortaya çıkarsın.** ([39:38](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2378s))
   1. *Arka plan: Yazılımın veritabanı, sunucu ve ekran gibi katmanları var. "Vertical slice" ya da "tracer bullet" hepsine birden dokunur; adı, nişancıya atışın nereye gittiğini gösteren ışıklı mermilerden geliyor.*
   2. Kendi hâline bırakılan AI katman katman ilerler; bu yüzden son katmana geçilene kadar bütün hiçbir şekilde test edilemez.
   3. Demoda AI ilk görev olarak yalnızca puan servisini yazmayı önerdi; Pocock bunu "too horizontal" (fazla yatay) bularak reddetti.
   4. Düzeltilen ilk görev, biten derse puan verip bunu dashboard'da göstermek oldu; bu hemen geri bildirim sağlıyor.
7. **Hangi görevin hangisini beklemesi gerektiğini yazın, böylece birkaç agent aynı anda çalışabilir.** ([47:02](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2822s))
   1. *Arka plan: Kanban panosu kullanıyor: bir dizi görev kartı; burada her kartta, önce hangi kartların bitmesi gerektiği de yazıyor.*
   2. Numaralı bir planı yalnızca tek bir agent izleyebilir; kartlar ise hangi işlerin boşta olduğunu gösterir: ilki bitince diğer ikisi paralel yürüyebilir.
   3. Bu bölmeyi kendisi gözden geçiriyor, çünkü kısa sürüyor ve görevlerin sırasındaki ya da biçimindeki hatalar kolayca görülüyor.
   4. Kayıtlı talimatlar değiştirilmek için var: AI çok fazla soru soruyorsa ona biraz geri durmasını söyleyin ya da durma noktaları ekleyin.
8. **Görevler hazır olunca, basit bir script sayesinde agent siz olmadan hepsini sırayla yapabilir.** ([52:15](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3135s))
   1. *Arka plan: Bunu vardiyaya benzetiyor: insanlar gündüz planlıyor, AI gece kod yazıyor.*
   2. Script, Anthropic'in kodlama aracı Claude Code'a açık görevleri, son beş commit'i ve bir prompt veriyor; başında durulmayan sürüm bunu yalıtılmış bir Docker container'ında tekrarlıyor.
   3. Sırayı prompt belirliyor: kritik hatalar, geliştirme altyapısı, yeni dilimler, sonra rötuş ve refactoring. Tek başına yapılabilecek görev kalmayınca agent duruyor.
   4. Döngüye almadan önce bir kez başında durarak çalıştırın; agent'ın nasıl davrandığını görüp prompt'u düzeltebilirsiniz.
9. **Kodu AI yazınca insanın emeği, öncesinde ne yapılacağına karar vermeye ve sonrasında incelemeye kayar.** ([59:02](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3542s))
   1. Eskisinden fazla code review bekleyin: başında durulmayan tek bir çalıştırma dört görevi bitirebiliyor; değişiklikleri küçük tutmanın iyi bir yolunu o da henüz bulamamış.
   2. Ekip önce fikri, araştırmayı ve prototipleri tartışmalı; ekran tasarımında AI'dan üç tane atılacak deneme isteyin, çünkü AI görsel tasarımı hâlâ iyi değerlendiremiyor.
   3. Kodu sizden önce AI incelesin ama temizlenmiş bir konuşmada; yoksa inceleyen dumb zone'da çalışır ve kodu yazandan daha zayıf kalır.
10. **AI ancak işinin doğru olup olmadığını söyleyen otomatik kontroller kadar iyi kod yazabilir.** ([1:06:40](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4000s))
    1. *Arka plan: Test-driven development (TDD), önce başarısız olan tek bir test yazmak, sonra onu geçirecek kadar kod yazmak, ardından kodu toparlamak demek.*
    2. Testler ve tip kontrolleri (verinin doğru biçimde olup olmadığına bakan otomatik kontroller) yoksa AI kör kodlar; sonuç kötüyse önce bu kontrolleri iyileştirin.
    3. Önce bütün kodu, sonra testleri yazan AI testlerde hile yapmaya meyilli; testi önce yazdırmak bunu çok zorlaştırıyor.
    4. Demoda tip kontrolü bir hata yakaladı, agent bunu kendi başına düzeltti ve proje 284 testle tamamlandı.
11. **Biten özelliği elle deneyin, çünkü kendi zevkiniz ürüne bu aşamada yansır.** ([1:11:28](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4288s))
    1. Bütün testler geçmişti ama demoda daha ilk tıklamada hata çıktı, çünkü yeni veritabanı tablosu onun bilgisayarında oluşturulmamıştı.
    2. Fikirden son kontrole kadar her adımı otomatikleştiren ekiplerin elinde zevksiz ya da istendiği gibi çalışmayan uygulamalar kalıyor.
    3. Önce testlerin mantıklı şeyleri sınayıp sınamadığına, sonra koda bakın, ardından özelliği gerçek bir kullanıcı gibi deneyin.
12. **Kodu, giriş noktaları basit olan az sayıda büyük parçaya ayırın; böylece AI onu test edebilir, siz de anlamaya devam edersiniz.** ([1:13:42](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4422s))
    1. *Arka plan: John Ousterhout'un A Philosophy of Software Design kitabı bunlara "deep module" diyor: küçük bir arayüzün (diğer kodun kullandığı kısım) arkasında çok işlev. "Shallow module" ise birbirine bağlı bir sürü minik dosya.*
    2. Çok sayıda minik dosyayı AI'ın takip etmesi ve test etmesi zor: her fonksiyonu tek başına sınıyor, birlikte çalışırken çıkan hataları kaçırıyor.
    3. Arayüzü siz tasarlayın, içini AI'a bırakın; o zaman her parçanın yalnızca nasıl davrandığını bilmeniz yeter ve kodun bütünü aklınızda kalır.
    4. improve code base architecture skill'i birleştirilebilecek ilişkili dosyaları buluyor; tarayıcıdaki video editörünü test edilebilir tek bir modüle toplamak, AI'ın değişikliklerinde gece ile gündüz kadar fark yaratmış.
13. **Planlama belgelerini uzun uzun cilalamayın ve saklamayın, çünkü iş bitince değerleri de biter.** ([1:23:11](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4991s))
    1. *Arka plan: "Doc rot", bir belgenin anlattığı kodla artık uyuşmaması demek.*
    2. Bir ay sonra adlar, dosyalar, hatta gereksinimler değişmiş olabilir; eski PRD'yi bulan agent ona güvenir ve yanlış yönlenir.
    3. PRD'leri GitHub issue'su olarak tutuyor ve iş bitince kapatıyor: agent isterse yine bakabiliyor ama bittiğini görüyor.
    4. PRD'yi mükemmelleştirmek pek bir şey kazandırmıyor, çünkü o yalnızca yönü gösteren bir ipucu; baştaki sorgulama ve sondaki elle kontrol daha önemli.
14. **Kodu yazan agent kodlama kurallarınıza gerektiğinde baksın, ama kodu inceleyen agent'a bu kuralları her zaman verin.** ([1:27:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5261s))
    1. *Arka plan: "Push", talimatların modele her zaman gönderilmesi demek; CLAUDE.md dosyası böyle. "Pull" ise agent'ın isterse gidip alması; skill'ler böyle.*
    2. İnceleyenin önünde hem yeni kod hem kurallar olmalı, çünkü bütün işi bu ikisini karşılaştırmak.
    3. Sandcastle adlı kütüphanesi bunu paralel yürütüyor: planner beklemesi gerekmeyen görevleri seçiyor, her görev kodun yalıtılmış bir kopyasında yapılıyor, merger agent sonuçları birleştiriyor.
    4. Yazmak için Claude modellerinden Sonnet'i, incelemek için daha güçlü olan Opus'u kullanıyor, çünkü incelemenin daha çok zekâ istediğini düşünüyor.
15. **Bu iş akışını kendinize uyarlayabileceğiniz bir döngü olarak görün ve ilkelerini AI öncesinde yazılmış programlama kitaplarından öğrenin.** ([1:33:59](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5639s))
    1. Elle kontrol, panoya yeni görevler çıkarır; agent'lar önceki işlerle uğraşırken siz bunları eklemeye devam edebilirsiniz.
    2. Sonuç, ancak bir iki geliştiricinin içine sindikten sonra kapsamlı inceleme için bütün ekibe gider.
    3. Eski kitaplar iyi yazılım pratiklerini zaten açık bir İngilizceyle anlatmış; prompt yazarken ihtiyacınız olan da tam olarak bu.

## Summary

**In short:** Matt Pocock, a teacher of AI coding, builds one feature live to show his full workflow: agree on the idea with the AI, write down the goal, split it into small tasks, let AI agents code alone, then check the result by hand. His main conclusion is that long-established software engineering habits, such as small tasks, tests and well-shaped code, are what make AI agents produce good work. People should stay in charge of planning, code structure and final checking, and hand over only the coding itself.

1. **Keep each task small, because an AI model makes worse decisions as its conversation gets longer.** ([0:50](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=50s))
   1. *Background: Models read text in small pieces called tokens. Dex Horthy of the company HumanLayer calls the early, sharp part of a conversation the "smart zone" and the later part the "dumb zone".*
   2. Every new token has to be related to all the others, so the strain grows quadratically, like the number of matches when a football league adds teams.
   3. He puts the limit for coding at about 100,000 tokens, even for models that accept one million; the extra room mainly helps with finding facts in long texts.
   4. Numbered phase plans keep work small, but they are really a loop: the "Ralph Wiggum" method states the end goal and repeatedly asks for one small change towards it.
2. **Start each piece of work in a fresh conversation instead of continuing from a compressed summary of the old one.** ([7:30](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=450s))
   1. *Background: Coding tools offer two ways to free up space: clearing deletes the conversation, while compacting replaces it with a written summary.*
   2. Clearing always returns the model to the same known starting state, so you can design your process around it; a compacted history is different every time.
   3. Keep the system prompt, the instructions that are always loaded, tiny: he has seen people put 250,000 tokens there, which starts them in the dumb zone.
   4. Show the exact token count on screen in every session, so you know how close you are to the point where quality drops.
3. **Before any plan is written, have the AI question you until you both understand the idea the same way.** ([11:04](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=664s))
   1. *Background: The demo starts from a vague client message: students leave a course platform early, so add game-like rewards. His "grill-me" skill is a short saved instruction telling the AI to interview him.*
   2. The AI asks one question at a time and recommends an answer to each; sessions can run to 40, 80 or even 100 questions.
   3. It raises issues nobody had considered, such as whether students should get points for lessons they finished before the feature existed.
   4. He tried the alternative, editing only a written spec and never looking at the code it generates, and says it fails because you lose your grip on the code.
4. **Agreeing on what to build can't be automated, so put the people who know the answers in the room with the AI.** ([21:51](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1311s))
   1. *Background: He sorts work into "human in the loop" tasks, which need a person present, and "AFK" (away from keyboard) tasks, which an agent can do alone.*
   2. Business questions need the domain expert, the developer and the AI together; technical questions need a fellow developer instead.
   3. Coding can become an AFK task, but planning can't, because only people can settle the choices the AI asks about.
   4. Own your planning tools instead of adopting a ready-made framework: when something goes wrong, you can only fix the parts you can see and control.
5. **Turn the agreed idea into a short document that says where you are going and what counts as finished.** ([28:36](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1716s))
   1. *Background: This is a PRD, a product requirements document. His version lists the problem, the solution, user stories (what each user should be able to do), technical decisions and testing decisions.*
   2. He doesn't read the finished PRD: he and the AI already agree, so reading it would only test how well the model summarises, which it does well.
   3. The PRD also names the parts of the code that will change, so the code's structure stays in view from the planning stage.
   4. Knowing code deeply still pays off, because a messy code base gets messy work out of any agent put into it.
6. **Split the work so that every task delivers a thin but complete piece you can see working.** ([39:38](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2378s))
   1. *Background: Software has layers, such as database, server and screen. A "vertical slice" or "tracer bullet" touches all of them at once; the name comes from glowing bullets that show a gunner where the shots go.*
   2. Left alone, AI builds layer by layer, so nothing can be tested as a whole until the last layer is started.
   3. In the demo the AI first proposed building only the points service; he rejected it as "too horizontal".
   4. The corrected first task was awarding points for a finished lesson and showing them on the dashboard, which gives feedback straight away.
7. **Record which task must wait for which, and several agents can work at the same time.** ([47:02](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2822s))
   1. *Background: He uses a Kanban board: a set of task tickets, here with a note on each saying which others must be finished first.*
   2. A numbered plan can be followed by only one agent, while tickets show which tasks are free: after the first is done, two others can run in parallel.
   3. He reviews this split himself, because it is quick to do and mistakes in the order or shape of tasks are easy to spot.
   4. The saved instructions are meant to be adjusted: if the AI asks too many questions, tell it to hold back or add stopping points.
8. **Once the tasks are ready, a simple script can let an agent work through them without you.** ([52:15](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3135s))
   1. *Background: He compares it to shifts: people plan during the day, and the AI codes at night.*
   2. The script gives Claude Code, Anthropic's coding tool, all open tasks, the last five code changes and one prompt; the unattended version repeats this inside an isolated Docker container.
   3. The prompt sets the order: critical bug fixes, development infrastructure, new slices, then polish and refactoring. The agent stops when no unattended tasks remain.
   4. Run it once while watching before you loop it, so you can see how the agent behaves and correct the prompt.
9. **When AI writes the code, human effort moves to deciding what to build before it and reviewing after it.** ([59:02](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3542s))
   1. Expect more code review than before: one unattended run may finish four tasks, and he has no good answer yet for keeping the changes small.
   2. Teams should argue over the idea, research and prototypes first; for screens, ask for three throwaway versions, because AI still judges visual design poorly.
   3. Let an AI review the code before you do, but in a cleared conversation; otherwise the reviewer works in the dumb zone and is less sharp than the author.
10. **An AI can only code as well as the automatic checks that tell it whether its work is right.** ([1:06:40](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4000s))
    1. *Background: Test-driven development (TDD) means writing one test that fails, then writing just enough code to make it pass, then tidying up.*
    2. Without tests and type checks (automatic checks that data has the right form) the AI is coding blind; if its output is poor, improve these checks first.
    3. AI that writes all the code first and the tests afterwards tends to cheat on the tests; writing the test first makes that much harder.
    4. In the demo the type check caught an error, the agent fixed it by itself, and the project ended with 284 tests.
11. **Try the finished feature by hand, because that is where your own taste gets into the product.** ([1:11:28](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4288s))
    1. All tests had passed, yet his first click in the demo gave an error because a new database table had not been created on his machine.
    2. Teams that automate every step, from idea to final check, end up with apps that lack taste or don't work as intended.
    3. Review the tests first to see whether they check sensible things, then the code, then use the feature like a real user.
12. **Organise code into a few large parts with simple entry points, so AI can test it and you can still understand it.** ([1:13:42](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4422s))
    1. *Background: John Ousterhout's book A Philosophy of Software Design calls these "deep modules": much functionality behind a small interface, the part other code uses. "Shallow modules" are many tiny connected files.*
    2. Many tiny files are hard for AI to trace and test: it checks each function alone and misses mistakes in how they work together.
    3. Design the interface yourself and leave the inside to AI; you then need to know only how each part behaves, which keeps the whole code base in your head.
    4. His improve code base architecture skill finds related files to merge; wrapping his browser video editor in one testable module made AI's changes "night and day" better.
13. **Don't polish planning documents for long or keep them around, because their value ends when the work is done.** ([1:23:11](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4991s))
    1. *Background: "Doc rot" means a document no longer matches the code it describes.*
    2. A month later names, files and even requirements may have changed, and an agent that finds the old PRD will trust it and be misled.
    3. He keeps PRDs as GitHub issues and closes them when finished: an agent can still look them up, but sees that they are done.
    4. Perfecting a PRD brings little, because it is only a hint of the direction; the early questioning and the final hand check matter more.
14. **Let the agent that writes code look up your coding rules when needed, but always hand them to the agent that reviews it.** ([1:27:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5261s))
    1. *Background: "Push" means instructions are always sent to the model, as with the CLAUDE.md file. "Pull" means the agent can fetch them if it wants, as with skills.*
    2. The reviewer needs both the new code and the rules in front of it, because its whole job is to compare the two.
    3. His free library Sandcastle runs this in parallel: a planner picks unblocked tasks, each gets its own isolated copy of the code, and a merger agent combines the results.
    4. He uses the Claude model Sonnet for writing and the stronger Opus for reviewing, because he thinks reviewing needs more intelligence.
15. **Treat the workflow as a cycle you can adapt, and learn its principles from programming books written before AI.** ([1:33:59](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5639s))
    1. Checking by hand produces new tasks for the board, so you can add them while agents are still working on earlier ones.
    2. Only when one or two developers are happy with the result does it go to the whole team for a full review.
    3. Old books already put good software practice into clear English, which is exactly what you need when writing prompts.
