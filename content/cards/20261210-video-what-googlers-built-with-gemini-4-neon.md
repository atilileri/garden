---
title: "What Googlers built with Gemini 4 Neon"
description: "Jack Wotherspoon and Sam Sheffer of Google show seven projects that Google employees built with Gemini 4 Neon, one of Google's AI models."
date: "2026-12-09"
tags: ["model-and-harness-choice", "gemini", "multi-agent", "mcp", "generative-art"]
video_id: "wr_RP850CIY"
aliases: ["videos/wr_RP850CIY"]
publish: true
---

Google for Developers · 2026-12-09 · 6:51 · [Watch on YouTube](https://www.youtube.com/watch?v=wr_RP850CIY)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261210-video-what-googlers-built-with-gemini-4-neon.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261210-video-what-googlers-built-with-gemini-4-neon.md)

[![What Googlers built with Gemini 4 Neon](https://i.ytimg.com/vi/wr_RP850CIY/hqdefault.jpg)](https://www.youtube.com/watch?v=wr_RP850CIY)

## Özet

**Kısaca:** Google'dan Jack Wotherspoon ve Sam Sheffer, Google çalışanlarının şirketin yapay zekâ modellerinden Gemini 4 Neon ile yaptığı yedi projeyi gösteriyor. Vardıkları sonuç şu: Neon koca 3D dünyaları, animasyonları ve video araçlarını kod olarak yazabiliyor, çoğu zaman hazır model, görsel ya da kütüphane kullanmadan. Bu, Google'ın kendi ekibinin hazırladığı bir tanıtım; projelerin ne kadar sürdüğü ve kaça mal olduğu söylenmiyor.

1. **Neon, gerçek dünya verilerini ve eski fotoğrafları içinde gezilebilen 3D mekânlara dönüştürebiliyor; normalde bu iş 3D sanatçıları ve büyük hazır içerik paketleri gerektirir.** ([0:48](https://www.youtube.com/watch?v=wr_RP850CIY&t=48s)) <a id="ozet-1"></a>
   1. *Arka plan: İki proje de yazılımı yapay zekâ agent'larının yazdığı, Google'ın kodlama aracı Google Antigravity'de yapıldı. Biri, 1936'da evrensel makineyi, yani her programı çalıştırabilen hayalî bir bilgisayarı tarif eden matematikçi Alan Turing'in odasını canlandırıyor.*
   2. Kayak simülatörü gerçek Mont Blanc yükseklik verisine ve yaklaşık 10.000 satır JavaScript'e dayanıyor; hazır 3D model ya da ses dosyası yok, kar sesini bile kod üretiyor.
   3. Tarayıcıda saniyede 120 kareyle çalışıyor; altı gerçek Alp pisti var, kar izleri anında oluşuyor ve tek tuşla çığ başlatılabiliyor.
   4. Birlikte çalışan birkaç agent, Cambridge'deki King's College'ın arşiv fotoğraflarından Turing'in çalışma odasını yeniden kurdu; masada makinesinin çalışan bir sürümü duruyor.
2. **Neon ayrıntılı görsel işler de çıkarabiliyor: ya profesyonel bir 3D programını kendisi kullanıyor ya da yalnızca tarayıcıda çalışan sade kod yazıyor.** ([2:13](https://www.youtube.com/watch?v=wr_RP850CIY&t=133s)) <a id="ozet-2"></a>
   1. *Arka plan: Blender, yaygın kullanılan bir 3D modelleme programı. Neon onu bir MCP server üzerinden yönetiyor; bu, yapay zekâ modelinin başka bir programı kullanmasını sağlayan standart bir bağlantı.*
   2. Neon, Blender'da argon, karbon, hidrojen ve neonu gösteren gerçekçi bir kimya tezgâhı kurdu; dört Gemini 4 modeli adını bu elementlerden alıyor.
   3. Karbon ve hidrojen alev olarak yanıyor, argon ve neon cam tüplerde parlıyor; pirinç vanalar ve el yazısı bant etiketler bile kodla modellenip yerleştirildi.
   4. Ode to Autumn, John Keats'in 1819 tarihli şiirini kütüphanesiz, sade JavaScript ile canlandırıyor; her fırça darbesi saniyede 12 kareyle, seslendirmeyle eşzamanlı çiziliyor.
3. **Dört Neon agent'ından oluşan bir ekip, sıradan bir Google Sheets dosyasına yalnızca tablo formülleriyle görüntü işletmeyi başardı.** ([3:30](https://www.youtube.com/watch?v=wr_RP850CIY&t=210s)) <a id="ozet-3"></a>
   1. *Arka plan: Computer vision, görüntüleri inceleyen yazılımlara verilen ad; örneğin nesnelerin kenarlarını bulur. Sheets CV Lab adlı bu projede her küçük hücre, resmin bir noktası gibi çalışıyor.*
   2. Tabloda 100.000'den fazla hücre ve yarım milyon canlı formül var, gömülü görsel ise yok; tek bir hücreden uzaklaştıkça resim ortaya çıkıyor.
   3. Açılır menüden seçim yapınca tablo resmi bulanık hâliyle, kenar çizgileriyle, derinlik haritası olarak ya da başka açıdan ışıklandırılmış biçimde yeniden hesaplıyor.
   4. İş bittikten sonra ayrı bir denetçi agent bir milyondan fazla formül hücresini inceledi; söylenene göre hiç hata bulmadı.
4. **Neon çok büyük miktarda malzemeyi aynı anda işleyebildiği için bin video klibi aranabilir hâle getirip bunlardan ilk kurguyu çıkarabiliyor.** ([4:39](https://www.youtube.com/watch?v=wr_RP850CIY&t=279s)) <a id="ozet-4"></a>
   1. *Arka plan: ReelRoom adlı uygulama, içerik üreticilerinin tek bir iyi çekimi bulmak için harcadığı saatleri hedefliyor. Neon tek seferde 1 milyon token'a, yani modelin girdiyi böldüğü küçük parçalara kadar malzeme alabiliyor.*
   2. Demodaki 1.000 klip yaklaşık 903.000 token tuttuğu için arşivin tamamı sığıyor; önemli kareler, ışık ve konuşmalar otomatik olarak dizinleniyor.
   3. Klipler sahneye göre gruplanan 3D bir bulutta görünüyor; kahvaltı çekimleri ve Los Angeles konuşması arandığında 22 klip bulundu, üç taslak kurgu önerildi.
   4. Anlatmak istediğiniz hikâyeyi tarif ediyorsunuz; uygulama uygun görüntüleri geçişli, başlıklı ve altyazılı, oynatılabilir bir taslakta birleştiriyor.
5. **Neon, fizik kurallarına göre işleyen uzun bir zincirleme reaksiyonu kodlayabiliyor; Google ekibinden biri bununla bir dakikayı aşan bir film yaptı.** ([5:35](https://www.youtube.com/watch?v=wr_RP850CIY&t=335s)) <a id="ozet-5"></a>
   1. *Arka plan: Rube Goldberg makinesi, her adımın bir sonrakini tetiklediği, bilerek aşırı karmaşık kurulmuş bir düzenektir. Buradaki, karanlık bir 1980'ler oyun salonunda geçiyor; Neon ve Google'ın müzik üretme modeli Lyria 3.5 ile yapıldı.*
   2. Neon simülasyonu, hassas bir fizik motoru olan MuJoCo ile yazdı; hareket saniyede 1.000 kez hesaplanıyor.
   3. Toplar bir pinball makinesinden geçip sonunda ışıklı bir tabelayı yakıyor; görüntüler, ışığın izlediği yol hesaplanarak üretilen 1.700'den fazla çekimden oluşuyor.
   4. Neon şu anda Google Antigravity'de ve Google'ın modellerini deneme sitesi Google AI Studio'da kullanılabiliyor.

## Summary

**In short:** Jack Wotherspoon and Sam Sheffer of Google show seven projects that Google employees built with Gemini 4 Neon, one of Google's AI models. Their point is that Neon can write whole 3D worlds, animations and video tools as code, often without ready-made models, images or libraries. It is a showcase by Google's own staff, and it does not say how long the builds took or what they cost.

1. **Neon can turn real-world data and old photos into 3D places you can explore, work that normally takes 3D artists and large packs of ready-made assets.** ([0:48](https://www.youtube.com/watch?v=wr_RP850CIY&t=48s)) <a id="summary-1"></a>
   1. *Background: Both projects were made in Google Antigravity, Google's coding tool where AI agents write the software. One of them recreates the room of Alan Turing, the mathematician who in 1936 described a universal machine: an imagined computer that can run any program.*
   2. A ski simulator uses real Mont Blanc elevation data and about 10,000 lines of JavaScript, with no ready-made 3D models or audio; even the snow sound is generated by code.
   3. It runs in the browser at 120 frames per second, with six real Alpine runs, snow tracks carved live and an avalanche triggered by one key.
   4. Several agents working together used archival photos of King's College, Cambridge to rebuild Turing's study, with a working version of his machine on the desk.
2. **Neon can also make detailed visual art, either by operating professional 3D software itself or by writing plain browser code.** ([2:13](https://www.youtube.com/watch?v=wr_RP850CIY&t=133s)) <a id="summary-2"></a>
   1. *Background: Blender is a widely used 3D modelling program. Neon controls it through an MCP server, a standard connector that lets an AI model operate another program.*
   2. In Blender, Neon built a realistic chemistry bench showing argon, carbon, hydrogen and neon, the elements the four Gemini 4 models are named after.
   3. Carbon and hydrogen burn as flames while argon and neon glow in glass tubes; even the brass valves and handwritten tape labels were modelled and placed with code.
   4. Ode to Autumn animates John Keats's 1819 poem in plain JavaScript with no libraries, drawing each brush stroke live at 12 frames per second, in sync with narration.
3. **A group of four Neon agents made an ordinary Google Sheets file process images using nothing but spreadsheet formulas.** ([3:30](https://www.youtube.com/watch?v=wr_RP850CIY&t=210s)) <a id="summary-3"></a>
   1. *Background: Computer vision is software that analyses images, for example by finding the edges of objects. In this project, called Sheets CV Lab, each tiny cell acts as one dot of the picture.*
   2. The sheet has over 100,000 cells and half a million live formulas, and no embedded image; zooming out from a single cell reveals the picture.
   3. A dropdown makes the sheet recalculate the picture as a blur, edge outlines, a map of distances or a version lit from another angle.
   4. A separate checking agent reviewed over a million formula cells after the work and reportedly found no errors.
4. **Because Neon can take in a huge amount of material at once, it can make a thousand video clips searchable and assemble a first edit from them.** ([4:39](https://www.youtube.com/watch?v=wr_RP850CIY&t=279s)) <a id="summary-4"></a>
   1. *Background: The app is called ReelRoom, and it targets the hours creators spend looking for one good shot. Neon can hold up to 1 million tokens, the small pieces a model splits its input into, in a single request.*
   2. The 1,000 clips in the demo take about 903,000 tokens, so the whole camera roll fits; key frames, lighting and spoken words are indexed automatically.
   3. Clips appear in a 3D cloud grouped by scene; a search for breakfast shots plus talk about Los Angeles found 22 clips and proposed three draft cuts.
   4. You describe the story, and it combines matching footage into a playable draft with transitions, titles and synced captions.
5. **Neon can code a long, physically simulated chain reaction, which one Google teammate used to make a film of over a minute.** ([5:35](https://www.youtube.com/watch?v=wr_RP850CIY&t=335s)) <a id="summary-5"></a>
   1. *Background: A Rube Goldberg machine is a deliberately overcomplicated device in which each step sets off the next. This one is set in a dark 1980s arcade and was made with Neon and Lyria 3.5, Google's music generation model.*
   2. Neon wrote the simulation in MuJoCo, a precise physics engine, which calculates the motion 1,000 times per second.
   3. Balls roll through a pinball machine and finally light a glowing sign, shown in over 1,700 shots rendered by tracing the paths of light.
   4. Neon is available now in Google Antigravity and in Google AI Studio, Google's site for trying its models.
