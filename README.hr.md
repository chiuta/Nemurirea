# NEMURIREA — Doba koja piše našu biološku sudbinu

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno za esej i kviz; poveznice u odjeljku „Izvori i dodatna literatura“ zahtijevaju internet

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaktivni esej o biološkim satovima i znanosti o dugovječnosti, dio serije Nemurirea, Atlantykron 2026.

**Aplikacija uživo:** https://chiuta.github.io/Nemurirea/

![Snimka zaslona](screenshot.en.png)

## Što je to

NEMURIREA je stranica s esejem u jednoj HTML datoteci, potpisana od Alexija, datirana 14/07/2026 (otprilike 9 minuta čitanja). Polazi od intervjua koji je Elena Oceanu vodila s prof. dr. Albertom Berettom, objavljenog na SmartLiving.ro, i od podataka predstavljenih na Milan Longevity Summit 2026; tekst navodi da znanstvene ideje pripadaju Beretti i citiranim istraživačima, a interpretacija i struktura autoru eseja. Esej je informativan i obrazovni te ne predstavlja liječnički savjet (izjava dana u aplikaciji).

## Značajke

- **Esej sa živim izvorima (v2.0.0):** način provjere povezuje 29 tvrdnji s izvorima s vlastitog popisa eseja, s razinom pouzdanosti prema vrsti izvora (primarni/službeni, nerecenzirani preprint, sekundarni, komercijalni interes, bez navedenog izvora, mišljenje autora); dijaloški prozor o tome što se može, a što ne može zaključiti, osobna oznaka „Ovo sam provjerio/la“ i CSV registar. Poveznice prikazuju atribuciju eseja, a ne neovisnu provjeru; nije liječnički savjet.
- Esej po odjeljcima: „Deset tisuća godina stari san“ (vremenska crta od Gilgameša do krionike), „Pravi satovi“ (epigenetski sat, GlycanAge, proteomski satovi), „Tri otkrića s Milan Longevity Summit 2026“, „Odlučno desetljeće“, „Kako razlikovati znanost od marketinga“, „Testirajte svoj znanstveni instinkt“, „Prava besmrtnost“, „Izvori i dodatna literatura“.
- Navigacija u zaglavlju: Članak, Satovi, Desetljeće, Test, Besmrtnost.
- Test znanstvenog instinkta: pet pitanja nasumično izvučenih iz skupa od deset (s višestrukim izborom, redoslijed odgovora je promiješan), s objašnjenjem nakon svakog odgovora („Sljedeće pitanje“, „Ponovi test“); na kraju upute na odjeljke eseja koji odgovaraju pogrešnim odgovorima.
- Tanka traka napretka čitanja na vrhu (skrivena pri ispisu).
- Gumb „↑“ za povratak na vrh stranice; elementi se postupno pojavljuju pri pomicanju.
- Gumb „Svijetla tema / Noćna tema“ u zaglavlju (noćna tema ostaje zadana; izbor se čuva u `localStorage`, ako preglednik to dopušta).
- Slika za društveni pregled (`nemurirea-og.png`) za dijeljenje.

## Korisnički priručnik

1. Čitajte esej pomicanjem stranice ili upotrijebite poveznice u zaglavlju (Članak, Satovi, Desetljeće, Test, Besmrtnost).
2. U odjeljku „Testirajte svoj znanstveni instinkt“ odaberite odgovor na svako pitanje; pojavljuje se objašnjenje.
3. Pritisnite „Sljedeće pitanje“ za nastavak; na kraju pritisnite „Ponovi test“ za početak iznova.
4. Odjeljak „Izvori i dodatna literatura“ sadrži poveznice na citirane izvore (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobelova nagrada, arXiv, GlycanAge).
5. Gumb „↑“ vraća vas na vrh stranice.

## Privatnost i mreža

- Lokalno: jedina vrijednost pohranjena u `localStorage` je izbor teme (ključ `nemurirea.tema`); `sessionStorage` i IndexedDB se ne koriste, a rezultat testa se ne sprema.
- Mreža: nisam pronašao nijedan poziv `fetch` niti vanjske skripte i fontove; stranica se učitava iz jedne datoteke (plus slika `nemurirea-og.png`, koja se koristi samo za društveni pregled).
- Vanjske poveznice (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) otvaraju se samo ako ih kliknete. U podnožju piše: „Jedna datoteka, izvan mreže, bez telemetrije“.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; esej i test rade bez interneta. Poveznice u odjeljku „Izvori i dodatna literatura“ zahtijevaju internet.

## Pregled izvora (27.10.2026.)

