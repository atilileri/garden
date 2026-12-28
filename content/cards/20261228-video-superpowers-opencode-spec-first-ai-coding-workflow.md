---
title: "Superpowers + OpenCode:  Spec-First AI Coding Workflow is 100X Better Than Vibe Coding"
description: "The narrator of the AI Stack Engineer channel walks through Superpowers, a free pack of skills (plain text instruction files that a coding agent reads when they apply), and how to install it in OpenC…"
date: "2026-11-20"
tags: ["ai-coding-workflow", "agent-skills", "skill-packs", "spec-driven-development", "subagents", "code-review", "verification", "testing"]
video_id: "tA1jKARjlh8"
aliases: ["videos/tA1jKARjlh8"]
publish: true
---

AI Stack Engineer · 2026-11-20 · 11:14 · [Watch on YouTube](https://www.youtube.com/watch?v=tA1jKARjlh8)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261228-video-superpowers-opencode-spec-first-ai-coding-workflow.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261228-video-superpowers-opencode-spec-first-ai-coding-workflow.md)

[![Superpowers + OpenCode:  Spec-First AI Coding Workflow is 100X Better Than Vibe Coding](https://i.ytimg.com/vi/tA1jKARjlh8/hqdefault.jpg)](https://www.youtube.com/watch?v=tA1jKARjlh8)

## Özet

**Kısaca:** AI Stack Engineer kanalının anlatıcısı, Superpowers adlı ücretsiz skill paketini (kodlama agent'ının yeri geldiğinde okuduğu düz metin talimat dosyaları) ve bunun Claude Code benzeri bir kodlama agent'ı olan OpenCode'a nasıl kurulduğunu anlatıyor. Paket, agent'a önce soru sorduruyor, spec ve plan yazdırıyor, testi koddan önce yazdırıyor ve yaptığı işi incelemeden geçiriyor. Vardığı sonuç: Bu yol yavaş ve daha çok token harcıyor, tek satırlık bir düzeltme için fazla; ama büyük işlerde sonradan toparlanacak şeyi genellikle azaltıyor. Video bunu destekleyen bir ölçüm göstermiyor.

1. **Kodlama agent'ları birkaç değişiklikten sonra isteğin ipini kaçırıyor; Superpowers buna daha akıllı bir prompt'la değil, sabit bir süreçle karşılık veriyor.** ([0:00](https://www.youtube.com/watch?v=tA1jKARjlh8&t=0s)) <a id="ozet-1"></a>
   1. Tipik sorun şu: Agent isteğin yarısını okuyup dosyaları değiştirmeye başlıyor, dördüncü beşinci değişiklikte de baştan ne dediğinizi unutmuş oluyor.
   2. Sürecin her adımı tek bir markdown dosyası (SKILL.md); agent onu yalnızca sırası geldiğinde okuyor.
   3. Çok yaygın: GitHub'da yaklaşık 322.000 yıldızı var, Anthropic'in plugin sayfasında da 1 milyondan fazla kurulum görünüyor.
2. **Plan, özensiz bir junior'ın bile izleyebileceği kadar açık yazılıyor; çünkü o zaman sohbetinizi hiç görmemiş yeni bir agent da onu izleyebiliyor.** ([1:04](https://www.youtube.com/watch?v=tA1jKARjlh8&t=64s)) <a id="ozet-2"></a>
   1. *Arka plan: Subagent, ana agent'ın boş bir hafızayla başlattığı ayrı bir yardımcı agent'tır. Agent önce sorularla sizden bir spec (ne yapılacağının tarifi) çıkarıyor, planı da ancak siz onu onayladıktan sonra yazıyor.*
   2. Hayal edilen okur; hevesli ama zevksiz, muhakemesi zayıf, projeyi bilmeyen ve test yazmayı sevmeyen bir junior.
   3. Başla dediğinizde her görev yeni bir subagent'a gidiyor, sıradakine geçmeden inceleniyor; repoya göre birkaç saatlik çalışmalar plandan sapmadan sürebiliyor.
   4. Özel komut yazmıyorsunuz: Özellik istemek brainstorming skill'ini, bir hata çıkması da debugging skill'ini tetikliyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8): Take the good parts of Superpowers into ai-flow

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-2): Research which sides of Superpowers, a free pack of 15 skills for coding agents, stand out

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-3): Write every plan so that an agent who never saw the chat can follow it

3. **Superpowers 15'ten fazla kodlama agent'ında çalışıyor, ama her birine ayrı kurmanız gerekiyor; bir proje de istediği skill'in yerine kendi sürümünü koyabiliyor.** ([2:28](https://www.youtube.com/watch?v=tA1jKARjlh8&t=148s)) <a id="ozet-3"></a>
   1. *Arka plan: OpenCode'un kendi plugin sistemi var ve Claude Code kurulumunuzla hiçbir şey paylaşmıyor.*
   2. Claude Code'da tek komut yetiyor: /plugin install superpowers@claude-plugins-official. Google'ın Antigravity aracında da tek komutla kuruluyor.
   3. OpenCode'da agent'a repodaki INSTALL.md'yi izlemesini söylüyor ya da opencode.json'a tek satır ekliyorsunuz; anahtar V1'de "plugin", V2'de "plugins".
   4. Sürüm sabitlemezseniz OpenCode paketi her açılışta yeniden çekiyor; projenin .opencode/skills klasöründeki skill, kişisel ve varsayılan olanların önüne geçiyor.
4. **Kötü bir fikri yakalamanın en ucuz yeri yazılı plan; çünkü bir cümleyi değiştirmek, yazılmış kodu geri almaktan daha az zahmetli.** ([5:22](https://www.youtube.com/watch?v=tA1jKARjlh8&t=322s)) <a id="ozet-4"></a>
   1. *Arka plan: Git worktree, aynı reponun kendi branch'inde duran ikinci bir çalışma klasörüdür; böylece agent'ın değişiklikleri sizinkilerden ayrı kalır.*
   2. Brainstorming işin boyuna göre değişiyor: Küçük değişiklik sohbette kararlaştırılıyor, gerçek bir proje için başkasının plan çıkarabileceği bir tasarım belgesi yazılıyor.
   3. Onaydan sonra agent bir worktree açıp hiçbir şeye dokunmadan testleri çalıştırıyor; böylece önceden var olan hatalar ona yüklenmiyor.
   4. Plan, 2-5 dakikalık görevlerden oluşan, düzenlenebilir bir markdown dosyası; her görevde tam dosya yolları, kodun tamamı ve doğrulama adımları var.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8): Take the good parts of Superpowers into ai-flow

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-2): Research which sides of Superpowers, a free pack of 15 skills for coding agents, stand out

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-3): Write every plan so that an agent who never saw the chat can follow it

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-5): Run the tests in a clean, separate workspace before the agent changes anything
5. **Kod yazılırken agent önce başarısız olan bir test yazmak ve görevler arasında incelemeden geçmek zorunda; bu, agent'ların sevdiği kestirmeleri engelliyor.** ([6:51](https://www.youtube.com/watch?v=tA1jKARjlh8&t=411s)) <a id="ozet-5"></a>
   1. *Arka plan: Test-driven development, önce başarısız olan bir test, sonra da onu geçirecek en küçük kodu yazmaktır.*
   2. Testinden önce yazılan kod siliniyor ve baştan başlanıyor; bazıları bunu can sıkıcı buluyor.
   3. Her subagent'ın işi iki kez inceleniyor: önce spec'e uygunluk, sonra kod kalitesi. Kritik bir sorun, düzeltilene kadar her şeyi durduruyor.
   4. Repo sayfasında daha ucuz bir yol da var: Bütün görevler mevcut oturumda yapılıyor, sonda tüm branch bir kez sıfırdan inceleniyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8): Take the good parts of Superpowers into ai-flow

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-2): Research which sides of Superpowers, a free pack of 15 skills for coding agents, stand out
6. **Ana iş akışının ötesinde, 15 skill agent'a düzeltmelerini kanıtlatıyor, inceleme yorumlarını sorgulatıyor ve kendi skill'lerinizi yazmanıza yardım ediyor.** ([7:55](https://www.youtube.com/watch?v=tA1jKARjlh8&t=475s)) <a id="ozet-6"></a>
   1. *Arka plan: Skill'ler dört gruba ayrılıyor: test (1), hata ayıklama (3), iş birliği (9) ve meta (2), yani skill sisteminin kendisiyle ilgili olanlar.*
   2. Hata ayıklama dört aşamada kök nedene iniyor; agent, geçen bir test çalıştırması gibi bir kanıt göstermeden bir şeye düzeldi diyemiyor.
   3. İnceleme yorumu geldiğinde agent her öneriyi uygulamadan önce gerçek kodla karşılaştırıyor, yanlışsa itiraz ediyor.
   4. writing-skills, ekibin deploy ya da inceleme listesi gibi kendi rutinini bir skill'e dönüştürüyor ve onu test etmenin bir yolunu da sunuyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8): Take the good parts of Superpowers into ai-flow

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-2): Research which sides of Superpowers, a free pack of 15 skills for coding agents, stand out

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-4): The agent may not say "fixed" or "done" without showing proof

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-6): The agent checks each review comment against the code before applying it, and tells me when it is wrong

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-youtube-tA1jKARjlh8-7): Test a new skill by first watching the agent fail without it

