---
title: "How KV Cache Speeds Up LLMs for Faster AI Models on GPUs"
description: "Legare Kerrison, a developer advocate at Red Hat, explains why a language model slows down when many people use it at once, and how vLLM, a free open-source program for running such models, fixes it."
date: "2026-06-30"
tags: ["llm-inference-and-tokens"]
video_id: "o0gkdZBtwEg"
aliases: ["videos/o0gkdZBtwEg"]
publish: true
---

IBM Technology · 2026-06-30 · 11:14 · [Watch on YouTube](https://www.youtube.com/watch?v=o0gkdZBtwEg)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-how-kv-cache-speeds-up-llms-for-faster-ai-models.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-how-kv-cache-speeds-up-llms-for-faster-ai-models.md)

[![How KV Cache Speeds Up LLMs for Faster AI Models on GPUs](https://i.ytimg.com/vi/o0gkdZBtwEg/hqdefault.jpg)](https://www.youtube.com/watch?v=o0gkdZBtwEg)

## Özet

**Kısaca:** Red Hat'te developer advocate olan Legare Kerrison, bir dil modelinin aynı anda çok kişi kullanınca neden yavaşladığını ve bu modelleri çalıştıran ücretsiz, açık kaynaklı vLLM programının bunu nasıl çözdüğünü anlatıyor. İki temel araç var: önceki hesapları saklayıp tekrarını önleyen KV cache ve bu cache'i küçük parçalar halinde tutarak GPU belleğinin boşa gitmesini azaltan paged attention. Sonuç: asıl darboğaz bellek; belleği daha iyi kullanarak ve birkaç ayarla eldeki GPU'dan çok daha fazla verim alınabilir.

1. **Bir model çok kullanıcı altında yavaşlıyorsa sorun genellikle modelin kendisi değil, belleğin nasıl kullanıldığıdır.** ([0:00](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Dil modelleri metni token'lar, yani kelimeler veya kelime parçaları halinde okur ve yazar. Cevap üretirken o ana kadar oluşturduğu bağlamı GPU belleğinde tutar.*
   2. Tek kullanıcıda ilk token çok hızlı gelir; 10 kullanıcıda gecikme artar; 100 kullanıcıda GPU bellek kullanımı fırlar, toplam üretim düşer.
   3. Boşa giden her GPU döngüsü para demektir; bu yüzden bağlamı saklama ve geri okuma biçimini düzeltmek hem beklemeyi hem maliyeti azaltır.
2. **Her cevabın sınırı farklı iki aşaması vardır: prompt'u okumayı işlem gücü, cevabı yazmayı ise bellek sınırlar.** ([1:21](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=81s)) <a id="ozet-2"></a>
   1. İlk token'dan önceki bekleme, prefill denen okuma aşamasıdır: çıktı başlamadan önce prompt'un tamamı modelin bütün katmanlarından geçmek zorundadır.
   2. Yazma aşamasına decode denir: sistem her yeni token için o kullanıcının giderek büyüyen bağlamını GPU belleğinden yeniden okur.
   3. Bellek doluysa, parça parça boşluklara bölünmüşse veya içindekiler yeniden hesaplanıyorsa kullanıcı bunu gecikme olarak hisseder.
3. **Önceki token'ların hesapları saklanınca modelin yalnızca en yeni token için hesap yapması yeterli olur.** ([2:53](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=173s)) <a id="ozet-3"></a>
   1. *Arka plan: Model her token için üç şey hesaplar: query ("benim için ne önemli?" sorusu) ile diğer token'lar adına bu soruyu cevaplayan key ve value. Metin token token üretilir ve her yeni token öncekilerin hepsine bakar.*
   2. Cache olmazsa 1.000. token için model, önceki 999 token'ın key ve value değerlerini baştan hesaplamak zorunda kalır.
   3. KV cache bu key ve value'ları saklar; yeni token yalnızca kendi üç değerini hesaplar, gerisini hazır bulur.
   4. Bedeli, daha az hesap karşılığında daha çok bellektir; uzun metinlerde buna değer, ama darboğaz artık bellek olur.
4. **Eski sistemler her istek için olası en büyük alanı ayırdığından, KV cache'e kalan belleğin %60-80'ini boşa harcar.** ([4:20](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=260s)) <a id="ozet-4"></a>
   1. *Arka plan: Modelin ağırlıkları, öğrendiği sayılardır ve sürekli GPU belleğinde durmaları gerekir. Bütün aktif kullanıcıların KV cache'i ancak geriye kalan alana sığar.*
   2. Örnek: 13 milyar parametreli bir modelin ağırlıkları 40 GB'lık kartın yaklaşık 26 GB'ını kaplar; daha ilk kullanıcı gelmeden belleğin %65'i dolmuştur.
   3. Her isteğe 2.048 token'lık kesintisiz bir blok ayrılır; 200 token girip 300 token çıkarsa yaklaşık 1.500'lük yer boş ama kilitli kalır.
   4. İki kayıp daha var: yeni isteğin sığamayacağı kadar dağınık boşluklar ve her istek için yeniden saklanan aynı system prompt (uygulamanın sabit talimatları).
5. **Paged attention, cache'i belleğin herhangi bir yerinde durabilen ve yalnızca gerektiğinde ayrılan küçük parçalara bölerek bu israfı ortadan kaldırır.** ([6:55](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=415s)) <a id="ozet-5"></a>
   1. *Arka plan: İşletim sistemleri bunu bilgisayarın normal belleğinde zaten yapar: belleği sabit boyutlu küçük sayfalara böler, program da sayfalarının dağınık durduğunu fark etmez.*
   2. Her sayfa varsayılan olarak 16 token tutar; böylece kısa bir cevap tam boy bir blok yerine yalnızca birkaç sayfa kullanır.
   3. Küçük bir eşleme tablosu, modelin gördüğü sırayı GPU belleğindeki gerçek yerlere bağlar; bu yüzden sayfaların yan yana olması gerekmez.
   4. Ağırlıklar yine %65 yer kaplar, ama kalan %35'in neredeyse tamamı istekler için kullanılabilir hale gelir.
6. **Üç vLLM ayarı aynı GPU'dan daha fazla verim alır: cache'e daha çok bellek vermek, ortak prompt başlangıçlarını yeniden kullanmak ve uzun prompt'ları parça parça işlemek.** ([7:50](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=470s)) <a id="ozet-6"></a>
   1. --gpu-memory-utilization cache'in bellek payını belirler (varsayılan 0.9): düzenli trafikte 0.95, ani yükte bellek hatası çıkarsa 0.8 deneyin; önce açık kaynaklı GuideLLM ile ölçün.
   2. --enable-prefix-caching ortak system prompt'u bir kez saklar; sohbet, kodlama agent'ı ve belge arayan uygulamalarda %75-95 yeniden kullanım yaygındır, ilk token çok daha erken gelir.
   3. --enable-chunked-prefill süren cevaplara öncelik vererek uzun prompt'ların onları takıltmasını önler; bazı sistemlerde verim %50 arttı. Yanında max_num_batched_tokens değerini 2048'in üstüne çıkarın.
7. **Hızlı cevap toplam üretimden daha önemliyse, sonraki token'ları küçük bir modele tahmin ettirip büyük modele kontrol ettirin.** ([9:37](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=577s)) <a id="ozet-7"></a>
   1. *Arka plan: Buna speculative decoding denir. İşe yarar, çünkü yazma aşamasında GPU belleği beklerken işlem gücünün bir kısmı boşta kalır.*
   2. Büyük model tahmin edilen birkaç token'ı tek geçişte kontrol edip yanlışları düzeltir; kalite, tek başına çalıştığındakiyle aynıdır.
   3. Aynı anda çok fazla kullanıcı varsa kazanç azalır, çünkü GPU zaten meşguldür.
   4. Yapılandırılmış veya tekrarlı metinlerde --speculative-model ngram tahminleri ek maliyet olmadan yapar.

## Summary

**In short:** Legare Kerrison, a developer advocate at Red Hat, explains why a language model slows down when many people use it at once, and how vLLM, a free open-source program for running such models, fixes it. The two main tools are the KV cache, which saves earlier calculations so they are not repeated, and paged attention, which stores that cache in small pieces so little GPU memory is wasted. The conclusion: memory is the real bottleneck, so better memory use and a few settings get much more out of a GPU you already have.

1. **When a model gets slow under many users, the cause is usually how memory is used, not the model itself.** ([0:00](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=0s)) <a id="summary-1"></a>
   1. *Background: A language model reads and writes text in tokens, which are words or pieces of words. While answering, it keeps the context it has built so far in the GPU's memory.*
   2. With one user the first token comes very fast; at 10 users the delay grows; at 100, GPU memory use spikes and total output drops.
   3. Every wasted GPU cycle costs money, so fixing how context is stored and fetched cuts both waiting time and cost.
2. **Every answer has two phases with different limits: reading the prompt is limited by computing power, and writing the answer is limited by memory.** ([1:21](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=81s)) <a id="summary-2"></a>
   1. The wait before the first token is the reading phase, called prefill: the whole prompt must pass through every layer of the model before any output.
   2. The writing phase is called decode: for each new token, the system fetches that user's growing context from GPU memory again.
   3. If that memory is full, broken into scattered gaps, or its contents must be recalculated, users feel it as delay.
3. **Saving the calculations for earlier tokens means the model only has to do new work for the newest one.** ([2:53](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=173s)) <a id="summary-3"></a>
   1. *Background: For each token the model computes three things: a query ("what is relevant to me?"), and a key and a value, which answer that question for other tokens. Text is produced one token at a time, and each new token looks back at all earlier ones.*
   2. Without a cache, the 1,000th token forces the model to recompute the keys and values of all 999 tokens before it.
   3. The KV cache stores those keys and values, so a new token computes only its own three and then looks up the rest.
   4. The price is extra memory in exchange for less computing, which pays off for long texts but makes memory the bottleneck.
4. **Older systems waste 60 to 80% of the memory meant for the KV cache, because they reserve the maximum possible space for every request.** ([4:20](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=260s)) <a id="summary-4"></a>
   1. *Background: A model's weights are its learned numbers, and they must sit in GPU memory all the time. Only what is left over can hold the KV cache of all active users.*
   2. Example: the weights of a 13-billion-parameter model take about 26 GB of a 40 GB card, so 65% is gone before the first user arrives.
   3. Each request gets one unbroken block for 2,048 tokens; if it uses 200 in and 300 out, about 1,500 stay empty and locked.
   4. Two more losses: free gaps too scattered to fit a new request, and the same system prompt (the app's fixed instructions) stored again for every request.
5. **Paged attention removes this waste by cutting the cache into small pieces that can sit anywhere in memory and are handed out only when needed.** ([6:55](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=415s)) <a id="summary-5"></a>
   1. *Background: Operating systems already do this with a computer's ordinary memory: they split it into small fixed-size pages, and a program never notices that its pages are scattered.*
   2. Each page holds 16 tokens by default, so a short answer takes only a few pages instead of a full-size block.
   3. A small lookup table links the order the model sees to the real places in GPU memory, so pages need not be side by side.
   4. The weights still take 65%, but nearly all of the remaining 35% becomes usable for serving requests.
6. **Three vLLM settings get more from the same GPU: give the cache more memory, reuse shared prompt beginnings, and process long prompts in pieces.** ([7:50](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=470s)) <a id="summary-6"></a>
   1. --gpu-memory-utilization sets the cache's share of memory (default 0.9): try 0.95 for steady traffic, 0.8 if bursts cause out-of-memory errors, and benchmark first with the open-source tool GuideLLM.
   2. --enable-prefix-caching stores a shared system prompt once; chats, coding agents and document-search apps often reuse 75 to 95%, so the first token comes much sooner.
   3. --enable-chunked-prefill stops long prompts from making other users' answers stutter, by serving running answers first; some deployments gained 50% throughput. Set max_num_batched_tokens above 2048 with it.
7. **If fast replies matter more than total output, let a small model guess the next tokens and a large model check them.** ([9:37](https://www.youtube.com/watch?v=o0gkdZBtwEg&t=577s)) <a id="summary-7"></a>
   1. *Background: This is called speculative decoding. It works because the GPU has idle computing power while it waits for memory during the writing phase.*
   2. The large model checks several guessed tokens in one pass and corrects the wrong ones, so quality is the same as running it alone.
   3. With very many simultaneous users the gain shrinks, because the GPU is already busy.
   4. For structured or repetitive text, --speculative-model ngram makes the guesses at no extra cost.
