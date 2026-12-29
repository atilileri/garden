---
title: "Akıl Yürütme: Doğal ve Yapay"
description: "Immanuel Tolstoyevski, host of the Turkish show Fularsız Entellik, uses classic logic puzzles to ask whether AI models really reason, and picks apart a much-discussed Apple paper that says they don't."
date: "2025-07-08"
tags: ["benchmarks", "generalization", "llm-inference-and-tokens", "logic-puzzles", "reasoning-models", "deepseek"]
publish: true
---

Fularsız Entellik · 2025-07-08 · 51:14 · [Listen on Spotify](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261228-audio-akil-yurutme-dogal-ve-yapay.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261228-audio-akil-yurutme-dogal-ve-yapay.md)

## Özet

**Kısaca:** Fularsız Entellik'in sunucusu Immanuel Tolstoyevski, klasik mantık bulmacaları üzerinden yapay zekanın gerçekten akıl yürütüp yürütmediğini sorguluyor ve "yürütmüyor" diyen, çok konuşulan Apple makalesini didikliyor. Vardığı sonuç: Bir testte hafızayla akıl yürütmeyi ayırmak çok zor, o yüzden düşünerek yaptığımız işlerin hangilerini yapay zekanın yeterince iyi yapabildiğini sormak daha faydalı. Bonus bölümde Çinli DeepSeek şirketinin güçlü bir modeli nasıl çok daha ucuza çıkardığı ve bunun çip üreticisi Nvidia'yı neden sarstığı anlatılıyor.

1. **Nehir geçme bulmacaları bin yılı aşkın süredir ilgi çekiyor, çünkü ağır hesap değil, tek bir yeni fikir istiyorlar.** ([0:03](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=3)) <a id="ozet-1"></a>
   1. *Arka plan: Bir kurdu, bir kuzuyu ve bir balya otu, her seferinde yalnızca birini taşıyabilen bir sandalla karşıya geçirmeniz gerekiyor. Başıboş kalınca kurt kuzuyu, kuzu da otu yiyor.*
   2. Kilit fikir, sandalın dönüşte de yük taşıyabilmesi: Kuzuyu götür, kurdu götür, kuzuyu geri getir, otu götür, sonra dönüp kuzuyu al.
   3. Bulmacaların kaynağı, 8. yüzyılda Charlemagne'ın sarayındaki bir İngiliz rahibin çocukların aklını çalıştırmak için hazırladığı 53 soru.
   4. Cevabı verilmeyen daha zor hali: Üç misyoner, üç yamyam, iki kişilik sandal; misyonerler hiçbir kıyıda azınlıkta kalmayacaksa en az kaç sefer gerekir?

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-7): Find example puzzles for Ridelz, starting with the five in a Fularsız Entellik podcast episode on reasoning

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-12): Look for more puzzles in "Problems to Sharpen the Young", an 8th-century Latin collection of 53
2. **Sohbet botları bir yıl önce bu bulmacaları çözemiyordu; yeni modeller ise adım adım, sesli düşünerek çözüyor.** ([4:30](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=270)) <a id="ozet-2"></a>
   1. *Arka plan: Dil modelleri bir sonraki kelimeyi tahmin ederek yazar. Yeni "akıl yürütme" modelleri ise cevap vermeden önce düşüncelerini yazıya dökecek şekilde eğitiliyor.*
   2. Eski modeller ezberindeki çözümle başlıyor, ama yanlış tahmin edilen tek bir kelime devamını tamamen yoldan çıkarıyordu.
   3. Sandalın herkesi birden taşıyabildiği söylenince insanlar hemen uyum sağlıyor, eski modeller ise bildikleri kalıbı sürdürüyordu.
   4. Yeni modeller amacı ve kuralları tekrarlıyor, deniyor, olmazsa geri dönüyor; Apple araştırmacılarına göreyse bu yalnızca ileri düzey örüntü tanıma.
