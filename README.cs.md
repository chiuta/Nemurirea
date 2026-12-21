# NEMURIREA — Věk, který píše náš biologický osud

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní · **Offline:** kompletní pro esej a kvíz; odkazy v části „Zdroje a další četba“ vyžadují internet

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaktivní esej o biologických hodinách a vědě o dlouhověkosti, součást série Nemurirea, Atlantykron 2026.

**Živá aplikace:** https://chiuta.github.io/Nemurirea/

![Snímek obrazovky](screenshot.en.png)

## Co to je

NEMURIREA je esejová stránka v jediném souboru HTML, podepsaná Alexiem a datovaná 14. 7. 2026 (čtení zabere asi 9 minut). Vychází z rozhovoru, který Elena Oceanu vedla s prof. dr. Albertem Berettou a který byl zveřejněn na SmartLiving.ro, a z údajů prezentovaných na Milan Longevity Summit 2026; text uvádí, že vědecké myšlenky patří Berettovi a citovaným výzkumníkům, zatímco interpretace a struktura patří autorovi eseje. Esej má informativní a vzdělávací charakter a nepředstavuje lékařskou radu (prohlášení uvedené v aplikaci).

## Funkce

- **Esej s živými zdroji (v2.0.0):** režim ověřování propojuje 29 tvrzení se zdroji v seznamu samotné eseje, s úrovní důvěryhodnosti podle typu zdroje (primární/oficiální, nerecenzovaný preprint, sekundární, komerční zájem, bez uvedeného zdroje, názor autora); dialog o tom, co lze a co nelze vyvodit, osobní zaškrtnutí „ověřil jsem to“ a registr ve formátu CSV. Odkazy ukazují přiřazení v eseji, nikoli nezávislé ověření; nejde o lékařskou radu.
- Esej v oddílech: „Desettisíciletý sen“ (časová osa od Gilgameše po kryoniku), „Skutečné hodiny“ (epigenetické hodiny, GlycanAge, proteomické hodiny), „Tři objevy z Milan Longevity Summit 2026“, „Rozhodující dekáda“, „Jak odlišit vědu od marketingu“, „Otestujte svůj vědecký instinkt“, „Pravá nesmrtelnost“, „Zdroje a další četba“.
- Navigace v záhlaví: Článek, Hodiny, Dekáda, Test, Nesmrtelnost.
- Test vědeckého instinktu: pět otázek náhodně vybraných z deseti (výběr z možností, pořadí odpovědí je zamícháno) s vysvětlující poznámkou po každé odpovědi („Další otázka“, „Opakovat test“); na konci odkazy na oddíly eseje odpovídající chybným odpovědím.
- Tenký ukazatel postupu čtení v horní části (při tisku skrytý).
- Tlačítko „↑“ pro návrat na začátek stránky; prvky se při posouvání objevují postupně.
- Tlačítko „Světlé téma / Noční téma“ v záhlaví (noční téma zůstává výchozí; volba se uchovává v `localStorage`, pokud to prohlížeč dovolí).
- Obrázek pro sociální náhled (`nemurirea-og.png`) ke sdílení.

## Návod k použití

1. Čtěte esej posouváním stránky, nebo použijte odkazy v záhlaví (Článek, Hodiny, Dekáda, Test, Nesmrtelnost).
2. V oddílu „Otestujte svůj vědecký instinkt“ zvolte u každé otázky odpověď; zobrazí se vysvětlující poznámka.
3. Stiskem „Další otázka“ pokračujte; na konci stiskem „Opakovat test“ začněte znovu.
4. Oddíl „Zdroje a další četba“ obsahuje odkazy na citované zdroje (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobelova cena, arXiv, GlycanAge).
5. Tlačítko „↑“ vás vrátí na začátek.

## Soukromí a síť

- Lokálně: jedinou hodnotou uloženou v `localStorage` je volba tématu (klíč `nemurirea.tema`); `sessionStorage` a IndexedDB se nepoužívají a výsledek testu se neukládá.
- Síť: nenašel jsem žádná volání `fetch` ani externí skripty či písma; stránka se načítá z jediného souboru (plus obrázek `nemurirea-og.png`, používaný jen jako sociální náhled).
- Externí odkazy (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) se otevřou, jen pokud na ně kliknete. Zápatí uvádí „Jediný soubor, offline, bez telemetrie“.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; esej a test fungují bez internetu. Odkazy v části „Zdroje a další četba“ vyžadují internet.

## Revize zdrojů (27. 10. 2026)

