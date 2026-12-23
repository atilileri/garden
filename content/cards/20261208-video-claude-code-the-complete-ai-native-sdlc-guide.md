---
title: "Claude Code: The Complete AI-Native SDLC Guide"
description: "Eric, a former Amazon and Microsoft engineer, walks through Anthropic's 14-lesson playbook for building software with its AI coding tool, Claude Code."
date: "2026-09-20"
tags: ["ai-coding-workflow"]
video_id: "6CaQ9ZFuuKI"
aliases: ["videos/6CaQ9ZFuuKI"]
publish: true
---

Eric Tech · 2026-09-20 · 21:02 · [Watch on YouTube](https://www.youtube.com/watch?v=6CaQ9ZFuuKI)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-claude-code-the-complete-ai-native-sdlc-guide.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-claude-code-the-complete-ai-native-sdlc-guide.md)

[![Claude Code: The Complete AI-Native SDLC Guide](https://i.ytimg.com/vi/6CaQ9ZFuuKI/hqdefault.jpg)](https://www.youtube.com/watch?v=6CaQ9ZFuuKI)

## Özet

**Kısaca:** Eski Amazon ve Microsoft mühendisi Eric, Anthropic'in yapay zekâlı kodlama aracı Claude Code ile yazılım geliştirmek için hazırladığı 14 derslik rehberi anlatıyor. Yapay zekâ kod yazmayı hızlandırdığı için artık asıl özen isteyen işler gereksinimleri netleştirmek, sonucu denetlemek ve güvenle yayına almak. Rehberin çözümü şu: işi bir aşamadan diğerine taşıyan kısa yazılı dosyalar, her aşamada otomatik kontroller ve yeni sorunları bir sonraki plana dönüştüren izleme.

1. **Yapay zekâ kodlama adımını kısalttığı için yazılımda yavaş kalan kısımlar artık gereksinim toplama, inceleme ve yayına alma.** ([0:00](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Yazılım işi genelde altı aşamaya ayrılır: planlama, tasarım, geliştirme, test, yayına alma ve bakım. Bunların bütününe yazılım geliştirme yaşam döngüsü (SDLC) denir.*
   2. Yapay zekâ ajanlarından önce her aşama insan hızında ilerliyor, en çok zamanı kod yazmak alıyordu; şimdi bu, döngünün ince bir dilimi.
   3. Eski yöntem, yavaş sürüm döngüsü olan düz bir çizgi; yenisi ise bakımın doğrudan planlamaya bağlandığı bir döngü.
   4. Bir tur haftalar yerine saatler sürüyor; işi başlatan, yönlendiren ve denetleyen yine insan.
2. **Her değişikliğe, yapay zekânın konuyu iyice anlayana kadar sana soru sormasıyla başla; sonucu da değişikliğin neden gerektiğini anlatan kısa bir dosyaya kaydet.** ([1:47](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=107s)) <a id="ozet-2"></a>
   1. *Arka plan: Bu dosyanın adı intent.md: insanın okuyabildiği, ajanın da doğrudan işe dökebildiği düz bir metin. Skill, ajana verilen yeniden kullanılabilir talimatlardır; grill-me adlı skill, planın her dalı hakkında seni sorguya çeker.*
   2. Anthropic'in şablonunda beş bölüm var: sorun, hedeflenen sonuç, etkilenen kullanıcılar ve sistemler, kısıtlar, açık sorular.
   3. Eric'in prompt'u yapay zekâya yalnızca senin söylediklerini yazmasını, söylenmeyenleri açık sorulara koymasını söylüyor; böylece bir şey uydurmuyor.
   4. Proje başına değil, değişiklik başına bir dosya yaz; ya kod deposunda ya da Jira gibi bir iş takip sisteminde tut, ikisinde birden değil.
3. **Sonraki adımda yapay zekâ, bu “neden”i tam olarak ne yapılacağını anlatan bir tanıma dönüştürsün.** ([4:07](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=247s)) <a id="ozet-3"></a>
   1. *Arka plan: Bu ikinci dosya spec.md. Teknik gereksinimleri ve beklenen davranışı içerir; intent.md ise gerekçeleri ve iş hedeflerini taşır.*
   2. Anthropic'in prompt'u, mevcut koda uyan ve şirketin kurallarına, güvenlik politikalarına ve tasarım standartlarına bağlı kalan bir spec istiyor.
   3. Ayrıca yapay zekâdan, birbiriyle çelişen politikalar gibi sorunlu noktaları açıkça yazmasını istiyor.
   4. Bu prompt şart değil: Matt Pocock'un skill'leri veya Superpowers gibi hazır setler ya da şirketinin kendi şablonları da aynı işi görür.
4. **Kod yazılmadan önce gerekçeleri ve gereksinimleri, işin bittiğinin nasıl kanıtlanacağını da söyleyen sıralı bir görev listesine çevir.** ([5:46](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=346s)) <a id="ozet-4"></a>
   1. *Arka plan: Bu üçüncü dosya plan.md. Ajanlar içindeki görevleri sırayla ya da paralel olarak yapar.*
   2. Anthropic'in şablonunda değişecek dosyalar, iş sırası, riskler ve kanıt var; örneğin dört talep durumunu kapsayan bir test dosyası.
   3. Superpowers'ın planlama skill'i daha ayrıntılı: 2-5 dakikalık adımlar, tam dosya yolları ve her komutun beklenen sonucu.
   4. Herkese uyan tek bir plan biçimi yok; sende işleyeni koru, rehberi yalnızca eksiklerini bulmak için kullan.
5. **Önce testleri yaz ve yapay zekâya kendi işini denetleyecek bir yol ver; böylece hatalarını insan görmeden düzeltir.** ([8:37](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=517s)) <a id="ozet-5"></a>
   1. *Arka plan: Önce başarısız olan testi, sonra onu geçirecek kodu yazmaya test odaklı geliştirme (TDD) denir. Lint, yazım biçimini ve basit hataları otomatik denetler; build ise programın derlenip derlenmediğini gösterir.*
   2. Ajan kodu yazar; test, lint ve build'i çalıştırır, hepsi geçene kadar tekrarlar. Yoksa her şeyi bir insan denetler ve darboğaz o olur.
   3. Kuralı Claude Code'un okuduğu talimat dosyası CLAUDE.md'ye yaz: üç kontrol de yeşil olmadan “bitti” deme.
   4. Her komutun yanına beklenen çıktıyı da yaz, örneğin “0 failed”; yoksa neyin başarı sayılacağına ajan kendisi karar verir.
6. **Testi aşağıdan yukarıya kur: önce tek tek fonksiyonlar, sonra ekran parçaları, en son kullanıcının izlediği yolun tamamı.** ([12:11](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=731s)) <a id="ozet-6"></a>
   1. Hesaplama veya veri isteği gibi fonksiyonlar Jest ya da Vitest ile test edilir.
   2. Buton ve form gibi ekran parçaları React Testing Library ile test edilir; bir parça birçok fonksiyona dayanabildiği için ikinci sıradadır.
   3. Birden çok sayfaya yayılan kullanıcı akışları, gerçek kullanıcı gibi davranan Cypress veya Playwright ile canlandırılır.
7. **Yapay zekâ modelini veya talimatlarını her değiştirdiğinde, daha önce çözdüğü görevleri yeniden çalıştır ve bir şeyin kötüleşip kötüleşmediğine bak.** ([13:59](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=839s)) <a id="ozet-7"></a>
   1. *Arka plan: Yeniden çalıştırılan bu görevlere eval denir: bir prompt ve kabul edilebilir sonucu tanımlayan kontroller. Kod değiştikçe kontrolleri otomatik çalıştıran CI sisteminde koşabilir.*
   2. Eski pull request'ler veya GitHub issue'ları gibi bitmiş işlerden 20-50 gerçek görev topla; görev uydurma.
   3. Örnek iş akışı her gece ve CLAUDE.md ya da ajan ayarları her değiştiğinde, başında kimse olmadan Claude Code'u çalıştırıyor.
   4. Başarı oranını düşüren değişiklik, eklenmeden önce incelenir; canlıda yaşanan her olay da yeni bir eval olur.
8. **Her kod değişikliğini yapay zekâ yazılı kurallara göre incelesin; insanlar da değişikliğin amacına uyup uymadığına ve riskin kabul edilebilirliğine odaklansın.** ([15:48](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=948s)) <a id="ozet-8"></a>
   1. *Arka plan: Pull request, incelenmeyi bekleyen kod değişikliği önerisidir. Kurallar, ekibin teknik liderinin yazdığı REVIEW.md dosyasında durur.*
   2. Örnek dosya üç ayrı tur istiyor: hatalar, güvenlik, spec.md ve plan.md'ye uygunluk.
   3. Gereksiz yorumu da sınırlıyor: inceleme başına en fazla beş küçük not; üretilmiş dosyalar ve otomatik kontrollerin zaten yakaladıkları için hiç yorum yok.
   4. Eric'in önerisi: yapay zekâ eski pull request'lerdeki insan yorumlarını okusun, tekrar eden kalıpları REVIEW.md'ye eklesin.
9. **Yapay zekâ değişiklikleri yayına almaya ve geri çekmeye yardım etsin, ama canlı sistemle arasına kesin engeller koy.** ([17:06](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=1026s)) <a id="ozet-9"></a>
   1. *Arka plan: Hook, ajan bir şey yapmaya kalktığında otomatik çalışan küçük bir betiktir; işleme izin verebilir, engelleyebilir ya da bir insan onaylayana kadar bekletebilir.*
   2. Hook'lar ajanın koda şifre eklemesini, korunan dosyaları değiştirmesini veya canlı veritabanına dokunmasını önleyebilir; canlıya çıkışı da insan onayına kadar bekletebilir.
   3. Yayından önce build bozulursa Claude kaydı okur, olası nedeni bulur ve normal test ve incelemeden geçecek bir düzeltme gönderir.
   4. Yayından sonra Claude, Datadog veya Sentry gibi izleme araçlarına bakar ve önceki sürüme dönebilir; bu araçları bağlayıp denemek sana düşer.
10. **Yayından sonra otomatik izleme sorunları yakalamalı ve neyin neden düzeltilmesi gerektiğini yazarak bir sonraki turu başlatmalı.** ([19:37](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=1177s)) <a id="ozet-10"></a>
    1. *Arka plan: Örnekte otomatik testlerin başarısızlık oranı son 30 günle karşılaştırılıyor. Yapay zekâ içermeyen düz bir betik, sayının normalden ne kadar saptığını standart sapmayla (olağan dalgalanma miktarıyla) ölçüyor.*
    2. Tepki sapmayla büyüyor: bir standart sapmada yalnızca kaydediliyor, ikide Claude hiçbir şeyi değiştirmeden araştırıyor, üçte düzeltme veya geri alma önerebiliyor.
    3. Tekrarlayan hatalar, yavaşlayan veri sorguları veya uygulamayı bırakan kullanıcılar, bütün aşamalardan yeniden geçecek yeni bir intent.md'ye dönüşebilir.
    4. Aşamalar arasında sabit bir kontrol ya da eleştirel ikinci bir yapay zekâ ajanı, işin sürmesine veya üst mercie taşınmasına karar veriyor.

## Summary

**In short:** Eric, a former Amazon and Microsoft engineer, walks through Anthropic's 14-lesson playbook for building software with its AI coding tool, Claude Code. AI has made writing code fast, so the work that now needs care is stating requirements, checking the result and releasing it safely. The playbook's answer is a chain of short written files that hand work from one stage to the next, automatic checks at each stage, and monitoring that turns new problems into the next plan.

1. **Because AI shrinks the coding step, the slow parts of making software are now gathering requirements, reviewing and releasing.** ([0:00](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=0s)) <a id="summary-1"></a>
   1. *Background: Software work is usually split into six stages: plan, design, build, test, deploy (put it live) and maintain. Together they are called the software development life cycle, or SDLC.*
   2. Before AI agents, every stage ran at human speed and building took by far the most time; now it is a thin slice of the cycle.
   3. The old way is a straight line with one slow release cycle; the new way is a loop where maintenance feeds straight back into planning.
   4. A loop takes hours instead of weeks, while humans still start, direct and govern the work.
2. **Start each change by letting the AI question you until it understands, then save the result as a short file that says why the change is needed.** ([1:47](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=107s)) <a id="summary-2"></a>
   1. *Background: The file is called intent.md: plain text that people can read and an agent can act on. A skill is a reusable set of instructions for the agent; one called grill-me makes it interview you about every branch of a plan.*
   2. Anthropic's template has five sections: problem, proposed outcome, affected users and systems, constraints, and open questions.
   3. Eric's prompt tells the AI to write only what you said and put anything unsaid under open questions, so it invents nothing.
   4. Write one file per change, not per project, and keep it either in the code repository or in a ticket system like Jira, not both.
3. **Next, have the AI turn the why into an exact description of what to build.** ([4:07](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=247s)) <a id="summary-3"></a>
   1. *Background: This second file is spec.md. It holds the technical requirements and the expected behaviour, while intent.md holds the reasons and business goals.*
   2. Anthropic's prompt asks for a spec that fits the existing code and follows the company's guidelines, security policies and design standards.
   3. It also tells the AI to describe areas of concern clearly, such as policies that contradict each other.
   4. The exact prompt is optional: ready-made skill sets such as Matt Pocock's or Superpowers, or your company's own templates, do the same job.
4. **Before any code is written, turn the reasons and requirements into an ordered task list that also says how you will prove the work is done.** ([5:46](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=346s)) <a id="summary-4"></a>
   1. *Background: This third file is plan.md. Agents follow its tasks one by one or in parallel.*
   2. Anthropic's template lists the files that change, the order of work, the risks, and the proof, such as a test file covering four claim states.
   3. The Superpowers planning skill goes finer: steps of 2 to 5 minutes, with exact file paths and the expected result of each command.
   4. No plan format fits everyone, so keep what already works for you and use the playbook only to find gaps.
5. **Write the tests first and give the AI a way to check its own work, so it fixes its mistakes before a person sees them.** ([8:37](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=517s)) <a id="summary-5"></a>
   1. *Background: Writing a failing test before the code that makes it pass is called test-driven development. Linting is an automatic check for style and simple errors; a build checks that the program compiles.*
   2. The agent writes code, runs tests, lint and build, and repeats until all pass; otherwise a person must check everything and becomes the bottleneck.
   3. Put the rule in CLAUDE.md, the instruction file Claude Code reads: "Do not report done until all three are green."
   4. Write the expected output next to each command, such as "0 failed"; without it the agent decides for itself what passing looks like.
6. **Test from the bottom up: single functions first, then pieces of the screen, then the whole path a user takes.** ([12:11](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=731s)) <a id="summary-6"></a>
   1. Functions, such as a calculation or a data request, are tested with Jest or Vitest.
   2. Screen parts such as buttons and forms are tested with React Testing Library; they come second because one part can rely on many functions.
   3. Full user journeys across several pages are simulated with Cypress or Playwright, which act like a real user.
7. **Whenever you change the AI model or its instructions, rerun tasks it has already solved to see whether anything got worse.** ([13:59](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=839s)) <a id="summary-7"></a>
   1. *Background: Such a rerun task is called an eval: a prompt plus the checks that define an acceptable result. It can run in CI, the system that automatically runs checks when code changes.*
   2. Collect 20 to 50 real tasks from finished work, such as old pull requests or GitHub issues; do not invent them.
   3. The sample workflow runs every night and on any change to CLAUDE.md or the agent's settings, starting Claude Code without a person present.
   4. A change that lowers the pass rate is reviewed before it goes in, and every production incident becomes a new eval.
8. **Let the AI review every code change against written rules, so people can focus on whether it does what was intended and whether the risk is acceptable.** ([15:48](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=948s)) <a id="summary-8"></a>
   1. *Background: A pull request is a proposed code change waiting for review. The rules live in a file called REVIEW.md, written by the team's tech lead.*
   2. The sample file asks for three passes: bugs, security, and compliance with spec.md and plan.md.
   3. It limits noise: at most five minor remarks per review, and nothing on generated files or things automatic checks already catch.
   4. Eric suggests having the AI read human comments on past pull requests and add the recurring patterns to REVIEW.md.
9. **Let the AI help release and undo changes, but put hard blocks between it and the live system.** ([17:06](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=1026s)) <a id="summary-9"></a>
   1. *Background: A hook is a small script that runs automatically when the agent tries to do something, and can allow it, block it or pause it until a person approves.*
   2. Hooks can stop the agent from committing passwords, editing protected files or touching the production database, and can hold a live release for human approval.
   3. Before release, if a build fails, Claude reads the log, finds the likely cause and submits a fix that goes through normal tests and review.
   4. After release, Claude checks monitoring tools such as Datadog or Sentry and can restore the previous version; you must connect and test these tools yourself.
10. **After release, automatic monitoring should spot problems and start the next round by writing a new statement of what needs fixing and why.** ([19:37](https://www.youtube.com/watch?v=6CaQ9ZFuuKI&t=1177s)) <a id="summary-10"></a>
    1. *Background: The example watches how often automatic tests fail, compared with the last 30 days. A plain script with no AI measures how far the number strays from normal, in standard deviations (the usual size of its ups and downs).*
    2. The response grows with the deviation: at one it is only logged, at two Claude investigates without changing anything, at three it may propose a fix or rollback.
    3. Repeated errors, slow data queries or users leaving can each become a new intent.md that goes through every stage again.
    4. Between stages, a fixed check or a second, critical AI agent decides whether the work continues or is escalated.