3. **Bazı problemler kuralları sabırla izleyince çözülür, bazıları ise ancak yeni bir açıdan bakınca; o içgörü bir kez gelince sonraki bulmaca da kolaylaşır.** ([6:14](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=374)) <a id="ozet-3"></a>
   1. *Arka plan: Dört kişi karanlıkta, aynı anda en fazla iki kişi taşıyan çürük bir köprüden geçecek. Tek meşale 15 dakika yanıyor; kişiler köprüyü 1, 2, 5 ve 8 dakikada geçiyor.*
   2. İlk akla gelen plan, en hızlının herkese tek tek eşlik etmesi; ama iki dönüş yüzünden 17 dakika tutuyor.
   3. Çözüm tam 15 dakika: 1 ile 2 geçer, 1 döner, 5 ile 8 geçer, 2 döner, 1 ile 2 tekrar geçer.
   4. Fikir misyoner bulmacasındakiyle aynı: Meşale de sandal gibi el değiştirebilir, insanlar aynı yolu iki kez yürüyebilir.

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-7): Find example puzzles for Ridelz, starting with the five in a Fularsız Entellik podcast episode on reasoning

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-9): Put puzzles that share one idea in a row and tell the child they belong together, so solving one helps with the next
4. **Basit programlar kuralları net bulmacaları izin verilen hamleleri tarayarak çözer; insan ise aslında kimsenin koymadığı sınırların dışına çıkabilir.** ([8:37](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=517)) <a id="ozet-4"></a>
   1. *Arka plan: Dokuz nokta bulmacasında noktalar telefon tuşları gibi 3'e 3 dizilidir. Elinizi kaldırmadan, dört düz çizgiyle hepsini birleştirmeniz gerekir.*
   2. Nehir ve köprü bulmacalarında yalnızca birkaç yüz geçerli hamle dizisi var; standart arama yöntemleri en iyisini her seferinde buluyor.
   3. Dokuz nokta ancak çizgiler karenin dışına taşarsa çözülüyor; bunu yardımsız görenlerin oranı yaklaşık %5.
   4. Noktaları kağıdın köşesine çizmek gibi ufak bir ipucu başarıyı epey artırıyor ve sonraki bulmacalarda da işe yarıyor.

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-7): Find example puzzles for Ridelz, starting with the five in a Fularsız Entellik podcast episode on reasoning

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-8): Give a small hint when a child is stuck, before showing the answer

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-11): Check every puzzle's answer with a small program, not with an AI chatbot
5. **Sohbet botları yaklaşımlarını artık etkileyici biçimde açıklıyor, ama hâlâ kendinden emin yanlış cevaplar verip düzeltilince övgüye başlayabiliyorlar.** ([11:11](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=671)) <a id="ozet-5"></a>
   1. *Arka plan: Sunucu bulmacaları ChatGPT ile saatlerce konuşmuş ve dokuz noktada, noktaların dışına çıkmadan kaç farklı ilk çizgi çizilebileceğini sormuş. Kendi saydığı cevap 28.*
   2. ChatGPT güzel bir açıklamayla 16 demiş, yeni bir sohbette neredeyse aynı açıklamayla 30; Google'ın Gemini'si ise 62 civarı bir sayı vermiş.
   3. Cevaplar o kadar emin geliyormuş ki sunucu doğru sonucundan şüphelenip tekrar tekrar saymış.
   4. Sayımı adım adım gösterince bot bu kez sunucuyu ince gördüğü için övmeye başlamış.

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-11): Check every puzzle's answer with a small program, not with an AI chatbot
6. **Yapay zekanın hatırladığını mı, akıl yürüttüğünü mü anlamak zor, çünkü her iyi test kısa sürede eğitim malzemesine dönüşüyor.** ([13:37](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=817)) <a id="ozet-6"></a>
   1. *Arka plan: ARC, IQ testlerindeki şekilli sorulara benzeyen görsel bir bulmaca testi. İnsanlara kolay, yapay zeka modellerine ise çok zor geliyordu.*
   2. Modeller klasik bulmacalar hakkında binlerce metin okudu ve o kalıpları yeni bulmuş gibi sunacak şekilde eğitildi.
   3. İlk ARC testinde akıl yürütme modelleri rezalet skorlardan kısa sürede insan seviyesine çıktı.
   4. İkinci sürümde küçük insan grupları yine %100 yaparken hiçbir model %5'i pek geçemedi; demek ki eski teste göre ayarlanmışlardı.
