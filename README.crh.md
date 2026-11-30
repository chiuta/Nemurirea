# NEMURIREA — Biologik Kaderimizni Yazğan Asır

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** esse ve sınav içün tam; “Membalar ve ilâve okuv” bölükindeki baylanışlar içün internet kerek

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Biologik saatler ve uzun ömür ilmi hakkında interaktiv bir esse; Nemurirea serisiniñ, Atlantykron 2026'nıñ bir parçası.

**Canlı ilâve:** https://chiuta.github.io/Nemurirea/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

NEMURIREA, bir tek HTML dosyasında esse saifesidir; Alexio imzalı, tarihi 14/07/2026 (taqriben 9 daqqalıq okuv). Esse, Elena Oceanu'nıñ Prof. Dr. Alberto Beretta ile yapqan ve SmartLiving.ro'da neşir etilgen mülâqatından ve Milan Longevity Summit 2026'da sunulğan malümatlardan başlana; metin, ilmiy fikirler Beretta'ğa ve añılğan araştırıcılarğa, izah ve yapı ise esseniñ müellifine ait olğanını bildire. Esse malümat ve talim maqsatlıdır, tıbbiy tavsiye teşkil etmey (ilâvede berilgen beyan).

## İmkânlar

- **Canlı membalı esse (v2.0.0):** tasdiqlav rejimi 29 iddianı esseniñ öz tizimindeki membalarğa baylay; membanıñ türüne köre bir itimat seviyesi bar (asıl/resmiy, hakemlik körmegen ön neşir, ikinci derece, ticariy menfaat, mebası körsetilmegen, müellifniñ fikri); neniñ çıqarılıp neniñ çıqarılamağanı hakkında bir diyalog penceresi, şahsiy “Bunı teşkerdim” işareti ve bir CSV defteri. Baylanışlar esseniñ atıfını kösterir, müstaqil tasdiqlavnı degil; tıbbiy tavsiye degil.
- Bölükler boyunca esse: “On bin yıllıq hayal” (Gilgameşten kriyonikağa qadar zaman çizgisi), “Aqiqiy saatler” (epigenetik saat, GlycanAge, proteomik saatler), “Milan Longevity Summit 2026'dan üç keşfiyat”, “Hal etici on yıl”, “İlimni marketingden nasıl ayırmalı”, “İlmiy sezgiñizni sınañız”, “Aqiqiy ölmezlik”, “Membalar ve ilâve okuv”.
- Üst qısım gezintisi: Esse, Saatler, On yıl, Sınav, Ölmezlik.
- İlmiy sezgi sınavı: on suallik bir toplamdan tesadüfiy çekilgen beş sual (çoq variantlı, cevap tertibi qarıştırılğan), er cevaptan soñra izaat notası (“Soñraki sual”, “Sınavnı tekrarla”); soñunda yañlış cevaplarğa uyğun esse bölüklerine yollamalar.
- Saifeniñ üstünde yoqarı inceçe okuv ilerleyiş çizgisi (basqanda gizlenir).
- Saifeniñ başına qaytmaq içün “↑” düymesi; unsurlar aydırğanda tedricen peyda ola.
- Üst qısımda “Açıq tema / Gece temasi” düymesi (gece temasi ögünden olğanı kibi qala; saylav, brauzer izin bergende `localStorage`'da saqlana).
- Paylaşmaq içün içtimaiy ögünden körüv suretçigi (`nemurirea-og.png`).

## Qullanıcı qılavuzı

1. Esseni saifeni aydırıp okuñız, yahut üst qısımdaki baylanışlardan faydalanıñız (Esse, Saatler, On yıl, Sınav, Ölmezlik).
2. “İlmiy sezgiñizni sınañız” bölüginde er sual içün bir cevap saylañız; izaat notası peyda ola.
3. Devam etmek içün “Soñraki sual”nı basıñız; soñunda yañıdan başlamaq içün “Sınavnı tekrarla”nı basıñız.
4. “Membalar ve ilâve okuv” bölügi añılğan membalarğa (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobel mükâfatı, arXiv, GlycanAge) baylanışlarnı ihtiva ete.
5. “↑” düymesi sizni saifeniñ başına qaytara.

## Mahremlik ve şebeke

- Mahalliy: `localStorage`'da saqlanğan yalıñız qıymet tema saylavıdır (açar `nemurirea.tema`); `sessionStorage` ve IndexedDB qullanılmay, sınav neticesi saqlanmay.
- Şebeke: hiç bir `fetch` çağırışı, haricî skript yahut şrift tapmadım; saife bir tek dosyadan yüklene (ve yalıñız içtimaiy ögünden körüv olaraq qullanılğan `nemurirea-og.png` suretçigi).
- Haricî baylanışlar (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) yalıñız tıqlağanıñızda açıla. Alt qısımda “Bir tek dosya, oflayn, telemetriya yoq” yazılı.

## Mahalliy / oflayn işletmek

`index.html` dosyasını endiriñiz ve brauzerde açıñız; esse ve sınav internetsiz çalışa. “Membalar ve ilâve okuv” bölükindeki baylanışlar içün internet kerek.

## Memba teşkerüvi (27.10.2026)

Esse 2026 senesi 14 temmuzda yazılğan ve yañıdan yazılmağan. Uzun ömür tez inkişaf etken bir saadır: bu yerde yazılğanlar yañı tedqiqatlar tarafından eskirip qalabilir. Aşağıda 27 oktâbr 2026'da (bu teşkerüv künü) aqiqatan teşkerilebilgen membalar berilgen.

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — 27.10.2026'da teşkerildi: 20–23 mayıs 2026, Allianz MiCo, Milano; Alberto Beretta ilmiy komitetke reislik ete ve SoLongevity Fondunıñ ilmiy direktorıdır; Thomas Südhof keynote çıqışı yapa (22 mayıs).
- [Dica33 — 2026 neşirniñ programı](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — 27.10.2026'da teşkerildi (22.04.2026 tarihli maqale): 20–23 mayıs 2026 künlerini ve 2013 senesi Tıp Nobel laureatı olaraq tarif etilgen Thomas Südhofnıñ iştirakini tasdiqlay.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — 27.10.2026'da teşkerildi: bir milyondan ziyade qadından (Clalit/İsrail ve NHANES/ABŞ) taqriben 300 milyon laboratoriya tahlili. ScienceAlert'e (13.10.2026) köre tedqiqat o vaqıttan berli Nature Medicine'de çıqtı (DOI 10.1038/s41591-026-04614-0) — jurnal saifesinde tasdiqlanacaq; tasdiqlav rejimindeki “ön neşir” seviyesi alâ degiştirilmedi.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Essede añılğan PhenoAge hakkında ilâve okuv. Maqalenıñ bar olğanı 27.10.2026'da teşkerildi (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Epigenetik saat (DNA metilasiyası) hakkında ilâve okuv. Maqalenıñ bar olğanı 27.10.2026'da teşkerildi (DOI 10.1186/gb-2013-14-10-r115).

Bu teşkerüvde yañıdan açılmağanlar (çalışma muhitinden irişim kısıtlı edi): SmartLiving.ro mülâqatı, milanlongevitysummit.org'daki profil, solongevity.com, glycanage.com ve Nobel saifesi. Olar “müellif tarafından teşkerilecek” olaraq qala; yuqarıdaki tizimdeki baylanışları degiştirilmedi.

Tamamlanacaq: işaretlengen 29 iddianıñ 6'sınıñ (çoğı tarihiy bölükte: Gilgameş, Çinniñ ilk imperatorı, alkimyagerler, Ponce de León, James Bedford) añılğan membası yoq — “Canlı membalı esse” rejimine baqıñız.

## Tarihiy iddialar içün tasdiqlanğan membalar (v2.1.0)

### 2.1.0 — 2026-10-27
- 6 tarihiy iddia içün tasdiqlanğan membalar; 3'ü qısmen qaplanğan, işaretlengen.


“Canlı membalı esse” rejimindeki membasız 6 iddianıñ endi 27 oktâbr 2026'da vebde teşkerilgen ikinci derece membaları bar (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), olar “Membalar ve okuv” bölügünde tizilgen (8 til; fr/it/es/pt/de/hu maşina tercümeleridir, işaretlengen).

- Tamamen qaplanğan: Gilgameş, Ponce de León, organ qartaluvı tedqiqatı (NIH).
- QISMEN qaplanğan (diyalogta işaretlengen): ilk imperator içün simap (membalar bunı añmay), Avropada ve Arap dünyasında alkimyagerler / zamanaviy kimyanıñ menşei (memba iksirni ve Çinni qaplay), Bedford içün “−196 °C” (memba “nazariy olaraq” de).
- Esse metni degiştirilmedi. İkinci derece membalar asıl membalarnıñ yerini tutmay. Yañı testler: `tests/surse-noi.test.mjs`.

## Tarih / Degişiklikler jurnalı

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: tıqlav nişanları ve eñ az metin ölçüsi. Tıqlav nişanları/metin ilâvede tüzetildi.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: 600 000 tekrarlı PBKDF2, clickjacking'ke qarşı qorçalav.

### 1.2.2 — 2026-10-22
- Mobil: metin eñ azı 12 px'tir; düymeler ve sahalar dar ekranlarda daa büyük tıqlav nişanlarına saip.
- Mobil: üst qısımnıñ 2 px'lik yatay taşqını tüzetildi (tema düymesi endi 360 px ekranlarda taşmay); memba tizimi baylanışlarınıñ tıqlav nişanları daa büyük.

### 1.1.0 — 2026-10-14
- Yedek ve malümat etiketlemesi (fff-kit).

### 1.0.0 — 2026 senesi 12 oktâbr
- Versiya ve soñki yañartma künü ilâvede kösterile (alt qısım).

### 11.10.2026 (üçünci yañartma) — 2026 senesi 11 oktâbr
- İhtiyariy açıq tema (üst qısımda düyme; kontrast eki temada, masaüstünde ve mobilde axe ile teşkerildi); gece temasi ögünden olğanı kibi qala.
- CSP: `connect-src 'none'`.

### 11.10.2026 (ikinci yañartma) — 2026 senesi 11 oktâbr
- Sınav: toplam 5 suallikten 10 suallikke kenişletildi (ep esseniñ metnine esaslı); er devrede 5 sual tesadüfiy çekile, şuña köre tekrarlağanda aynı suallar tekrarlanmay; netice qayta okumaq kerek bölüklerni kösterir.
- Okuv ilerleyiş çizgisi.

### 11.10.2026 — 2026 senesi 11 oktâbr
- Sınav: cevap variantlarınıñ tertibi er sual ve er tekrar içün qarıştırıla (doğru cevap endi deyerli ikinci variant degil).
- Qatı Content-Security-Policy ilâve etildi (hashli skript, şebeke baylanışları yoq); ihlâlsiz axe teşkerüvi.

## Lisenziya

MIT — `LICENSE` dosyasına baqıñız. İlâveniñ alt qısımında şu yazılı: "© 2026 Centrul STRING · Text and layout: Alexio".

## Müellif

Alexio — Alexandru-Ionuț Chiuță, alâqa: alexio@trom.tf. İlâve Centrul STRING'ni (CSPCF) Atlantykron 2026 çerçivesinde Nemurirea serisiniñ neşirçisi olaraq aña.

## Hulâsa

NEMURIREA, biologik qartaluv saatleri ve uzun ömür ilmi hakkında (Nemurirea serisiniñ, Atlantykron 2026'nıñ bir parçası), qısqa çoq variantlı sınavlı, bir tek dosyalıq, romence esse. Prof. Alberto Beretta ile mülâqatqa ve Milan Longevity Summit 2026 malümatlarına dayana. Brauzer saqlavı ve haricî istekler tapılmadı; malümat maqsatlıdır, tıbbiy tavsiye degil.
