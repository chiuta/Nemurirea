# NEMURIREA — Vek, ktorý píše náš biologický osud

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne pre esej a kvíz; odkazy v časti „Zdroje a ďalšie čítanie“ vyžadujú internet

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaktívna esej o biologických hodinách a vede o dlhovekosti, súčasť série Nemurirea, Atlantykron 2026.

**Živá aplikácia:** https://chiuta.github.io/Nemurirea/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

NEMURIREA je stránka s esejou v jedinom súbore HTML, podpísaná Alexiom, datovaná 14/07/2026 (približne 9 minút čítania). Vychádza z rozhovoru, ktorý Elena Oceanu viedla s prof. Dr. Albertom Berettom a ktorý vyšiel na SmartLiving.ro, a z údajov prezentovaných na Milan Longevity Summit 2026; text uvádza, že vedecké myšlienky patria Berettovi a citovaným výskumníkom, kým interpretácia a štruktúra patria autorovi eseje. Esej je informatívna a vzdelávacia a nepredstavuje lekárske poradenstvo (vyhlásenie uvedené v aplikácii).

## Funkcie

- **Esej so živými zdrojmi (v2.0.0):** režim overovania prepája 29 tvrdení so zdrojmi z vlastného zoznamu eseje, s úrovňou dôveryhodnosti podľa typu zdroja (primárny/oficiálny, nerecenzovaný preprint, sekundárny, komerčný záujem, bez uvedeného zdroja, názor autora); dialóg o tom, čo možno a čo nemožno z toho vyvodiť, osobné označenie „Overil/a som to“ a register vo formáte CSV. Odkazy zobrazujú atribúciu eseje, nie nezávislé overenie; nejde o lekárske poradenstvo.
- Esej v častiach: „Desaťtisícročný sen“ (časová os od Gilgameša po kryoniku), „Skutočné hodiny“ (epigenetické hodiny, GlycanAge, proteomické hodiny), „Tri objavy z Milan Longevity Summit 2026“, „Rozhodujúce desaťročie“, „Ako rozoznať vedu od marketingu“, „Otestujte svoj vedecký inštinkt“, „Skutočná nesmrteľnosť“, „Zdroje a ďalšie čítanie“.
- Navigácia v hlavičke: Článok, Hodiny, Desaťročie, Test, Nesmrteľnosť.
- Test vedeckého inštinktu: päť otázok náhodne vybraných z desiatich (s ponukou odpovedí, poradie odpovedí je premiešané), s vysvetľujúcou poznámkou po každej odpovedi („Ďalšia otázka“, „Zopakovať test“); na konci odkazy na časti eseje zodpovedajúce nesprávnym odpovediam.
- Tenký indikátor priebehu čítania hore (pri tlači skrytý).
- Tlačidlo „↑“ na návrat na začiatok stránky; prvky sa pri posúvaní objavujú postupne.
- Tlačidlo „Svetlá téma / Nočná téma“ v hlavičke (nočná téma zostáva predvolená; voľba sa uchováva v `localStorage`, ak to prehliadač dovoľuje).
- Obrázok pre sociálny náhľad (`nemurirea-og.png`) na zdieľanie.

## Používateľská príručka

1. Esej čítajte posúvaním stránky alebo použite odkazy v hlavičke (Článok, Hodiny, Desaťročie, Test, Nesmrteľnosť).
2. V časti „Otestujte svoj vedecký inštinkt“ vyberte odpoveď na každú otázku; zobrazí sa vysvetľujúca poznámka.
3. Stlačením „Ďalšia otázka“ pokračujte; na konci stlačením „Zopakovať test“ začnite odznova.
4. Časť „Zdroje a ďalšie čítanie“ obsahuje odkazy na citované zdroje (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobelova cena, arXiv, GlycanAge).
5. Tlačidlo „↑“ vás vráti na začiatok stránky.

## Súkromie a sieť

- Lokálne: jediná hodnota uchovávaná v `localStorage` je voľba témy (kľúč `nemurirea.tema`); `sessionStorage` a IndexedDB sa nepoužívajú a výsledok testu sa neukladá.
- Sieť: nenašiel som žiadne volania `fetch` ani externé skripty a písma; stránka sa načíta z jedného súboru (plus obrázok `nemurirea-og.png`, používaný iba ako sociálny náhľad).
- Externé odkazy (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) sa otvoria, iba ak na ne kliknete. V pätičke stojí: „Jeden súbor, offline, bez telemetrie“.

## Spustenie lokálne / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; esej a test fungujú bez internetu. Odkazy v časti „Zdroje a ďalšie čítanie“ vyžadujú internet.

## Kontrola zdrojov (27.10.2026)

