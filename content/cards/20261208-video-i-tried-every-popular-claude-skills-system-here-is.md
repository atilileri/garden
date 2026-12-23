---
title: "I Tried Every Popular Claude Skills System, Here is the Best"
description: "Rob Shocks, who teaches building software with AI, compares the popular libraries of skills: reusable written instructions that a coding agent (an AI that writes and runs code) loads when it needs th…"
date: "2026-05-18"
tags: ["agent-skills"]
video_id: "VoxL_YmHR-I"
aliases: ["videos/VoxL_YmHR-I"]
publish: true
---

Rob Shocks - Switch Dimension · 2026-05-18 · 15:32 · [Watch on YouTube](https://www.youtube.com/watch?v=VoxL_YmHR-I)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-i-tried-every-popular-claude-skills-system-here-is.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-i-tried-every-popular-claude-skills-system-here-is.md)

[![I Tried Every Popular Claude Skills System, Here is the Best](https://i.ytimg.com/vi/VoxL_YmHR-I/hqdefault.jpg)](https://www.youtube.com/watch?v=VoxL_YmHR-I)

## Özet

**Kısaca:** Yapay zekâ ile yazılım geliştirme dersleri veren Rob Shocks, popüler skill kütüphanelerini karşılaştırıyor. Skill, kod yazan bir yapay zekâ ajanının gerektiğinde yüklediği, tekrar kullanılabilen yazılı talimat demek. Kütüphanelerin çoğu bilinen geliştirme adımlarını tekrarlıyor; bugünün ajanları da bunların çoğunu zaten kendiliğinden yapıyor. Bu yüzden önerisi hazır bir kütüphaneye bağlanmak yerine araştırma, prototip, plan, geliştirme ve testten oluşan basit bir döngü izlemek ve zamanla kendi kısa skill'lerini yazmak.

1. **Skill, özel bir dosyaya kaydedilmiş düz yazı bir prompt'tan ibarettir ve yapay zekâ modelini çevreleyen sistemin yalnızca bir parçasıdır.** ([0:00](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Bu sisteme agent harness deniyor: bir dil modelini iş yapan bir kodlama ajanına dönüştüren planlama, hafıza, araçlar ve kontrollerin tümü.*
   2. Dosyanın adı SKILL.md; başında modelin her zaman gördüğü bir ad ve açıklama bulunur, model elinde hangi skill'ler olduğunu böyle bilir.
   3. Talimatların tamamı ancak skill tetiklenince yüklenir; ekrandaki rehber bunları 500 satırın altında tutmayı öneriyor.
   4. Skill klasöründe script'ler, başvuru belgeleri ve şablon gibi dosyalar da durabilir; bunlar yalnızca gerektiğinde kullanılır.
2. **Tanınmış geliştiriciler artık skill'lerini kütüphane olarak paylaşıyor ve bunların ortak yanı çok: ajana sıradan bir geliştirme turunu adım adım yaptırıyorlar.** ([1:02](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=62s)) <a id="ozet-2"></a>
   1. *Arka plan: En net örnek, Google'dan Addy Osmani'nin agent-skills kütüphanesi. Spec, neyin yapılacağını tam olarak anlatan yazılı tarif demek.*
   2. Osmani'nin kütüphanesinde yedi komut var: spec yaz, planla, geliştir, test et, incele, kodu sadeleştir ve yayına al.
   3. Ajan her seferinde küçük bir parça geliştiriyor, sonra sonucun plana ve spec'e uyup uymadığını test ediyor.
   4. İlgi çok büyük: Everything Claude Code kütüphanesinin GitHub'da yaklaşık 183.000 yıldızı var; 20 yıllık bazı büyük açık kaynak projelerinde bile bu kadar yok.
3. **Örnek alınacak alışkanlıklar: önce projenin ortak dilinde anlaşmak, küçük ve kontrol edilen parçalarla ilerlemek, arka plandaki işleyişten önce ekranları tasarlamak.** ([2:35](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=155s)) <a id="ozet-3"></a>
   1. *Arka plan: Bunlar, TypeScript geliştiricisi ve yapay zekâ mühendisi Matt Pocock'un küçük, kolay uyarlanan skill'lerinden geliyor. Bir ajan aynı anda ancak sınırlı miktarda metni aklında tutabilir; buna context window deniyor.*
   2. grill-with-docs skill'i ajanın planını sorgulamasını ve projenin terimlerini bir dosyaya yazmasını sağlıyor; böylece her seferinde baştan anlatmıyorsun.
   3. Kütüphanelerin hepsi kodla birlikte test yazmayı savunuyor, çünkü testler yeni kodun eskisini bozduğunu gösteriyor; yine de bazı modeller testi hileyle geçiyor.
   4. Front end prototipi (yalnızca kullanıcının gördüğü kısım) hızlı hazırlanıyor ve ajana back end'in, yani arkadaki mantık ve verinin, neyi karşılaması gerektiğini gösteriyor.
4. **En büyük kütüphaneler, olduğu gibi benimsenecek sistemler olmaktan çok fikir alınacak kaynaklar olarak işe yarıyor.** ([4:28](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=268s)) <a id="ozet-4"></a>
   1. *Arka plan: İkisi öne çıkıyor: girişim yatırımcısı Y Combinator'ın başındaki Garry Tan'in gstack'i ve Affaan Mustafa'nın başka kodlama ajanlarıyla da çalışan Everything Claude Code'u.*
   2. gstack; CEO, tasarımcı, testçi gibi rollerle koca bir şirketi taklit ediyor. Shocks bunu gereğinden karmaşık ama incelemeye değer buluyor.
   3. office-hours skill'i girişim fikrin hakkında altı zorlayıcı soru soruyor; herkes hızla ürün çıkarabildiğinde farkı neyi yapacağını bilmek yaratıyor.
   4. Everything Claude Code çok kapsamlı bir harness'ın neye benzediğini gösteriyor: hafıza, sürekli öğrenme, doğrulama döngüleri, yardımcı ajanlar ve güçlü bir güvenlik odağı.
5. **Ayrıntılı bir yazılı plan üzerine kurulu kütüphaneler skill kütüphaneleriyle büyük ölçüde örtüşüyor; ağır olanları daha çok büyük şirketlere uygun.** ([5:37](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=337s)) <a id="ozet-5"></a>
   1. *Arka plan: Spec odaklı kütüphaneler, ajana kod yazmadan önce ürünün tam bir tarifini yazdırıyor.*
   2. BMAD bir şirket sürecini canlandırıyor: iş analisti, ürün yöneticisi ve kıdemli mimar rolleri neyin yapılacağını birlikte belirliyor.
   3. Superpowers daha hafif; Shocks bu gruptan en çok onu beğeniyor ve iyi sonuçlar aldığını söylüyor.
   4. Yine de Shocks bunların hiçbirine fazla bel bağlamıyor, hafif ve kendine özel bir süreci tercih ediyor.
6. **Yapay zekânın ürettiği kodu incelemek ekiplerde darboğaza dönüştü; bu yüzden işi çok daha küçük parçalar hâlinde kaydedip göndermek gerekiyor.** ([6:20](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=380s)) <a id="ozet-6"></a>
   1. Son bir yılda kurumsal geliştirme ekiplerinden gelen en büyük şikâyetlerden biri, incelenmesi gereken binlerce satır kod.
   2. Daha küçük ve sık commit'ler (kaydedilen değişiklik grupları) ekip arkadaşlarının işini kolaylaştırıyor, ama inceleme yine de yapılmak zorunda.
7. **Araştırma, prototip, plan, geliştirme ve testten oluşan basit bir döngü, Shocks'un tahminine göre bu kütüphanelerin sunduğunun %90'ını sağlıyor.** ([8:48](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=528s)) <a id="ozet-7"></a>
   1. *Arka plan: İlk iki adım için kütüphane gerekmiyor. Bunlar ajana yazılan sıradan istekler ya da kendi yazacağın kısa bir skill.*
   2. Araştırma: ajan seninle neyi, neden ve kimin için yaptığın üzerine röportaj yapsın, cevaplarını da sorgulasın; Cursor ve Claude Code'da ask mode var.
   3. Prototip: metin karakterleriyle çizilmiş hızlı bir taslak ya da uydurma veriyle çalışan, bağlantıları işleyen, back end'i olmayan bir front end iste.
   4. Basit bir özellikte, yalnızca back end işinde ya da ne istediğini zaten iyi biliyorsan prototipi atla.
8. **Planlama ve temel testler artık kodlama ajanlarının içinde geliyor; bunlar için ek skill gerekmiyor, ama sonucu yine de bir insanın denemesi şart.** ([10:24](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=624s)) <a id="ozet-8"></a>
   1. *Arka plan: Claude Code, Codex ve Cursor'ın her birinde plan mode var: ajan koda dokunmadan önce bir plan yazıyor.*
   2. Plan mode; aşamalara bölünmüş, görev listesi ve kontrolleri olan bir belge çıkarıyor; spec kütüphanelerinin yaptığına çok benziyor.
   3. Ajan kodun derlendiğini kontrol edip uygulamayı tarayıcıda deneyebiliyor, ama sorunları sık sık kaçırıyor; bu yüzden uygulamayı kendin de tıklayarak dene.
   4. Gerekirse ekleme yap: planda kodla birlikte test yazılmasını iste, biten kodu da başka bir şirketin modeline inceletip sadeleştirt.
9. **En iyi skill sistemi kendi kurduğun sistemdir; yeni bir skill'i ancak ajanın buna ihtiyacı olduğu ortaya çıkınca ekle.** ([12:32](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=752s)) <a id="ozet-9"></a>
   1. Düz prompt'larla ve ajanın kendi ask, plan ve build modlarıyla başla.
   2. Ajan bir şeyi yanlış yaptığında ya da koduna özel bilgi veya sık tekrarladığın bir süreç gerektiğinde skill yaz.
   3. Birkaç kısa paragrafı geçmesin, çünkü fazla metin context window'u dolduruyor ve modelin kafasını karıştırıyor; sonra eksik kaldığı yerleri düzelt.
10. **Skill'ler de her belge gibi eskir, o yüzden sayısını az tut; ama kendi kodun üzerinde zamanla olgunlaşan bir set seni diğerlerinden ayıracak şeydir.** ([13:37](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=817s)) <a id="ozet-10"></a>
    1. Güncelliğini yitirmiş bir skill ileride modeli yanıltabilir; bu yüzden eklemeden önce gerçekten gerekli mi diye sor.
    2. Ekiplerin skill'leri paylaşıp güncelleyecek bir yola da ihtiyacı var; barındırma şirketi Vercel'in skills.sh hizmeti bunları özel depolarda tutabiliyor.
    3. Her yeni kütüphanenin peşinden koşmana gerek yok, çünkü çoğu yazılımcıların 30-40 yıldır kullandığı geliştirme döngülerini tekrarlıyor.

## Summary

**In short:** Rob Shocks, who teaches building software with AI, compares the popular libraries of skills: reusable written instructions that a coding agent (an AI that writes and runs code) loads when it needs them. The libraries mostly repeat the same old development steps, and today's coding agents already do much of that themselves. So the advice is to install none of them by default: follow a simple loop of research, prototype, plan, build and test, and slowly write a few short skills of your own.

1. **A skill is just a plain-language prompt saved in a special file, and it is only one part of the system around an AI model.** ([0:00](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=0s)) <a id="summary-1"></a>
   1. *Background: That surrounding system is called the agent harness: the planning, memory, tools and checks that turn a language model into a working coding agent.*
   2. The file is called SKILL.md and starts with a name and a description, which the model always sees, so it knows which skills it has.
   3. The full instructions load only when the skill is triggered, and the on-screen guide advises keeping them under 500 lines.
   4. The skill's folder can also hold scripts, reference documents and assets such as templates, which are used only when needed.
2. **Well-known developers now share their skills as libraries, and these libraries have a lot in common: they walk an agent through one normal round of development.** ([1:02](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=62s)) <a id="summary-2"></a>
   1. *Background: The clearest example is agent-skills by Addy Osmani of Google. A spec, short for specification, is a written description of exactly what will be built.*
   2. Osmani's library has seven commands: write the spec, plan, build, test, review, simplify the code and ship it.
   3. The agent builds one small slice at a time, then tests that the result matches the plan and the spec.
   4. Interest is huge: the Everything Claude Code library has about 183,000 stars (bookmarks) on GitHub, more than some big 20-year-old open source projects.
3. **The habits worth copying are agreeing on the project's vocabulary first, working in small checked pieces, and designing the screens before the machinery behind them.** ([2:35](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=155s)) <a id="summary-3"></a>
   1. *Background: These come from the small, adaptable skills of Matt Pocock, a TypeScript developer and AI engineer. An agent can hold only a limited amount of text at once, called its context window.*
   2. The grill-with-docs skill makes the agent question your plan and record the project's terms in a file, so you don't explain them again every time.
   3. All the libraries favour tests written alongside the code, because they show when new code breaks old code, though some AI models cheat to pass them.
   4. A front-end prototype (only the part users see) is quick to make and shows the agent what the back end, the hidden logic and data, must support.
4. **The biggest libraries are better as places to learn ideas from than as something to adopt whole.** ([4:28](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=268s)) <a id="summary-4"></a>
   1. *Background: Two stand out: gstack by Garry Tan, head of the startup investor Y Combinator, and Everything Claude Code by Affaan Mustafa, which also works with other coding agents.*
   2. gstack imitates a whole company with roles such as CEO, designer and tester; Shocks finds it over-engineered but worth studying.
   3. Its office-hours skill asks six tough questions about your startup idea, which matters because when anyone can build fast, choosing what to build sets you apart.
   4. Everything Claude Code shows what a very full harness looks like: memory, continuous learning, checking loops, helper agents and a strong focus on security.
5. **Libraries built around a detailed written plan overlap heavily with the skill libraries, and the heavy ones mainly suit large companies.** ([5:37](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=337s)) <a id="summary-5"></a>
   1. *Background: Spec-driven libraries make the agent write a full description of the product before any code.*
   2. BMAD plays out a company process, with a business analyst, a product manager and a senior architect working out together what to build.
   3. Superpowers is lighter and is Shocks's favourite of this group, with some good results.
   4. Even so, Shocks doesn't rely heavily on any of them and prefers a light, custom process.
6. **Checking the code that AI produces has become the bottleneck for teams, so save and submit work in much smaller pieces.** ([6:20](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=380s)) <a id="summary-6"></a>
   1. Over the last year, one of the biggest complaints from company development teams has been having thousands of lines to review.
   2. Smaller, more frequent commits (saved sets of changes) make that work easier for teammates, though the review still has to be done.
7. **A simple loop of research, prototype, plan, build and test gives you, by Shocks's estimate, 90% of what all these libraries offer.** ([8:48](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=528s)) <a id="summary-7"></a>
   1. *Background: The first two steps need no library. They are ordinary requests to the agent, or a short skill you write yourself.*
   2. Research: have the agent interview you about what you are building, why and for whom, and challenge your answers; Cursor and Claude Code have an ask mode.
   3. Prototype: ask for a quick sketch drawn in text characters, or for the front end only, with made-up data, working links and no back-end logic.
   4. Skip the prototype for a basic feature, for pure back-end work, or when you already know well what you need.
8. **Planning and basic testing are now built into the coding agents, so you need no extra skills for them, but a person must still try the result.** ([10:24](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=624s)) <a id="summary-8"></a>
   1. *Background: Claude Code, Codex and Cursor each have a plan mode, in which the agent writes a plan before it touches the code.*
   2. Plan mode produces a document split into phases, with a task list and checks, much like what the spec libraries do.
   3. Agents can check that the code compiles and click through the app in a browser, but this often misses problems, so click through it yourself.
   4. Add extras when needed: ask for tests written alongside the code in the plan, and have a different company's model review and simplify the finished code.
9. **The best skill system is the one you build yourself, adding a skill only when the agent has shown it needs one.** ([12:32](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=752s)) <a id="summary-9"></a>
   1. Start with plain prompts and the agent's own ask, plan and build modes.
   2. Write a skill when the agent got something wrong, or when it needs special knowledge of your code or a process you repeat often.
   3. Keep it to a few short paragraphs, because extra text fills the context window and confuses the model; then adjust it where it falls short.
10. **Skills go out of date like any documentation, so keep few of them, but a set refined over time on your own code is what will set you apart.** ([13:37](https://www.youtube.com/watch?v=VoxL_YmHR-I&t=817s)) <a id="summary-10"></a>
    1. An outdated skill can mislead the model later, so ask whether each one is really necessary before adding it.
    2. Teams also need a way to share and update skills; skills.sh, a service from the hosting company Vercel, can keep them in private repositories.
    3. You need not chase every new library, because most repeat development loops that programmers have used for 30 to 40 years.
