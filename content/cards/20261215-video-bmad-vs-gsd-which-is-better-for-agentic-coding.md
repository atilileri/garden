---
title: "BMAD vs. GSD: Which Is Better for Agentic Coding?"
description: "Sam Anthony, a data scientist at IBM, compares BMAD and GSD, two ways of organizing AI coding agents so that big projects don't fall apart."
date: "2026-12-14"
tags: ["context-engineering", "ai-coding-workflow", "agent-skills", "spec-driven-development", "subagents", "multi-agent", "skill-packs", "agent-delegation"]
video_id: "-Mip_TAht3M"
aliases: ["videos/-Mip_TAht3M"]
publish: true
---

IBM Technology · 2026-12-14 · 9:08 · [Watch on YouTube](https://www.youtube.com/watch?v=-Mip_TAht3M)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261215-video-bmad-vs-gsd-which-is-better-for-agentic-coding.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261215-video-bmad-vs-gsd-which-is-better-for-agentic-coding.md)

[![BMAD vs. GSD: Which Is Better for Agentic Coding?](https://i.ytimg.com/vi/-Mip_TAht3M/hqdefault.jpg)](https://www.youtube.com/watch?v=-Mip_TAht3M)

## Özet

**Kısaca:** IBM'de veri bilimci olan Sam Anthony, büyük projeler dağılmasın diye AI kodlama agent'larını düzenlemenin iki yolunu, BMAD ile GSD'yi karşılaştırıyor. BMAD ağırlığı uzmanlaşmış agent'lardan oluşan bir ekiple planlamaya, GSD ise geliştirme sırasında her agent'ın çalışma belleğini küçük tutmaya veriyor. İş karmaşık ya da belirsizse BMAD, yön belli ama geliştirme uzunsa GSD seçilmeli; küçük işlerde ikisine de gerek yok.

1. **AI kodlama agent'ları küçük işleri kolayca yapıyor ama büyük işlerde güvenilirliğini yitiriyor; çünkü planlar bozuluyor ve baştaki hedef yolda kayboluyor.** ([0:00](https://www.youtube.com/watch?v=-Mip_TAht3M&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Kodlama agent'ı, birçok adım boyunca kendi başına kod yazan ve değiştiren bir AI modelidir. BMAD ve GSD, bu agent'ları yönlendirmeye yarayan yöntemlerdir.*
   2. Tek bir fonksiyon yazmak ya da tek bir hatayı düzeltmek basit; ama koca bir uygulama istendiğinde agent, 12 tur önce konan hedefi unutabiliyor.
   3. İki yöntem de agent'ların çalışmasını düzenlemek için yapılandırılmış prompt'lar, roller ve iş akışları kullanıyor.
   4. İkisi de agent'a niyetten plana, uygulamaya ve doğrulamaya güvenilir biçimde ilerleyebileceği kadar yapı ve context vermeye çalışıyor.
2. **BMAD, neyin nasıl yapılacağını daha kod yazılmadan kararlaştırıp belgeleyerek agent'ların yoldan çıkmasını önlüyor.** ([1:14](https://www.youtube.com/watch?v=-Mip_TAht3M&t=74s)) <a id="ozet-2"></a>
   1. *Arka plan: BMAD, Breakthrough Method for Agile AI-Driven Development'ın kısaltması. Temelinde spec-driven development var: yazılı spec'ler, bir proje planı ya da sözleşme gibi herkesin dönüp baktığı tek doğru kaynak oluyor.*
   2. Prompt'lar işi tam bir ekip gibi çalışan agent'lara bölüyor: iş analisti, ürün yöneticisi, UX tasarımcısı, sistem mimarı, yazılım mühendisi ve test mimarı.
   3. Agent'lar gereksinim ve mimari belgelerini yazıp ayrıntılı spec'lere bölüyor; böylece hiçbir konuşmanın bütün kararları tek başına hatırlaması gerekmiyor.
   4. Bunun bedeli başta planlamaya daha çok zaman ayırmak; karşılığında kodlama başlayınca daha az tahmin ve yeniden keşif gerekiyor.
3. **GSD, geliştirmeyi küçük parçalara bölüp her parçayı yalnızca gerekeni gören yeni bir agent'a vererek odağı koruyor.** ([3:36](https://www.youtube.com/watch?v=-Mip_TAht3M&t=216s)) <a id="ozet-3"></a>
   1. *Arka plan: Konuşmacı GSD'yi "Get Ship Done" diye açıyor. Context, modelin aynı anda önünde duran her şeydir; context rot ise bu yığın büyüdükçe modelin işinin kötüleşmesidir.*
   2. Uzun bir oturumda gereksinimler, kararlar, belgeler ve ek istekler modelin dikkati için yarışıyor; model de fark ettirmeden sapabiliyor, gereksinim atlayabiliyor ya da önceki kararlarla çelişebiliyor.
   3. Bu, sizden belli bir elma istenip ardından başka ürünler, değişiklikler, tarifler ve havadan sudan sohbet eklenmesine benziyor: yanlış elmayı getirebilir ya da elmayı tümden unutabilirsiniz.
   4. GSD de spec yazıyor; bunlarla her yeni agent'a gereken bilgiyi yeniden kuruyor, ana oturum da büyük ölçüde temiz kalıyor.
4. **Ne yapılacağı henüz net değilse BMAD'i, net olup asıl zorluk geliştirirken odağı korumaksa GSD'yi seçin.** ([6:11](https://www.youtube.com/watch?v=-Mip_TAht3M&t=371s)) <a id="ozet-4"></a>
   1. İkisi de context sorunlarına karşı yapıya, planlamaya ve spec'lere dayanıyor; fark, ağırlığı nereye verdiklerinde.
   2. BMAD süreci tanımlı roller, açık gereksinimler, mimari planlama ve belgelerle biçimlendiriyor; bu da sıkı koordinasyon ve erken karar isteyen karmaşık projelere uyuyor.
   3. GSD ise uygulamayı biçimlendiriyor: sınırları belli görevler, temiz context'le başlayan ayrı agent'lar ve her adıma yalnızca gereken bilgi.
5. **Küçük ve iyi anlaşılmış işlerde ikisini de kullanmayın; çünkü fazladan yapı daha çok kontrol sağlasa da kendi iş yükünü getiriyor.** ([7:42](https://www.youtube.com/watch?v=-Mip_TAht3M&t=462s)) <a id="ozet-5"></a>
   1. Her belge ve agent'lar arasındaki her devir ek yük getiriyor; tek bir küçük düzeltme için buna değmez.
   2. Bu tür yöntemlerin ortaya çıkması bile kodlama agent'larının hâlâ nerede zorlandığını gösteriyor: çok adımlı planlama, kod tabanı context'i, koordineli uygulama ve otomatik doğrulama.
   3. Agent'lar tek seferlik kod üretiminden uzun soluklu işlere geçtikçe, bu işin nasıl yapılandırılacağı başlı başına bir mühendislik kararına dönüşüyor.

## Summary

**In short:** Sam Anthony, a data scientist at IBM, compares BMAD and GSD, two ways of organizing AI coding agents so that big projects don't fall apart. BMAD puts the effort into planning with a team of specialized agents, while GSD puts it into keeping each agent's working memory small during the build. Choose BMAD when the work is complex or unclear, GSD when the direction is clear but the build is long, and neither for small tasks.

1. **AI coding agents handle small tasks easily but become unreliable on big ones, because plans break down and the original goal gets lost along the way.** ([0:00](https://www.youtube.com/watch?v=-Mip_TAht3M&t=0s)) <a id="summary-1"></a>
   1. *Background: A coding agent is an AI model that writes and changes code by itself over many steps. BMAD and GSD are methods for guiding such agents.*
   2. Writing one function or fixing one bug is simple, but when asked for a whole application, the agent can lose a goal that was set 12 turns earlier.
   3. Both methods use structured prompts, roles and workflows to organize how agents work.
   4. Both try to give the agent enough structure and context to get reliably from intent to plan, to execution, to verification.
2. **BMAD keeps agents on track by deciding and writing down what to build, and how, before any code is written.** ([1:14](https://www.youtube.com/watch?v=-Mip_TAht3M&t=74s)) <a id="summary-2"></a>
   1. *Background: BMAD stands for Breakthrough Method for Agile AI-Driven Development. It relies on spec-driven development: written specifications act as the single source of truth, like a blueprint or contract.*
   2. Prompts split the work among agents that act as a full team: business analyst, product manager, UX designer, system architect, software engineer and test architect.
   3. The agents write requirements and architecture documents, then break them into detailed specs, so no single conversation has to remember every decision.
   4. The trade-off is more time spent on planning up front, in return for less guessing and rediscovering once coding starts.
3. **GSD keeps agents focused by splitting the build into small pieces and giving each one to a new agent that sees only what it needs.** ([3:36](https://www.youtube.com/watch?v=-Mip_TAht3M&t=216s)) <a id="summary-3"></a>
   1. *Background: The speaker expands GSD as "Get Ship Done". Context is everything the model has in view at once; context rot means its work gets worse as that pile grows.*
   2. In a long session, requirements, decisions, documents and follow-ups compete for the model's attention, so it can silently drift, miss requirements or contradict earlier decisions.
   3. It is like being asked for one specific apple, then hearing more groceries, changes, recipes and small talk: you may bring the wrong apple or none.
   4. GSD also writes specs, and uses them to rebuild the right information for each fresh agent, while the main session stays fairly clean.
4. **Choose BMAD when it is still unclear what to build, and GSD when that is clear and the hard part is staying focused while building it.** ([6:11](https://www.youtube.com/watch?v=-Mip_TAht3M&t=371s)) <a id="summary-4"></a>
   1. Both rely on structure, planning and specs to fight context problems; they differ in where they put the weight.
   2. BMAD shapes the process with defined roles, explicit requirements, architecture planning and documents, which suits complex builds that need close coordination and early decisions.
   3. GSD shapes the execution with bounded tasks, separate agents with fresh context, and only the information each step needs.
5. **Use neither for small, well-understood tasks, because extra structure gives more control but also adds work of its own.** ([7:42](https://www.youtube.com/watch?v=-Mip_TAht3M&t=462s)) <a id="summary-5"></a>
   1. Every document and every handoff between agents adds overhead, which makes no sense for a single small edit.
   2. That such methods are appearing at all shows what is still hard for coding agents: multi-step planning, codebase context, coordinated execution and automated validation.
   3. As agents move from one-shot code generation to long-running work, choosing how to structure that work becomes an engineering decision in its own right.
