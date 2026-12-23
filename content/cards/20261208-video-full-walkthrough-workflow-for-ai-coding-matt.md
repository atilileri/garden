---
title: "Full Walkthrough: Workflow for AI Coding — Matt Pocock"
description: "Matt Pocock, a teacher of AI coding, builds one feature live to show a full workflow: agree on the idea with the AI, write it down, split it into small tickets, let AI agents code them, then test by…"
date: "2026-04-24"
tags: ["ai-coding-workflow", "context-engineering"]
video_id: "-QFHIoCo-Ko"
aliases: ["videos/-QFHIoCo-Ko"]
publish: true
---

AI Engineer · 2026-04-24 · 1:36:30 · [Watch on YouTube](https://www.youtube.com/watch?v=-QFHIoCo-Ko)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-full-walkthrough-workflow-for-ai-coding-matt.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-full-walkthrough-workflow-for-ai-coding-matt.md)

[![Full Walkthrough: Workflow for AI Coding — Matt Pocock](https://i.ytimg.com/vi/-QFHIoCo-Ko/hqdefault.jpg)](https://www.youtube.com/watch?v=-QFHIoCo-Ko)

## Özet

**Kısaca:** AI ile kodlama eğitmeni Matt Pocock, canlı olarak tek bir özellik geliştirip baştan sona bir iş akışı gösteriyor: AI ile fikir üzerinde anlaşmak, bunu yazıya dökmek, küçük işlere bölmek, kodu AI agent'lara yazdırmak ve sonucu elle test etmek. Vardığı ana sonuç şu: AI agent'lara iyi iş çıkartan şey, küçük görevler, erken geri bildirim, iyi testler ve düzgün kod yapısı gibi köklü yazılım mühendisliği alışkanlıkları. Planlama, kodun yapısı ve son test insanda kalmalı; yalnızca aradaki kodlama devredilmeli.

1. **Konuşma uzadıkça AI modeli daha kötü kararlar veriyor; bu yüzden işleri küçük tutma öğüdü AI ile daha da önemli.** ([0:50](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=50s)) <a id="ozet-1"></a>
   1. *Arka plan: Modeller metni token denen küçük kelime parçaları hâlinde okur; context window, modelin aynı anda tutabildiği metnin tamamıdır. Pocock bunun baş kısmına "smart zone", geri kalanına "dumb zone" diyor; terimler HumanLayer şirketinden Dex Horthy'ye ait.*
   2. Pencere ne kadar büyük olursa olsun kalite 100.000 token civarında düşüyor; çünkü her yeni token diğerlerinin hepsiyle ilişkilendiriliyor ve yük karesel artıyor.
   3. Büyük bir iş aşamalara bölünebilir; her aşama aynı planla yeni bir konuşmada başlayınca hepsi smart zone içinde kalır.
   4. Bu aşamalar döngüye alınabilir; Ralph Wiggum denen yöntem yalnızca hedefi verip "küçük bir değişiklik yap" komutunu tekrarlar, ama Pocock daha fazla yapıyı tercih ediyor.
2. **Yeni bir konuşma açmak, uzun bir konuşmayı araca özetletip sıkıştırmaktan daha iyi.** ([7:29](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=449s)) <a id="ozet-2"></a>
   1. *Arka plan: Model, konuşmalar arasında hiçbir şey hatırlamaz. Kodlama araçları yer açmak için iki yol sunar: clear, sabit başlangıç talimatları dışında her şeyi siler; compact ise konuşmanın yerine kısa bir yazılı geçmiş koyar.*
   2. Clear her seferinde aynı, bilinen duruma döndürür ve çalışma düzenini buna göre kurabilirsin; Pocock compact'i bu özelliği olmadığı için sevmiyor.
   3. Sabit başlangıç talimatlarını çok kısa tut; buraya 250.000 token koyup daha iş başlamadan dumb zone'a girenler var.
   4. Her kodlama oturumunda token sayısını ekranda göster ki kalitenin düştüğü noktaya ne kadar yakın olduğunu bilesin.
3. **Plan yazılmadan önce AI sana sorular sorsun; ta ki ikiniz de fikri aynı şekilde anlayana kadar.** ([11:11](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=671s)) <a id="ozet-3"></a>
   1. *Arka plan: Örnek uygulama bir çevrimiçi kurs platformu; istek ise öğrenciler yarıda bıraktığı için puan, seviye ve günlük seri isteyen kurgusal bir müşteri mesajı. Pocock işe "grill-me" ile başlıyor; bu bir skill, yani AI'ın yükleyebildiği kısa ve tekrar kullanılabilir bir talimat dosyası.*
   2. Skill soruları tek tek sorup her birine bir cevap öneriyor, çünkü AI araçları yoksa hemen plana atlıyor; oturumlar 40 ila 100 soruyu bulabiliyor.
   3. Daha önce bitirilen derslerin puan kazandırıp kazandırmayacağını sordu; bunu ne müşteri ne Pocock düşünmüştü. Kimse sıfırdan başlamasın diye evet cevabını önerdi.
   4. Bu adım yalnızca AI'a bırakılamaz: cevabı bilen kişiyi, yani alan uzmanını ya da başka bir geliştiriciyi aynı oturuma kat.
4. **Üzerinde anlaşılan fikri, işin bitmiş hâlini anlatan bir belgeye dönüştür; ama onu satır satır okumakla vakit harcama.** ([28:36](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1716s)) <a id="ozet-4"></a>
   1. *Arka plan: Bu belgeye PRD, yani ürün gereksinimleri belgesi deniyor. PRD varılacak yeri, ayrı bir görev listesi ise oraya giden yolu anlatıyor.*
   2. İçinde sorun, çözüm, kullanıcı hikâyeleri (örnekte 18 tane), kod ve test kararları ile vazgeçilenleri kaydeden bir kapsam dışı listesi var.
   3. Pocock belgeyi okumuyor; ortak anlayış görüşmede zaten kuruldu ve modeller iyi özetliyor, yani okumak yalnızca özeti denetlemek olurdu.
   4. Kod burada bile hesapta: AI programın hangi parçalarını ekleyip değiştireceğini listeliyor, Pocock da belge yazılmadan önce bunları onaylıyor.
5. **Ne daha akıllı araçlar ne de metin için daha geniş yer, kodunu anlama ihtiyacını ortadan kaldırıyor.** ([36:00](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2160s)) <a id="ozet-5"></a>
   1. Kötü kod tabanı kötü agent demek: dağınık kodda çalışan AI dağınık iş çıkarır, bu yüzden kodu derinlemesine anlayan geliştirici AI'dan daha çok verim alır.
   2. Bir milyon token'lık pencereler çoğunlukla dumb zone'u büyütüyor; dev metinlerde bilgi bulmaya yarıyor, ama kodlamada verimli aralık hâlâ 100.000 token civarında.
6. **İşi, her biri sistemin tamamından geçen ince parçalara böl; böylece her parça biter bitmez denenebilir.** ([39:39](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2379s)) <a id="ozet-6"></a>
   1. *Arka plan: Bir uygulamanın veritabanı, sunucu kodu ve ekranlar gibi katmanları vardır. Vertical slice bunların hepsine birden dokunur; nereye nişan aldığını gösteren ışıklı mermiden esinle tracer bullet da denir.*
   2. AI kendi hâline bırakılınca katman katman ilerliyor; bu yüzden katmanların birlikte çalışıp çalışmadığı son aşamaya kadar test edilemiyor.
   3. Örnekte önerilen ilk görev yalnızca veritabanını ve servisi kuruyordu; Pocock "The first slice is too horizontal" (ilk dilim fazla yatay) diye karşılık verdi.
   4. Yeni ilk görev, ders bitirince kazanılan ve öğrencinin panelinde görünen puan oldu; bölünmeyi gözden geçirmek kısa sürüyor ve bu tür hataları yakalıyor.
7. **Planlama talimatlarının kontrolü sende olsun ki işine yaramadıklarında değiştirebilesin.** ([47:12](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2832s)) <a id="ozet-7"></a>
   1. Ortada net bir kazanan yokken hazır planlama framework'leri riskli; bir şey ters gittiğinde içini göremediğin için düzeltemiyorsun.
   2. AI'ın soruları çok uzuyorsa skill'i değiştir: daha az sorsun ya da durma noktaları olsun.
   3. Pocock eskiden planlar rahat okunsun diye AI'a kısalık uğruna dil bilgisinden ödün vermesini söylüyordu; plan okumanın yerini görüşme alınca bundan vazgeçti.
8. **Görevleri, önce neyin bitmesi gerektiğini belirten ayrı kayıtlar olarak yaz; böylece AI agent'lar sen olmadan sırayla halledebilir.** ([49:31](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2971s)) <a id="ozet-8"></a>
   1. *Arka plan: Pocock bu kayıtları Kanban board olarak tutuyor; yani hangi işin hangisini beklettiğini gösteren bir görev listesi. İnsanlar "gündüz vardiyasında" plan yapıyor, agent'lar "gece vardiyasında" kod yazıyor.*
   2. Numaralı bir plan tek agent'a uygun; bağımlılıkları belli görevlerde ise birkaç agent, önü açık işleri aynı anda alabiliyor.
   3. Küçük bir script agent'a tüm görevleri, son beş commit'i ve talimatları veriyor; agent bir işi yapıp commit ediyor ve iş kalmayana kadar tekrarlıyor.
   4. Önce başında durarak bir kez çalıştır ve talimatları düzelt; gözetimsiz sürüm sonra bilgisayarda yalıtılmış bir ortam olan Docker içinde çalışıyor.
9. **Kodlamayı AI'a devretmek insana incelenecek daha çok kod bırakıyor; ne yapılacağına karar vermek ise hâlâ ekip işi.** ([58:12](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3492s)) <a id="ozet-9"></a>
   1. Bir döngü tek seferde dört görevi bitirebiliyor, bu da kod incelemelerini küçük tutma kuralıyla çelişiyor; Pocock'un çözümü yok, daha çok inceleme bekliyor.
   2. Ekipte fikri, araştırmayı, prototipi ve gereksinim belgesini paylaşıp tartışın; hedef netleşene kadar gidip gelin, kodlamaya ancak ondan sonra başlayın.
   3. AI ekranların nasıl göründüğünü değerlendirmede hâlâ zayıf; üç geçici sürüm iste, birini seç ve bu seçimi planlama görüşmesine geri taşı.
10. **AI'ın yazdığı kodun ne kadar iyi olabileceğini, otomatik kontrollerinin kalitesi belirliyor.** ([1:04:23](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3863s)) <a id="ozet-10"></a>
    1. *Arka plan: Test gibi kontroller olmadan AI, kodunun çalışıp çalışmadığını bilemez. Test-driven development (TDD) yönteminde önce başarısız olan bir test, sonra onu geçirecek kadar kod yazılır.*
    2. Testi önce yazmak hile yapmayı zorlaştırıyor; AI önce tüm kodu, sonra tüm testleri yazınca testler genelde kötü oluyor.
    3. Örnekte kontroller bir tip hatası, yani veri türü uyuşmazlığı yakaladı; agent bunu düzeltti ve ardından 284 testin hepsi geçti.
    4. AI'a kodunu yeni bir konuşmada incelet; uzun bir konuşmanın sonunda yapılan inceleme dumb zone'a denk gelir.
11. **Biten özelliği yine de bir insan elle denemeli; insanın muhakemesi ve zevki ürüne bu noktada giriyor.** ([1:11:03](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4263s)) <a id="ozet-11"></a>
    1. Bütün testler geçtiği hâlde örnek uygulama tamamlanan ilk derste hata verdi, çünkü yeni veritabanı tablosu o makinede henüz oluşturulmamıştı.
    2. Fikirden son teste kadar her şeyi otomatikleştiren ekiplerin elinde zevkten yoksun ya da istendiği gibi çalışmayan uygulamalar kalıyor.
12. **Kodu, dışarıdan kullanımı basit, az sayıda büyük parçadan kur; AI o zaman yolunu bulabiliyor ve parçaları düzgün test edebiliyor.** ([1:13:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4421s)) <a id="ozet-12"></a>
    1. *Arka plan: John Ousterhout'un A Philosophy of Software Design kitabı bunlara deep module diyor: küçük bir arayüzün, yani diğer kodun kullandığı kısmın arkasında çok işlev. Shallow module'lar ise birbirine bağımlı bir sürü minik dosya.*
    2. Çok sayıda minik parça olunca AI her bağlantıyı izlemek zorunda kalıyor; parçaları tek tek test edip birlikte çalışırken çıkan hataları kaçırıyor.
    3. Arayüzleri kendin tasarla, içini AI'a yazdır; böylece her satırı incelemeden kodunun haritasını aklında tutarsın.
    4. "Improve codebase architecture" adlı skill birleştirmeye değer parçaları buluyor; örnekte ilk sıradaki bulgu, hiç testi olmayan quiz puanlamaydı.
13. **Biten planları ortadan kaldır, yenilerini de sonsuza dek cilalama; çünkü güncelliğini yitirmiş belgeler AI agent'ları yanıltıyor.** ([1:23:09](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4989s)) <a id="ozet-13"></a>
    1. Bir ay sonra isimler, dosyalar, hatta gereksinimler değişmiş olabilir; ama eski planı bulan agent ona güvenir. Pocock buna doc rot (belge çürümesi) diyor.
    2. Pocock planları GitHub issue, yani çevrimiçi iş kaydı olarak tutup bitince kapatıyor; agent isterse okuyabiliyor ama işin bittiğini de görüyor.
    3. Gereksinim belgesini mükemmelleştirmenin getirisi az; emek asıl baştaki görüşmede ve sonucu test ederken karşılığını veriyor.
14. **Kodu yazan AI kodlama kurallarına gerektiğinde baksın; ama kodu inceleyen AI'a bu kuralları her zaman ver.** ([1:27:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5261s)) <a id="ozet-14"></a>
    1. *Arka plan: Push, talimatın agent'a her zaman gönderilmesidir; örneğin CLAUDE.md dosyasıyla. Pull ise agent'ın talimatı istediğinde açabilmesidir; skill'lerde olduğu gibi.*
    2. İnceleyen agent'ın karşılaştırma yapabilmesi için hem yeni kod hem de kurallar önünde olmalı.
    3. Pocock'un ücretsiz aracı Sandcastle bunu paralel yürütüyor: planlayıcı önü açık görevleri seçiyor, her birine yalıtılmış bir yazar ve inceleyici düşüyor, sonuçları bir birleştirici topluyor.
    4. Pocock kodu daha ucuz model Sonnet'e yazdırıp daha güçlü Opus'a incelettiriyor, çünkü inceleme daha fazla zekâ istiyor.
15. **İş akışını kendine göre uyarladığın bir döngü olarak gör; ilkelerini de AI öncesinde yazılmış yazılım kitaplarından öğren.** ([1:32:47](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5567s)) <a id="ozet-15"></a>
    1. Elle test yeni görevler doğuruyor; agent'lar öncekiler üzerinde çalışırken bile bunlar listeye eklenebiliyor.
    2. Bu döngüyü bir iki geliştirici yürütebilir; sonuçtan memnun kaldıklarında işi tam bir inceleme için ekiple paylaşırlar.
    3. Onlarca yıllık kitaplar iyi uygulamaları zaten sade bir dille anlatmış; bu fikirler doğrudan AI talimatlarına konabiliyor.

## Summary

**In short:** Matt Pocock, a teacher of AI coding, builds one feature live to show a full workflow: agree on the idea with the AI, write it down, split it into small tickets, let AI agents code them, then test by hand. The main conclusion is that long-standing software engineering habits, such as small tasks, early feedback, good tests and clean code structure, are what make AI agents produce good work. People should stay in charge of planning, code structure and final testing, and hand over only the coding in between.

1. **An AI model makes worse decisions as a conversation gets longer, so the old advice to keep tasks small matters even more with AI.** ([0:50](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=50s)) <a id="summary-1"></a>
   1. *Background: Models read text as tokens, which are small pieces of words, and the context window is all the text a model can hold at once. Pocock calls its early part the "smart zone" and the rest the "dumb zone", terms borrowed from Dex Horthy of the company HumanLayer.*
   2. Quality drops at around 100,000 tokens whatever the window size, because every new token must be related to all the others, so the load grows quadratically.
   3. A big job can be cut into phases, each started in a fresh conversation with the same plan, so every phase stays in the smart zone.
   4. Those phases can run in a loop; one version, called Ralph Wiggum, gives only the end goal and repeats "make a small change", but Pocock prefers more structure.
2. **Starting a fresh conversation is better than letting the tool shrink a long one into a summary.** ([7:29](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=449s)) <a id="summary-2"></a>
   1. *Background: A model remembers nothing between conversations. Coding tools offer two ways to free space: clearing deletes everything except the fixed starting instructions, while compacting replaces the conversation with a short written history.*
   2. Clearing always returns to exactly the same known state, so you can design your way of working around it; Pocock dislikes compacting for lacking this.
   3. Keep the fixed starting instructions tiny, because some people load 250,000 tokens there and begin in the dumb zone before doing any work.
   4. Show the exact token count on screen in every coding session, so you know how close you are to the point where quality drops.
3. **Before any plan is written, have the AI question you until you both understand the idea the same way.** ([11:11](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=671s)) <a id="summary-3"></a>
   1. *Background: The demo app is an online course platform, and the brief is a made-up client message asking for points, levels and streaks because students drop out. Pocock starts with "grill-me", a skill, meaning a short reusable instruction file the AI can load.*
   2. The skill asks one question at a time and recommends an answer to each, because AI tools otherwise rush to a plan; sessions can reach 40 to 100 questions.
   3. It asked whether lessons already finished should earn points, something neither the client nor Pocock had considered, and suggested yes so nobody starts at zero.
   4. This step can't be left to AI alone: bring the person who knows the answers, a domain expert or another developer, into the same session.
4. **Turn the agreed idea into a document that says what finished looks like, but don't spend time reading it closely.** ([28:36](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=1716s)) <a id="summary-4"></a>
   1. *Background: This is a PRD, a product requirements document. It describes the destination, while a separate set of tasks describes the journey there.*
   2. It holds the problem, the solution, user stories (18 in the demo), code and testing decisions, and an out-of-scope list that records what was decided against.
   3. Pocock doesn't read it, because the interview already created the shared understanding and models are good at summarizing, so reading would only check the summary.
   4. The code is considered even here: the AI lists which parts of the program it will add or change, and Pocock confirms them before the document is written.
5. **Neither smarter tools nor more room for text removes the need to understand your code.** ([36:00](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2160s)) <a id="summary-5"></a>
   1. Bad codebases make bad agents: an AI working in messy code produces messy results, so developers who understand code deeply get more out of it.
   2. One-million-token windows mostly add more dumb zone; they help with finding facts in huge texts, but the useful range for coding stays around 100,000 tokens.
6. **Split the work into thin pieces that each run through the whole system, so every piece can be tried as soon as it is done.** ([39:39](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2379s)) <a id="summary-6"></a>
   1. *Background: An app has layers, such as the database, the server code and the screens. A vertical slice, also called a tracer bullet after glowing ammunition that shows where you are aiming, touches all of them at once.*
   2. Left alone, AI builds layer by layer, so nobody can test whether the layers work together until the last phase.
   3. In the demo the first proposed task built only the database and the service, so Pocock replied "The first slice is too horizontal".
   4. The new first task was points for finishing a lesson, visible on the student's dashboard; reviewing the split is quick and catches such mistakes.
7. **Keep control of your own planning instructions, so you can change them when they stop working for you.** ([47:12](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2832s)) <a id="summary-7"></a>
   1. Ready-made planning frameworks are risky while no clear winner exists, because when something fails you can't see inside them to fix it.
   2. If the AI's interview goes on too long, edit the skill to ask less or to add stopping points.
   3. Pocock used to tell the AI to "sacrifice grammar for the sake of concision" to get readable plans, but dropped it once the interview replaced reading plans.
8. **Write tasks as separate tickets that say what must be finished first, so AI agents can work through them without you.** ([49:31](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=2971s)) <a id="summary-8"></a>
   1. *Background: Pocock keeps the tickets as a Kanban board, a list of tasks with links showing which one blocks which. People plan during the "day shift", and agents code during the "night shift".*
   2. A numbered plan suits only one agent, while tickets with dependencies let several agents take any unblocked tasks at the same time.
   3. A small script gives the agent all tickets, the last five code commits and instructions; it does one task, commits, and repeats until none are left.
   4. Run it once while watching and fix the instructions first; the unattended version then runs inside Docker, an isolated environment on the computer.
9. **Handing coding to AI leaves people with more code to review, and deciding what to build is still team work.** ([58:12](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3492s)) <a id="summary-9"></a>
   1. One loop can finish four tickets at once, which clashes with the rule of keeping code reviews small; Pocock has no solution and expects more reviewing.
   2. In a team, share and argue over the idea, research, prototype and requirements document, going back and forth until the goal is clear, and only then start coding.
   3. AI is still weak at judging how screens look, so ask for three throwaway versions, pick one, and feed that choice back into the planning interview.
10. **The quality of your automatic checks sets the limit on how good the AI's code can be.** ([1:04:23](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=3863s)) <a id="summary-10"></a>
    1. *Background: Without checks such as tests, the AI can't tell whether its code works. In test-driven development (TDD), you write a test that fails first, then just enough code to make it pass.*
    2. Writing the test first makes cheating harder; when AI writes all the code and then all the tests, the tests tend to be poor.
    3. In the demo the checks caught a type error, a mismatch in the kind of data used, which the agent fixed before all 284 tests passed.
    4. Have the AI review its code in a fresh conversation, because a review at the end of a long one happens in the dumb zone.
11. **A person must still try the finished feature by hand, because that is where human judgment and taste enter the product.** ([1:11:03](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4263s)) <a id="summary-11"></a>
    1. Although every test had passed, the demo app showed an error on the first completed lesson, because the new database table had not been created on that machine.
    2. Teams that automate everything, from the idea to the final testing, end up with apps that lack taste or don't work as intended.
12. **Build code from a few large parts that are simple to use from outside, because AI can then find its way and test them properly.** ([1:13:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4421s)) <a id="summary-12"></a>
    1. *Background: John Ousterhout's book A Philosophy of Software Design calls these deep modules: much functionality behind a small interface, the part other code uses. Shallow modules are many tiny files that depend on each other.*
    2. With many tiny parts, AI must trace every link and tends to test each one alone, missing mistakes in how they work together.
    3. Design the interfaces yourself and let AI write the insides; you keep a map of your code without reviewing every line.
    4. A skill called "improve codebase architecture" finds parts worth joining; in the demo its top finding was quiz scoring, which had no tests.
13. **Put finished plans away and don't polish new ones endlessly, because outdated documents mislead AI agents.** ([1:23:09](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=4989s)) <a id="summary-13"></a>
    1. A month later the names, files and even requirements may have changed, yet an agent that finds the old plan will trust it; Pocock calls this doc rot.
    2. Pocock keeps plans as GitHub issues, online task records, and closes them when done, so an agent can still read them but sees they are finished.
    3. Perfecting the requirements document brings little; the effort pays off in the opening interview and in testing the result.
14. **Let the AI that writes code look up your coding rules when needed, but always give them to the AI that reviews it.** ([1:27:41](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5261s)) <a id="summary-14"></a>
    1. *Background: Pushing means the instruction is always sent to the agent, for example through the CLAUDE.md file. Pulling means the agent can open it when it wants, as with a skill.*
    2. The reviewer needs both the new code and the rules in front of it, so it can compare the two.
    3. Pocock's free tool Sandcastle runs this in parallel: a planner picks unblocked tickets, each gets its own isolated coder and reviewer, and a merger combines the results.
    4. Pocock uses the cheaper model Sonnet to write code and the stronger Opus to review it, because reviewing needs more intelligence.
15. **Treat the workflow as a cycle you adapt to yourself, and learn its principles from software books written before AI.** ([1:32:47](https://www.youtube.com/watch?v=-QFHIoCo-Ko&t=5567s)) <a id="summary-15"></a>
    1. Testing by hand creates new tickets, which can join the board even while agents are still working on earlier ones.
    2. One or two developers can run this cycle and share the work for a full team review once they are happy with it.
    3. Decades-old books already put good practice into plain English, so their ideas can go straight into instructions for AI.
