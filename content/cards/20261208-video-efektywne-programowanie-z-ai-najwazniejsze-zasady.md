---
title: "Efektywne programowanie z AI: najważniejsze zasady"
description: "Olaf Sulich, a Polish developer who no longer writes code by hand, shares the rules that have held up over his three years of coding with AI agents."
date: "2026-03-30"
tags: ["context-engineering"]
video_id: "4RZc8uXeqYA"
aliases: ["videos/4RZc8uXeqYA"]
publish: true
---

Olaf Sulich · 2026-03-30 · 11:07 · [Watch on YouTube](https://www.youtube.com/watch?v=4RZc8uXeqYA)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-efektywne-programowanie-z-ai-najwazniejsze-zasady.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-efektywne-programowanie-z-ai-najwazniejsze-zasady.md)

[![Efektywne programowanie z AI: najważniejsze zasady](https://i.ytimg.com/vi/4RZc8uXeqYA/hqdefault.jpg)](https://www.youtube.com/watch?v=4RZc8uXeqYA)

## Özet

**Kısaca:** Artık elle kod yazmayan Polonyalı geliştirici Olaf Sulich, AI agent'larla kod yazdığı üç yılda geçerliliğini koruyan kuralları anlatıyor. Ana fikri şu: Sonucu modelden çok context window, yani modelin aynı anda işleyebildiği sınırlı metin miktarı belirliyor; bu alanı kabaca yarısından fazla doldurmamak ve içine yalnızca gerekli bilgiyi koymak gerekiyor. Bunu, tek bir özelliği araştırma, plan ve uygulama aşamalarına bölüp bulguları bir dosyayla temiz bir konuşmaya taşıyarak gösteriyor.

1. **Context window'u nasıl yönettiğin, hangi modeli seçtiğinden daha önemli; çünkü kötü yönetildiğinde en iyi model bile birkaç kat daha zayıf sonuç verebiliyor.** ([0:38](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=38s)) <a id="ozet-1"></a>
   1. *Arka plan: Context window, modelin kısa süreli belleği gibi çalışır. Hem senin yazdıklarını hem modelin cevaplarını tutar ve token (küçük metin parçaları) ile ölçülür.*
   2. Senin yazmadığın şeyler de burayı doldurur: aracın yerleşik talimatları, agent'ın okuduğu dosyalar, araç çağrıları ve skill'ler (tekrar kullanılabilen talimat dosyaları).
   3. Çok sayıda kural veya MCP sunucusu (dış araçlara bağlantılar) daha soru sormadan boş alanı daraltabilir; birçok kodlama aracında bunu görebilirsin.
   4. Kurallar belirli bir araca değil sürece dair; bu yüzden küçük yan projelerde de büyük üretim sistemlerinde de her kodlama agent'ıyla işe yarıyor.
2. **Dev bir context window sorunu çözmüyor; çünkü araştırmalara göre modeller uzun girdiyi dengesiz kullanıyor ve girdi büyüdükçe kötüleşiyor.** ([2:42](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=162s)) <a id="ozet-2"></a>
   1. *Arka plan: Yeni modeller 1 milyon token'a kadar girdi kabul ediyor; bu da istediğin kadar ekleyebilirsin izlenimi veriyor. İki araştırma, modellerin uzun girdiyi gerçekte ne kadar iyi kullandığını ölçtü.*
   2. 2023 tarihli Lost in the Middle araştırması cevabın girdideki yerini değiştirdi: Modeller en iyi sonucu cevap başa veya sona yakınken, en kötüsünü ortadayken verdi.
   3. En kötü durumda GPT-3.5-Turbo, 20 veya 30 belgeyle, hiç belge verilmeden aldığı %56,1'in bile altında kaldı.
   4. 2025'te Chroma şirketi 18 modele basit görevler verip yalnızca çevredeki metin miktarını değiştirdi: Metin uzadıkça başarı düştü, inandırıcı ama yanlış bilgiler modelleri kolayca yanılttı.
3. **Context window'un kabaca yarısını aşmamaya çalış; çünkü o noktadan sonra modelin performansı belirgin biçimde düşüyor.** ([3:38](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=218s)) <a id="ozet-3"></a>
   1. *Arka plan: Geliştiriciler bu noktadan önceki kısma "smart zone", sonrasına "dumb zone" diyor. Sınır kesin değil; videodaki şema onu %40-60 arasında gösteriyor.*
   2. GPT-5.4'te düşüş daha da erken gelebiliyor: Bir uzun bağlam testinde 128.000-256.000 token'da %79,3 alırken 256.000-512.000'de %57,5'e, sonrasında %36,6'ya indi.
   3. Araç çağrıları, skill'ler ve MCP bağlantıları alanı baştan doldurursa asıl işin çoğu bu zayıf bölgede yapılır.
4. **Konuşma fazla dolduğunda önemli bulguları bir dosyaya kaydettir, sonra bu dosyayı ekleyerek yeni bir konuşma başlat.** ([5:06](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=306s)) <a id="ozet-4"></a>
   1. *Arka plan: Uygulamanın bilmediğin bir bölümünü incelemek, sonraki adımlar bir yana, daha analiz bitmeden alanın verimli yarısını tüketebilir.*
   2. Örneğin Markdown biçimindeki bu dosya, konuşmanın kısaltılmış hâli ya da yalnızca temel sonuçları olabilir; böylece işe temiz bir pencereyle devam edersin.
   3. Bağlamı aktarmanın başka yolları da var: subagent'lar (kendi ayrı penceresi olan yardımcı agent'lar) veya bazen koddaki basit bir yorum.
   4. Araçların yerleşik otomatik sıkıştırmasından kaçınıyor; çünkü bu, kontrolü ve toplanan verilerle çalışmaya devam etme imkânını elinden alıyor.
5. **Agent'a verdiğin bilginin niteliği de miktarı kadar önemli; bu yüzden kontrolü bırakma, net ol ve her seferinde tek bir iş ver.** ([6:49](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=409s)) <a id="ozet-5"></a>
   1. *Arka plan: Yanlış ya da eksik bilgi, sonucu birkaç adım sonra bile bozabilir.*
   2. Üretilen belge ve kodu körü körüne kabul etmek yerine takip et; bilmediğin bir teknolojide bile genel resme hâkim olmak, sonradan belirli noktaları sormanı sağlar.
   3. Ne istediğini ne kadar net söylersen agent'ın sapacağı alan o kadar daralır; onu ancak keşif yaparken veya henüz kararsızken serbest bırak.
   4. Sorumlulukları karıştırma, modüller arasında atlama: Kodu genellikle bir konuşmada analiz ediyor, değişikliği yeni bir konuşmada uyguluyor.
6. **Bir özelliğe yalnızca araştırmayla başla: Agent'a hâlihazırda ne olduğunu yazdır, devam etmeden önce de o dosyayı oku.** ([8:11](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=491s)) <a id="ozet-6"></a>
   1. *Arka plan: Demoda, zamanlanmış işleri izleyen örnek uygulaması Cronpilot'ta yarım kalmış ekip daveti özelliği tamamlanıyor. Research, Plan, Implement (araştır, planla, uygula) yönteminin sadeleştirilmiş hâli izleniyor.*
   2. Üç subagent paralel çalışıyor ve her birinin tek sorusu var: hangi davet kodu mevcut, hangi sistemlere bağlanıyor, hangi kod kalıpları izlenmeli.
   3. Prompt onlardan eleştirmeden ve iyileştirme önermeden sadece var olanı anlatmalarını, her bulguda tam dosya yolu ve satır numarası vermelerini istiyor.
   4. Her subagent yaklaşık 48.000-64.000 token harcadı; buna rağmen ana konuşma %20 civarında kaldı ve sonunda sekiz açık soru bulunan 517 satırlık bir dosya çıktı.
7. **Ardından konuşmayı temizle ve araştırma dosyasını küçük fazlardan oluşan bir plana dönüştür; böylece her adım az bağlam kullanır ve her değişikliği yapılmadan önce görürsün.** ([9:15](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=555s)) <a id="ozet-7"></a>
   1. Planlama prompt'u agent'tan kodu yeniden taramak yerine araştırma dosyasına dayanmasını ve kapsam dışı kalanları listelemesini istiyor.
   2. Ortaya beş faz çıkıyor: veritabanı, ortak tipler, API, e-posta ve frontend; her birinde net değişiklikler, otomatik ve elle yapılacak kontroller ve doğrulama molası var.
   3. Sonra faz faz uygulayıp biteni işaretleyebilirsin; video hazır planı gösteriyor ama kodlama aşamasını göstermiyor.
8. **Agent'lara hiç hata yapmayan programcılar gibi davranma; onları ne kadar sıkı kontrol edeceğini de işe göre ayarla.** ([10:31](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=631s)) <a id="ozet-8"></a>
   1. Kendisi de her zaman tüm süreci uygulamıyor: Bazen agent'ı tamamen serbest bırakıyor, bazen de yalnızca tek bir dosyayı ve yapılacak net değişikliği gösteriyor.

## Summary

**In short:** Olaf Sulich, a Polish developer who no longer writes code by hand, shares the rules that have held up over his three years of coding with AI agents. His main point is that results depend less on the model than on its context window, the limited amount of text it can take in at once: keep it under about half full and put only relevant information in it. He shows this by splitting one feature into research, plan and implementation, with a saved file carrying the findings into a fresh conversation.

1. **How you manage the context window matters more than which model you pick, because even the best model can give results several times worse when it is managed badly.** ([0:38](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=38s)) <a id="summary-1"></a>
   1. *Background: The context window works like the model's short-term memory. It holds both what you write and what the model answers, measured in tokens (small pieces of text).*
   2. It also fills with things you don't type: the tool's built-in instructions, files the agent reads, tool calls and skills (reusable instruction files).
   3. Many rules or MCP servers (connections to outside tools) can shrink the free space before you ask anything; many coding tools let you check this.
   4. These rules are about process, not a specific tool, so they work with any coding agent, on side projects and large production systems alike.
2. **A huge context window does not solve the problem, because studies show that models use long input unevenly and get worse as it grows.** ([2:42](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=162s)) <a id="summary-2"></a>
   1. *Background: Newer models accept up to 1 million tokens, which suggests you can simply keep adding. Two studies tested how well models really use long input.*
   2. A 2023 study, Lost in the Middle, moved the answer around within the input: models did best when it was near the start or end, worst in the middle.
   3. In its worst case, GPT-3.5-Turbo scored lower with 20 or 30 documents than the 56.1% it got with no documents at all.
   4. In 2025 the company Chroma gave 18 models simple tasks and changed only the amount of surrounding text: results fell with length, and plausible but wrong information easily misled them.
3. **Try to stay below roughly half of the context window, because beyond that point the model's performance drops noticeably.** ([3:38](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=218s)) <a id="summary-3"></a>
   1. *Background: Developers call the part before this point the "smart zone" and the part after it the "dumb zone". The border is not fixed; the video's diagram puts it at 40-60%.*
   2. GPT-5.4 can weaken even earlier: on a long-context test it scored 79.3% at 128,000-256,000 tokens, but 57.5% at 256,000-512,000 and 36.6% beyond that.
   3. If tool calls, skills and MCP connections fill the window early, most of the real work happens in the weak part.
4. **When a conversation gets too full, have its key findings saved to a file, then start a new conversation with that file attached.** ([5:06](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=306s)) <a id="summary-4"></a>
   1. *Background: Analysing an unfamiliar part of an app can use up the good half of the window before the analysis is finished, let alone the later steps.*
   2. The file, for example in Markdown, can be a shortened version of the whole talk or only its key conclusions, so work continues with a clean window.
   3. Context can also be passed on through subagents (helper agents with their own separate window), or sometimes just a comment in the code.
   4. He avoids the tools' built-in automatic compression, because it takes away his control and the chance to keep working with the collected data.
5. **The quality of what you give the agent matters as much as the amount, so stay in control, be precise and give it one thing at a time.** ([6:49](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=409s)) <a id="summary-5"></a>
   1. *Background: Wrong or missing information can spoil the result even several steps later.*
   2. Keep up with the documents and code it produces instead of accepting everything blindly; even with unfamiliar technology, a general understanding lets you ask about specific parts later.
   3. The more exactly you say what you want, the less room the agent has to wander; leave it loose only when exploring or still undecided.
   4. Don't mix responsibilities or jump between modules: he usually analyses code in one conversation and implements the change in a new one.
6. **Start a feature with research only: have the agent write down what already exists, then read that file before going further.** ([8:11](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=491s)) <a id="summary-6"></a>
   1. *Background: The demo finishes a half-built team invitation feature in Cronpilot, his sample app that monitors scheduled jobs. It follows a simplified version of a method called Research, Plan, Implement.*
   2. Three subagents work in parallel, each with one question: what invite code exists, which systems it connects to, and which code patterns to follow.
   3. The prompt tells them to describe, not criticise or improve, and to give exact file paths and line numbers for every finding.
   4. Each subagent used about 48,000-64,000 tokens, yet the main conversation stayed near 20% full and produced a 517-line file ending with eight open questions.
7. **Next, clear the conversation and turn the research file into a plan of small phases, so each step uses little context and you see every change before it is made.** ([9:15](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=555s)) <a id="summary-7"></a>
   1. The planning prompt tells the agent to rely on the research file instead of exploring the code again, and to list what is out of scope.
   2. The result has five phases: database, shared types, API, email and frontend, each with exact changes, automatic and manual checks, and a pause for verification.
   3. You then implement phase by phase and can mark what is done; the video shows the finished plan but not the coding itself.
8. **Don't treat agents as programmers who never make mistakes, and match how tightly you control them to the task.** ([10:31](https://www.youtube.com/watch?v=4RZc8uXeqYA&t=631s)) <a id="summary-8"></a>
   1. He doesn't always use the full process: sometimes he lets the agent run freely, and sometimes he just points to one file and one exact change.
