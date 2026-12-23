---
title: "Google's New Way Of Using Claude Code Is Insane"
description: "The software company behind the AI LABS channel explains a Google study on why AI coding agents such as Claude Code drift into work nobody asked for, which Google calls side quests."
date: "2026-11-17"
tags: ["context-engineering"]
video_id: "JhZB3spnuIY"
aliases: ["videos/JhZB3spnuIY"]
publish: true
---

AI LABS · 2026-11-17 · 13:47 · [Watch on YouTube](https://www.youtube.com/watch?v=JhZB3spnuIY)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-googles-new-way-of-using-claude-code-is-insane.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-googles-new-way-of-using-claude-code-is-insane.md)

[![Google's New Way Of Using Claude Code Is Insane](https://i.ytimg.com/vi/JhZB3spnuIY/hqdefault.jpg)](https://www.youtube.com/watch?v=JhZB3spnuIY)

## Özet

**Kısaca:** AI LABS kanalının arkasındaki yazılım şirketi, Claude Code gibi kod yazan yapay zekâ agent'larının neden kimsenin istemediği işlere saptığını bir Google araştırması üzerinden anlatıyor; Google bunlara "side quest" (yan görev) diyor. Asıl sebep projede kalan eski metinler: eski planlar, eski hata notları ve güncelliğini yitirmiş CLAUDE.md, yani Claude Code'un her oturumda yüklediği talimat dosyası. Önerdikleri çözüm, agent'ın notlara değil koda güvenmesini sağlayan birkaç kural, her iş için yeni bir oturum ve eski notları ancak kanıt ve onayınızla kaldıran bir temizlik komutu.

1. **Agent'ların dikkati dağılıyor, çünkü işle ilgili görünen her şeyi okuyorlar ve eski notları yapılması gereken işler sanıyorlar.** ([0:00](https://www.youtube.com/watch?v=JhZB3spnuIY&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Claude Code bir şey yapmaya başlamadan önce plan çıkarmak için projenin talimatlarını, planlarını ve ilgili dosyalarını okur. Bunların hepsi context'ine, yani modelin üzerinde çalıştığı metne girer.*
   2. Projelerde zamanla eski planlar, çoktan çözülmüş hataların notları ve güncellenmemiş dokümanlar birikiyor; insan bunları atlayıp geçer, agent ise peşine düşer.
   3. Yan görev en iyi ihtimalle yalnızca zaman ve token (ücreti ödenen metin birimi) harcatıyor; en kötü ihtimalle agent artık doğru olmayan bilginin üstüne iş kuruyor.
   4. Agent'lara yeni araçlar ve skill'ler eklendikçe risk büyüyor, çünkü buldukları daha çok şey üzerinde harekete geçebiliyorlar.
2. **Google'ın agent'ları koddaki eski bir hata notunun peşine düştüğünde, beş seferin dördünden fazlasında bunu onlardan kimse istememişti.** ([2:03](https://www.youtube.com/watch?v=JhZB3spnuIY&t=123s)) <a id="ozet-2"></a>
   1. *Arka plan: Geliştiriciler, düzeltilmesi gereken hatalar için koda TODO notları bırakır ve her not hatanın kaydına bağlanır. Google da böylece hatanın zaten çözülüp çözülmediğine ve kullanıcının bunu isteyip istemediğine bakabildi.*
   2. İnceleme binlerce Google mühendisinin milyonlarca oturumunu kapsıyor; yaklaşık her yedi oturumdan birinde böyle bir nota rastlanmış.
   3. Yan görevlerin %41'inde hata zaten çözülmüştü; bir örnekte başka bir hata üzerinde çalışan agent, 2023'te kapanmış bir hatayı kurcalamaya başlamış.
   4. %57'sinde hata hâlâ açıktı ve agent kimse istemeden düzeltmeye girişti.
3. **İstemediğiniz bir düzeltme doğru bile olsa pahalıya patlıyor ve bunun olduğunu hiç fark etmeyebilirsiniz.** ([3:18](https://www.youtube.com/watch?v=JhZB3spnuIY&t=198s)) <a id="ozet-3"></a>
   1. Yan göreve sapılan oturumlarda, işten sapılmayan oturumlara göre %70 daha fazla işlem yapılmış, %77 daha fazla token harcanmış ve süre iki katını aşmış.
   2. Agent, başka türlü yapmayı planladığınız bir şeyi kurabilir ya da dokunulmasını istemediğiniz bir yeri değiştirebilir; siz de bunu kontrol etmek veya geri almak zorunda kalırsınız.
   3. Konuşmacıya göre Claude'un Opus ve Fable modelleri bunu sık yapıyor, çünkü istenenin ötesine geçmeye yatkınlar.
4. **Eski, fazla uzun veya kendi içinde çelişen bir CLAUDE.md agent'ı yanıltıyor, çünkü agent o dosyada yazan her şeyi projenin gerçeği sayıyor.** ([4:05](https://www.youtube.com/watch?v=JhZB3spnuIY&t=245s)) <a id="ozet-4"></a>
   1. Claude Code ve Codex (OpenAI'ın kod yazan agent'ı) üzerinde yapılan bir çalışmada agent'lar on seferin dokuzunda uygulamanın kendisine değil, eskimiş talimat dosyasına uymuş.
   2. Agent'a yazdırılan talimat dosyaları çoğu zaman gereğinden uzun oluyor; araştırmacılara göre bunlar her işi yaklaşık %20 pahalılaştırıyor, sonucu ise iyileştirmiyor.
   3. Kurallar biriktikçe ikisi birbiriyle çelişmeye başlıyor; Claude da hangisinin doğru olduğunu sormadan birini seçebiliyor.
5. **Eski bilgi agent'ın kendi hafızasında, kişisel not arşivlerinde ve uzun oturumların içinde de birikiyor.** ([5:04](https://www.youtube.com/watch?v=JhZB3spnuIY&t=304s)) <a id="ozet-5"></a>
   1. *Arka plan: Claude, onu düzelttiğinizde kendisi için not kaydeder. "Second brain" ise bir agent'ın okuyabildiği kişisel not arşividir.*
   2. Claude'un hafıza notlarının son kullanma tarihi yok; hâlâ gerekli olsalar da olmasalar da birikmeye devam ediyorlar.
   3. Bir proje planını uygulamayla karşılaştırabilirsiniz, ama second brain'in karşılaştırılacağı bir şey yok; agent hangi notu görmezden geleceğini bilemiyor.
   4. Başarısız denemeler oturumun context'inde kalıyor; Chroma şirketi, test ettiği 18 modelin hepsinin context uzadıkça daha az güvenilir hale geldiğini görmüş.
6. **Geliştirme sırasında fikrinizi değiştirdiğiniz anda plan eskiyor ve sonraki bir oturum, vazgeçtiğiniz özelliği yapmaya kalkabiliyor.** ([6:11](https://www.youtube.com/watch?v=JhZB3spnuIY&t=371s)) <a id="ozet-6"></a>
   1. *Arka plan: Ekip her özellik için bir gereksinim dokümanı tutuyordu. Giriş özelliğinin dokümanında hem e-posta hem Google hesabıyla giriş planlanmıştı.*
   2. Geliştirme sırasında agent'a yalnızca e-postayla giriş yapmasını söylemişler; agent bunu yapmış ama gereksinim dokümanını güncellememiş.
   3. Eksik özellikleri eklemesi istenen yeni bir oturum, Google ile girişi planda görüp uygulamada bulamaz ve bilerek vazgeçildiğini bilmeden onu yapar.
7. **Google binlerce eski notu, her birini kaldırmadan önce geçmişini inceleyerek temizledi; asıl örnek alınması gereken kısım da bu inceleme.** ([7:10](https://www.youtube.com/watch?v=JhZB3spnuIY&t=430s)) <a id="ozet-7"></a>
   1. *Arka plan: Bir not eski görünse de hâlâ gerekli olabilir; örneğin çevresindeki kod silinirse hatanın geri geleceğini söyleyen bir uyarı gibi.*
   2. Google'ın agent'ları hatanın kaydını ve yıllara yayılan kod değişikliklerini okumuş, ancak hem not hem de gerekçesi geçerliliğini yitirmişse silmeyi önermiş.
   3. Her öneriyi bir mühendis incelemiş; altı ayda önerilerin %95'inden fazlası kabul edilmiş.
   4. Google'ın aracı şirket içinde kalıyor; Claude Code'un bir işi tekrarlayan veya izleyen özellikleri de oturum kapanınca duruyor, yani kendi düzeninizi kurmanız gerekiyor.
8. **CLAUDE.md'ye eklenen birkaç kural, planlanan her işe bir durum etiketi ve her iş için yeni bir oturum, yeni dikkat dağıtıcıların birikmesini önlüyor.** ([9:17](https://www.youtube.com/watch?v=JhZB3spnuIY&t=557s)) <a id="ozet-8"></a>
   1. *Arka plan: Ekip planını ticket'lara bölüyor; her iş parçasının ayrı bir dosyası var. Her birine bir durum yazılıyor: bitti, sürüyor veya başlanmadı.*
   2. Birinci kural: notlarla kod çelişirse koda güven ve farkı bildir, süren ticket'lar hariç; böyle bir kural, çalışmadaki onda dokuzluk sonucu tersine çevirmiş.
   3. İkinci kural: sorulmayan şeye dokunma; bir testte Claude bu kuralla hiç fazladan iş yapmamış, kural yokken yaklaşık altı denemeden birinde yapmış.
   4. Üçüncü kural: her yeni isteği mevcut planlarla karşılaştır, çelişki varsa yapmadan önce sor; böylece plan hemen o anda güncellenir.
9. **Zaten eskimiş notlar için agent'a yalnızca rapor veren, kanıt arayan ve onayınızı bekleyen bir temizlik komutu yazdırın.** ([11:20](https://www.youtube.com/watch?v=JhZB3spnuIY&t=680s)) <a id="ozet-9"></a>
   1. *Arka plan: Skill, Claude Code'un komut gibi çalıştırabildiği kayıtlı talimatlardır. Onlarınkinin adı sweep; koddaki notları, planları, CLAUDE.md'yi ve Claude'un hafızasını tarıyor.*
   2. Her notu uygulamanın şu anki hali ve projenin geçmişiyle karşılaştırıyor; eskidiğini kanıtlayamadığı hiçbir şeye dokunmuyor.
   3. Siz onaylayınca artık gerekmeyen dosyalar, yalnızca kayıt olarak tutulan bir arşive taşınıyor.
   4. Agent bir şey okumadan, aramadan veya düzenlemeden önce çalışan bir script, yani hook, arşivdeki dosyaları açmasını engelliyor.
10. **Bulguları, ilk agent'ın neden şüphelendiğini bilmeyen ikinci bir agent kontrol etmeli; böylece onu onaylamaya yönlendirilemez.** ([12:22](https://www.youtube.com/watch?v=JhZB3spnuIY&t=742s)) <a id="ozet-10"></a>
    1. Kontrol eden agent'a yalnızca iddiaların kendisi veriliyor; o da her birini koda ve kodun geçmişine bakarak değerlendiriyor.
    2. Bir hafıza notu veya kural kodla çelişiyorsa hemen eskimiş sayılmıyor, çünkü yanlış olan kod olabilir; bu çelişkilerde kararı siz veriyorsunuz.
    3. Kendi uygulamalarında 62 iddiayı kontrol edip beşini eskimiş bulmuş; örneğin CLAUDE.md, adı catalog olarak değişen sayfayı hâlâ products diye gösteriyormuş.

## Summary

**In short:** The software company behind the AI LABS channel explains a Google study on why AI coding agents such as Claude Code drift into work nobody asked for, which Google calls side quests. The main cause is outdated text in the project: old plans, old bug notes and a stale CLAUDE.md, the instruction file Claude Code loads in every session. Their fix is a few rules that make the agent trust the code over the notes, a fresh session per task, and a cleanup command that removes old notes only with proof and your approval.

1. **Agents get distracted because they read everything that looks related to a task and treat old notes as things to act on.** ([0:00](https://www.youtube.com/watch?v=JhZB3spnuIY&t=0s)) <a id="summary-1"></a>
   1. *Background: Before building, Claude Code reads the project's instructions, plans and related files to work out a plan. All of it goes into its context, the text the model works from.*
   2. Projects fill up with old plans, notes on bugs fixed long ago and docs nobody updated; a person skips them, but an agent follows them.
   3. At best a side quest only wastes time and tokens (the units of text you pay for); at worst the agent builds on information that is no longer true.
   4. The risk grows as agents get more tools and skills, because they can then act on more of what they find.
2. **When Google's agents chased an old bug note in the code, more than four times out of five nobody had asked them to.** ([2:03](https://www.youtube.com/watch?v=JhZB3spnuIY&t=123s)) <a id="summary-2"></a>
   1. *Background: Developers leave TODO notes in code where a bug still needs fixing, each linked to the bug's record. So Google could check whether the bug was already fixed and whether the person had asked about it.*
   2. The check covered millions of sessions from thousands of Google engineers; about one session in seven ran into such a note.
   3. In 41% of the side quests the bug was already fixed; in one example, an agent working on another bug dug into one closed in 2023.
   4. In 57% the bug was still open, and the agent started fixing it without being asked.
3. **Even a correct fix you did not ask for is costly, and you may never notice it happened.** ([3:18](https://www.youtube.com/watch?v=JhZB3spnuIY&t=198s)) <a id="summary-3"></a>
   1. Sessions with a side quest took 70% more actions, used 77% more tokens and lasted more than twice as long as sessions that stayed on task.
   2. The agent may build something you planned to do differently or change a part you wanted left alone, so you must check or undo it.
   3. The speaker says Claude's Opus and Fable models do this a lot, because they tend to go beyond the request.
4. **An outdated, overlong or contradictory CLAUDE.md misleads the agent, because it takes everything in that file as the truth about the project.** ([4:05](https://www.youtube.com/watch?v=JhZB3spnuIY&t=245s)) <a id="summary-4"></a>
   1. In one study of Claude Code and Codex (OpenAI's coding agent), the agents followed an outdated instruction file over the actual app nine times out of ten.
   2. Files the agent writes for itself are often too long; researchers found they make each task cost about 20% more with no better results.
   3. As rules pile up, two end up contradicting each other, and Claude may simply pick one without asking you which is right.
5. **Old information also builds up in the agent's own memory, in personal note collections and inside long sessions.** ([5:04](https://www.youtube.com/watch?v=JhZB3spnuIY&t=304s)) <a id="summary-5"></a>
   1. *Background: Claude saves notes for itself when you correct it. A second brain is a personal collection of notes that an agent can read.*
   2. Claude's memory notes never expire, so they keep piling up whether or not they are still needed.
   3. A project plan can be checked against the app, but a second brain has nothing to check against, so the agent can't tell which notes to ignore.
   4. Failed attempts stay in a session's context, and the company Chroma found all 18 models it tested became less reliable as context grew.
6. **A plan goes out of date the moment you change your mind mid-build, and a later session may then build the feature you dropped.** ([6:11](https://www.youtube.com/watch?v=JhZB3spnuIY&t=371s)) <a id="summary-6"></a>
   1. *Background: The team kept a requirements document per feature. The one for login planned sign-in by email or by Google account.*
   2. During the build they told the agent to use email only; it built that but never updated the requirements document.
   3. A new session asked to add missing features would see Google sign-in in the plan but not in the app, and build it, unaware it was dropped on purpose.
7. **Google cleared out thousands of old notes by checking the history behind each one before removing it, and that check is the part worth copying.** ([7:10](https://www.youtube.com/watch?v=JhZB3spnuIY&t=430s)) <a id="summary-7"></a>
   1. *Background: A note can look old and still matter, such as a warning that a bug comes back if someone removes the code around it.*
   2. Google's agents read the bug's record and years of code changes, and proposed removal only when both the note and its reason were out of date.
   3. An engineer reviewed every suggestion; over six months they accepted more than 95% of them.
   4. Google's tool is internal, and Claude Code's built-in features for repeating or watching a task stop when you close the session, so you need your own setup.
8. **A few rules in CLAUDE.md, a status on every planned task and a fresh session per task stop new distractions from building up.** ([9:17](https://www.youtube.com/watch?v=JhZB3spnuIY&t=557s)) <a id="summary-8"></a>
   1. *Background: The team splits its plan into tickets, one file per piece of work. Each gets a status: done, in progress or not started.*
   2. Rule one: if notes and code disagree, trust the code and report the mismatch, except for tickets in progress; a rule like this reversed the nine-in-ten study result.
   3. Rule two: leave alone anything not asked about; in one test Claude then never did extra work, against about one run in six without the rule.
   4. Rule three: compare any new request with existing plans and ask before building if they clash, so the plan gets updated right then.
9. **For notes that are already out of date, have the agent build a cleanup command that only reports, needs proof and waits for your approval.** ([11:20](https://www.youtube.com/watch?v=JhZB3spnuIY&t=680s)) <a id="summary-9"></a>
   1. *Background: A skill is a saved set of instructions Claude Code can run as a command. Theirs is called sweep and covers code notes, plans, CLAUDE.md and Claude's memory.*
   2. It compares each note with the current app and the project's history; anything it can't prove outdated is left alone.
   3. After you approve, files no longer needed move to an archive kept only as a record.
   4. A hook, a script that runs before the agent reads, searches or edits, blocks it from opening anything in the archive.
10. **Findings should be checked by a second agent that isn't told what the first one suspects, so it can't be steered into agreeing.** ([12:22](https://www.youtube.com/watch?v=JhZB3spnuIY&t=742s)) <a id="summary-10"></a>
    1. The checker gets only the claims themselves and judges each against the code and its history.
    2. If a memory or rule disagrees with the code, it isn't automatically called outdated, since the code may be wrong; you decide those conflicts.
    3. On their own app it checked 62 claims and found five outdated, such as CLAUDE.md still listing a products page that had been renamed catalog.
