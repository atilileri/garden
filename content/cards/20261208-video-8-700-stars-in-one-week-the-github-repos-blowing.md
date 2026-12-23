---
title: "8,700 Stars in One Week: The GitHub Repos Blowing Up"
description: "YouTuber Beau Johnson tried five open-source tools for coding agents that were trending on GitHub in mid-November 2026, running each in an isolated test setup."
date: "2026-11-20"
tags: ["agent-skills", "agent-trust-and-verification", "github-trending", "code-review", "plan-mode", "frontend"]
video_id: "0E_b626WuwI"
aliases: ["videos/0E_b626WuwI"]
publish: true
---

Beau Johnson · 2026-11-20 · 13:40 · [Watch on YouTube](https://www.youtube.com/watch?v=0E_b626WuwI)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-8-700-stars-in-one-week-the-github-repos-blowing.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-8-700-stars-in-one-week-the-github-repos-blowing.md)

[![8,700 Stars in One Week: The GitHub Repos Blowing Up](https://i.ytimg.com/vi/0E_b626WuwI/hqdefault.jpg)](https://www.youtube.com/watch?v=0E_b626WuwI)

## Özet

**Kısaca:** YouTuber Beau Johnson, Kasım 2026 ortasında GitHub'da trend olan, kodlama agent'larına yönelik beş açık kaynak aracı yalıtılmış bir test ortamında denemiş. Bunlar tek bir geliştiricinin plan inceleme aracı, Anthropic'in Office dosyası skill'leri, Alibaba'nın kod inceleme aracı, Google Chrome'un web kodlama rehberi ve Meta'nın tasarım sistemi. Bugün yalnızca plan inceleme aracını ve Chrome rehberini kurarmış, çünkü her aracın bir pürüzü var ve bu çoğunlukla aracın kendi README'sinde, lisansında ya da dokümanlarında yazıyor.

1. **Plan inceleme aracı, Claude Code'un planına evet, hayır ya da uzun bir paragrafla cevap vermek yerine tek tek satırlara yorum yazmanızı sağlıyor.** ([0:36](https://www.youtube.com/watch?v=0E_b626WuwI&t=36s)) <a id="ozet-1"></a>
   1. *Arka plan: Plannotator'ı neredeyse tamamen tek bir geliştirici, Michael Ramos yazmış. Claude Code plan modunda önce bir plan yazıyor ve koda dokunmadan önce onayınızı bekliyor.*
   2. Belirli bir anda çalışan bir script olan hook, Claude plan modundan çıkarken planı tarayıcıda açıyor; yorumlarınız da agent'a bir sonraki talimat olarak dönüyor.
   3. Uydurma bir planla yapılan denemede 4. adıma yazılan yorum ("too much for one PR") satır numarasıyla geri gelmiş; canlı bir Claude oturumu bağlanmamış.
   4. Varsayılan kurulum bulduğu her agent'a hook eklediği için --minimal kullanın; günlük anonim ping'i NO_ANON_PING=1 kapatıyor, sekiz günde 10 sürüm çıkması da aracın sık değiştiğini gösteriyor.
2. **Şirketler artık Anthropic'in Word, PDF, PowerPoint ve Excel skill'lerini değiştirip ürünlerine katabiliyor ve satabiliyor, çünkü lisansları 6 Kasım'da açık kaynağa geçti.** ([3:07](https://www.youtube.com/watch?v=0E_b626WuwI&t=187s)) <a id="ozet-2"></a>
   1. *Arka plan: Skill, Claude'un yalnızca ilgili bir iş çıktığında yüklediği, talimat ve script'lerden oluşan bir klasör. Claude'un Office dosyası ve PDF üretebilmesinin arkasında bu dördü var.*
   2. Eski lisans kopyalamayı ve türev çalışmayı yasaklıyordu; tek bir commit dördünü de Apache 2.0'a taşıdı, bu lisans yalnızca lisans metninin ve bildirimlerin korunmasını istiyor.
   3. PDF skill'inin script'leri, gerçek ABD vergi formu W-9 ile yapılan denemede 23 alan bulmuş, elle yazılan beş değeri forma işlemiş ve altı sayfanın hepsini görüntüye çevirmiş.
   4. Her şey bu kapsamda değil: doc-coauthoring klasöründe lisans dosyası yok. Skill'ler ayrıca agent'ınızın yetkileriyle kod çalıştırıyor, bu yüzden kurmadan önce okuyun.
3. **Alibaba'nın kod inceleme aracı, hata kaldırmayan adımları sıradan koda bırakıyor, AI modelini yalnızca incelemenin kendisi için kullanıyor.** ([5:26](https://www.youtube.com/watch?v=0E_b626WuwI&t=326s)) <a id="ozet-3"></a>
   1. *Arka plan: Open Code Review, kod değişikliklerinizi okuyup satır satır yorum yazan bir komut satırı aracı. Alibaba'nın şirket içi inceleme aracı olarak başlamış; şirkete göre on binlerce geliştiricisi kullanmış.*
   2. İncelenecek dosyaları model değil düz kod seçiyor, sonra ilişkili dosyaları grupluyor ve her gruba ayrı bir sub-agent veriyor.
   3. Kuralları dosya türüne göre eşleştiriyor; örneğin JavaScript'te eski `var` anahtar kelimesi kesinlikle yasak.
   4. AI okuyup arama yapabiliyor ama hiçbir şeyi düzenleyemiyor; her yorum da size gösterilmeden önce gerçek değişiklikle karşılaştırılıyor.
4. **Alibaba'nın aracı, Alibaba'nın kendi testinde Claude Code'u daha çok hata bulduğu için değil, çok daha az yanlış alarm verdiği için geçiyor.** ([6:23](https://www.youtube.com/watch?v=0E_b626WuwI&t=383s)) <a id="ozet-4"></a>
   1. *Arka plan: Test, her aracın gerçek pull request'lerdeki bilinen hataların kaçını bulduğunu sayıyor. Genel puan olan F1, bunu bildirimlerin ne kadarının gerçek hata olduğuyla birleştiriyor.*
   2. Aynı modelle (Claude 4.6 Opus) Alibaba'nın aracı yaklaşık %25, Claude Code %11,6 almış; süre 13 dakikaya karşı 1 dk 23 sn, token ise 5,7 milyona karşı 385 bin.
   3. Claude Code gerçek hataların daha fazlasını bulmuş (%20'ye karşı yaklaşık %29), ama 6.000'e yakın bildiriminin yalnızca 435'i gerçekmiş; Alibaba'nınkinde 889'un 301'i.
   4. Sonuca temkinli bakın: testi Alibaba kendi verisiyle ve iki aracın da eski sürümleriyle yapmış; kazanan bile bilinen her beş hatadan yalnızca birini yakalıyor.
5. **Alibaba'nın aracı her durumda size bir maliyet çıkarıyor: ya kendi API faturanızla çalışıyor ya da kodlama agent'ınızın kullanım hakkından yiyor.** ([7:11](https://www.youtube.com/watch?v=0E_b626WuwI&t=431s)) <a id="ozet-5"></a>
   1. *Arka plan: Aracın iki modu var. Native modda AI modelini kendisi çağırıyor; delegation modunda yalnızca dosyaları ve kuralları seçiyor, incelemeyi sizin agent'ınız yapıyor.*
   2. API anahtarı olmadan tam inceleme çalışmamış; delegation modu ise değişen iki dosyayı da bulmuş ve koda bilerek konan iki açık için uygulanacak güvenlik kurallarını listelemiş.
   3. Native mod, ortamınızda ya da shell profilinizde duran Anthropic ayarlarını kullanıyor; yani hiçbir ayar yapmadan fatura ödemeye başlayabilirsiniz.
   4. Pull request'lere boğulmuş bir ekip için denemeye değer; tek başına çalışıp Claude Code'un incelemelerinden memnun olan biri geçebilir.
6. **Chrome'un rehberi, agent'lara işe başlamadan önce güncel doğru yöntemi aratarak eskimiş web kodu yazmalarını önlüyor.** ([8:11](https://www.youtube.com/watch?v=0E_b626WuwI&t=491s)) <a id="ozet-6"></a>
   1. *Arka plan: Modern Web Guidance, Google Chrome ekibinin bir skill'i; 1.0 sürümü 10 Kasım'da çıktı. Agent'lar, tarayıcıların artık hazır sunduğu açılır pencere ve ilerleme çubuğu gibi şeyleri sıfırdan yazma eğiliminde.*
   2. Agent birkaç kelimeyle arama yapıyor, tarayıcı desteği bilgisiyle birlikte uygun rehberi çekiyor, kodunu buna göre kontrol ediyor ve hangi kuralı kullandığını söylemek zorunda.
   3. Ayrı bir tarama da mevcut bir kod tabanını gezip modernleştirilebilecek eski kalıpları arıyor.
   4. Google'a göre agent'lar 1.114 görevde en iyi uygulama kontrollerinin %92'sini rehberle, %52'sini rehbersiz geçiyor; ancak burada Google kendi aracına not veriyor.
7. **Chrome rehberi eski bir şablonda gerçek sorunlar bulmuş, ama varsayılan olarak Google'a kullanım verisi gönderiyor ve agent'ın daha çok token harcamasına yol açıyor.** ([9:36](https://www.youtube.com/watch?v=0E_b626WuwI&t=576s)) <a id="ozet-7"></a>
   1. Tarama, eski bir yönetim paneli şablonunda modernleştirilecek 12 nokta bulmuş; bunların arasında elle yapılmış dokuz ilerleme çubuğu ve autocomplete ayarı eksik şifre alanları var.
   2. Agent'ınızın adını, çektiği rehberleri ve yazdığı arama sorgularını bildiriyor; DISABLE_TELEMETRY=1 bunu kapatıyor.
   3. Rehber aramak daha fazla araç çağrısı demek: Google'ın kendi örneklerinden birinde kullanım 82 binden 112 bin token'a çıkmış.
8. **Meta'nın tasarım sistemi, agent'ı tahmine bırakmak yerine ona gerçek bileşenler ve sayfa şablonları vererek uygulamaların o bildik AI görünümünden kurtulmasına yardım ediyor.** ([10:25](https://www.youtube.com/watch?v=0E_b626WuwI&t=625s)) <a id="ozet-8"></a>
   1. *Arka plan: Astryx hazır arayüz parçaları, temalar ve sayfalardan oluşuyor. Meta'ya göre şirket içinde sekiz yılda gelişmiş ve 13.000'den fazla uygulamada kullanılıyor; herkese açık sürüm, web arayüzü kütüphanesi React 19 için yeniden yazılmış hali.*
   2. Kurulum, agent'ınızın dosyalarına talimatlar yazıyor; agent da doğru bileşeni ve dokümanını Astryx'in komut satırı aracına ya da MCP sunucusuna soruyor.
   3. Denemede tek komut koca bir dashboard'u projeye kopyalamış; elle düzenlenen tek dosyadan sonra aynı uygulama birer komutla birbirinden çok farklı üç temaya geçmiş.
   4. Yeni değil: beta haziranda açılmış; Claude Code ve Codex eklentisi, bir buluşma ve uygulama oluşturma aracı v0'a eklenmesinin ardından bir haftada 8.700 yıldız almış.
9. **Meta'nın tasarım sistemi hâlâ hızla değişen, tamamlanmamış bir beta ve yalnızca React'in yeni sürümleriyle çalışıyor.** ([12:22](https://www.youtube.com/watch?v=0E_b626WuwI&t=742s)) <a id="ozet-9"></a>
   1. Videonun çekildiği hafta beş sürüm yayımlanmış; 700'den fazla da açık pull request varmış.
   2. React 19 ya da üstünü istiyor; bu yüzden Vue veya Svelte gibi başka framework'lerle yazılmış projelerde işe yaramıyor.
   3. Kurulum, agent'ınızın talimat dosyalarını değiştiriyor; basit deneme uygulamasında gothic teması da dark mode açılana kadar neredeyse okunmuyormuş.
10. **Bugün kurmaya değer olanlar yalnızca Chrome rehberi ve plan inceleme aracı; diğer üçü durumunuza bağlı.** ([12:46](https://www.youtube.com/watch?v=0E_b626WuwI&t=766s)) <a id="ozet-10"></a>
    1. Chrome rehberini telemetrisi kapalı olarak her web projesine ekleyin; plan modu kullanıyorsanız plan inceleme aracını minimal kurun ve yalnızca Claude Code eklentisini ekleyin.
    2. Meta'nın tasarım sistemini bir yan projede deneyin; Anthropic'in Office skill'lerini kaydedin, şirketseniz fork'layın; Alibaba'nın aracını bütçesi ve çok sayıda pull request'i olan ekiplere bırakın.
    3. Bir şey kurmadan önce README'yi, lisansı ve dokümanları okuyun, çünkü pürüzlerin neredeyse hepsi orada yazıyormuş.

## Summary

**In short:** YouTuber Beau Johnson tried five open-source tools for coding agents that were trending on GitHub in mid-November 2026, running each in an isolated test setup. They are a plan reviewer by a solo developer, Anthropic's Office file skills, Alibaba's code reviewer, Google Chrome's web coding guide and Meta's design system. He would install only the plan reviewer and the Chrome guide today, because every tool has a catch, usually stated in its own README, licence or docs.

1. **The plan reviewer lets you comment on single lines of Claude Code's plan instead of answering yes, no or a long paragraph.** ([0:36](https://www.youtube.com/watch?v=0E_b626WuwI&t=36s)) <a id="summary-1"></a>
   1. *Background: Plannotator is built almost entirely by one developer, Michael Ramos. In plan mode, Claude Code writes a plan and waits for your approval before it changes any code.*
   2. A hook, a script that runs at a set moment, opens the plan in your browser as Claude leaves plan mode; your comments return as its next instruction.
   3. In a test on a made-up plan, a comment on step 4 ("too much for one PR") came back with its line number; no live Claude session was connected.
   4. The default installer adds hooks to every agent it finds, so use --minimal; NO_ANON_PING=1 stops its daily anonymous ping, and 10 releases in eight days mean frequent changes.
2. **Companies may now change, build on and sell Anthropic's Word, PDF, PowerPoint and Excel skills, because their licence became open source on November 6.** ([3:07](https://www.youtube.com/watch?v=0E_b626WuwI&t=187s)) <a id="summary-2"></a>
   1. *Background: A skill is a folder of instructions and scripts that Claude loads only when a matching job comes up. These four are behind Claude's ability to make Office files and PDFs.*
   2. The old licence banned copies and derivative works; one commit moved all four to Apache 2.0, which only asks you to keep the licence and notices.
   3. Tested on the real US tax form W-9, the PDF skill's scripts found 23 fields, filled in five hand-typed values and rendered all six pages.
   4. Not everything is covered: the doc-coauthoring folder has no licence file. Skills also run code with your agent's permissions, so read them before installing.
3. **Alibaba's code reviewer leaves the steps that must not go wrong to ordinary code and uses the AI model only for the review itself.** ([5:26](https://www.youtube.com/watch?v=0E_b626WuwI&t=326s)) <a id="summary-3"></a>
   1. *Background: Open Code Review is a command line tool that reads your code changes and comments line by line. It began as Alibaba's internal reviewer, which the company says served tens of thousands of its developers.*
   2. Plain code, not the model, picks the files to review, then groups related ones so that each group gets its own sub-agent.
   3. It matches rules to each file type; for JavaScript, for example, the old `var` keyword is strictly prohibited.
   4. The AI can read and search but never edit, and each comment is checked against the actual change before you see it.
4. **Alibaba's reviewer beats Claude Code on Alibaba's own test because it raises far fewer false alarms, not because it finds more bugs.** ([6:23](https://www.youtube.com/watch?v=0E_b626WuwI&t=383s)) <a id="summary-4"></a>
   1. *Background: The test counts how many known bugs in real pull requests each tool finds. The overall score, F1, combines that with the share of its reports that are real bugs.*
   2. With the same model, Claude 4.6 Opus, Alibaba's tool scored about 25% against 11.6%, taking 1m 23s instead of 13 minutes and 385,000 tokens instead of 5.7 million.
   3. Claude Code found more of the real bugs, about 29% against 20%, but only 435 of its nearly 6,000 reports were real; Alibaba's had 301 of 889.
   4. Treat the result with caution: Alibaba ran it on its own data with older versions of both tools, and even the winner catches only one known bug in five.
5. **Alibaba's reviewer costs you either way: it runs on your own API bill or uses up your coding agent's allowance.** ([7:11](https://www.youtube.com/watch?v=0E_b626WuwI&t=431s)) <a id="summary-5"></a>
   1. *Background: It has two modes. In native mode it calls an AI model itself; in delegation mode it only picks the files and rules, and your own agent does the review.*
   2. Without an API key the full review refused to run; delegation mode still found both changed files and listed the security rules to apply to the two planted bugs.
   3. Native mode reuses any Anthropic settings already in your environment or shell profile, so you can end up paying without setting anything up.
   4. It is worth testing for a team buried in pull requests; a solo developer happy with Claude Code's own reviews can skip it.
6. **Chrome's guide stops agents from writing outdated web code by making them look up current best practice before they start.** ([8:11](https://www.youtube.com/watch?v=0E_b626WuwI&t=491s)) <a id="summary-6"></a>
   1. *Background: Modern Web Guidance is a skill from the Google Chrome team; version 1.0 came out on November 10. Agents tend to hand-build things browsers now offer ready-made, such as pop-up dialogs and progress bars.*
   2. The agent searches with a few words, pulls the matching guide with browser support data, checks its code against it and must name the rule it used.
   3. A separate scan goes through an existing codebase and looks for old patterns to modernize.
   4. Google says agents pass 92% of its best-practice checks with the guide and 52% without, across 1,114 tasks, but this is Google grading its own tool.
7. **The Chrome guide found real problems in an old template, but it sends usage data to Google by default and makes the agent use more tokens.** ([9:36](https://www.youtube.com/watch?v=0E_b626WuwI&t=576s)) <a id="summary-7"></a>
   1. On an old admin page template, the scan found 12 things to modernize, including nine hand-built progress bars and password fields missing the autocomplete setting.
   2. It reports your agent's name, the guides it pulls and the search queries it writes; setting DISABLE_TELEMETRY=1 turns this off.
   3. Looking up guides means more tool calls: in one of Google's own example runs, usage rose from 82,000 to 112,000 tokens.
8. **Meta's design system helps agent-built apps avoid the usual AI look by giving the agent real components and page templates instead of letting it guess.** ([10:25](https://www.youtube.com/watch?v=0E_b626WuwI&t=625s)) <a id="summary-8"></a>
   1. *Background: Astryx is a set of ready-made interface parts, themes and pages. Meta says it grew inside the company for eight years and powers over 13,000 apps; the public version is a rebuild for React 19, a web interface library.*
   2. Setup writes instructions into your agent's files; the agent then asks Astryx's command line tool or MCP server for the right component and its docs.
   3. In the test, one command copied in a full dashboard, and single commands switched the same app between three very different themes after one hand-edited file.
   4. It is not new: the beta opened in June, and gained 8,700 stars in a week after a Claude Code and Codex plugin, a meetup and inclusion in the app builder v0.
9. **Meta's design system is still an unfinished beta that changes quickly and works only with recent versions of React.** ([12:22](https://www.youtube.com/watch?v=0E_b626WuwI&t=742s)) <a id="summary-9"></a>
   1. It had five releases in the week of the video and over 700 open pull requests.
   2. It needs React 19 or newer, so it is no use for projects built with other frameworks such as Vue or Svelte.
   3. Setup edits your agent's instruction files, and in the basic test app the gothic theme was almost unreadable until dark mode was turned on.
10. **Only the Chrome guide and the plan reviewer are worth installing today; the other three depend on your situation.** ([12:46](https://www.youtube.com/watch?v=0E_b626WuwI&t=766s)) <a id="summary-10"></a>
    1. Put the Chrome guide on any web project with telemetry off; if you use plan mode, add the plan reviewer's minimal install plus only its Claude Code plugin.
    2. Try Meta's design system on a side project, bookmark Anthropic's Office skills or fork them if you are a company, and keep Alibaba's reviewer for teams with a budget and many pull requests.
    3. Read the README, licence and docs before installing anything, because almost every catch was written there.