7. **Apple araştırmacılarına göre akıl yürütme modelleri belli bir zorluğa kadar iyi gidiyor, sonra bir anda çöküp pes ediyor.** ([15:59](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=959)) <a id="ozet-7"></a>
   1. *Arka plan: "Düşünme İllüzyonu" adlı makalede zorluğu kolayca artırılabilen bulmacalar kullanılmış. Biri Hanoi Kulesi: Üç çubuktan ilkindeki diskleri tek tek sonuncuya taşıyorsunuz, büyük disk hiçbir zaman küçüğün üstüne gelemiyor.*
   2. Eklenen her disk çözümü ikiye katlıyor: 3 disk 7, 4 disk 15, 10 disk 1023 hamle.
   3. Kolay soruları tüm modeller, muhtemelen ezberden çözdü; orta zorlukta ise daha uzun düşünen akıl yürütme modelleri öne geçti.
   4. Belli bir noktadan sonra hem doğru cevaplar hem düşünme miktarı çakıldı; çözüm yolu hazır verildiğinde bile.

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-7): Find example puzzles for Ridelz, starting with the five in a Fularsız Entellik podcast episode on reasoning

   ↩ [Ridelz: logic puzzles for children](https://github.com/atilileri/memex/blob/main/buckets/ridelz.md#nugget-507918f77eb4ad19-10): Make levels by growing the same puzzle, such as adding one disc at a time
8. **Apple araştırması iddiasını kanıtlamıyor, çünkü modellere aklı başında birinin kullanacağı alan ve araçlar verilmemiş.** ([19:05](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1145)) <a id="ozet-8"></a>
   1. *Arka plan: Context window, modelin aynı anda işleyebildiği metin miktarıdır. Recursion ise büyük bir problemi, daha küçük halinin çözümünü tekrar kullanarak çözmektir.*
   2. Modellere uzun çözümleri yazacak kadar yer verilmemiş; deneyleri daha geniş alanla tekrarlayanlar daha iyi sonuç almış.
   3. Umutsuz işi bırakmak insanca: 5,5 milyarın karesini kafadan al deseler biz de bir saniyede vazgeçeriz.
   4. Kuledeki esas sınav recursion'ı fark etmek; modeller her disk sayısını çözen kodu yazabiliyor, ama araştırmacılar araç kullanımını yasaklamış.
9. **Yapay zeka gerçekten düşünüyor mu diye sormak yerine, düşünerek yaptığımız işlerin ne kadarını devralabildiğini sormak gerekir.** ([23:12](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1392)) <a id="ozet-9"></a>
   1. Akıl yürütme, zeka ve yaratıcılığın üzerinde uzlaşılmış bir tanımı yok; tartışmaların çoğu aynı kelimeye farklı anlamlar yüklenmesinden çıkıyor.
   2. Modellerin hesap ve kelime sayma hatalarıyla, hesap makinesi ve sayaç kullanmaya başlayana dek dalga geçildi; esas kıstas araçları hedefe yönelik kullanabilmek.
   3. Kontrol de otomatikleşebilir: Biri raporu yazar, diğerleri kaynakları, hukuki riskleri ve anlaşılırlığı denetler; insana denetçileri denetlemek kalır.
10. **İnsanın akıl yürütmesi farklı, çünkü yaşadıklarımız kelimeleri gerçek şeylere bağlıyor ve neyin neye yol açtığını anlamamızı sağlıyor.** ([26:31](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1591)) <a id="ozet-10"></a>
    1. *Arka plan: Dil modelleri kelimeleri ve kavramları uzun sayı dizileri olarak tutar ve bu sayılar arasındaki ilişkileri öğrenir.*
    2. Model "düşmek" ile "yükselmek" arasındaki ilişkiyi biliyor, ama düşmenin korkusunu ve acısını hiç yaşamadığı için kavramlarının çapası yok.
    3. Battaniye satışlarıyla kar tatilleri birlikte artıyorsa sebebin kış olduğunu biliriz; modele göre biri diğerine yol açıyor olabilir.
    4. Arşimet altın tacı taşırdığı suyla sınayabildi, çünkü cisimlerin ve suyun davranışını tanıyordu; duyuları olan robotlar da bu bağları öğrenebilir.
11. **DeepSeek'in temel modeli en iyilere yakın kalırken çok daha ucuza çalışıyor, çünkü kaliteyi pek etkilemeyen işlemleri kısıyor.** ([32:09](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1929)) <a id="ozet-11"></a>
    1. *Arka plan: DeepSeek, yapay zekayla fon yöneten bir şirketten doğdu; yani bir garaj projesi değil. V3 modelinde yaklaşık 670 milyar parametre, yani eğitimde ayarlanan düğme var; düğme arttıkça işlem ve maliyet de artıyor.*
    2. Model uzman parçalara bölünmüş ve yalnızca gerekenler uyanıyor; aynı anda en fazla 37 milyar, yani yirmide bir kadar parametre çalışıyor.
    3. İki kat uzun bağlam yaklaşık dört kat işlem istiyor; bu yüzden tekrar kullanılacak sonuçları sıkıştırıp kıt olan GPU hafızasından tasarruf ediyor.
    4. Eğitimde birkaç kelimeyi birden tahmin ediyor ve basit sayı formatları kullanıyor; ayrıntılı formatı kullanıcının fark edeceği yerlere saklıyor.
12. **DeepSeek, ucuz temel modelini ek eğitimden geçirip ona akıl yürütmeyi öğretti, sonra bu beceriyi daha küçük ve ucuz modellere aktardı.** ([38:06](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2286)) <a id="ozet-12"></a>
    1. *Arka plan: Haberler üç ayrı ürünü birbirine karıştırdı: R1-Zero, R1 ve R1 Distill modelleri. Distillation (damıtma), küçük bir modeli büyük bir modelin cevaplarıyla eğitmektir; iyi bir öğretmenin öğrencisi olmak gibi.*
    2. R1-Zero, cevabı bilinen matematik ve kodlama sorularında otomatik ödüllendirildi; geri dönüp varsayımlarını gözden geçirmeyi kendi kendine öğrendi.
    3. R1'e insan yardımıyla daha masraflı bir ince ayar yapıldı ve model, OpenAI'ın o dönemki en ileri akıl yürütme modelini yakaladı.
    4. Küçük modeller işin %90-95'ini ucuza yapıyor; OpenAI, DeepSeek'i modellerinden kopyalamakla suçluyor, oysa kendisi de eğitim verisine telif ödemedi.
13. **DeepSeek'in her şeyi 5,5 milyon dolara yaptığı iddiası yanıltıcı, ama fiyat avantajı gerçekti.** ([41:28](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2488)) <a id="ozet-13"></a>
    1. Bu rakam tek bir sürümün tek bir eğitim turu: Saati 2 dolardan kiralandığı varsayılan 2,8 milyon saatlik GPU kullanımı.
    2. Ar-Ge, önceki denemeler ve donanım dahil değil; medya yine de bunu rakiplerin veri merkezi harcamalarıyla kıyasladı.
    3. R1, OpenAI'ın benzer modelinden yaklaşık 25 kat ucuzdu, OpenAI günler içinde fiyat kırdı; DeepSeek'in açık paylaştığı çalışma da birçok yeni model doğurdu.
14. **Nvidia yaklaşık yarım trilyon dolar değer kaybetti, ama yapay zekanın ucuzlaması çiplerine olan talebi muhtemelen azaltmayacak.** ([43:24](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2604)) <a id="ozet-14"></a>
    1. *Arka plan: Nvidia, aynı anda çok sayıda basit hesap yapan GPU çiplerini üretiyor. Bunlar grafik için tasarlandı ama yapay zekaya da çok uygun.*
    2. Nvidia'nın esas gücü, 2006'dan beri geliştirdiği CUDA yazılımı; herkes ona alışmış ve çalışması için Nvidia kartı gerekiyor.
    3. ABD'nin ihracat yasağı en iyi çipleri Çin'e kapatıyor; bu da kara borsa yarattı ve Çinlileri daha verimli yöntemler bulmaya itti.
    4. Verimlilik yeni oyunculara kapı açıyor, devler de aynı yöntemleri kopyalayıp daha çok harcıyor: Veri merkezi projesi Stargate'in yatırım sözü 500 milyar dolar.
15. **Yapay zeka kaynaklara bakıp başka yazılımları kullanabildiğinde daha çok işe yarıyor; bu adımları planlamasını sağlayan da akıl yürütme.** ([48:19](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2899)) <a id="ozet-15"></a>
    1. *Arka plan: RAG, soru modele gitmeden önce ilgili kaynakları bulup soruya ekleyen bir yöntem. Ajan ise iş yapabilmesi için başka yazılım ve hizmetlere bağlanmış yapay zekadır.*
    2. Modeller veri tabanı değil; her cevabı baştan üretiyor ve bazen fazla yaratıcı oluyorlar, bu yüzden kaynak vermek isabeti artırıyor.
    3. RAG, modeli yeniden eğitmeden cevapları güncel tutuyor; örneğin şirket içi belgelerde veya bir hukuk bürosunun emsal kararlarında.
    4. Herkesin takvimine ve bir seyahat uygulamasına bağlı bir ajan, hangi aracı ne için kullanacağını planlayıp tüm iş seyahatlerini ayarlayabilir.

## Summary

**In short:** Immanuel Tolstoyevski, host of the Turkish show Fularsız Entellik, uses classic logic puzzles to ask whether AI models really reason, and picks apart a much-discussed Apple paper that says they don't. The conclusion: memory and reasoning are very hard to separate in a test, so it is more useful to ask which of our thinking jobs AI can do well enough. A bonus part explains how the Chinese company DeepSeek made a strong AI model far more cheaply, and why that shook the chip maker Nvidia.

1. **River-crossing puzzles have fascinated people for over a thousand years because they need one new idea, not heavy calculation.** ([0:03](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=3)) <a id="summary-1"></a>
   1. *Background: You must take a wolf, a sheep and a bale of hay across a river in a boat that carries only one of them at a time. Left alone, the wolf eats the sheep and the sheep eats the hay.*
   2. The key idea is that the boat can also carry something back: take the sheep, take the wolf, bring the sheep back, take the hay, fetch the sheep.
   3. The puzzles come from 53 questions that an English priest at Charlemagne's court wrote in the 8th century to train children's thinking.
   4. Harder version, left unanswered: three missionaries and three cannibals, a two-person boat, missionaries never outnumbered on either bank; what is the minimum number of trips?
2. **A year earlier AI chatbots failed these puzzles, while newer models solve them by working through the steps out loud.** ([4:30](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=270)) <a id="summary-2"></a>
   1. *Background: A language model writes by predicting the next word. Newer "reasoning" models are trained to write out their thinking before they answer.*
   2. Older models started from remembered solutions, but one wrongly guessed word sent everything after it off course.
   3. When told the boat could carry everyone at once, people adapted immediately, while the older models kept following the familiar solution.
   4. Newer models restate the goal and rules, try a move, note why it fails and go back, yet Apple researchers call this only advanced pattern recognition.
3. **Some problems yield to steady rule-following, others only open up when you see them in a new way, and one such insight makes the next puzzle easier.** ([6:14](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=374)) <a id="summary-3"></a>
   1. *Background: Four people must cross a weak bridge in the dark; it holds two at a time. Their one torch burns for 15 minutes, and they need 1, 2, 5 and 8 minutes to cross.*
   2. The obvious plan, in which the fastest person walks each of the others across, takes 17 minutes because of the two return trips.
   3. The solution takes exactly 15: 1 and 2 cross, 1 returns, 5 and 8 cross, 2 returns, 1 and 2 cross again.
   4. It uses the same idea as the missionary puzzle: the torch, like the boat, can change hands, and people may walk the same way twice.
4. **Simple programs can solve clearly defined puzzles by searching the allowed moves, but people can step outside limits that nobody actually set.** ([8:37](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=517)) <a id="summary-4"></a>
   1. *Background: In the nine-dot puzzle, dots stand in a 3 by 3 square like phone keys. You must connect them all with four straight lines without lifting your pen.*
   2. The river and bridge puzzles have only a few hundred valid move sequences, so standard search methods find the best one every time.
   3. The nine dots work only if the lines run past the square; about 5% of people see this without help.
   4. A small hint, such as drawing the dots in a corner of the paper, raises success a lot and helps with later puzzles too.
5. **AI chatbots now explain their approach impressively, but they can still give confident wrong answers and then flatter you when you correct them.** ([11:11](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=671)) <a id="summary-5"></a>
   1. *Background: The host spent hours discussing the puzzles with ChatGPT and asked how many different first lines are possible in the nine-dot puzzle if you stay on the dots. The host's own count is 28.*
   2. ChatGPT said 16 with a neat explanation, then 30 in a new chat with almost the same explanation; Google's Gemini said about 62.
   3. The answers sounded so sure that the host began to doubt a correct count and kept recounting.
   4. Once shown the count step by step, the chatbot switched to praising the host for the sharp observation.
6. **It is hard to tell whether an AI remembered or reasoned, because any good test soon becomes training material.** ([13:37](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=817)) <a id="summary-6"></a>
   1. *Background: ARC is a test of visual puzzles, similar to the picture questions in IQ tests, that people find easy and AI models found very hard.*
   2. Models have read thousands of texts about the classic puzzles and are trained to present those patterns as if they had just discovered them.
   3. On the first ARC, reasoning models climbed quickly from terrible scores to human level.
   4. On the second version small groups of people still scored 100%, while no model passed about 5%, which suggests they had been tuned to the old test.
7. **Apple's researchers found that reasoning models do well up to a certain difficulty, then suddenly collapse and give up.** ([15:59](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=959)) <a id="summary-7"></a>
   1. *Background: Their paper, "The Illusion of Thinking", used puzzles whose difficulty is easy to raise. One is the Tower of Hanoi: move a stack of discs from the first of three rods to the last, one at a time, never putting a larger disc on a smaller one.*
   2. Each extra disc doubles the length of the solution: 3 discs need 7 moves, 4 need 15 and 10 need 1,023.
   3. Every model solved the easy puzzles, probably from memory, and reasoning models did better on medium ones because they thought longer.
   4. Past a certain point both the right answers and the amount of thinking dropped sharply, even when the solution method was handed to them.
8. **The Apple study does not prove its claim, because the models were denied the space and tools that a sensible solver would use.** ([19:05](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1145)) <a id="summary-8"></a>
   1. *Background: The context window is how much text a model can handle at once. Recursion means solving a big problem by reusing the solution of a smaller version of it.*
   2. The models had too little room to write long solutions, and others who repeated the tests with more room got better results.
   3. Giving up on a hopeless task is human too: asked to square 5.5 billion in our heads, we stop after a second.
   4. The tower's real test is spotting the recursion; models can write code that solves any number of discs, but the researchers banned tools.
9. **Instead of asking whether AI truly thinks, ask how much of the work we do by thinking it can take over.** ([23:12](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1392)) <a id="summary-9"></a>
   1. Words like reasoning, intelligence and creativity have no agreed definition, so most of these debates come from people using the same word for different things.
   2. Models were mocked for bad arithmetic and word counting until they got a calculator and a word counter, so using tools towards a goal matters most.
   3. Checking can be automated too: one AI writes a report, others check facts, legal risks and clarity, and people end up checking the checkers.
10. **Human reasoning differs because lived experience ties our words to real things and lets us work out what causes what.** ([26:31](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1591)) <a id="summary-10"></a>
    1. *Background: Language models store words and ideas as long lists of numbers and learn how those numbers relate to each other.*
    2. A model knows how "fall" relates to "rise", but has never felt the fear or pain of falling, so its concepts have no anchor.
    3. If blanket sales and snow days rise together, we know winter causes both; to a model, either one could be causing the other.
    4. Archimedes could test a gold crown by the water it displaced because he knew how objects and water behave; robots with senses might learn such links.
11. **DeepSeek's base model stayed close to the best while costing far less to run, because it cut work that barely affects quality.** ([32:09](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=1929)) <a id="summary-11"></a>
    1. *Background: DeepSeek grew out of an investment fund that used AI, so it was no garage project. Its V3 model has about 670 billion parameters, the internal settings adjusted in training; more settings mean more calculation and cost.*
    2. It is split into specialist parts and wakes only those a question needs, so at most 37 billion settings, about one twentieth, work at once.
    3. Remembering twice as much conversation takes about four times the calculation, so it stores reusable results in a compressed form that saves scarce graphics-card memory.
    4. It also learned to predict several words at once and used simpler number formats, keeping precise ones where users would notice.
12. **DeepSeek added reasoning by training its cheap base model further, and then passed the skill on to smaller, cheaper models.** ([38:06](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2286)) <a id="summary-12"></a>
    1. *Background: The news mixed up three releases: R1-Zero, R1 and the R1 Distill models. Distillation means training a small model on the answers of a big one, like a student with a good teacher.*
    2. R1-Zero was automatically rewarded on maths and coding problems with known answers, and learned by itself to go back and recheck its assumptions.
    3. R1 added more costly fine-tuning with human help, and matched OpenAI's leading reasoning model of the time.
    4. The small models do 90 to 95% of the job cheaply; OpenAI accuses DeepSeek of copying from its models, though its own training data was unpaid.
13. **The famous claim that DeepSeek did it all for 5.5 million dollars is misleading, but its price advantage was real.** ([41:28](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2488)) <a id="summary-13"></a>
    1. The figure covers one training run of one version: 2.8 million hours of graphics chips at an assumed rent of 2 dollars an hour.
    2. It leaves out research, failed attempts and equipment, yet the media compared it with rivals' spending on whole data centres.
    3. R1 cost users about 25 times less than OpenAI's similar model, so OpenAI cut prices within days; DeepSeek's openly shared work also led to many new models.
14. **Nvidia lost about half a trillion dollars in value, but cheaper AI will probably not reduce the demand for its chips.** ([43:24](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2604)) <a id="summary-14"></a>
    1. *Background: Nvidia makes GPUs, chips that do huge numbers of simple calculations at the same time. They were built for graphics but also suit AI.*
    2. Nvidia's real strength is CUDA, the software it has built since 2006 to control these chips; developers are used to it, and it needs Nvidia cards.
    3. US export bans keep the best chips out of China, which created a black market and pushed Chinese teams to invent more efficient methods.
    4. Efficiency lets in new players, while giants copy the tricks and still spend more: Stargate, a US data-centre project, promises 500 billion dollars.
15. **AI becomes more useful when it can look things up and use other software, and reasoning is what lets it plan those steps.** ([48:19](https://open.spotify.com/episode/1wFz6gLh8QnkyBkpCV07Gz?t=2899)) <a id="summary-15"></a>
    1. *Background: RAG is a method that first finds relevant sources and adds them to your question before the model sees it. An agent is an AI connected to other software and services so it can act.*
    2. Models are not databases: they recreate every answer from scratch and can get too creative, so supplied sources make them more accurate.
    3. RAG also keeps answers current without retraining, for example on a company's internal documents or a law firm's earlier court rulings.
    4. An agent linked to everyone's calendar and a travel service could plan all business trips, choosing which tool to use for what.
