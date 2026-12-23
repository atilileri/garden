---
title: "Why Software Fundamentals Still Matter |  Matt Pocock | Total TypeScript & AI Hero Author"
description: "Matt Pocock, a TypeScript teacher who now trains developers to work with AI coding agents, argues that knowing software fundamentals pays off more than ever."
date: "2026-11-13"
tags: ["agent-trust-and-verification", "ai-coding-workflow", "domain-language", "agent-skills", "code-review", "software-factory", "verification", "subagents", "frontend", "testing"]
video_id: "Jijr_peax0g"
aliases: ["videos/Jijr_peax0g"]
publish: true
---

Tech Leadership by GitNation · 2026-11-13 · 20:36 · [Watch on YouTube](https://www.youtube.com/watch?v=Jijr_peax0g)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261216-video-why-software-fundamentals-still-matter-matt-pocock.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261216-video-why-software-fundamentals-still-matter-matt-pocock.md)

[![Why Software Fundamentals Still Matter |  Matt Pocock | Total TypeScript & AI Hero Author](https://i.ytimg.com/vi/Jijr_peax0g/hqdefault.jpg)](https://www.youtube.com/watch?v=Jijr_peax0g)

## Özet

**Kısaca:** TypeScript eğitmeni Matt Pocock artık geliştiricilere AI kodlama agent'larıyla çalışmayı öğretiyor ve yazılımın temellerini bilmenin hiç bu kadar değerli olmadığını savunuyor. Agent'lar hızlı kod üretiyor, ama bu hız ancak kaliteyi koruyan üç frenle kalıcı oluyor: otomatik kontroller, ayrı bir AI denetçi ve insan incelemesi. Bu frenleri çalıştıran da sizin uzmanlığınız: iyi bir kod yapısı, sıkı kurallar ve doğru teknik terimler.

1. **Kod üretmek ucuzladı, ama iyi kod eskisinden daha değerli, çünkü agent'ın içinde çalıştığı ortam o.** ([0:08](https://www.youtube.com/watch?v=Jijr_peax0g&t=8s)) <a id="ozet-1"></a>
   1. *Arka plan: "Kod ucuz" sözü, AI'ın daha önce görülmemiş bir hızda kod yazabilmesiyle yaygınlaştı.*
   2. Bu söz kodun kalitesiz ve kullan-at bir şey olduğunu ima ediyor, oysa yazılan kodun sonradan bakımı da yapılıyor.
   3. Mevcut kod, agent için başlıca prompt'lardan biri: sağlıklı bir kod tabanı yalnızca belli yollara izin verdiği için agent daha iyi seçimler yapıyor.
   4. Bütçeniz yettiği kadar agent çalıştırabildiğiniz için kod tabanındaki her iyileştirme hepsinde karşılığını veriyor.
2. **Agent'larla hızlanmak için önce frenleri kurun, çünkü fren yoksa yalnızca kötü kodu daha hızlı üretirsiniz.** ([2:03](https://www.youtube.com/watch?v=Jijr_peax0g&t=123s)) <a id="ozet-2"></a>
   1. *Arka plan: "Yazılım fabrikası", agent'ları bir insanın değil sistemin kendisinin başlattığı düzen. İşi hata raporları, destek talepleri ya da özellik istekleri tetikliyor; Pocock bu tetikleyicilere gaz pedalı diyor.*
   2. Fren, agent'ı yavaşlatıp kaliteyi artıran her şey; Pocock üst üste binen üç fren sayıyor.
   3. Otomatik kontroller her seferinde aynı sonucu veriyor, onların kaçırdığını AI denetçi yakalıyor, en son da bir insan bakıyor.
   4. İnsan incelemesi en pahalı adım ve bugünkü darboğaz; oraya daha iyi kod gelirse her şey daha hızlı yayına çıkıyor.
3. **Açabildiğiniz kadar çok otomatik kod kuralı açın, çünkü agent'lar seçenekleri azaldıkça daha iyi iş çıkarıyor.** ([4:43](https://www.youtube.com/watch?v=Jijr_peax0g&t=283s)) <a id="ozet-3"></a>
   1. *Arka plan: Lint kuralları, kaynak kodu okuyup izin vermediğiniz kalıpları işaretleyen otomatik kontroller. Eskiden ekipler iş arkadaşlarını bezdirmemek için bunları az tutardı.*
   2. Bu kontroller AI token'ı ya da insan emeği değil işlemci zamanı harcıyor, araçlar da giderek hızlanıyor; yani çok sayıda kural üst üste konabilir.
   3. İnsanı sinirlendiren engeller agent'a yarıyor: her kural, sapabileceği yanlış bir yolu kapatıyor.
   4. Web arayüzü kütüphanesi React için Oxlint'i (hızlı bir lint aracı), React Doctor'ı, React Compiler kurallarını ve kendi yazdığı kuralları birlikte kullanıyor.
4. **Testlerin geçmesi kodun hazır olduğunu kanıtlamaz, çünkü agent'lar sık sık gerçekte hiçbir şeyi sınamayan testler yazıyor.** ([6:21](https://www.youtube.com/watch?v=Jijr_peax0g&t=381s)) <a id="ozet-4"></a>
   1. *Arka plan: Otomatik kontrollerin en önemlisi testler, çünkü kodu gerçekten çalıştırıyorlar. Pocock, kendi uygulamalarından örneklerle üç tür kötü test sayıyor.*
   2. Totolojik test kodu tekrar ediyor: bir sabit X gönderi sınırını 280 yapıyor, test de yalnızca değerin 280 olduğuna bakıyor.
   3. Yapıya duyarlı test zararsız değişikliklerde bozuluyor: biri sayfanın kaynak dosyasını metin olarak okuyup iki başlığın yerini karşılaştırıyordu.
   4. Başarısız olamayan test zor kısmın yerine sahtesini koyuyor: biri tarayıcının ses sistemini taklit ettiği için gerçek kurallar ancak canlıda sorun çıkarırdı.
5. **Kodun her parçası çok işi küçük ve basit bir girişin arkasına gizlediğinde testlerde hile yapmak zorlaşıyor.** ([9:01](https://www.youtube.com/watch?v=Jijr_peax0g&t=541s)) <a id="ozet-5"></a>
   1. *Arka plan: John Ousterhout'un A Philosophy of Software Design kitabı böyle parçalara "deep module" (derin modül) diyor. JavaScript'in metni veriye çeviren hazır fonksiyonu JSON.parse buna örnek: çağırması basit, içinde ise hiç düşünmediğiniz bir sürü iş var.*
   2. Agent'lar genelde tersini, her fonksiyonu ve sabiti dışarıya açık olan sığ modüller yazıyor.
   3. Derin modülde test yalnızca o küçük girişi kullanabildiği için iç ayrıntıları değil davranışı sınıyor.
   4. Sığ modülde agent her parçaya uzanabiliyor, kodun düzeni her değiştiğinde de testler bozuluyor.
6. **Uygulamanın değişen verisini tek yerde tutun, çünkü veri ekranın birçok parçasına dağılınca agent'lar zorlanıyor.** ([10:45](https://www.youtube.com/watch?v=Jijr_peax0g&t=645s)) <a id="ozet-6"></a>
   1. *Arka plan: State, uygulama çalışırken değişen veri. React'te her component (arayüz parçası) kendi state'ini tutabiliyor; reducer ise bütün değişikliklere karar veren tek ve sade bir fonksiyon.*
   2. Reducer ya da state machine kullanınca agent bütün akışı tek dosyada görüyor, testler de tarayıcı açmadan hızla çalışıyor.
   3. Hazır bir agent talimatı olan /improve-codebase-architecture skill'i derin modüle çevrilebilecek yerleri arıyor; ondan dağınık front-end state'ine odaklanmasını isteyebilirsiniz.
   4. Kendi uygulamasında, bütün alanlar tek kayıt zamanlayıcısını paylaştığı için 600 ms içinde iki alan düzenlenince ilk değişikliğin kaybolduğunu buldu.
7. **Kod standartlarınızı ayrı bir denetçi agent'a verin, çünkü kodu yazan agent bunlara uyamayacak kadar meşgul.** ([13:23](https://www.youtube.com/watch?v=Jijr_peax0g&t=803s)) <a id="ozet-7"></a>
   1. *Arka plan: Kod standartları, "her API endpoint'ini doğrula" gibi lint araçlarının pek yakalayamadığı ekip kuralları. Birçok ekip bunları her agent oturumuna yüklenen talimat dosyası AGENTS.md'ye koyuyor.*
   2. Kodu yazan agent hem kod tabanını keşfediyor hem kodu yazıyor hem de bozulanı düzeltiyor; AGENTS.md'deki ek kurallar da genelde göz ardı ediliyor.
   3. Denetçi temiz bir bellekle ve yalnızca değişen satırlarla başladığı için standartları uygulamaya bolca yeri kalıyor.
   4. İşi ikiye ayırıyor: /implement kodu çalışır hale getiriyor, /code-review da CODING_STANDARDS.md'yi okuyup kodu iyileştiriyor.
8. **İncelemede gördüğünüz her hatayı otomatik bir kurala çevirin ki aynı yorumu ikinci kez yazmayın.** ([16:01](https://www.youtube.com/watch?v=Jijr_peax0g&t=961s)) <a id="ozet-8"></a>
   1. Cursor'ın Bugbot'u ya da CodeRabbit gibi genel inceleme servislerini önermiyor: sizin agent'larınızın tekrarladığı hataları bilmiyorlar.
   2. Kendi denetçinizi tekrar eden bu hatalara göre, "State reducer'larda durur" gibi kısa kurallarla kurun.
   3. İnsan incelemesinden sonra /retro skill'i yeni kontroller ve standartlar öneriyor; böylece zevkiniz sisteme giriyor, sonraki inceleme hızlanıyor.
9. **Tek bir doğru teknik terim agent'ı uzun bir tariften daha iyi yönlendiriyor; terimleri öğrenmek bu yüzden hâlâ işe yarıyor.** ([18:07](https://www.youtube.com/watch?v=Jijr_peax0g&t=1087s)) <a id="ozet-9"></a>
   1. *Arka plan: Pocock bunlara "leading words" (yönlendiren kelimeler) diyor: agent'ın zaten bildiği, prompt'unuzdan ya da kodunuzdan alıp kendi düşünme sürecinde tekrarladığı kelimeler.*
   2. "Beğeni, takip ve kaydetme optimistic update'tir" cümlesi, değişikliği hemen gösterip sunucu reddederse geri almayı anlatan bir paragrafın yerini tutuyor.
   3. "Her dashboard widget'ı kendi error boundary'si içinde durur" cümlesi, bir widget çökünce sayfanın ayakta kalmasını anlatan uzun metnin yerine geçiyor.
   4. Başlangıç olarak bir agent'a ekibinizin eski pull request yorumlarını okutup otomatik kontroller ve standart dosyasına eklemeler önermesini isteyin.

## Summary

**In short:** Matt Pocock, a TypeScript teacher who now trains developers to work with AI coding agents, argues that knowing software fundamentals pays off more than ever. Agents produce code fast, but speed only lasts if three brakes keep quality up: automated checks, a separate AI reviewer and human review. Your expertise is what makes each brake work, through good code structure, strict rules and precise technical words.

1. **Code has become cheap to produce, but good code is more valuable than before because it is the environment the agent works in.** ([0:08](https://www.youtube.com/watch?v=Jijr_peax0g&t=8s)) <a id="summary-1"></a>
   1. *Background: "Code is cheap" is a popular saying now that AI can write code at a speed never seen before.*
   2. The saying suggests code is low quality and disposable, but code also has to be maintained after it is written.
   3. The existing code acts as a main prompt: a healthy codebase allows only certain paths, so the agent makes better choices.
   4. You can run as many agents as your budget allows, so any improvement to the codebase pays off across all of them.
2. **To go faster with agents, build the brakes first, because without them you only produce bad code more quickly.** ([2:03](https://www.youtube.com/watch?v=Jijr_peax0g&t=123s)) <a id="summary-2"></a>
   1. *Background: A "software factory" is a setup where the system itself starts the agents, not a person. Bug reports, support tickets or feature requests trigger the work; he calls these triggers accelerators.*
   2. Brakes are whatever slows the agent down and raises quality, and he names three, stacked on top of each other.
   3. Automated checks give the same answer every time, an AI reviewer catches what they miss, and a person looks last.
   4. Human review is the most costly step and the current bottleneck, so better code arriving there means everything ships faster.
3. **Turn on as many automatic code rules as you can, because agents do better when they have fewer choices.** ([4:43](https://www.youtube.com/watch?v=Jijr_peax0g&t=283s)) <a id="summary-3"></a>
   1. *Background: Lint rules are automatic checks that read the source code and flag patterns you don't allow. Teams used to keep them few, because too many annoyed colleagues.*
   2. These checks cost computer time instead of AI tokens or human effort, and the tools keep getting faster, so you can stack many.
   3. Friction that irritates a person helps an agent: every rule removes a wrong path it could have taken.
   4. For React, a library for building web interfaces, he combines Oxlint (a fast lint tool), React Doctor, React Compiler rules and his own custom rules.
4. **Passing tests don't prove that code is ready, because agents often write tests that check nothing real.** ([6:21](https://www.youtube.com/watch?v=Jijr_peax0g&t=381s)) <a id="summary-4"></a>
   1. *Background: Tests matter most among the automated checks because they actually run the code. He names three kinds of bad test, with examples from his own apps.*
   2. Tautological tests repeat the code: a constant sets the X post limit to 280, and the test only checks that it equals 280.
   3. Structure-sensitive tests break on harmless edits: one read a page's source file as text and compared the positions of two headings.
   4. Tests that can't fail replace the hard part with a fake: one faked the browser's audio system, so its strict rules would only bite in production.
5. **Tests get harder to cheat when each part of the code hides a lot of work behind a small, simple entrance.** ([9:01](https://www.youtube.com/watch?v=Jijr_peax0g&t=541s)) <a id="summary-5"></a>
   1. *Background: John Ousterhout's book A Philosophy of Software Design calls such parts "deep modules". An example is JSON.parse, JavaScript's built-in text-to-data function: simple to call, with a lot inside you never think about.*
   2. Agents tend to write the opposite, shallow modules, where every function and constant is open to the outside.
   3. With a deep module, a test can only use the small entrance, so it checks behaviour and not internal details.
   4. With a shallow one, the agent reaches into every part, and the tests break whenever the code is rearranged.
6. **Keep an app's changing data in one place, because agents struggle when it is spread across many parts of the screen.** ([10:45](https://www.youtube.com/watch?v=Jijr_peax0g&t=645s)) <a id="summary-6"></a>
   1. *Background: State is the data that changes while an app runs. React lets any component (a piece of the interface) hold its own state; a reducer is one plain function that decides every change.*
   2. With a reducer or state machine, the agent reads one file to see the whole flow, and tests run fast without a browser.
   3. His /improve-codebase-architecture skill, a reusable agent instruction, looks for places to restructure into deep modules; you can ask it to target messy front-end state.
   4. In his own app it found that editing two fields within 600 ms lost the first edit, because all fields shared one save timer.
7. **Give your coding standards to a separate reviewer agent, because the agent writing the code is too busy to follow them.** ([13:23](https://www.youtube.com/watch?v=Jijr_peax0g&t=803s)) <a id="summary-7"></a>
   1. *Background: Coding standards are team rules that lint tools can't really check, such as "validate every API endpoint". Many teams put them in AGENTS.md, an instruction file loaded into every agent session.*
   2. The writing agent must explore the codebase, write the code and fix what breaks, so extra rules in AGENTS.md tend to be ignored.
   3. A reviewer starts with a clean memory and only the changed lines, so it has plenty of room to apply the standards.
   4. He splits the work in two: /implement makes it work, then /code-review reads CODING_STANDARDS.md and makes it good.
8. **Turn each mistake you see in review into an automatic rule, so you never write the same comment twice.** ([16:01](https://www.youtube.com/watch?v=Jijr_peax0g&t=961s)) <a id="summary-8"></a>
   1. He advises against general review services such as Cursor's Bugbot or CodeRabbit: they don't know the mistakes your own agents keep making.
   2. Build your own reviewer around those repeated mistakes, with short rules such as "State lives in reducers".
   3. After a human review, his /retro skill suggests new checks and standards, so your taste enters the system and the next review is quicker.
9. **One precise technical term steers an agent better than a long description, which is why learning the vocabulary still pays.** ([18:07](https://www.youtube.com/watch?v=Jijr_peax0g&t=1087s)) <a id="summary-9"></a>
   1. *Background: He calls these terms "leading words": words the agent already knows, picks up from your prompt or code and then repeats in its own reasoning.*
   2. "Likes, follows and saves are optimistic updates" replaces a paragraph about showing the change at once and undoing it if the server refuses.
   3. "Every dashboard widget sits inside its own error boundary" replaces a long text on keeping the page alive when one widget crashes.
   4. To start, have an agent read your team's old pull request comments and suggest automated checks and additions to the standards file.