Esej byla napsána 14. července 2026 a nebyla přepsána. Dlouhověkost je rychle se vyvíjející obor: to, co je zde napsáno, mohou předstihnout nové studie. Níže jsou zdroje, které bylo možné skutečně zkontrolovat 27. října 2026 (datum této revize).

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Zkontrolováno 27. 10. 2026: 20.–23. května 2026, Allianz MiCo, Milán; Alberto Beretta předsedá vědeckému výboru a je vědeckým ředitelem Nadace SoLongevity; Thomas Südhof pronáší hlavní přednášku (22. května).
- [Dica33 — program ročníku 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Zkontrolováno 27. 10. 2026 (článek z 22. 4. 2026): potvrzuje data 20.–23. května 2026 a účast Thomase Südhofa, označeného za nositele Nobelovy ceny za medicínu z roku 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Zkontrolováno 27. 10. 2026: ~300 milionů laboratorních testů od více než milionu žen (Clalit/Izrael a NHANES/USA). Podle ScienceAlert (13. 10. 2026) studie mezitím vyšla v Nature Medicine (DOI 10.1038/s41591-026-04614-0) — je třeba potvrdit na stránce časopisu; úroveň „preprint“ v režimu ověřování zatím nebyla změněna.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Další četba o PhenoAge, zmíněném v eseji. Dne 27. 10. 2026 bylo zkontrolováno, že práce existuje (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Další četba o epigenetických hodinách (metylace DNA). Dne 27. 10. 2026 bylo zkontrolováno, že práce existuje (DOI 10.1186/gb-2013-14-10-r115).

V této revizi znovu neotevřeno (přístup z pracovního prostředí byl omezen): rozhovor na SmartLiving.ro, profil na milanlongevitysummit.org, solongevity.com, glycanage.com a stránka Nobelovy ceny. Zůstávají „k ověření autorem“; jejich odkazy ve výše uvedeném seznamu nebyly změněny.

K doplnění: 6 z 29 označených tvrzení (většinou v historické části: Gilgameš, první čínský císař, alchymisté, Ponce de León, James Bedford) nemá uvedený zdroj — viz režim „Esej s živými zdroji“.

## Ověřené zdroje pro historická tvrzení (v2.1.0)

### 2.1.0 — 27. 10. 2026
- Ověřené zdroje pro 6 historických tvrzení; 3 částečně pokryta, označena.


6 tvrzení, která v režimu „Esej s živými zdroji“ neměla zdroj, má nyní sekundární zdroje ověřené na webu dne 27. října 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), uvedené v části „Zdroje a četba“ (8 jazyků; fr/it/es/pt/de/hu jsou strojové překlady, označené).

- Plně pokryto: Gilgameš, Ponce de León, studie stárnutí orgánů (NIH).
- ČÁSTEČNĚ pokryto (označeno v dialogu): rtuť u prvního císaře (zdroje ji nezmiňují), alchymisté v Evropě a arabském světě / původ moderní chemie (zdroj se týká elixíru a Číny), „−196 °C“ u Bedforda (zdroj uvádí „teoreticky“).
- Text eseje nebyl změněn. Sekundární zdroje nenahrazují primární zdroje. Nové testy: `tests/surse-noi.test.mjs`.

## Historie / Seznam změn

### 1.2.4 — 22. 10. 2026

fff-kit 1.1.4: dotykové plochy a minimální velikost textu. Dotykové plochy/text opraveny v aplikaci.

### 1.2.3 — 22. 10. 2026

fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.2 — 22. 10. 2026
- Mobil: text má alespoň 12 px a tlačítka a pole mají na úzkých obrazovkách větší dotykové plochy.
- Mobil: opraveno 2px vodorovné přetečení záhlaví (tlačítko tématu už nepřečnívá na obrazovkách o šířce 360 px); odkazy v seznamu odkazů mají větší dotykové plochy.

### 1.1.0 — 14. 10. 2026
- Záloha a označování dat (fff-kit).

### 1.0.0 — 12. října 2026
- Verze a datum poslední aktualizace se zobrazují v aplikaci (zápatí).

### 11. 10. 2026 (třetí aktualizace) — 11. října 2026
- Volitelné světlé téma (tlačítko v záhlaví; kontrast ověřen nástrojem axe v obou tématech, na počítači i mobilu); noční téma zůstává výchozí.
- CSP: `connect-src 'none'`.

### 11. 10. 2026 (druhá aktualizace) — 11. října 2026
- Test: sada byla rozšířena z 5 na 10 otázek (všechny vycházejí z textu eseje); každé kolo losuje 5 náhodně, takže opakování už neopakuje stejné otázky; výsledek odkazuje na oddíly k opětovnému přečtení.
- Ukazatel postupu čtení.

### 11. 10. 2026 — 11. října 2026
- Test: pořadí možností odpovědí se míchá pro každou otázku a každé opakování (správná odpověď už není téměř vždy druhá možnost).
- Přidána přísná Content-Security-Policy (skript s hashem, žádná síťová spojení); kontrola axe bez porušení.

## Licence

MIT — viz soubor `LICENSE`. Zápatí aplikace uvádí: „© 2026 Centrul STRING · Text a vzhled: Alexio“.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Aplikace uvádí Centrul STRING (CSPCF) jako vydavatele série Nemurirea v rámci Atlantykronu 2026.

## Anglické shrnutí

NEMURIREA je esej v jediném souboru v rumunštině o biologických hodinách stárnutí a vědě o dlouhověkosti (součást série Nemurirea, Atlantykron 2026) s krátkým kvízem s výběrem z možností. Vychází z rozhovoru s prof. Albertem Berettou a z údajů Milan Longevity Summit 2026. Nebylo zjištěno žádné úložiště prohlížeče ani externí požadavky; je informativní, nikoli lékařskou radou.
