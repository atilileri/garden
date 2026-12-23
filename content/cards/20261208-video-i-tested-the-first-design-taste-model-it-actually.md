---
title: "I Tested the First \"Design Taste\" Model (It Actually Gets UX)"
description: "Hal Shin, a developer who builds small software tools and makes videos about AI coding, tests Juice-1, a small AI model trained to design web pages, app screens, emails and slides."
date: "2026-12-06"
tags: ["ai-design", "ui-generation", "claude-code-plugins", "web-design"]
video_id: "jTc7a5_NPuw"
aliases: ["videos/jTc7a5_NPuw"]
publish: true
---

Hal Shin · 2026-12-06 · 13:30 · [Watch on YouTube](https://www.youtube.com/watch?v=jTc7a5_NPuw)

My card (private): [card](https://github.com/atilileri/memex/blob/main/cards/20261208-video-i-tested-the-first-design-taste-model-it-actually.md) · [raw](https://github.com/atilileri/memex/blob/main/raw/20261208-video-i-tested-the-first-design-taste-model-it-actually.md)

[![I Tested the First "Design Taste" Model (It Actually Gets UX)](https://i.ytimg.com/vi/jTc7a5_NPuw/hqdefault.jpg)](https://www.youtube.com/watch?v=jTc7a5_NPuw)

## Özet

**Kısaca:** Küçük yazılım araçları geliştiren ve yapay zekâyla kodlama üzerine videolar çeken Hal Shin; web sayfası, uygulama ekranı, e-posta ve slayt tasarlamak için eğitilmiş küçük bir yapay zekâ modeli olan Juice-1'i deniyor. Modeli Claude Code üzerinden kendi projelerinde kullanınca sonuçları alışıldık yapay zekâ tasarımlarından daha temiz, her ekranın ne işe yaradığını kavrayışını da büyük modellerden daha iyi buluyor. Yine de modele gerçek bağlam ve iyi fikirler vermek gerekiyor; tasarımların çoğu 0,17 ile 2 dolar arasında tutuyor.

1. **Juice-1, tasarımcı gibi çalışmak üzere eğitilmiş küçük bir model; yapımcısı, tasarımda kendisinden çok daha büyük modelleri geçtiğini öne sürüyor.** ([0:00](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=0s)) <a id="ozet-1"></a>
   1. *Arka plan: Modeli, eskiden Anthropic'te çalışmış olan ve şimdi tasarım aracı şirketi MagicPath'i yöneten Pietro Schirano geliştirdi. Aşağıdaki puanlar bağımsız bir teste değil, yapımcının kendi ölçümüne dayanıyor.*
   2. 27 milyar parametresi (model büyüklüğünün ölçüsü) var; kişisel bir bilgisayara sığacak kadar küçük. Hal'e göre önde gelen modellerde bu sayı trilyonları buluyor.
   3. Yapımcıya göre sayfalarının %92'sinde "slop" (sıradan yapay zekâ görünümü) yok; en yakın rakipte bu oran %67.
   4. Video çekildiğinde açık kaynak değildi; yalnızca Juice'un sitesinden, API'sinden veya bir eklentiyle kullanılabiliyor.
2. **Juice'u kullanmanın en iyi yolu onu bir kodlama ajanına eklenti olarak kurmak; çünkü ajan, projenizin ayrıntılarını modele aktarabiliyor.** ([2:08](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=128s)) <a id="ozet-2"></a>
   1. *Arka plan: Kodlama ajanı, Claude Code gibi dosyalarınızı ve web sitelerini okuyabilen, komut çalıştırabilen bir yapay zekâ aracıdır.*
   2. Yeni hesaplara 5 dolarlık ücretsiz bakiye veriliyor; bu, birkaç tasarım denemeye yetiyor.
   3. En kolay yol sitedeki sohbet kutusu: açılış sayfası, web uygulaması, mobil uygulama ya da slayt seçip isteğinizi yazıyorsunuz.
   4. API ayarlarını denemek için bir deneme alanı da var; belgelerde her kodlama ajanı için kurulum adımları yer alıyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-8b3a2ee8abebb7e8): Try UI/UX skills

3. **Juice'a yalnızca web adresi verilince ürünü yanlış tahmin etti; sitenin gerçek içeriği verilince ise temiz, kullanılabilir bir sayfa çıkardı.** ([3:11](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=191s)) <a id="ozet-3"></a>
   1. *Arka plan: Denemede kullanılan ürün, Hal'in sahada tek başına çalışanlar için yaptığı Safir uygulaması: Çalışan yola çıkmadan kayıt bırakıyor, ekip de kimin dönüşte geciktiğini görüyor.*
   2. Juice adresi açamadığı için isimden tahmin yürüttü ve uydurma bir siber güvenlik şirketine site tasarladı.
   3. Hal bunun üzerine siteyi Claude Code'a okutup içeriğini aktarttı; yeni sayfada gerçek çıkış panosu, gecikme uyarıları, adımlar ve fiyatlar yer aldı.
   4. Hal sonucu mevcut siteden daha iyi ve temiz buluyor, ama yayımlamadan önce ufak tefek düzeltmeler yapacağını söylüyor.
4. **Hal'i en çok etkileyen, modelin her ekranda gösterilenleri o ekrana kimin baktığına göre değiştirmesi oldu; önde gelen modellerin bunu kötü yaptığını söylüyor.** ([4:30](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=270s)) <a id="ozet-4"></a>
   1. *Arka plan: Burada Safir'in telefon uygulaması yeniden tasarlandı. Uygulamada kişisel bir ana ekran ve dışarıdaki herkesi gösteren ortak bir pano var.*
   2. Kişisel ekran ile ortak pano artık bilgiyi farklı sunuyor; çünkü insanın kendisi hakkında görmek istedikleriyle ekip hakkında görmek istedikleri aynı değil.
   3. Durum rozeti seçilince artık renk değiştiriyor; mevcut uygulamada yalnızca yazısı değişiyor.
   4. Hatalar da var: Bir rozet konum yazısının üstüne biniyor, ayrıca uygulama koyu temalıyken tasarım açık temalı çıkmış.
5. **E-posta, slayt ve veri panosu tasarımlarında da ufak kusurlar dışında iyi iş çıkarıyor.** ([6:02](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=362s)) <a id="ozet-5"></a>
   1. Safir'in hoş geldin e-postası, şu anki neredeyse düz metin halinden çok daha iyi; ancak logosu görünmüyor gibi.
   2. 10 slaytlık sunum sade ve doğrudan konuya giriyor; son slaytta renklerin ters çevrilmesi hoş bir dokunuş olmuş.
   3. Hal'in YouTube verilerini gösteren panoda, yapay zekânın her yere serpiştirdiği süs noktaları az; Hal yine de bazılarının yerine rozet koyardı.
6. **Tasarım için geliştirilmiş bir model bile, istem ve arkasındaki fikir zayıfsa kötü sonuç veriyor.** ([7:45](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=465s)) <a id="ozet-6"></a>
   1. Hal'in YouTube kanal sayfasından yola çıkan kişisel site pek iyi görünmüyor.
   2. Bunun bir kısmı teknik bir sorundan kaynaklanabilir: Video kapak görselleri, belki de sayfanın barındırıldığı yer yüzünden yüklenmemiş.
7. **Tek seferde kusursuz sonuç beklemek yerine birbirinden çok farklı birkaç seçenek isteyin, beğendiğinizi seçip onu geliştirin.** ([8:21](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=501s)) <a id="ozet-7"></a>
   1. *Arka plan: Hal, projelerini ve videolarını sergilediği tek kişilik yazılım laboratuvarı Overseed AI için üç ayrı ana sayfa istedi.*
   2. Şık, siyah ilk sayfa hayal kırıklığı yarattı: Kartlar yazının üstüne biniyor, portre Hal'e benzemiyor, proje görselleri de uydurma.
   3. Hal, öne çıkarılmış bir proje ve oyununun gerçek ekran görüntüsünü içeren koyu gri ikinciyi beğendi; üçüncüsü fazla yeşildi, logosu da göze benziyordu.
   4. Hal, çok sayıda seçeneği yan yana görmek için sonsuz tuvalli bir yapay zekâ tasarım aracı olan ParaFrame'i de kullanıyor.

   ↩ [ai-flow: a personal AI coding workflow](https://github.com/atilileri/memex/blob/main/buckets/ai-flow.md#nugget-8b3a2ee8abebb7e8): Try UI/UX skills
8. **Bir tasarım yaklaşık 0,17 ile 2 dolar arasında tutuyor; bu, koca bir site için az, bu kadar küçük bir model için ise yüksek.** ([10:49](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=649s)) <a id="ozet-8"></a>
   1. Dökümde e-posta 0,17, uygulama tasarımı 0,25, sunum 0,30, Overseed ana sayfalarının her biri ise 0,60 dolar civarında görünüyor.
   2. İki Safir sitesi 1,09 ve 1,59 dolara, tenis aksesuarları satan üç deneme mağazası ise 0,73 ila 2,03 dolara mal olmuş.
   3. Hal, tenis sayfalarının daha çok görsel üretildiği için pahalıya geldiğini tahmin ediyor.
9. **Kodlama ajanıyla yapılan tasarımlar Juice sitesinde ayrı bir kayıt sayfasında duruyor; orada önizleyip HTML'ini indirebiliyorsunuz.** ([11:58](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=718s)) <a id="ozet-9"></a>
   1. Sitede yapılan tasarımlar Create sekmesinde görünüyor; ajanla yapılanlar ise Platform altındaki Logs bölümünde.
   2. Orada sayfayı tablet ve telefon boyutlarında deneyebilir, HTML dosyasını indirip yayımlayabilir ya da iş arkadaşlarınızla paylaşabilirsiniz.
   3. Hal yine de ajan yolunu öneriyor; çünkü Juice'un bir ürünü yanlış anlamasının nedeni bağlam eksikliği.

## Summary

**In short:** Hal Shin, a developer who builds small software tools and makes videos about AI coding, tests Juice-1, a small AI model trained to design web pages, app screens, emails and slides. Trying it on their own projects through Claude Code, they find the results cleaner than usual AI designs, and its sense of what each screen is for better than that of the big models. It still needs real context and good ideas from the user, and most designs cost between $0.17 and $2.

1. **Juice-1 is a small model trained to work like a designer, and its maker claims it beats much larger models at design.** ([0:00](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=0s)) <a id="summary-1"></a>
   1. *Background: It was made by Pietro Schirano, who used to work at Anthropic and now runs the design tool company MagicPath. The scores below are the maker's own, not an independent test.*
   2. It has 27 billion parameters (a measure of model size), small enough to run on a personal computer, while Hal puts the leading models in the trillions.
   3. The maker says 92% of its pages came out free of "slop" (the generic AI look), against 67% for the next best model.
   4. It was not open source when the video was recorded, so it can only be used through the Juice website, the API or a plugin.
2. **The best way to use Juice is as a plugin inside a coding agent, because the agent can pass it details about your project.** ([2:08](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=128s)) <a id="summary-2"></a>
   1. *Background: A coding agent is an AI tool such as Claude Code that can read your files and websites and run commands.*
   2. A new account starts with $5 of free credit, enough to try a few designs.
   3. The simplest route is the website's chat box, where you choose a landing page, web app, mobile app or slides.
   4. There is also a playground for testing API settings, and the docs have setup steps for each coding agent.
3. **Given only a web address, Juice guessed the product wrong, but with the site's real content it made a clean, usable page.** ([3:11](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=191s)) <a id="summary-3"></a>
   1. *Background: The test product was Safir, Hal's app for people who work alone in the field: they check out before leaving, and the team sees who is late coming back.*
   2. Juice could not open the address, so it guessed from the name and designed a site for an invented cybersecurity company.
   3. Hal then had Claude Code read the site and pass on its content; the new page showed the real check-out board, late alerts, steps and prices.
   4. Hal finds it better and cleaner than the current site, but would still fix small things before publishing.
4. **What impressed Hal most was that the model changed what each app screen shows to suit who is looking at it, which they say leading models do badly.** ([4:30](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=270s)) <a id="summary-4"></a>
   1. *Background: This was a redesign of the Safir phone app, which has a personal home screen and a shared board of everyone who is out.*
   2. The personal screen and the shared board now present information differently, because you need different things about yourself than about the team.
   3. The status badge now changes colour when it is selected, while the current app only changes its text.
   4. There were mistakes: a badge covers part of the location text, and the design came out light although the app is dark.
5. **It also handles emails, slides and data dashboards well, with only small flaws.** ([6:02](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=362s)) <a id="summary-5"></a>
   1. The Safir welcome email is a big step up from the current mostly plain-text one, though its logo seems to be invisible.
   2. The 10-slide pitch deck is simple and to the point, and its last slide swaps the colours as a finishing touch.
   3. The dashboard of Hal's YouTube numbers has few of the decorative dots AI tends to scatter around, though Hal would replace some with badges.
6. **A model built for design still gives poor results when the prompt and the idea behind it are weak.** ([7:45](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=465s)) <a id="summary-6"></a>
   1. A personal website based on Hal's YouTube channel page came out looking not very good.
   2. Part of it may be a technical problem: the video thumbnails did not load, perhaps because of where the page was hosted.
7. **Ask for several very different versions, pick the one you like and keep refining it, instead of expecting one perfect result.** ([8:21](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=501s)) <a id="summary-7"></a>
   1. *Background: Hal asked for three homepages for Overseed AI, their one-person software lab, whose site lists their projects and videos.*
   2. The first, a sleek black page, disappointed: cards covered the text, the portrait didn't look like Hal, and the project pictures were invented.
   3. Hal liked the second, a dark grey page with a featured project and a real screenshot of their game; the third was very green, with an eye-like logo.
   4. Hal also uses ParaFrame, an AI design tool with an endless canvas, to compare many variations side by side.
8. **A design costs from about $0.17 to $2, which is little for a whole website but high for such a small model.** ([10:49](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=649s)) <a id="summary-8"></a>
   1. On the bill, the email cost $0.17, the app redesign $0.25, the slides $0.30 and each Overseed homepage about $0.60.
   2. The two Safir websites cost $1.09 and $1.59, and three test shops for tennis accessories cost $0.73 to $2.03.
   3. Hal guesses that the tennis pages cost more because more pictures had to be generated for them.
9. **Designs made through a coding agent are saved in a separate log page on the Juice site, where you can preview them and download the HTML.** ([11:58](https://www.youtube.com/watch?v=jTc7a5_NPuw&t=718s)) <a id="summary-9"></a>
   1. Designs made on the website appear in the Create tab, but those made through an agent are under Platform, then Logs.
   2. There you can try the page at tablet and phone sizes, then download the HTML file to host it or share it with colleagues.
   3. Hal still recommends the agent route, because missing context is what makes Juice misunderstand a product.
