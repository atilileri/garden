---
title: "Watch me ship a 21,000-line feature with mattpocock/skills"
description: "Matt Pocock, a TypeScript teacher who publishes reusable instruction packs (\"skills\") for coding agents, builds a real feature for his own video app with Claude Code over about an hour: drawing diagr…"
date: "2026-11-18"
tags: ["ai-coding-workflow", "domain-language"]
video_id: "jVBlkOF8sHk"
aliases: ["videos/jVBlkOF8sHk"]
publish: true
---

Matt Pocock · 2026-11-18 · 1:09:30 · [Watch on YouTube](https://www.youtube.com/watch?v=jVBlkOF8sHk)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-watch-me-ship-a-21-000-line-feature-with.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-watch-me-ship-a-21-000-line-feature-with.md)

[![Watch me ship a 21,000-line feature with mattpocock/skills](https://i.ytimg.com/vi/jVBlkOF8sHk/hqdefault.jpg)](https://www.youtube.com/watch?v=jVBlkOF8sHk)

## Özet

**Kısaca:** Ajan kodlama araçları için yeniden kullanılabilir talimat paketleri ("skill") yayımlayan TypeScript eğitmeni Matt Pocock, kendi video uygulaması için gerçek bir özelliği Claude Code ile yaklaşık bir saatte geliştiriyor: video küçük resimlerinin üzerine doğrudan diyagram çizmek. Kendi zamanının çoğunu ajanın onu sorguya çekmesine ("grilling") ayırıyor; terimler, veri modeli ve görünüm netleşince ajanlar yaklaşık 21.000 satırı gözetimsiz yazıyor. Sonra kodu inceliyor ve bir "retro" (tüm ajan oturumlarına geriye dönük bakış) ile şikâyetlerini otomatik kontrollere dönüştürüyor. Vardığı sonuç: insan en çok başta (hizalanma, prototip) ve sonda (inceleme, zevk) değerli; aradaki kısım kendi kendine yürüyebilir.

1. **Matt Pocock, gerçek bir özellik üzerinde tüm geliştirme sürecini gösteriyor ve iki skill'e odaklanıyor: biri ajanın onu sorguya çekip üzerinde anlaşılan terimleri ve kararları kaydettiği, diğeri geçmiş oturumları inceleyip düzeni iyileştiren skill.** ([0:00](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Skill'ler, bir kodlama ajanının gerektiğinde yüklediği yeniden kullanılabilir talimat dosyalarıdır; Pocock'a göre onun skills reposu dünyada en çok yıldız alan skills reposu.*
   2. grill-with-docs skill'i bir planı turlar hâlinde sorgular, kelime dağarcığını ve zor kararları repoya yazar; npx skills@latest add mattpocock/skills ile kuruluyor.
   3. retro skill'i oturumlara geriye dönük bakıyor, burada yaklaşık 30 oturum, ve repoya ve skill'lere iyileştirmeler öneriyor.
   4. Ayrıca ortaya çıkan pull request'i, 21.000 satırı aşan eklemesiyle, gerçekten bir insan olarak inceliyor.
2. **Özellik, video küçük resminde yüzünün yanına doğrudan diyagram çizebilmek; değişiklik büyük olduğu için ajanın tek seferde yazmasına izin vermek yerine önce sorguya çekilmekle başlıyor.** ([1:33](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=93s)) <a id="ozet-2"></a>
   1. *Arka plan: Course video manager (CVM), video kurgusu, küçük resim hazırlama ve paylaşım planlama için yazdığı kendi uygulaması. Küçük resim aracı yüzünü çekip arka planından ayırıyor, bir diyagram ekran görüntüsünü yapıştırıp sağa sola kaydırmaya izin veriyor.*
   2. Sorun: diyagram aracına geç, ekran görüntüsü al, yapıştır ve her hatada bu turu baştan yap; üstelik diyagramı yüzünün yanında görmeden.
   3. Karar ağacı: değişiklik küçük ve yeniden denemesi ucuzsa tek seferde yaptır, sonra hizalan; değilse önce sorgulat, iş büyürse /wayfinder'a (birçok oturuma yayılan planlama) geç.
   4. Kurulum: orta efor ayarında Opus 5.5 ile Claude Code, kendi skill'lerini de barındıran özel kişisel wiki reposundan çalışıyor.
3. **Ajana ne yapacağını değil neden istediğini anlatıyor; böylece ajan çözüm öneriyor ve tek bir kod yazılmadan önce ikisi aynı şeyi anlayana kadar sormaya devam ediyor.** ([5:33](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=333s)) <a id="ozet-3"></a>
   1. *Arka plan: Grilling'de ajan numaralı bir soru turu soruyor, her soruya kendi önerdiği cevabı ekliyor, yanıtları bekliyor, sonra bir sonraki turu soruyor.*
   2. Hazır bir çözüm yerine sorunu vermek, ona göre ajanı daha yaratıcı yapıyor; doğru adlar henüz olmadığı için ilk cevapları da bulanık kalıyor.
   3. Bu arada arka planda bir ajan mevcut kodu tarayıp iki soruyu değiştiriyor; örneğin yüz kesitinin diyagramın üstünde durduğunu fark ediyor.
   4. Düz plan moduna kıyasla önce hizalanmak daha öngörülebilir sonuç veriyor ve buradan son incelemeye kadar her şey "raylara oturmuş" gidiyor.
4. **Uygulamanın kendi terimlerini tanımlayan bir sözlük ve geçmiş kararların gerekçelerini tutan kayıtlar, az sözle çok şey anlatmasını ve ajanın anlamadığı eski seçimleri bozmasını önlemeyi sağlıyor.** ([10:23](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=623s)) <a id="ozet-4"></a>
   1. *Arka plan: GLOSSARY.md (yaklaşık 560 satır) her kavramı tanımlıyor; örneğin Diagram adı olan bir çizim, DiagramSnapshot ise bir klip çekildiği anda alınmış dondurulmuş kopyası. ADR'ler (architecture decision records) bir tasarım kararının neden alındığını açıklayan kısa dosyalar.*
   2. Küçük resmin tek bir donmuş hâl taşıdığını, yani diyagramdan çok snapshot'a benzediğini savunuyor; dışarıdan jargon gibi ama sözlük bağlamda olduğu için model anlıyor.
   3. Oturumu yönlendirmek için "aksini söyleyene kadar bana tek tek soru sor" diyebiliyor ya da sorgulamayı bitirebiliyor: direksiyonda ajan değil insan var.
   4. Chesterton'ın çiti (neden dikildiğini bilmeden bir çiti kaldırma) ADR'lerin önemini açıklıyor: eski kararların gerekçelerini görünür tutuyorlar.
5. **En zor karar, olgun diyagram veri modelini kullanmak mı yoksa küçük resim çizimlerini ayrı tutmak mı sorusu, ikisini ayrı tutup her çizimin nereden geldiğini kaydederek çözüldü; böylece hiçbir bağ kaybolmuyor.** ([16:41](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1001s)) <a id="ozet-5"></a>
   1. Ajanın gerekçesi: iki taraf da aynı sahne formatını saklıyor, yani sonradan birleştirmek ucuz bir migration; karıştırdıktan sonra ayırmak ise zor. Tek bir "started from" referansı olası bağı karşılıyor.
   2. Adlandırmaya önem veriyor çünkü adlar veritabanı tablolarına ve modüllere dönüşüyor; iyi bir grilling kodu bilen saygın bir meslektaşla sesli düşünmek gibi.
   3. Ajan sormadan "Thumbnail Drawing" terimini ve bir ADR yazdı; o "drawing" sözcüğünü reddetti (sözlük bunu yasaklıyor), ajan da ADR'yi şaşırtıcı ve gerçek bir ödünleşim olarak savundu.
6. **Aday adları gündelik cümlelerle sınamak, bir kusuruna rağmen en iyisinin "Thumbnail Diagram" olduğunu gösterdi, çünkü doğal olarak söyleyeceği ad bu.** ([22:37](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1357s)) <a id="ozet-6"></a>
   1. *Arka plan: Senaryo testi, gerçekten kuracağınız cümleleri ya da bir ajana vereceğiniz görevleri yazıp hangi adın her birine yanıltmadan uyduğuna bakmak demek.*
   2. "Thumbnail Diagram Snapshot" elendi, çünkü snapshot'lar tanım gereği değişmez ama bu düzenleniyor; ayrıca "snapshot"a kısalır ve o sözcük başka bir şey demek.
   3. "Thumbnail Scene" çoğu senaryoyu geçti ama bir kod terimi ve "scene" sözlükte başka yerde zaten var.
   4. Bir Diagram türü gibi okunma kusuru, "It is not a Diagram" tanım satırı ve ADR ile gideriliyor.
7. **Çekirdek netleşince aynı anda çok soru istedi; hızlı turlar geri kalanı doldurdu ve aynı zamanda kod tabanının düzenli bir kontrolü işlevi gördü.** ([25:36](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1536s)) <a id="ozet-7"></a>
   1. *Arka plan: Soft delete, bir kaydı silmek yerine arşivlenmiş olarak işaretleyip gizlemek demek; böylece sonradan geri alınabiliyor.*
   2. Kararlar: boş tuvalle başla, mevcut diyagramları üstüne bırak; playground ve küçük resim editörü ayrışmasın diye tek ortak editör; React bileşenleriyle karışmasın diye "Component" adı "Diagram Component" oldu.
   3. Ajan yanıldığında itiraz etti (aramanın olmadığını iddia etmişti) ve kullanmayacağı karmaşıklığı, örneğin yapıştırılan şekillerin kaynağını izlemeyi, reddetti.
   4. Sorgulama yeni bir fikir çıkardı: eski küçük resim diyagramları diyagram editöründen de aranabilmeli; küçük resimler silinmiyor, arşivleniyor.
8. **Elle deneyebileceği üç atılacak sürüm, konuşarak çözülemeyen bir "his" sorusunu çözdü ve gerçek yapımdan önce görünümü sabitledi.** ([33:13](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1993s)) <a id="ozet-8"></a>
   1. *Arka plan: tldraw, uygulamasının diyagramlar için kullandığı çizim kütüphanesi; kendi geri alma geçmişini tutuyor.*
   2. A sürümü editörü 16:9 çerçeveye kırptı; B yüzü tam bir tuvalin içine koydu ve fazla büyük geldi; C bölünmüş görünümdü, hizalamayı göz kararı yaptırıyordu. A kazandı.
   3. İkinci sürüm gerçek sayfadaydı: imleç çerçevedeyken soluklaşan "hayalet yüz", bileşen ve diyagram ekleme, tldraw sayesinde yüz ve çizim için tek geri alma geçmişi.
   4. Ortaya çıkan beyaz şerit için ajan ilk teorisine güvenmek yerine hatayı kendi tarayıcısında yeniden üretip piksel renklerini okudu.
9. **Bir ajanın işi, çalışma belleği doldukça kötüleşiyor; bu yüzden taze ve odaklı ajanları tercih ediyor, artık esas olarak uydurma bilgiden kaçınmak için değil, daha iyi sonuç ve daha düşük maliyet için.** ([40:15](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2415s)) <a id="ozet-9"></a>
   1. *Arka plan: Dex Horthy'ye atfedilen "akıllı bölge - aptal bölge" fikrine göre ajanlar bağlamlarında kabaca 150.000 token'ı geçince aptallaşmaya başlıyor.*
   2. Nedeni: modelin izlemesi gereken ilişkiler token sayısıyla karesel artıyor ve asıl sinyali duymak zorlaşıyor.
   3. Eski modellerde 80.000-120.000 token'da bağlamı temizlemek gerekiyordu; 750.000 token'da önbellek dolunca her tur hepsini yeniden faturalıyor.
   4. Burada prototip alt ajanı 260.000 token'a ulaşmıştı; beyaz şerit için yenisini başlatmayı tercih ederdi.
10. **Yazılı bir şartname ve kapsamı çizilmiş görevler, kodu yazan ajana neredeyse hiç karar bırakmıyor; çünkü verdiği her karar kötü seçim yapma fırsatı.** ([42:29](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2549s)) <a id="ozet-10"></a>
    1. *Arka plan: to-spec bir şartname yazıyor (burada bir GitHub issue); to-tickets onu "şuna bağlı" bağlantıları olan görevlere bölüyor.*
    2. Beyaz şeridin dışa aktarılan görselden değil, Windows'un %125 ekran ölçeklemesinde Chrome'dan geldiği anlaşıldı; önizlemeler artık tam cihaz pikselinde çiziliyor.
    3. Şartname (issue #2724) 47 kullanıcı hikâyesi, uygulama kararları, mevcut reducer'larda üç test giriş noktası ve kapsam dışı listesi içeriyordu.
    4. Dokuz görev çıktı; şartname oturumlar boyunca varılacak hedef, her görev bir alt ajanın oturumunu sınırlıyor, engeli olmayanlar paralel çalışıyor.
11. **Sohbeti bir özete sıkıştırdıktan sonra ajan tüm özelliği gözetimsiz yazdı, ardından 21.000 satırlık sonucu dokuz küçük değişikliğe böldü; böylece geri alınamayan tek adım küçücük kaldı.** ([46:28](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2788s)) <a id="ozet-11"></a>
    1. *Arka plan: Compact, ajanın belleğini boşaltmak için sohbeti bir özete sıkıştırıyor. "İki yönlü kapı" değişikliği birleştirilip geri alınabilir; veritabanı migration'ı gibi "tek yönlü kapı" ise zor geri alınır.*
    2. /compact bağlamı 149.000'den 45.000 token'a indirdi; /implement-spec görevleri paralel alt ajanlarda çalıştırıp 71 dosyada +21.349 satır üretti.
    3. Otomatik inceleme bir ciddi ihlal (küçük resim yazmalarının taslak korumasını atlaması), bir eksik gereksinim ve dört kapsam taşması buldu; bir ajan bunları düzeltti.
    4. Migration'ı ortadaki 35 satırlık bir PR'a taşımak ve editörü varsayılanı kapalı bir bayrağın arkasına saklamak, zinciri geri alınabilir bir bayrak açılışıyla bitirdi.
12. **Kodu, çalışıp çalışmadığını görmekten çok sevmediği kalıpları yakalayıp zamanla sıkılaştırılan otomatik kontrollere dönüştürmek için inceliyor; böylece ajanlar onları tekrarlamıyor.** ([51:30](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3090s)) <a id="ozet-12"></a>
    1. *Arka plan: "Cırcırlı" (ratchet) bir lint kuralı mevcut ihlallere başta göz yumuyor, sonra sayılarının yalnızca azalmasına izin veriyor.*
    2. İşaretlediği kalıplar: her yerde uzun yorumlar (ajanın güncel tutması gereken fazladan metin ve ajanın kendi gelecek oturumları için bıraktığı notlar), TypeScript "as" dönüşümleri, tip kesişimleri, çıplak fetch çağrıları ve sihirli dizelerle okunan arama parametreleri.
    3. Zorunlu tuttuğu tek inceleme tek yönlü migration PR'ıydı; küçük ve geri alınabilir olanlar için otomatik birleştirmeyi açtı.
    4. Tek kullanıcı olduğu için önce birleştirip özelliği sonda kontrol ediyor; üretimdeki bir sistemde birleştirmeden önce yerelde çalıştırırdı.
13. **Yaklaşık 30 ajan dökümüne ve 12 inceleme yorumuna geriye dönük bakış, ajanların kod tabanında ve belgelerde gördüklerini kopyaladığını gösterdi; çözüm otomatik kontroller ve düzeltilmiş belgeler, yorumların çoğu da silinebilir.** ([57:50](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3470s)) <a id="ozet-13"></a>
    1. *Arka plan: Lauren Tan (Poteto), kod yorumlarını tamamen yasaklayan bir geliştirici.*
    2. Yeni kontrollerin başlangıç sayıları: 2.078 "as" dönüşümü, yaklaşık 228 useEffect, 151 çıplak fetch; yorumlar yeni özelliğin satırlarının %18'i, repo genelinde %12.
    3. Diğer bulgular GitHub issue'su oldu: prototip kodu yeniden yazılmak yerine kopyalanmış, tek bir inceleyici 66 dosyalık farkı kapsayamıyor, PR yapısı yazmadan önce kararlaştırılmalı.
    4. Yorumların geçici çözümleri gizlemeye izin verdiği söylenince sert bir denetim 22 silinecek yorum, yeniden tasarlanacak 18 geçici çözüm (adlı sarmalayıcılar, test adları) ve ADR'ye değer yalnızca 3 madde buldu.
14. **Birleştirilen özellik neredeyse tam prototip gibi çalışıyor; kendi değerini başta (hizalanma, prototip) ve sonda (inceleme, zevk, geriye dönük bakış) görüyor, ortayı ajanlar yapıyor.** ([1:06:01](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3961s)) <a id="ozet-14"></a>
    1. Canlı uygulamada yüzünü çekiyor, elinin gösterdiği bir kutu çiziyor, koyu paneli açıp kapatıyor, ikon ekliyor ve yüklemek için seçmeden önce YouTube boyutundaki önizlemelere bakıyor.
    2. Sonraki adım: özelliği test etmek, küçük issue'lar açmak ve her değişiklik küçük olacağı için ajanlara sorgulamadan tek seferde düzelttirmek.
    3. Grilling ve retro, elle test etme ve her şeyin doğru hissettirdiğinden emin olmanın yanında sisteme dokunduğu iki ana nokta.

## Summary

**In short:** Matt Pocock, a TypeScript teacher who publishes reusable instruction packs ("skills") for coding agents, builds a real feature for his own video app with Claude Code over about an hour: drawing diagrams directly on his video thumbnails. He spends most of his own time being interviewed by the agent ("grilling") until the terms, data model and look are agreed, lets agents build about 21,000 lines unattended, then reviews the code and runs a "retro" (a look back over all agent sessions) to turn his complaints into automatic checks. His conclusion: the human matters most at the start (alignment, prototypes) and the end (review, taste), and the middle can run by itself.

1. **Matt Pocock walks through his full development process on a real feature, focusing on two skills: one where the agent interviews him and records the agreed terms and decisions, and one that reviews past sessions to improve the setup.** ([0:00](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=0s)) <a id="summary-1"></a>
   1. *Background: Skills are reusable instruction files a coding agent loads on demand; he says his skills repo is the most-starred skills repo in the world.*
   2. The grill-with-docs skill interviews you about a plan in rounds and writes the vocabulary and hard decisions into your repo; it installs with npx skills@latest add mattpocock/skills.
   3. The retro skill looks back over sessions, here about 30 of them, and suggests improvements to the repo and the skills.
   4. He also does a real human review of the resulting pull request, which grew to over 21,000 added lines.
2. **The feature is drawing diagrams directly on his video thumbnail next to his face, and because the change is large he starts by being interviewed instead of letting the agent build it in one go.** ([1:33](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=93s)) <a id="summary-2"></a>
   1. *Background: His course video manager (CVM) is his own app for editing videos, making thumbnails and scheduling posts. Its thumbnail creator captures his face, cuts it out, and lets him paste a diagram screenshot and slide it left or right.*
   2. The friction: switch to the diagram tool, screenshot, paste, and repeat the whole round trip for every mistake, without seeing the diagram next to his face.
   3. His decision tree: if the change is tiny and cheap to retry, one-shot it and align afterwards; otherwise grill first, and switch to /wayfinder (planning across many sessions) if it grows.
   4. Setup: Claude Code with Opus 5.5 on medium effort, run from his private personal wiki repo that also holds his custom skills.
3. **He tells the agent why he wants something rather than what to build, so it proposes solutions and keeps asking until both share one understanding before any code is written.** ([5:33](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=333s)) <a id="summary-3"></a>
   1. *Background: In grilling, the agent asks a numbered round of questions, each with its own recommended answer, waits for replies, then asks the next round.*
   2. Giving the problem instead of a fixed solution, he says, makes the agent more creative; his own first answers were loose because the right names didn't exist yet.
   3. Meanwhile a background agent mapped the existing code and revised two questions, for example noting that the face cutout sits on top of the diagram.
   4. Compared with plain plan mode, aligning first gives more predictable output, and everything from there to the final review runs "on rails".
4. **A glossary of the app's own terms plus records of why past decisions were made let him say rich things in a few words and keep the agent from undoing old choices it doesn't understand.** ([10:23](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=623s)) <a id="summary-4"></a>
   1. *Background: GLOSSARY.md (about 560 lines) defines each concept; for example a Diagram is a named drawing, and a DiagramSnapshot is a frozen copy of it taken when a clip was filmed. ADRs (architecture decision records) are short files explaining why a design choice was made.*
   2. He argued the thumbnail holds one frozen state, more like a snapshot than a diagram; jargon to outsiders, but the model understood because the glossary was in its context.
   3. To steer the session he can say "ask me one question at a time until I say otherwise", or simply end grilling: the human drives, not the agent.
   4. Chesterton's fence (don't remove a fence until you know why it was built) is why ADRs matter: they keep the reasons for old decisions visible.
5. **The hardest call, reusing the mature diagram data model or keeping thumbnail drawings separate, was settled by keeping them apart while recording where each drawing came from so no link is lost.** ([16:41](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1001s)) <a id="summary-5"></a>
   1. The agent's case: both sides store the same scene format, so merging later is a cheap migration, whereas untangling after mixing is hard; one "started from" reference covers the likely link.
   2. He stresses naming because names become database tables and modules; grilling at its best feels like thinking aloud with a respected colleague who knows the code.
   3. The agent wrote a "Thumbnail Drawing" term and an ADR without asking; he rejected "drawing" (the glossary bans it), and it justified the ADR as surprising and a real trade-off.
6. **Testing candidate names against everyday sentences showed "Thumbnail Diagram" was best despite one flaw, because it is what he would naturally say.** ([22:37](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1357s)) <a id="summary-6"></a>
   1. *Background: Scenario testing means writing sentences you would really say or tasks you would give an agent, and checking which name fits each without misleading.*
   2. "Thumbnail Diagram Snapshot" failed because snapshots never change by definition, yet you edit this; it would also shrink to "snapshot", which already means something else.
   3. "Thumbnail Scene" passed most scenarios but is code vocabulary, and "scene" already appears elsewhere in the glossary.
   4. The flaw, that it reads like a kind of Diagram, is handled by the definition line "It is not a Diagram" and the ADR.
7. **Once the core was settled he asked for many questions at once, and the quick rounds filled in the rest while also serving as a regular check-up on the codebase.** ([25:36](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1536s)) <a id="summary-7"></a>
   1. *Background: Soft delete means marking a record as archived and hiding it instead of erasing it, so it can be recovered later.*
   2. Decisions: start from an empty canvas and drop in existing diagrams; one shared editor so the playground and thumbnail editor never drift; rename "Component" to "Diagram Component" to avoid clashing with React components.
   3. He pushed back where the agent was wrong (it claimed search didn't exist) and refused complexity he wouldn't use, such as tracking the source of pasted shapes.
   4. Grilling surfaced a new idea: past thumbnail diagrams should be searchable from the diagram editor too; thumbnails get archived, not deleted.
8. **Three throwaway versions he could try by hand settled a question about feel that discussion couldn't, and fixed the look before any real build.** ([33:13](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=1993s)) <a id="summary-8"></a>
   1. *Background: tldraw is the drawing library his app uses for diagrams; it keeps its own undo history.*
   2. Variant A clipped the editor to the 16:9 frame; B put the face inside a full canvas and felt too big; C, a split view, made him line things up by eye. A won.
   3. The second version sat in the real page: a "ghost face" fading while the pointer is in the frame, inserting components and diagrams, and one undo history for face and drawing via tldraw.
   4. For a stray white bar, the agent reproduced it in its own browser and read pixel colours instead of trusting its first theory.
9. **An agent's work gets worse as its working memory fills, so he prefers fresh, focused agents, now mainly for better results and lower cost rather than to avoid made-up facts.** ([40:15](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2415s)) <a id="summary-9"></a>
   1. *Background: The "smart zone versus dumb zone" idea, credited to Dex Horthy, says agents start getting dumber past roughly 150,000 tokens of conversation in their context.*
   2. The cause: the relationships the model must track grow quadratically with the number of tokens, making the signal harder to hear.
   3. Older models needed clearing at 80,000 to 120,000 tokens; at 750,000 tokens every turn re-bills all of them once the cache expires.
   4. Here the prototype sub-agent had reached 260,000 tokens; he would rather have started a new one for the white bar.
10. **A written specification plus a set of scoped tasks leave the building agent almost no decisions, because every decision it makes is a chance to pick badly.** ([42:29](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2549s)) <a id="summary-10"></a>
    1. *Background: to-spec writes a specification (here a GitHub issue); to-tickets splits it into tasks with "blocked by" links.*
    2. The white bar turned out to come from Chrome at Windows' 125% display scaling, not from the exported image; previews are now drawn at exact device pixels.
    3. The spec (issue #2724) held 47 user stories, implementation decisions, three test entry points in existing reducers, and an out-of-scope list.
    4. Nine tickets followed; the spec is the destination across sessions, and each ticket scopes one sub-agent's session, so unblocked ones run in parallel.
11. **After shrinking the conversation into a summary, the agent built the whole feature unattended, then split the 21,000-line result into nine small changes so that only one tiny step could not be undone.** ([46:28](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=2788s)) <a id="summary-11"></a>
    1. *Background: Compacting squashes a conversation into a summary to free the agent's memory. A "two-way door" change can be merged and reverted; a "one-way door", such as a database migration, is hard to undo.*
    2. /compact cut the context from 149,000 to 45,000 tokens; /implement-spec ran tickets in parallel sub-agents and produced +21,349 lines across 71 files.
    3. Its automatic review found one hard violation (thumbnail writes skipping a draft guard), a missing requirement and four cases of scope creep, which an agent then fixed.
    4. Moving the migration into a 35-line middle PR and hiding the editor behind an off-by-default flag made the stack end on a reversible flag switch.
12. **He reviews code less to check it works than to spot patterns he dislikes and turn them into automatic checks, tightened over time, so agents stop repeating them.** ([51:30](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3090s)) <a id="summary-12"></a>
    1. *Background: A "ratcheted" lint rule starts by tolerating existing violations and then only lets their count go down.*
    2. Flagged patterns: long comments everywhere (more text the agent must keep updated, and notes the agent left for its own future sessions), TypeScript "as" casts, type intersections, raw fetch calls, and search parameters read by magic strings.
    3. His only mandatory review was the one-way migration PR; he enabled auto-merge for the small, reversible ones.
    4. As sole user he merges first and checks the feature at the end; on a production system he would run it locally before merging.
13. **A look back over about 30 agent transcripts and his 12 review comments found the agents simply copied what the codebase and docs showed, so the fix is automatic checks and corrected docs, and most comments can go.** ([57:50](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3470s)) <a id="summary-13"></a>
    1. *Background: Lauren Tan (Poteto) is a developer who bans code comments entirely.*
    2. Starting counts for the new checks: 2,078 "as" casts, about 228 useEffect calls, 151 raw fetch calls; comments were 18% of the new feature's lines against 12% repo-wide.
    3. Other findings became GitHub issues: prototype code was copied rather than rewritten, one reviewer can't cover a 66-file diff, and the PR shape should be agreed before building.
    4. Told that comments let workarounds hide, an aggressive audit found 22 comments to delete, 18 workarounds to redesign (named wrappers, test names) and only 3 worth ADRs.
14. **The merged feature works almost exactly like the prototype, and he sees his own value at the start (alignment, prototypes) and at the end (review, taste, the look back), with agents doing the middle.** ([1:06:01](https://www.youtube.com/watch?v=jVBlkOF8sHk&t=3961s)) <a id="summary-14"></a>
    1. In the live app he captures his face, draws a box his hand points at, toggles the dark panel, inserts icons and checks YouTube-size previews before picking it for upload.
    2. Next he would test the feature, file small issues, and let agents fix them in one go without grilling, since each change should be tiny.
    3. Grilling and the retro are his two main touch points, plus testing by hand and making sure everything feels right.
