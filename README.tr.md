# NEMURIREA — Biyolojik Kaderimizi Yazan Çağ

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** deneme yazısı ve sınav için tam; “Kaynaklar ve ileri okuma” bölümündeki bağlantılar için internet gerekir

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Biyolojik saatler ve uzun yaşam bilimi üzerine etkileşimli bir deneme yazısı; Nemurirea serisinin, Atlantykron 2026'nın bir parçası.

**Canlı uygulama:** https://chiuta.github.io/Nemurirea/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

NEMURIREA, tek bir HTML dosyasında bir deneme yazısı sayfasıdır; Alexio imzalıdır, tarihi 14/07/2026'dır (yaklaşık 9 dakikalık okuma). Yazı, Elena Oceanu'nun Prof. Dr. Alberto Beretta ile yaptığı ve SmartLiving.ro'da yayımlanan röportajdan ve Milan Longevity Summit 2026'da sunulan verilerden yola çıkar; metin, bilimsel fikirlerin Beretta'ya ve anılan araştırmacılara, yorumun ve yapının ise deneme yazısının yazarına ait olduğunu belirtir. Deneme yazısı bilgilendirici ve eğitseldir, tıbbi tavsiye niteliği taşımaz (uygulamada yapılan bir beyan).

## Özellikler

- **Canlı kaynaklı deneme yazısı (v2.0.0):** bir doğrulama modu, 29 iddiayı deneme yazısının kendi listesindeki kaynaklara bağlar; kaynak türüne göre bir güven düzeyi vardır (birincil/resmî, hakem denetimi görmemiş ön baskı, ikincil, ticari çıkar, kaynak belirtilmemiş, yazarın görüşü); neyin çıkarılıp neyin çıkarılamayacağına dair bir iletişim kutusu, kişisel bir “Bunu kontrol ettim” işareti ve bir CSV kaydı. Bağlantılar bağımsız bir doğrulamayı değil, deneme yazısının atıfını gösterir; tıbbi tavsiye değildir.
- Bölümlere ayrılmış deneme yazısı: “On bin yıllık hayal” (Gılgamış'tan kriyonik bekletmeye bir zaman çizelgesi), “Gerçek saatler” (epigenetik saat, GlycanAge, proteomik saatler), “Milan Longevity Summit 2026'dan üç keşif”, “Belirleyici on yıl”, “Bilimi pazarlamadan nasıl ayırt edersiniz”, “Bilimsel sezginizi sınayın”, “Gerçek ölümsüzlük”, “Kaynaklar ve ileri okuma”.
- Üst bilgi gezintisi: Yazı, Saatler, On yıl, Sınav, Ölümsüzlük.
- Bilimsel sezgi sınavı: on soruluk bir kümeden rastgele çekilen beş soru (çoktan seçmeli, yanıt sırası karıştırılmış), her yanıttan sonra açıklayıcı bir not (“Sonraki soru”, “Sınavı yeniden çöz”); sonunda yanlış yanıtlara karşılık gelen deneme bölümlerine yönlendirmeler.
- Sayfanın üstünde ince bir okuma ilerleme çubuğu (yazdırırken gizlenir).
- Sayfanın başına dönmek için “↑” düğmesi; öğeler kaydırdıkça kademeli olarak belirir.
- Üst bilgide “Açık tema / Gece teması” düğmesi (gece teması varsayılan olmaya devam eder; seçim, tarayıcı izin veriyorsa `localStorage` içinde saklanır).
- Paylaşım için sosyal önizleme görseli (`nemurirea-og.png`).

## Kullanım kılavuzu

1. Deneme yazısını sayfayı kaydırarak okuyun ya da üst bilgideki bağlantıları kullanın (Yazı, Saatler, On yıl, Sınav, Ölümsüzlük).
2. “Bilimsel sezginizi sınayın” bölümünde her soru için bir yanıt seçin; açıklayıcı not görünür.
3. Devam etmek için “Sonraki soru”ya basın; sonunda yeniden başlamak için “Sınavı yeniden çöz”e basın.
4. “Kaynaklar ve ileri okuma” bölümü, anılan kaynaklara (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobel Ödülü, arXiv, GlycanAge) giden bağlantıları içerir.
5. “↑” düğmesi sizi sayfanın başına götürür.

## Gizlilik ve ağ

- Yerel: `localStorage` içinde saklanan tek değer tema seçimidir (anahtar `nemurirea.tema`); `sessionStorage` ve IndexedDB kullanılmaz, sınav sonucu kaydedilmez.
- Ağ: hiçbir `fetch` çağrısı, harici betik veya yazı tipi bulmadım; sayfa tek bir dosyadan yüklenir (ayrıca yalnızca sosyal önizleme olarak kullanılan `nemurirea-og.png` görseli).
- Harici bağlantılar (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) yalnızca tıklarsanız açılır. Altbilgide “Tek dosya, çevrimdışı, telemetri yok” yazar.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; deneme yazısı ve sınav internetsiz çalışır. “Kaynaklar ve ileri okuma” bölümündeki bağlantılar için internet gerekir.

## Kaynak incelemesi (27.10.2026)

Deneme yazısı 14 Temmuz 2026'da yazılmıştır ve yeniden yazılmamıştır. Uzun yaşam, hızla gelişen bir alandır: burada yazılanlar yeni çalışmalarla geçersiz kalabilir. Aşağıda, 27 Ekim 2026'da (bu incelemenin tarihi) gerçekten kontrol edilebilen kaynaklar yer almaktadır.

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — 27.10.2026'da kontrol edildi: 20–23 Mayıs 2026, Allianz MiCo, Milano; Alberto Beretta bilimsel kurula başkanlık eder ve SoLongevity Vakfı'nın bilimsel direktörüdür; Thomas Südhof bir açılış konuşması yapar (22 Mayıs).
- [Dica33 — 2026 baskısının programı](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — 27.10.2026'da kontrol edildi (22.04.2026 tarihli makale): 20–23 Mayıs 2026 tarihlerini ve 2013 Tıp Nobel ödüllü olarak tanımlanan Thomas Südhof'un katılımını doğrular.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — 27.10.2026'da kontrol edildi: bir milyondan fazla kadından (Clalit/İsrail ve NHANES/ABD) yaklaşık 300 milyon laboratuvar testi. ScienceAlert'e (13.10.2026) göre çalışma o tarihten sonra Nature Medicine'de yayımlandı (DOI 10.1038/s41591-026-04614-0) — dergi sayfasında doğrulanacak; doğrulama modundaki “ön baskı” düzeyi henüz değiştirilmedi.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Deneme yazısında anılan PhenoAge hakkında ileri okuma. Makalenin var olduğu 27.10.2026'da kontrol edildi (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Epigenetik saat (DNA metilasyonu) hakkında ileri okuma. Makalenin var olduğu 27.10.2026'da kontrol edildi (DOI 10.1186/gb-2013-14-10-r115).

Bu incelemede yeniden açılmayanlar (çalışma ortamından erişim kısıtlıydı): SmartLiving.ro röportajı, milanlongevitysummit.org üzerindeki profil, solongevity.com, glycanage.com ve Nobel sayfası. Bunlar “yazar tarafından kontrol edilecek” olarak kalır; yukarıdaki listedeki bağlantıları değiştirilmedi.

Tamamlanacak: işaretlenen 29 iddiadan 6'sının (çoğu tarihsel bölümde: Gılgamış, Çin'in ilk imparatoru, simyacılar, Ponce de León, James Bedford) anılan bir kaynağı yok — bkz. “Canlı kaynaklı deneme yazısı” modu.

## Tarihsel iddialar için doğrulanmış kaynaklar (v2.1.0)

### 2.1.0 — 2026-10-27
- 6 tarihsel iddia için doğrulanmış kaynaklar; 3'ü kısmen karşılanmış, işaretlendi.


“Canlı kaynaklı deneme yazısı” modunda kaynağı olmayan 6 iddianın artık 27 Ekim 2026'da web'de kontrol edilmiş ikincil kaynakları var (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters); bunlar “Kaynaklar ve okuma” bölümünde listelenmiştir (8 dil; fr/it/es/pt/de/hu makine çevirisidir, işaretlenmiştir).

- Tamamen karşılanan: Gılgamış, Ponce de León, organ yaşlanması çalışması (NIH).
- KISMEN karşılanan (iletişim kutusunda işaretli): ilk imparator için cıva (kaynaklar bundan söz etmiyor), Avrupa'da ve Arap dünyasında simyacılar / modern kimyanın kökeni (kaynak iksiri ve Çin'i kapsıyor), Bedford için “−196 °C” (kaynak “kuramsal olarak” diyor).
- Deneme metni değiştirilmedi. İkincil kaynaklar birincil kaynakların yerini tutmaz. Yeni testler: `tests/surse-noi.test.mjs`.

## Geçmiş / Değişiklik günlüğü

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu. Dokunma hedefleri/metin uygulamada düzeltildi.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, tıklama gasbına (clickjacking) karşı koruma.

### 1.2.2 — 2026-10-22
- Mobil: metin en az 12 px'tir; düğmeler ve alanlar dar ekranlarda daha büyük dokunma hedeflerine sahiptir.
- Mobil: üst bilginin 2 px'lik yatay taşması düzeltildi (tema düğmesi artık 360 px ekranlarda dışarı taşmıyor); kaynak listesi bağlantılarının dokunma hedefleri daha büyük.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 1.0.0 — 12 Ekim 2026
- Sürüm ve son güncelleme tarihi uygulamada gösterilir (altbilgi).

### 11.10.2026 (üçüncü güncelleme) — 11 Ekim 2026
- İsteğe bağlı açık tema (üst bilgide düğme; kontrast her iki temada, masaüstünde ve mobilde axe ile denetlendi); gece teması varsayılan olmaya devam eder.
- CSP: `connect-src 'none'`.

### 11.10.2026 (ikinci güncelleme) — 11 Ekim 2026
- Sınav: küme 5 sorudan 10 soruya genişletildi (hepsi deneme metnine dayalı); her turda 5 soru rastgele çekilir, böylece yeniden çözüldüğünde aynı sorular tekrarlanmaz; sonuç, yeniden okunacak bölümleri gösterir.
- Okuma ilerleme çubuğu.

### 11.10.2026 — 11 Ekim 2026
- Sınav: yanıt seçeneklerinin sırası her soru ve her yeniden çözüşte karıştırılır (doğru yanıt artık neredeyse hep ikinci seçenek değildir).
- Katı bir Content-Security-Policy eklendi (karma değerli betik, ağ bağlantısı yok); ihlalsiz axe denetimi.

## Lisans

MIT — bkz. `LICENSE` dosyası. Uygulamanın altbilgisinde şu yazar: "© 2026 Centrul STRING · Text and layout: Alexio".

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf. Uygulama, Centrul STRING'i (CSPCF) Atlantykron 2026 kapsamında Nemurirea serisinin yayıncısı olarak anar.

## Özet

NEMURIREA, biyolojik yaşlanma saatleri ve uzun yaşam bilimi üzerine (Nemurirea serisinin, Atlantykron 2026'nın bir parçası), kısa bir çoktan seçmeli sınavı olan, tek dosyalık, Romence bir deneme yazısıdır. Prof. Alberto Beretta ile yapılan bir röportaja ve Milan Longevity Summit 2026 verilerine dayanır. Hiçbir tarayıcı depolaması ve hiçbir harici istek bulunmamıştır; bilgilendiricidir, tıbbi tavsiye değildir.
