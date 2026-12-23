---
title: "What Is LLM Inference? How AI Models Generate Responses"
description: "Grace Ableidinger, a developer advocate at Red Hat, follows one message through an AI language model, from the prompt to the reply."
date: "2026-10-22"
tags: ["llm-inference-and-tokens"]
video_id: "615-yWyS1n0"
aliases: ["videos/615-yWyS1n0"]
publish: true
---

IBM Technology · 2026-10-22 · 7:45 · [Watch on YouTube](https://www.youtube.com/watch?v=615-yWyS1n0)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-what-is-llm-inference-how-ai-models-generate.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-what-is-llm-inference-how-ai-models-generate.md)

[![What Is LLM Inference? How AI Models Generate Responses](https://i.ytimg.com/vi/615-yWyS1n0/hqdefault.jpg)](https://www.youtube.com/watch?v=615-yWyS1n0)

## Özet

**Kısaca:** Red Hat'te developer advocate olan Grace Ableidinger, bir mesajın yapay zekâ dil modelindeki yolculuğunu prompt'tan cevaba kadar izliyor. Eğitilmiş bir modeli çalıştırıp cevap almaya inference deniyor; her istekte tekrarlandığı için zamanla genellikle eğitimden daha pahalıya geliyor. Hızlı ve ucuz cevap, GPU'ları (grafik işlemcileri) boş bırakmamaya ve sınırları farklı iki adıma bağlı: prompt'u okumak ham işlem gücü, cevabı yazmak hızlı bellek istiyor.

1. **Bir modeli çalıştırmak genellikle onu eğitmekten daha pahalıya gelir, çünkü eğitim bir kez, çalıştırma ise her mesajda yapılır.** ([0:00](https://www.youtube.com/watch?v=615-yWyS1n0&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Eğitilmiş model, eğitim sırasında bilgiyi temsil edecek şekilde ayarlanmış büyük bir sayı yığınından ibarettir; bu sayılara ağırlık (weight) denir. Yeni bir girdiyle çalıştırılana kadar hiçbir şey yapmaz.*
   2. Önde gelen bir modeli eğitmek yüz milyonlarca dolar tutabilir ve aylar sürebilir, ama ortaya çıkan şey bellekte öylece durur.
   3. Inference, bu sayıları yeni bir girdiyle çalıştırıp çıktı üretir: Fransa'nın başkentini sorarsınız, "Paris" cevabını verir.
   4. Maliyet her istekte yeniden doğduğu için modelleri verimli sunmak zamanla daha da önem kazanır.
2. **Modeli özel bir yazılım sunar; bu yazılımla çalışırken metniniz önce numaralı küçük parçalara çevrilir ve prompt'un fiyatını bu parçaların sayısı belirler.** ([1:15](https://www.youtube.com/watch?v=615-yWyS1n0&t=75s)) <a id="ozet-2"></a>
   1. *Arka plan: Bu yazılıma inference engine denir; vLLM, Ollama ve llama.cpp bunlara örnektir. İstekleri sıraya koyar, GPU'ları yönetir ve hangi işlerin birlikte işleneceğine karar verir.*
   2. Çoğu engine, istekleri OpenAI API'siyle aynı biçimde kabul eder; böylece bir uygulama, kodu yeniden yazılmadan başka bir modele geçebilir.
   3. Tokenization metni token'lara (kelime, kelime parçası veya noktalama) böler ve her birine rastgele bir numara verir, çünkü model yalnızca bu numaraları görür.
   4. Bu adım neredeyse hiç işlem gücü istemez ama ücret token başına alınır; daha geniş kelime dağarcığı prompt'taki token sayısını azaltır, eğitimdeki hesap yükünü artırır.
3. **İstekler gruplar hâlinde işlenir ve bitenin yerini hemen yenisi alır; böylece pahalı işlemciler neredeyse hiç boş kalmaz.** ([2:59](https://www.youtube.com/watch?v=615-yWyS1n0&t=179s)) <a id="ozet-3"></a>
   1. *Arka plan: Donanım genellikle bir veri merkezindedir. İstek önce, GPU'ları kullanma hakkınız olduğunu gösteren bir API anahtarı veya token ile doğrulanır.*
   2. Router, prompt'un uzunluğuna ve içeriğine bakıp onu o anda müsait olan en uygun donanıma yönlendirir.
   3. İstekleri tek tek işlemek, sanayi tipi fırında her seferinde tek bir çörek pişirmeye benzer: GPU kapasitesi boşa gider, karşılanan istek sayısı düşer.
   4. İstekler farklı sürelerde bittiği için continuous batching'de scheduler, bütün grubu beklemeden boşalan yeri hemen doldurur.
4. **Model önce prompt'un tamamını bir kerede okur, sonra cevabı küçük parçalar hâlinde tek tek yazar; bu iki adımı donanımın farklı kısımları yavaşlatır.** ([4:23](https://www.youtube.com/watch?v=615-yWyS1n0&t=263s)) <a id="ozet-4"></a>
   1. *Arka plan: Okuma adımına prefill, yazma adımına decode denir. Prefill, o ana kadar okunan her şeyin belleği olan KV (key-value) cache'i oluşturur; decode da sürekli ona geri bakar.*
   2. Bu cache olmasaydı model her yeni token için bütün konuşmayı baştan işlerdi ve uzun sohbetler aşırı yavaşlardı.
   3. Decode'da model, dağarcığındaki her token'a bir olasılık verir; örneğin "Visit the" sonrasında "Parthenon" 0,5, "drugstore" 0,001 alır. Biri seçilip eklenir ve süreç tekrarlanır.
   4. Prefill çok sayıda paralel hesap yaptığı için onu ham işlem gücü sınırlar; decode her adımda cache'i yeniden okuduğu için onu verinin bellekten çıkma hızı sınırlar.
5. **İki bekleme süresi, yani cevabın ilk parçasından önceki ve sonraki parçaların arasındaki süre, hangi adımın yavaş olduğunu gösterir.** ([6:21](https://www.youtube.com/watch?v=615-yWyS1n0&t=381s)) <a id="ozet-5"></a>
   1. *Arka plan: Bu iki sayı, bir modelin latency'si, yani kullanıcının hissettiği gecikme denince kastedilen şeyin büyük kısmını oluşturur.*
   2. Time to first token (TTFT), kullanıcının cevabın başlaması için ne kadar beklediğidir; dolayısıyla esas olarak prefill'in süresini gösterir.
   3. Inter-token latency (ITL), bir token ile sonraki arasındaki süredir; dolayısıyla her decode adımının ne kadar sürdüğünü gösterir.

## Summary

**In short:** Grace Ableidinger, a developer advocate at Red Hat, follows one message through an AI language model, from the prompt to the reply. Running a trained model to get an answer is called inference, and it usually costs more over time than training because it happens on every request. Fast, cheap replies depend on keeping the graphics chips (GPUs) busy and on two steps with different limits: reading the prompt needs raw computing power, writing the answer needs fast memory.

1. **Running a model usually ends up costing more than training it, because training happens once and running happens on every message.** ([0:00](https://www.youtube.com/watch?v=615-yWyS1n0&t=0s)) <a id="summary-1"></a>
   1. *Background: A trained model is only a large set of numbers, called weights, that were tuned during training to represent information. It does nothing until it is run on new input.*
   2. Training a leading model can cost hundreds of millions of dollars and take months, but the result just sits in memory.
   3. Inference runs those numbers against new input to get an output: ask for the capital of France and it returns "Paris".
   4. Because the cost returns with each request, serving models efficiently matters more as time goes on.
2. **Special software serves the model, and it first turns your text into small numbered pieces, whose count sets the price of your prompt.** ([1:15](https://www.youtube.com/watch?v=615-yWyS1n0&t=75s)) <a id="summary-2"></a>
   1. *Background: The software is called an inference engine; vLLM, Ollama and llama.cpp are examples. It schedules requests, manages the GPUs and decides which work to process together.*
   2. Most engines accept requests in the same format as OpenAI's API, so an app can switch models without code being rewritten.
   3. Tokenization splits text into tokens (words, word pieces or punctuation) and gives each an arbitrary ID, because the model only ever sees those IDs.
   4. This step needs almost no computing power, but billing is per token; a larger vocabulary means fewer tokens per prompt but more computation in training.
3. **Requests are processed in groups, and a new one takes the place of each finished one, so the expensive chips are almost never idle.** ([2:59](https://www.youtube.com/watch?v=615-yWyS1n0&t=179s)) <a id="summary-3"></a>
   1. *Background: The hardware usually sits in a data center. A request is first checked with an API key or token that proves you may use the GPUs.*
   2. A router looks at the prompt's length and content and sends it to the available hardware that suits it best at that moment.
   3. Handling requests one by one would be like baking a single pastry at a time in an industrial oven: it wastes GPU capacity and cuts how many requests get served.
   4. Requests take different amounts of time, so with continuous batching a scheduler fills each freed slot at once instead of waiting for the whole group.
4. **The model first reads the whole prompt at once, then writes the answer one small piece at a time, and each step is slowed by a different part of the hardware.** ([4:23](https://www.youtube.com/watch?v=615-yWyS1n0&t=263s)) <a id="summary-4"></a>
   1. *Background: The reading step is called prefill and the writing step decode. Prefill builds the KV (key-value) cache, a running memory of everything read so far, and decode keeps looking back at it.*
   2. Without that cache the model would reprocess the entire conversation for every new token, so long chats would become dramatically slower.
   3. In decode the model gives every token in its vocabulary a probability, for example "Parthenon" 0.5 and "drugstore" 0.001 after "Visit the"; one is picked, added, and the process repeats.
   4. Prefill does huge bursts of parallel math, so raw computing power limits it; decode rereads the cache at each step, so the speed of moving data out of memory limits it.
5. **Two waiting times, the one before the first piece of the answer and the one between later pieces, show which step is slow.** ([6:21](https://www.youtube.com/watch?v=615-yWyS1n0&t=381s)) <a id="summary-5"></a>
   1. *Background: Together these two numbers make up most of what people mean by a model's latency, the delay a user feels.*
   2. Time to first token (TTFT) is how long the user waits for the answer to begin, so it mostly shows how long prefill takes.
   3. Inter-token latency (ITL) is the gap between one token and the next, so it shows how long each decode step takes.
