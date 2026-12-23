---
title: "Pocock vs Pstack vs Osmani: Which Skill Pack Wins?"
description: "Rob Shocks, who makes videos about AI coding, compares three popular skill packs, meaning sets of instruction files that tell an AI coding agent how to work: Addy Osmani's agent-skills, Matt Pocock's…"
date: "2026-10-07"
tags: ["agent-skills", "ai-coding-workflow"]
video_id: "sU9MW8Ycq2M"
aliases: ["videos/sU9MW8Ycq2M"]
publish: true
---

Rob Shocks - Switch Dimension · 2026-10-07 · 12:54 · [Watch on YouTube](https://www.youtube.com/watch?v=sU9MW8Ycq2M)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-pocock-vs-pstack-vs-osmani-which-skill-pack-wins.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-pocock-vs-pstack-vs-osmani-which-skill-pack-wins.md)

[![Pocock vs Pstack vs Osmani: Which Skill Pack Wins?](https://i.ytimg.com/vi/sU9MW8Ycq2M/hqdefault.jpg)](https://www.youtube.com/watch?v=sU9MW8Ycq2M)

## Özet

**Kısaca:** Yapay zekâ ile kodlama üzerine videolar çeken Rob Shocks, üç popüler skill paketini karşılaştırıyor; bunlar, kod yazan bir yapay zekâ agent'ına nasıl çalışacağını anlatan talimat dosyaları: Addy Osmani'nin agent-skills'i, Matt Pocock'ın skill'leri ve Cursor'dan Lauren Tan'ın pstack'i. Osmani'ninki geliştirme sürecinin tamamını kapsıyor, Pocock'ınki koddan önce ne yapılacağını netleştiriyor, pstack ise sonucun gerçekten çalıştığını kanıtlamaya odaklanıyor. Rob'a göre hiçbir projede hepsi birden gerekmiyor: Sürecin ağırlığını riske göre ayarlayın, paketleri ders kitabı gibi okuyun ve işe yarayanlardan kendi skill'lerinizi oluşturun.

1. **Osmani'nin skill'leri dikkate değer, çünkü çok deneyimli bir mühendisin çalışma alışkanlıklarını kısa metin dosyalarına döküyor.** ([0:00](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Addy Osmani 14 yıldan uzun süre Google'da çalıştı, Chrome'un geliştirici araçları ve web performansı ekiplerini yönetti; şimdi Anthropic'te Claude Code üzerinde çalışıyor.*
   2. agent-skills reposu ücretsiz ve açık kaynak; GitHub'da 100.000 yıldızı geçti.
   3. Mühendisler eskiden en iyi uygulamaları kalın teknik kitaplardan öğrenirdi; artık en iyilerin skill dosyalarını inceleyebiliyorlar.
2. **Osmani'nin paketi agent'ı altı tanıdık aşamadan geçiriyor (tanımla, planla, geliştir, doğrula, incele, yayınla); bu yüzden mevcut ekiplere ve şirketlere iyi uyuyor.** ([1:22](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=82s)) <a id="ozet-2"></a>
   1. *Arka plan: Her aşama bir slash komutuyla, yani agent'a yazılan /spec gibi kısa bir talimatla başlıyor. Diğer iki paketin öğrenilmesi gereken kendi terimleri var; bu paket standart yazılım terimlerini kullanıyor.*
   2. /spec koddan önce gereksinimleri yazıyor, /plan bunları kabul kriterleri olan küçük görevlere bölüyor, /build ise her seferinde çalışan küçük bir parçayı yazıp test ediyor ve commit'liyor.
   3. /build auto, planı bir kez onayladıktan sonra tüm görevleri kendisi yürütüyor; her görev yine ayrı ayrı test edilip commit'leniyor, hata çıkarsa duruyor.
   4. Pakette 25 skill ve 4 inceleyici rolü (kıdemli mühendis, testçi, güvenlik, web performansı) var; ayrıca kalite çıtasını belirleyen, hızı denetleyen ve kodu sadeleştiren komutlar bulunuyor.
3. **Agent'ın öne sürebileceği bahaneleri cevaplarıyla birlikte önceden yazmak, adım atlamasını önlemeye yardımcı oluyor.** ([3:30](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=210s)) <a id="ozet-3"></a>
   1. *Arka plan: Osmani'nin paketindeki her skill'de onun anti-rationalization (bahane önleme) tablosu dediği bir bölüm var: Bir sütunda bahane, diğerinde gerçek yazıyor.*
   2. "Bu test edilemeyecek kadar basit" bahanesinin cevabı: Basit kod zamanla karmaşıklaşır, test de beklenen davranışı kayda geçirir.
   3. "Elle test ettim" bahanesinin cevabı: Elle yapılan test kalıcı değildir, yarınki değişiklik kodu bozabilir.
   4. Rob aynı bahaneleri hem agent'lardan hem de deneyimsiz geliştiricilerden duyduğunu söylüyor.
4. **Önemli kararlarda, tek işi hata bulmak olan ikinci bir agent işi yalnızca sonda değil, geliştirme sırasında da denetlemeli.** ([5:09](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=309s)) <a id="ozet-4"></a>
   1. *Arka plan: Osmani'nin paketi buna doubt-driven development (şüphe odaklı geliştirme) diyor. İkinci agent temiz bir context ile başlıyor, yani önceki konuşmayı görmüyor.*
   2. Adımlar şöyle: Kararı adlandır, yalnızca işi ve gereksinimlerini ilet, kusur ara, her bulguyu sınıflandır, sonra dur.
   3. Süreç, sonuç temiz çıkınca ya da en fazla üç turdan sonra bitiyor.
5. **Skill dosyaları köklü mühendislik ilkelerini agent talimatlarına dönüştürüyor; bu yüzden hiç kurmasanız bile okumak çok şey öğretiyor.** ([5:35](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=335s)) <a id="ozet-5"></a>
   1. *Arka plan: Videodaki ekran yazısı bu fikirleri, Google'ın mühendislik uygulamalarını anlatan Software Engineering at Google kitabına bağlıyor.*
   2. API (başka programların kullandığı arayüz) tasarımı skill'indeki Hyrum yasası: Gözlemlenebilen her davranışa er ya da geç birileri bel bağlar.
   3. Test skill'indeki Beyoncé kuralı: Bir şeyi beğendiysen ona bir test yazmalıydın.
   4. Kod sadeleştirme skill'indeki Chesterton'ın çiti: Bir şeyin neden orada olduğunu bilmeden onu kaldırma.
6. **Her paket farklı bir soruya cevap veriyor: Ne yapacağımız konusunda anlaştık mı (Pocock), gerçekten çalışıyor mu (pstack), sürecin tamamını izledik mi (Osmani)?** ([6:15](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=375s)) <a id="ozet-6"></a>
   1. Pocock'ın en popüler skill'i /grill-me, agent'ın hiçbir şey yazmadan önce sizi sorgulamasını sağlıyor; büyük framework'lerin kontrolü elinizden aldığını düşündüğü için skill'lerini küçük tutuyor.
   2. pstack'te bilerek planlama skill'i yok, çünkü Tan'a göre en iyi spec kodun kendisi; build'in geçmesi de çalıştığının kanıtı sayılmıyor.
   3. Yalnızca Osmani'nin paketi yayına alma, izleme ve eski kodu emekliye ayırma aşamalarına kadar uzanıyor; üstelik yaklaşık 70 farklı agent'a kurulabiliyor.
7. **Belirsiz problemler için Pocock'ın, canlıya ürün çıkaran ekipler için Osmani'nin skill'lerini, en zor hatalar ve uzun gözetimsiz çalışmalar için pstack'i kullanın.** ([7:42](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=462s)) <a id="ozet-7"></a>
   1. Pocock'ınkiler yıllarca birlikte yaşayacağınız kod tabanlarına da uygun; Rob her şeyden önce /grill-me'yi kurardı.
   2. pstack, tekrar üretilemeyen hatalar, migration'lar ve sabah sonucuna güvenmeniz gereken gece çalışmaları için uygun; özellikle de birkaç modelle Cursor editöründe.
   3. Rob üçünü hafif, orta ve ağır sürümler hâlinde karıştırıyor; mühendisler benzer yöntemlere vardığı için paketler büyük ölçüde örtüşüyor.
8. **Agent talimatlarınızı budayın; çünkü bugünün modelleri bunların çoğunu zaten biliyor, fazla metin yalnızca kafalarını karıştırıyor.** ([9:08](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=548s)) <a id="ozet-8"></a>
   1. *Arka plan: AGENTS.md, kod yazan agent'ın projede okuduğu kalıcı talimat dosyası. Okuduğu her şey context window'u, yani aynı anda dikkate alabildiği sınırlı metin alanını dolduruyor.*
   2. Skill'ler artık agent'a yeni bir şey öğretmekten çok, sizin nasıl çalışmayı sevdiğinizi anlatmaya yarıyor.
   3. Çok uzun ya da çok sayıda skill dosyası context window'u şişiriyor.
   4. Bir düğmenin rengini değiştirmek için gereksinim belgesi, görev dökümü ya da güvenlik denetimi gerekmiyor: Değiştirin ve bakın.
9. **Sürecin ağırlığı riske göre olmalı: Küçük bir düzeltmede neredeyse hiç, riskli ya da geri alınamaz işlerde ise tam inceleme.** ([9:56](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=596s)) <a id="ozet-9"></a>
   1. Küçük bir özellik için kısa bir /grill-me oturumu ve önce yazılan testler yetiyor; büyük ya da belirsiz olan için spec ve her aşaması doğrulanan bir plan gerekiyor.
   2. Canlı ortam, güvenlik ya da geri alınamaz işler tam inceleme, şüpheci ikinci agent ve güvenlik sıkılaştırması istiyor.
   3. Osmani'nin kendi rehberi, mevcut kod tabanına skill'leri doğrulamadan başlayarak kademeli eklemeyi öneriyor; fazla skill kurulursa bazıları yanlışlıkla tetiklenebiliyor.
10. **Bu paketlere ders kitabı gibi yaklaşın: İşe yarayanı alın, üzerine kendi skill'lerinizi kurun ve agent her hata yaptığında onları güncelleyin.** ([11:05](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=665s)) <a id="ozet-10"></a>
    1. Fikirlerin hiçbiri yeni değil: Küçük adımlar, önce test, üzerinde anlaşılmış gereksinimler ve kayda geçen kararlar eski kitaplardan ve büyük şirketlerdeki yılların deneyiminden geliyor.
    2. Testlerin geçmesi uygulamanın çalıştığı anlamına gelmiyor; gerçek ürünü ayrıca denemeniz gerekiyor.
    3. Kendi skill'leriniz çalışma biçiminizi ve kalite çıtanızı kayda geçiriyor; ekip de bunları paylaşıp birlikte geliştirebiliyor.

## Summary

**In short:** Rob Shocks, who makes videos about AI coding, compares three popular skill packs, meaning sets of instruction files that tell an AI coding agent how to work: Addy Osmani's agent-skills, Matt Pocock's skills, and pstack by Lauren Tan of Cursor. Osmani's covers the whole development process, Pocock's settles what to build before coding, and pstack focuses on proving the result works. Rob's conclusion is that no project needs all of them: match the amount of process to the risk, read the packs like textbooks, and build your own skills from what works.

1. **Osmani's skills deserve attention because they put a very experienced engineer's working habits into short text files.** ([0:00](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=0s)) <a id="summary-1"></a>
   1. *Background: Addy Osmani spent over 14 years at Google, leading work on Chrome's developer tools and web performance, and now works on Claude Code at Anthropic.*
   2. The agent-skills repo is free and open source, and has passed 100,000 stars on GitHub.
   3. Engineers used to learn best practice from thick technical books; now they can study the skill files of top performers instead.
2. **Osmani's pack walks the agent through six familiar stages (define, plan, build, verify, review, ship), so it suits existing teams and companies.** ([1:22](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=82s)) <a id="summary-2"></a>
   1. *Background: Each stage is started by a slash command, a short instruction such as /spec typed to the agent. The other two packs have their own vocabulary to learn; this one uses standard software terms.*
   2. /spec writes the requirements before any code, /plan splits them into small tasks with acceptance criteria, and /build makes, tests and commits one small working piece at a time.
   3. /build auto runs every task after you approve the plan once; each task is still tested and committed separately, and it stops if something fails.
   4. There are 25 skills and 4 reviewer roles (staff engineer, tester, security, web performance), plus commands that set a quality bar, check speed and simplify code.
3. **Writing down an agent's likely excuses in advance, each with a rebuttal, helps stop it from skipping steps.** ([3:30](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=210s)) <a id="summary-3"></a>
   1. *Background: Every skill in Osmani's pack has what he calls an anti-rationalization table: the excuse in one column, the reality in the other.*
   2. "This is too simple to test" is answered with: simple code gets complicated, and the test records how it should behave.
   3. "I tested it manually" is answered with: manual testing doesn't last, so tomorrow's change might break it.
   4. Rob has heard the same excuses from both agents and junior developers.
4. **For important decisions, a second agent whose only job is to find what is wrong should check the work during the build, not just at the end.** ([5:09](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=309s)) <a id="summary-4"></a>
   1. *Background: Osmani's pack calls this doubt-driven development. The second agent starts with a fresh context, meaning it has not seen the earlier conversation.*
   2. The steps are: name the decision, hand over only the work and its requirements, look for faults, sort every finding, then stop.
   3. It ends when the result is clean or after three rounds at most.
5. **The skill files turn long-standing engineering principles into agent instructions, so reading them teaches a lot even if you never install them.** ([5:35](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=335s)) <a id="summary-5"></a>
   1. *Background: The video's on-screen text links these ideas to Software Engineering at Google, a book on Google's engineering practices.*
   2. Hyrum's law, in the skill for designing APIs (the interfaces other programs use): somebody will eventually depend on every behaviour they can observe.
   3. The Beyoncé rule, in the testing skill: if you liked it, you should have put a test on it.
   4. Chesterton's fence, in the skill for simplifying code: don't remove something until you know why it is there.
6. **Each pack answers a different question: do we agree on what to build (Pocock), does it really work (pstack), and did we follow the whole process (Osmani)?** ([6:15](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=375s)) <a id="summary-6"></a>
   1. Pocock's most popular skill, /grill-me, has the agent question you before it writes anything; his skills stay small because he thinks big frameworks take away your control.
   2. pstack deliberately has no planning skills, because Tan holds that the best spec is the code; a passing build doesn't count as proof that it works.
   3. Only Osmani's pack runs through to deployment, monitoring and retiring old code, and it installs into around 70 different agents.
7. **Use Pocock's skills for unclear problems, Osmani's for teams shipping to production, and pstack for the hardest bugs and long unattended runs.** ([7:42](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=462s)) <a id="summary-7"></a>
   1. Pocock's also fit a codebase you will live with for years; Rob would install /grill-me before any other skill.
   2. pstack suits bugs you can't reproduce, migrations and overnight runs you must trust in the morning, especially in the Cursor editor with several AI models.
   3. Rob mixes all three in light, medium and heavy versions; the packs overlap a lot because engineers tend to arrive at the same methods.
8. **Cut back your agent instructions, because today's models already know most of it and extra text only confuses them.** ([9:08](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=548s)) <a id="summary-8"></a>
   1. *Background: AGENTS.md is a file of standing instructions that a coding agent reads in a project. Everything it reads fills its context window, the limited amount of text it can consider at once.*
   2. Skills are now more about telling the agent how you like to work than about teaching it something new.
   3. Very long skill files, or too many of them, bloat the context window.
   4. Changing a button's colour needs no requirements document, task breakdown or security audit: just change it and look at it.
9. **The amount of process should match what is at stake: almost none for a small tweak, full review for anything risky or irreversible.** ([9:56](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=596s)) <a id="summary-9"></a>
   1. A small feature gets a quick /grill-me session and tests written first; a big or unclear one gets a spec and a plan in phases, each verified.
   2. Production, security or irreversible work gets the full review, the doubting second agent and security hardening.
   3. Osmani's own guide advises adding skills gradually to an existing codebase, verification first; with too many installed, some may trigger by accident.
10. **Treat these packs as textbooks: take what works, build your own skills on top, and update them whenever the agent makes a mistake.** ([11:05](https://www.youtube.com/watch?v=sU9MW8Ycq2M&t=665s)) <a id="summary-10"></a>
    1. None of the ideas are new: small steps, tests first, agreed requirements and recorded decisions come from older books and from years of work at big companies.
    2. Passing tests don't mean the app works; you still have to check the real thing.
    3. Your own skills record how you work and your quality bar, and a team can share and improve them together.