Esej je napisan 14. srpnja 2026. i nije prepisivan. Dugovječnost je područje koje se brzo razvija: ono što je ovdje napisano mogu preteći nova istraživanja. U nastavku su izvori koji su doista mogli biti provjereni 27. listopada 2026. (datum ovog pregleda).

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Provjereno 27.10.2026.: 20.–23. svibnja 2026., Allianz MiCo, Milano; Alberto Beretta predsjeda znanstvenim odborom i znanstveni je direktor zaklade SoLongevity; Thomas Südhof drži uvodno izlaganje (22. svibnja).
- [Dica33 — program izdanja 2026.](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Provjereno 27.10.2026. (članak od 22.04.2026.): potvrđuje datume 20.–23. svibnja 2026. i nazočnost Thomasa Südhofa, opisanog kao dobitnika Nobelove nagrade za medicinu 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Provjereno 27.10.2026.: ~300 milijuna laboratorijskih pretraga više od milijun žena (Clalit/Izrael i NHANES/SAD). Prema ScienceAlertu (13.10.2026.) studija je u međuvremenu objavljena u Nature Medicine (DOI 10.1038/s41591-026-04614-0) — treba potvrditi na stranici časopisa; razina „preprint“ u načinu provjere još nije promijenjena.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Dodatna literatura o PhenoAgeu, spomenutom u eseju. Dana 27.10.2026. provjereno je da rad postoji (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Dodatna literatura o epigenetskom satu (metilacija DNK). Dana 27.10.2026. provjereno je da rad postoji (DOI 10.1186/gb-2013-14-10-r115).

Nije ponovno otvoreno u ovom pregledu (pristup iz radnog okruženja bio je ograničen): intervju na SmartLiving.ro, profil na milanlongevitysummit.org, solongevity.com, glycanage.com i stranica Nobelove nagrade. Ostaju „na provjeru autoru“; njihove poveznice u gornjem popisu nisu mijenjane.

Za dopunu: 6 od 29 označenih tvrdnji (uglavnom u povijesnom dijelu: Gilgameš, prvi kineski car, alkemičari, Ponce de León, James Bedford) nema navedenog izvora — vidi način „Esej sa živim izvorima“.

## Provjereni izvori za povijesne tvrdnje (v2.1.0)

### 2.1.0 — 2026-10-27
- Provjereni izvori za 6 povijesnih tvrdnji; 3 djelomično pokrivene, označene.


6 tvrdnji koje nisu imale izvor u načinu „Esej sa živim izvorima“ sada ima sekundarne izvore provjerene na webu 27. listopada 2026. (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), navedene u odjeljku „Izvori i literatura“ (8 jezika; fr/it/es/pt/de/hu su strojni prijevodi, označeni).

- Potpuno pokrivene: Gilgameš, Ponce de León, studija o starenju organa (NIH).
- DJELOMIČNO pokrivene (označene u dijalogu): živa za prvog cara (izvori je ne spominju), alkemičari u Europi i arapskom svijetu / podrijetlo moderne kemije (izvor pokriva eliksir i Kinu), „−196 °C“ za Bedforda (izvor kaže „teoretski“).
- Tekst eseja nije mijenjan. Sekundarni izvori ne zamjenjuju primarne. Novi testovi: `tests/surse-noi.test.mjs`.

## Povijest / Popis promjena

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dodirne površine i minimalna veličina teksta. Dodirne površine/tekst ispravljeni u aplikaciji.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.2.2 — 2026-10-22
- Mobilno: tekst je najmanje 12 px, a gumbi i polja imaju veće dodirne površine na uskim zaslonima.
- Mobilno: ispravljeno je vodoravno preljevanje zaglavlja od 2 px (gumb teme više ne viri na zaslonima od 360 px); poveznice na popisu referenci imaju veće dodirne površine.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 1.0.0 — 12. listopada 2026.
- Verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji (podnožje).

### 11.10.2026 (treće ažuriranje) — 11. listopada 2026.
- Neobavezna svijetla tema (gumb u zaglavlju; kontrast provjeren alatom axe u obje teme, na stolnom računalu i mobilnom); noćna tema ostaje zadana.
- CSP: `connect-src 'none'`.

### 11.10.2026 (drugo ažuriranje) — 11. listopada 2026.
- Test: skup je proširen s 5 na 10 pitanja (sva se temelje na tekstu eseja); svaki krug nasumično izvlači 5, pa ponovno rješavanje više ne ponavlja ista pitanja; rezultat upućuje na odjeljke koje treba ponovno pročitati.
- Traka napretka čitanja.

### 11.10.2026 — 11. listopada 2026.
- Test: redoslijed ponuđenih odgovora miješa se za svako pitanje i svako ponovno rješavanje (točan odgovor više nije gotovo uvijek druga opcija).
- Dodana je stroga Content-Security-Policy (skripta s hashem, bez mrežnih veza); provjera axe bez prekršaja.

## Licencija

MIT — vidi datoteku `LICENSE`. Podnožje aplikacije navodi: „© 2026 Centrul STRING · Text and layout: Alexio“.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Aplikacija navodi Centrul STRING (CSPCF) kao izdavača serije Nemurirea u okviru Atlantykrona 2026.

## Sažetak

NEMURIREA je esej na rumunjskom jeziku u jednoj datoteci o biološkim satovima starenja i znanosti o dugovječnosti (dio serije Nemurirea, Atlantykron 2026), s kratkim kvizom s višestrukim izborom. Temelji se na intervjuu s prof. Albertom Berettom i podacima s Milan Longevity Summit 2026. Nisu pronađeni ni pohrana preglednika ni vanjski zahtjevi; informativno je, nije liječnički savjet.
