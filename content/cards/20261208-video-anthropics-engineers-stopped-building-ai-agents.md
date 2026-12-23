---
title: "Anthropic's Engineers Stopped Building AI Agents (Here's What They Build Instead)"
description: "Jay E, who runs the AI business community RoboNuggets, explains why engineers at Anthropic, the company behind the AI model Claude, now advise building skills instead of more agents."
date: "2026-11-23"
tags: ["agent-skills", "model-and-harness-choice", "claude-code", "hobbling", "skill-creator"]
video_id: "IMSYKloMFrE"
aliases: ["videos/IMSYKloMFrE"]
publish: true
---

Jay E | RoboNuggets · 2026-11-23 · 16:34 · [Watch on YouTube](https://www.youtube.com/watch?v=IMSYKloMFrE)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-anthropics-engineers-stopped-building-ai-agents.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-anthropics-engineers-stopped-building-ai-agents.md)

[![Anthropic's Engineers Stopped Building AI Agents (Here's What They Build Instead)](https://i.ytimg.com/vi/IMSYKloMFrE/hqdefault.jpg)](https://www.youtube.com/watch?v=IMSYKloMFrE)

## Özet

**Kısaca:** RoboNuggets adlı yapay zeka ve iş topluluğunu yöneten Jay E, Claude modelini geliştiren Anthropic'in mühendislerinin neden artık yeni agent'lar yerine skill yapmayı önerdiğini anlatıyor. Agent, işleri kendi başına yürüten yapay zeka; skill ise agent'ın gerektiğinde açtığı, içinde talimatlar ve dosyalar bulunan bir klasör. Vardığı sonuç: Tek bir genel agent kullanın, ona işi iyi skill'lerle öğretin ve yeni modellerin skill'siz daha iyi iş çıkarıp çıkarmadığını ara sıra deneyin.

1. **Tek bir genel agent zaten pek çok alanda çalışabiliyor; eksik olan sizin uzmanlığınız, onu da skill'ler sağlıyor.** ([0:00](https://www.youtube.com/watch?v=IMSYKloMFrE&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Anthropic mühendisleri yapay zeka modelini bilgisayarın çipine, agent'ı işletim sistemine, skill'leri de yüklenen uygulamalara benzetiyor.*
   2. Bilgisayara yeni bir iş yaptırmak için yenisini almaz, uygulama yüklersiniz; agent'a skill eklemek de aynı mantıkla işliyor.
   3. Anthropic'ten Barry Zhang, önceleri kodlama, araştırma, finans ve pazarlama için ayrı agent'lar gerekeceğini düşündüklerini, sonra alttaki agent'ın sandıklarından daha evrensel olduğunu gördüklerini söylüyor.
   4. Jay bunu yöneticiliğe benzetiyor: Çok iyi kişilerden oluşan küçük bir ekibi yönetmek, doğru becerileri olmayan 100 dijital çalışanı yönetmekten kolay.
2. **Skill aslında sıradan bir klasör; en önemli kısmı da kısa açıklaması, çünkü Claude skill'i açıp açmayacağına ona bakarak karar veriyor.** ([2:09](https://www.youtube.com/watch?v=IMSYKloMFrE&t=129s)) <a id="ozet-2"></a>
   1. *Arka plan: Klasörün ana dosyası SKILL.md adlı düz metin dosyası: En üstte skill'in adı ve açıklaması, altında adımlar yer alıyor.*
   2. Ad ve açıklama, alet çantasının üstündeki etiket gibi: Claude içini okumadan önce isteğinizi bunlarla karşılaştırıyor.
   3. Örnekteki açıklama hem skill'in ne yaptığını (görüşme notlarından tek sayfalık teklif) hem de ne zaman kullanılacağını (satış görüşmesi notları paylaşıldığında) söylüyor.
   4. Adımlar genellikle gündelik dille yazılıyor; klasöre o işe özel örnekler, şablonlar, hatta yazılımlar da konabiliyor.
3. **Her iş için yeni bir agent kurup eğitmek yerine tek bir çalışma alanı kullanın ve en çok işinize yarayan skill'leri geliştirin.** ([2:59](https://www.youtube.com/watch?v=IMSYKloMFrE&t=179s)) <a id="ozet-3"></a>
   1. *Arka plan: Anthropic üç katman çiziyor: merkezde model, çevresinde agent harness (modeli saran kalıcı talimatlar ve bağlam), en dışta skill'ler. Anthropic'in agent uygulaması Claude Code'da her ayrı agent, genellikle kendi talimat dosyası (CLAUDE.md) ve hafızası olan bir çalışma klasörü demek.*
   2. Herkes aynı modeller arasından seçim yapıyor; farkı dış katmanlar, yani kendi bağlamınız ve skill'leriniz yaratıyor.
   3. Harness büyük ölçüde düz İngilizce metin: Anthropic'in talimatları, CLAUDE.md dosyanız ve agent'ın hafızası ilk mesajınızla birlikte sohbete ekleniyor.
   4. Jay, bugün yaklaşık 600.000 dosya barındıran tek bir çalışma klasörü kullanıyor ve skill'leri bu tek agent'a yüklüyor.
4. **Skill yapmayı öğrenmek, yapay zeka sağlayıcınızı değiştirseniz bile işe yarıyor; çünkü aynı format artık pek çok araçta çalışıyor.** ([4:34](https://www.youtube.com/watch?v=IMSYKloMFrE&t=274s)) <a id="ozet-4"></a>
   1. *Arka plan: Anthropic skill'leri Ekim 2025'te duyurdu, sonra da formatı her şirketin kullanabileceği açık bir standarda dönüştürdü.*
   2. ChatGPT, Cursor ve GitHub Copilot dahil 70'ten fazla platform formatı benimsedi; yani Claude için yapılan bir skill oralarda da çalışabiliyor.
   3. Kullanım alanı da genişledi: İlk skill'ler çoğunlukla rutin işlerin yazılı adımlarıydı, bugün çok daha fazlasını içerebiliyor.
5. **Skill'leri elle yazmayın; Anthropic'in skill üretmek için hazırladığı ücretsiz skill'le Claude'a yazdırın.** ([5:33](https://www.youtube.com/watch?v=IMSYKloMFrE&t=333s)) <a id="ozet-5"></a>
   1. *Arka plan: Jay skill kullanımını 0'dan 6'ya seviyelere ayırıyor. Seviye 0, skill'i kendiniz yazmak; bunu kimseye önermiyor. Seviye 1 ise Anthropic'in başka skill'ler üreten skill'i Skill Creator'dan istemek.*
   2. Claude'a her yeni skill'de Skill Creator'ı kullanmasını bir kez söyleyin; böylece hepsi baştan Anthropic'in önerdiği yöntemlere uygun olur.
   3. En iyi işlerinizi ekleyin: Görüşme notlarını tek sayfalık teklife çeviren bir skill için en iyi tekliflerinizi verin ki düzenini ve üslubunu örnek alsın.
6. **Çoğu kişi için en iyi yol, işi Claude'la bir kez birlikte yapıp o oturumu skill'e dönüştürmesini istemek.** ([6:51](https://www.youtube.com/watch?v=IMSYKloMFrE&t=411s)) <a id="ozet-6"></a>
   1. *Arka plan: Bu, seviye 2. Çoğu kişiye uyuyor, çünkü otomasyon ihtiyacı genellikle önceden değil, iş yapılırken ortaya çıkıyor.*
   2. Oturumun sonunda skill'e dönüşeceğini baştan söyleyin ve Claude'u bir stajyer gibi düzeltin; örneğin "Hep en çok satan ürünle başla" deyin.
   3. Sonunda yaptıklarınızı skill'e çevirmesini isteyin; adımları ve düzeltmelerinizi doğrudan sohbetten alıyor.
   4. Her tekrar yeni durumlar ve geri bildirim ekliyor: Jay animasyon skill'ini böyle geliştiriyor, videolarının tarzı da tutarlı kalıyor.
7. **Göstermesi anlatmasından kolay işlerde ekranınızı kaydedin; Claude kayda bakıp bir skill öneriyor.** ([9:10](https://www.youtube.com/watch?v=IMSYKloMFrE&t=550s)) <a id="ozet-7"></a>
   1. *Arka plan: Bu, seviye 3 ve Claude masaüstü uygulamasındaki "Record a skill" seçeneğiyle yapılıyor. Ekrandaki nota göre yalnızca Mac'te, Pro, Max, Ultra ve Team planlarında var.*
   2. Yeni bir çalışanı eğitir gibi neye neden tıkladığınızı anlatın; Claude tıklamalar ve yazdıklarınız kadar sesinizden de öğreniyor.
   3. Claude'un hazır bağlantısı olmayan sitelere uygun: Örneğin bir tedarikçinin haftalık sipariş sayfasında tarayıcıyı sonradan kendisi kullanabiliyor.
   4. Uygulama, kayıt Claude'a gönderildiği için kayıt sırasında şifre yazmamanız ve hassas bilgi göstermemeniz konusunda uyarıyor.
8. **Skill bir adım listesi olmak zorunda değil: Verilerinize yönlendirebilir, tasarım tarzınızı taşıyabilir ya da bir kelimeyle ne kastettiğinizi tanımlayabilir.** ([10:17](https://www.youtube.com/watch?v=IMSYKloMFrE&t=617s)) <a id="ozet-8"></a>
   1. *Arka plan: Bu, seviye 4; Jay'in sürekli kullandığı üç tür var.*
   2. Database skill kayıtlarınıza bağlantı veriyor: Her müşterinin alışverişleri, mesajları ve yaşam boyu değeri elinin altında olunca Claude kişiye özel yazabiliyor.
   3. Artifact skill marka renklerini, yazı tiplerini ve sayfa düzenlerini bir arada tutuyor; Jay'in bütün PDF rehberleri bununla otomatik olarak aynı tarzda çıkıyor.
   4. Definition skill birkaç satır olabiliyor: Jay'in "wildcard"ı sürpriz bir versiyon istiyor, Matt Pocock'un popüler "Grill Me"si ise planınızı tek tek sorularla sorgulatıyor.
9. **İhtiyacınız olan skill'lerin çoğu zaten ücretsiz olarak var; ama seçmeyi, güvenlik kontrolünü ve size uyarlamayı Claude'a yaptırın.** ([12:27](https://www.youtube.com/watch?v=IMSYKloMFrE&t=747s)) <a id="ozet-9"></a>
   1. *Arka plan: Bu, seviye 5. Bakılacak iki yer var: Claude uygulamasındaki, Notion ve Figma gibi ortakların skill'lerini de içeren Anthropic pazarı ve yazılım şirketi Vercel'in skill'leri yüklenme sayısına göre sıralayan dizini skills.sh.*
   2. Kendiniz gezinmek yerine dizini Claude'a verip size hangilerinin uyduğunu sorun; Codex veya Cursor için yapılanlar da genellikle çalışıyor.
   3. Yalnızca güvendiğiniz kaynakları kullanın; yüklemeden önce Claude her dosyayı okuyup sade dille açıklasın, verilerinizi dışarı gönderen bir şey varsa belirtsin.
   4. Ardından skill'i kendi araçlarınıza, dosyalarınıza ve çalışma biçiminize uyarlatın; bu genellikle olduğu gibi kullanmaktan iyi sonuç veriyor.
10. **Bazen bir işi hiç skill kullanmadan yaptırın; çünkü eski modeller için yazılmış ayrıntılı talimatlar yenilerini kısıtlayabiliyor.** ([13:34](https://www.youtube.com/watch?v=IMSYKloMFrE&t=814s)) <a id="ozet-10"></a>
    1. *Arka plan: Bu, seviye 6. Fikir, Claude Code'un yaratıcısı Boris Cherny'den geliyor: Altı ayda bir talimat dosyalarınızı, skill'lerinizi ve hook'larınızı (otomatik çalışan betikler) silip modelin tek başına ne yaptığına bakmayı öneriyor.*
    2. Jay silmeyi önermiyor: Claude'a aynı işi bir kez skill'le, bir kez skill'siz yaptırıp iki sonucu karşılaştırın.
    3. Cherny bu soruna "hobbling" (ayak bağı olmak) diyor: Model işi yapabilecekken, eski modellerin sınırlarına göre yazılmış talimatlarınız önüne geçiyor.
    4. Ekibi, eski modeller için yazılan kuralların çoğu bugünkülere uymadığından Claude Code'un yerleşik talimatlarını %80 kısalttı.

## Summary

**In short:** Jay E, who runs the AI business community RoboNuggets, explains why engineers at Anthropic, the company behind the AI model Claude, now advise building skills instead of more agents. An agent is an AI that carries out tasks by itself; a skill is a folder of instructions and files it opens when a job needs them. His conclusion: keep one general agent, teach it through good skills, and test now and then whether newer models do better without them.

1. **One general agent can already work in many fields, so what it lacks is your expertise, and skills supply that.** ([0:00](https://www.youtube.com/watch?v=IMSYKloMFrE&t=0s)) <a id="summary-1"></a>
   1. *Background: Anthropic's engineers compare the AI model to a computer's chip, the agent to its operating system, and skills to the apps you install.*
   2. To make a computer do something new you install an app, not buy another computer; adding a skill to an agent works the same way.
   3. Anthropic's Barry Zhang says they once expected separate coding, research, finance and marketing agents, then found the agent underneath was "more universal than we thought".
   4. Jay compares it to management: a small team of excellent people is easier to run than 100 digital employees without the right skills.
2. **A skill is just a folder, and its short description matters most because Claude uses it to decide whether to open the skill.** ([2:09](https://www.youtube.com/watch?v=IMSYKloMFrE&t=129s)) <a id="summary-2"></a>
   1. *Background: The folder's main file is SKILL.md, a plain text file with the skill's name and description at the top and the steps below.*
   2. The name and description work like the label on a toolbox: Claude matches your request against them before reading what is inside.
   3. The sample description says both what the skill does (call notes into a one-page proposal) and when to use it (when sales call notes are shared).
   4. The steps are usually in plain English, and the folder can also hold examples, templates or custom software for that job.
3. **Keep one workspace and keep improving the skills you use most, instead of setting up and training a new agent for each job.** ([2:59](https://www.youtube.com/watch?v=IMSYKloMFrE&t=179s)) <a id="summary-3"></a>
   1. *Background: Anthropic draws three layers: the model at the core, then the agent harness (the standing instructions and context around the model), then skills. In Claude Code, Anthropic's agent app, each separate agent is usually a workspace folder with its own instructions file (CLAUDE.md) and memory.*
   2. Everyone can choose the same models, so the difference comes from the outer layers: your own context and your skills.
   3. The harness is mostly plain English: Anthropic's instructions are added to each new chat with your first message, along with your CLAUDE.md and the agent's memory.
   4. Jay works from a single workspace folder that now holds about 600,000 files, and loads that one agent with skills.
4. **Learning to build skills pays off even if you change AI provider, because the same format now works across many tools.** ([4:34](https://www.youtube.com/watch?v=IMSYKloMFrE&t=274s)) <a id="summary-4"></a>
   1. *Background: Anthropic launched skills in October 2025 and later made the format an open standard, meaning any company can use it.*
   2. Over 70 AI platforms have adopted it, including ChatGPT, Cursor and GitHub Copilot, so a skill built for Claude can work there too.
   3. Use has also widened: early skills were mostly written step lists for routine work, while today they can hold much more.
5. **Don't write skills by hand; have Claude write them with Anthropic's own free skill for making skills.** ([5:33](https://www.youtube.com/watch?v=IMSYKloMFrE&t=333s)) <a id="summary-5"></a>
   1. *Background: Jay sorts ways of using skills into levels 0 to 6. Level 0 is writing one yourself, which he never recommends; level 1 is asking Skill Creator, Anthropic's skill that builds other skills.*
   2. Tell Claude once to use Skill Creator for every new skill, so each one follows Anthropic's best practices by default.
   3. Attach your best past work: for a skill that turns call notes into one-page proposals, include your best proposals so it copies their layout and tone.
6. **The best way for most people to make a skill is to do the task with Claude once, then have it turn that session into a skill.** ([6:51](https://www.youtube.com/watch?v=IMSYKloMFrE&t=411s)) <a id="summary-6"></a>
   1. *Background: This is level 2. It suits most people because the need for automation usually shows up while doing the work, not beforehand.*
   2. Say at the start that the session will become a skill, and correct Claude as you would an intern, for example "Always lead with the top seller".
   3. At the end, ask it to turn what you just did into a skill; it takes the steps and your corrections straight from the chat.
   4. Each repeat adds new cases and feedback: Jay keeps refining his animation skill this way, which keeps the style consistent across his videos.
7. **When a task is easier to show than to describe, record your screen and Claude will propose a skill from the recording.** ([9:10](https://www.youtube.com/watch?v=IMSYKloMFrE&t=550s)) <a id="summary-7"></a>
   1. *Background: This is level 3, through the "Record a skill" option in the Claude desktop app; the screen lists it as Mac only, on the Pro, Max, Ultra and Team plans.*
   2. Talk through what you click and why, as if training a new hire, because Claude learns from your voice as well as your clicks and typing.
   3. It suits websites Claude has no ready connection to, such as a supplier's weekly order page, where it can then click through the browser itself.
   4. The app warns not to type passwords or show sensitive information while recording, since the recording is sent to Claude.
8. **A skill doesn't have to be a list of steps: it can point to your data, hold your design style, or define what you mean by a word.** ([10:17](https://www.youtube.com/watch?v=IMSYKloMFrE&t=617s)) <a id="summary-8"></a>
   1. *Background: This is level 4, with three types that Jay uses all the time.*
   2. A database skill links to your records, such as each customer's purchases, messages and lifetime value, so Claude can write to each one personally.
   3. An artifact skill keeps brand colours, fonts and layouts in one place; Jay's produces all his PDF guides automatically in the same style.
   4. A definition skill can be a few lines: his "wildcard" asks for a surprise version, and Matt Pocock's popular "Grill Me" makes Claude question your plan one question at a time.
9. **Many skills you need already exist for free, but have Claude pick them, check them for safety and adapt them to your setup.** ([12:27](https://www.youtube.com/watch?v=IMSYKloMFrE&t=747s)) <a id="summary-9"></a>
   1. *Background: This is level 5. Two places to look are Anthropic's marketplace inside the Claude app, with skills from partners such as Notion and Figma, and skills.sh, a directory by the software company Vercel that ranks skills by installs.*
   2. Rather than browsing yourself, give Claude the directory and ask which skills fit your setup; ones made for Codex or Cursor usually work too.
   3. Use only sources you trust, and before installing have Claude read every file, explain it plainly and flag anything that sends your data out.
   4. Then ask Claude to adjust the skill to your own tools, files and way of working, which usually beats using it unchanged.
10. **Sometimes run a task without any skills, because detailed instructions written for older models can hold newer ones back.** ([13:34](https://www.youtube.com/watch?v=IMSYKloMFrE&t=814s)) <a id="summary-10"></a>
    1. *Background: This is level 6. It comes from Boris Cherny, creator of Claude Code, who suggests deleting your instruction files, skills and hooks (scripts that run automatically) every six months to see what the model does alone.*
    2. Jay wouldn't delete anything: ask Claude to do the same task once with your skill and once without, then compare the two results.
    3. Cherny calls the problem hobbling: the model could do something, but your instructions, based on what older models could do, get in its way.
    4. His team cut Claude Code's own built-in instructions by 80%, because many rules written for older models no longer suited the current ones.