Esej bola napísaná 14. júla 2026 a nebola prepísaná. Dlhovekosť je rýchlo sa vyvíjajúci odbor: to, čo je tu napísané, môžu predbehnúť nové štúdie. Nižšie sú zdroje, ktoré sa dali skutočne overiť 27. októbra 2026 (dátum tejto kontroly).

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Overené 27.10.2026: 20.–23. mája 2026, Allianz MiCo, Miláno; Alberto Beretta predsedá vedeckému výboru a je vedeckým riaditeľom nadácie SoLongevity; Thomas Südhof predstupuje s hlavným príspevkom (22. mája).
- [Dica33 — program ročníka 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Overené 27.10.2026 (článok z 22.04.2026): potvrdzuje dátumy 20.–23. mája 2026 a prítomnosť Thomasa Südhofa, opísaného ako nositeľa Nobelovej ceny za medicínu z roku 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Overené 27.10.2026: ~300 miliónov laboratórnych testov od viac ako milióna žien (Clalit/Izrael a NHANES/USA). Podľa ScienceAlert (13.10.2026) štúdia odvtedy vyšla v Nature Medicine (DOI 10.1038/s41591-026-04614-0) — treba potvrdiť na stránke časopisu; úroveň „preprint“ v režime overovania sa zatiaľ nezmenila.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Ďalšie čítanie o PhenoAge, spomenutom v eseji. Dňa 27.10.2026 sa overilo, že práca existuje (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Ďalšie čítanie o epigenetických hodinách (metylácia DNA). Dňa 27.10.2026 sa overilo, že práca existuje (DOI 10.1186/gb-2013-14-10-r115).

V tejto kontrole sa znova neotvárali (prístup z pracovného prostredia bol obmedzený): rozhovor na SmartLiving.ro, profil na milanlongevitysummit.org, solongevity.com, glycanage.com a stránka Nobelovej ceny. Zostávajú „na overenie autorom“; ich odkazy v zozname vyššie sa nezmenili.

Treba doplniť: 6 z 29 označených tvrdení (väčšinou v historickej časti: Gilgameš, prvý čínsky cisár, alchymisti, Ponce de León, James Bedford) nemá uvedený zdroj — pozri režim „Esej so živými zdrojmi“.

## Overené zdroje pre historické tvrdenia (v2.1.0)

### 2.1.0 — 2026-10-27
- Overené zdroje pre 6 historických tvrdení; 3 čiastočne pokryté, označené.


6 tvrdení, ktoré nemali v režime „Esej so živými zdrojmi“ zdroj, má teraz sekundárne zdroje overené na webe 27. októbra 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), uvedené v časti „Zdroje a čítanie“ (8 jazykov; fr/it/es/pt/de/hu sú strojové preklady, označené).

- Plne pokryté: Gilgameš, Ponce de León, štúdia o starnutí orgánov (NIH).
- ČIASTOČNE pokryté (označené v dialógu): ortuť pre prvého cisára (zdroje ju nespomínajú), alchymisti v Európe a arabskom svete / pôvod modernej chémie (zdroj pokrýva elixír a Čínu), „−196 °C“ pre Bedforda (zdroj hovorí „teoreticky“).
- Text eseje sa nezmenil. Sekundárne zdroje nenahrádzajú primárne. Nové testy: `tests/surse-noi.test.mjs`.

## História / Zoznam zmien

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu. Dotykové plochy/text opravené v aplikácii.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 so 600 000 iteráciami, ochrana proti clickjackingu.

### 1.2.2 — 2026-10-22
- Mobil: text má najmenej 12 px a tlačidlá a polia majú na úzkych obrazovkách väčšie dotykové plochy.
- Mobil: opravené 2 px horizontálne pretekanie hlavičky (tlačidlo témy už na obrazovkách 360 px nevyčnieva); odkazy v zozname referencií majú väčšie dotykové plochy.

### 1.1.0 — 2026-10-14
- Záloha a označovanie údajov (fff-kit).

### 1.0.0 — 12. októbra 2026
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (pätička).

### 11.10.2026 (tretia aktualizácia) — 11. októbra 2026
- Voliteľná svetlá téma (tlačidlo v hlavičke; kontrast overený nástrojom axe v oboch témach, na desktope aj na mobile); nočná téma zostáva predvolená.
- CSP: `connect-src 'none'`.

### 11.10.2026 (druhá aktualizácia) — 11. októbra 2026
- Test: sada sa rozšírila z 5 na 10 otázok (všetky vychádzajú z textu eseje); každé kolo náhodne vyberie 5, takže opakovanie už neopakuje tie isté otázky; výsledok odkazuje na časti, ktoré treba prečítať znova.
- Indikátor priebehu čítania.

### 11.10.2026 — 11. októbra 2026
- Test: poradie možností odpovedí sa premiešava pre každú otázku a každé opakovanie (správna odpoveď už nie je takmer vždy druhou možnosťou).
- Pridaná prísna Content-Security-Policy (skript s hashom, bez sieťových pripojení); kontrola axe bez porušení.

## Licencia

MIT — pozri súbor `LICENSE`. Pätička aplikácie uvádza: „© 2026 Centrul STRING · Text and layout: Alexio“.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Aplikácia uvádza Centrul STRING (CSPCF) ako vydavateľa série Nemurirea v rámci Atlantykron 2026.

## Zhrnutie

NEMURIREA je esej v rumunčine v jedinom súbore o biologických hodinách starnutia a vede o dlhovekosti (súčasť série Nemurirea, Atlantykron 2026) s krátkym kvízom s ponukou odpovedí. Vychádza z rozhovoru s prof. Albertom Berettom a z údajov Milan Longevity Summit 2026. Nenašlo sa žiadne úložisko prehliadača ani externé požiadavky; je informatívna, nie lekárske poradenstvo.