7. **Projeyi yürütenler paketi küçük tutuyor ve skill'lerin davranışını test ediyor; yani değişiklikler göz kararıyla değil, ölçülerek değerlendiriliyor.** ([9:27](https://www.youtube.com/watch?v=tA1jKARjlh8&t=567s)) <a id="ozet-7"></a>
   1. *Arka plan: Eval harness, bir agent'ı çalıştırıp beklendiği gibi davranıp davranmadığını kontrol eden test düzeneğidir.*
   2. Her şeyin arkasında dört fikir var: önce test, tahmin yerine süreç, sadelik ve başardım demeden önce kanıt.
   3. Yeni skill'ler genellikle kabul edilmiyor; bir skill'deki değişikliğin de desteklenen bütün agent'larda çalışması gerekiyor.
   4. Başkasının issue'sunu çözen, agent'ın yazdığı pull request'ler, projeyi yürütenlerden biri istemediyse reddediliyor.
8. **İsteğe bağlı bir özellik yapımcının sitesine bağlanıyor, ama yalnızca sürüm numarasını gönderiyor ve kapatılabiliyor.** ([10:14](https://www.youtube.com/watch?v=tA1jKARjlh8&t=614s)) <a id="ozet-8"></a>
   1. *Arka plan: Brainstorming skill'inin isteğe bağlı bir görsel yardımcısı var; üzerindeki logo Prime Radiant'ın sitesinden (primeradiant.com) yükleniyor.*
   2. Videoya göre bu istekle projeniz, prompt'larınız ya da kodunuz hakkında hiçbir şey gönderilmiyor.
   3. Kapatmak için SUPERPOWERS_DISABLE_TELEMETRY=true ayarlanıyor; Claude Code'un kendi telemetri kapatma ayarlarına da uyuyor.
9. **Yavaş başlangıç bilinçli bir tercih: Tek satırlık bir düzeltme için fazla, ama daha büyük işlerde sondaki toparlama işini genellikle azaltıyor.** ([10:48](https://www.youtube.com/watch?v=tA1jKARjlh8&t=648s)) <a id="ozet-9"></a>
   1. Bedeli, kod görmeden önce soruları yanıtlayıp plan okumak; subagent kullanırsanız buna fazladan token da ekleniyor.

## Summary

**In short:** The narrator of the AI Stack Engineer channel walks through Superpowers, a free pack of skills (plain text instruction files that a coding agent reads when they apply), and how to install it in OpenCode, a coding agent similar to Claude Code. The pack makes the agent ask questions, write a spec and a plan, test first and get its work reviewed. The conclusion: this is slow and costs more tokens, too much for a one-line fix, but on bigger work it usually means less cleanup; the video shows no measurements to back that up.

1. **Coding agents lose track of a request after a few changes, and Superpowers answers that with a fixed process instead of a smarter prompt.** ([0:00](https://www.youtube.com/watch?v=tA1jKARjlh8&t=0s)) <a id="summary-1"></a>
   1. The typical failure: the agent reads half the request, starts editing, and by the fourth or fifth change has forgotten what you said at the start.
   2. Each step of the process is one markdown file, SKILL.md, which the agent reads only when that step comes up.
   3. It is widely used: about 322,000 GitHub stars, and more than 1 million installs shown on Anthropic's plugin page.
2. **The plan is written so clearly that a careless junior could follow it, because then a fresh agent that never saw your chat can follow it too.** ([1:04](https://www.youtube.com/watch?v=tA1jKARjlh8&t=64s)) <a id="summary-2"></a>
   1. *Background: A subagent is a separate helper agent that the main agent starts with an empty memory. The agent first draws a spec (a description of what to build) out of you with questions, and plans only after you approve it.*
   2. The imagined reader is an eager junior with bad taste, no judgment, no project context and a dislike of testing.
   3. When you say go, each task goes to a new subagent and is reviewed before the next one starts; the repo says runs of a couple of hours stay on plan.
   4. You type no special commands: asking for a feature triggers the brainstorming skill, and a bug triggers the debugging one.
3. **Superpowers works in more than 15 coding agents, but you must install it separately in each one, and a project can replace any skill with its own version.** ([2:28](https://www.youtube.com/watch?v=tA1jKARjlh8&t=148s)) <a id="summary-3"></a>
   1. *Background: OpenCode has its own plugin system and shares nothing with a Claude Code setup.*
   2. In Claude Code it is one command: /plugin install superpowers@claude-plugins-official. Google's Antigravity also needs just one command.
   3. In OpenCode, tell the agent to follow the repo's INSTALL.md, or add one line to opencode.json; the key is "plugin" in V1 and "plugins" in V2.
   4. OpenCode refetches the pack at every launch unless you pin a version, and a skill in the project's .opencode/skills folder beats personal and default ones.
4. **The cheapest place to catch a bad idea is the written plan, because changing a sentence costs less than undoing code.** ([5:22](https://www.youtube.com/watch?v=tA1jKARjlh8&t=322s)) <a id="summary-4"></a>
   1. *Background: A git worktree is a second working folder of the same repository on its own branch, so the agent's changes stay apart from yours.*
   2. Brainstorming scales with the task: a small change is agreed in the chat, while a real project gets a design document someone else could plan from.
   3. After approval, the agent creates a worktree and runs the tests before changing anything, so faults that already existed aren't blamed on it.
   4. The plan is an editable markdown file of 2 to 5 minute tasks, each with exact file paths, complete code and steps to verify it.
5. **While building, the agent must write a failing test first and pass a review between tasks, which blocks the shortcuts agents like to take.** ([6:51](https://www.youtube.com/watch?v=tA1jKARjlh8&t=411s)) <a id="summary-5"></a>
   1. *Background: Test-driven development means writing a test that fails, then the smallest code that makes it pass.*
   2. Code written before its test must be deleted and started over; some people find this annoying.
   3. Each subagent's work is reviewed twice, first against the spec and then for code quality; a critical issue stops everything until it is fixed.
   4. The repo page also lists a cheaper route: do all tasks in the current session, with one fresh review of the whole branch at the end.
6. **Beyond the main workflow, the 15 skills make the agent prove its fixes, question review comments and help you write your own skills.** ([7:55](https://www.youtube.com/watch?v=tA1jKARjlh8&t=475s)) <a id="summary-6"></a>
   1. *Background: The skills fall into four groups: testing (1), debugging (3), collaboration (9) and meta (2), meaning skills about the skill system itself.*
   2. Debugging follows four phases to the root cause, and the agent can't call something fixed without proof, such as a passing test run.
   3. On review feedback, the agent checks each suggestion against the real code before applying it, and pushes back when it is wrong.
   4. The writing-skills skill turns a team's own routine, such as a deploy or review checklist, into a skill and includes a way to test it.
7. **The maintainers keep the pack small and test how the skills behave, so a change is measured instead of judged by eye.** ([9:27](https://www.youtube.com/watch?v=tA1jKARjlh8&t=567s)) <a id="summary-7"></a>
   1. *Background: An eval harness is a test setup that runs an agent and checks whether it behaves as intended.*
   2. Four ideas sit behind everything: tests first, process over guessing, keep it simple, and evidence before claiming success.
   3. New skills are generally declined, and a change to a skill must work on every supported coding agent.
   4. Agent-written pull requests that fix someone else's issue are turned down unless a maintainer asked for them.
8. **One optional feature contacts the maker's website, but it sends only the version number and can be switched off.** ([10:14](https://www.youtube.com/watch?v=tA1jKARjlh8&t=614s)) <a id="summary-8"></a>
   1. *Background: The brainstorming skill has an optional visual companion, whose logo loads from the website of Prime Radiant (primeradiant.com).*
   2. According to the video, nothing about your project, prompts or code is sent with that request.
   3. Set SUPERPOWERS_DISABLE_TELEMETRY=true to turn it off; it also respects Claude Code's own telemetry opt-outs.
9. **The slow start is deliberate: it is too much for a one-line fix, but on anything bigger it usually saves cleanup at the end.** ([10:48](https://www.youtube.com/watch?v=tA1jKARjlh8&t=648s)) <a id="summary-9"></a>
   1. The price is answering questions and reading a plan before you see any code, plus extra tokens if you use subagents.
