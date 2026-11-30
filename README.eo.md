# NEMURIREA — La epoko, kiu skribas nian biologian sorton

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plena por la eseo kaj la kvizo; la ligiloj en „Fontoj kaj plia legado“ postulas interreton

Lingvoj de la interfaco: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaga eseo pri la biologiaj horloĝoj kaj la scienco de la longviveco, parto de la serio Nemurirea, Atlantykron 2026.

**Reta aplikaĵo:** https://chiuta.github.io/Nemurirea/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

NEMURIREA estas eseo-paĝo en unu sola HTML-dosiero, subskribita de Alexio, datita je 14/07/2026 (ĉirkaŭ 9 minutoj da legado). Ĝi komenciĝas de la intervjuo, kiun Elena Oceanu faris kun prof. d-ro Alberto Beretta, publikigita en SmartLiving.ro, kaj de la datumoj prezentitaj en la Milan Longevity Summit 2026; la teksto deklaras, ke la sciencaj ideoj apartenas al Beretta kaj al la citataj esploristoj, dum la interpreto kaj la strukturo apartenas al la aŭtoro de la eseo. La eseo estas informa kaj eduka kaj ne konsistigas kuracistan konsilon (deklaro farita en la aplikaĵo).

## Funkcioj

- **Eseo kun vivantaj fontoj (v2.0.0):** kontrola reĝimo ligas 29 asertojn al la fontoj en la propra listo de la eseo, kun nivelo de fidindeco laŭ la speco de fonto (primara/oficiala, nerecenzita antaŭpublikigaĵo, sekundara, komerca intereso, neniu citita fonto, opinio de la aŭtoro); dialogo pri tio, kion eblas kaj ne eblas dedukti, persona marko „mi kontrolis tion“ kaj CSV-registro. La ligiloj montras la atribuon de la eseo, ne sendependan kontrolon; ne estas kuracista konsilo.
- Eseo en sekcioj: „La dekmiljara revo“ (templinio de Gilgameŝ ĝis la krionikado), „La veraj horloĝoj“ (la epigenetika horloĝo, GlycanAge, proteomikaj horloĝoj), „Tri malkovroj el la Milan Longevity Summit 2026“, „La decida jardeko“, „Kiel distingi sciencon de merkatiko“, „Provu vian sciencan instinkton“, „La vera senmorteco“, „Fontoj kaj plia legado“.
- Navigado en la kapo: Artikolo, La horloĝoj, La jardeko, La testo, Senmorteco.
- Testo pri scienca instinkto: kvin demandoj hazarde elektitaj el dek (plurelekta, la ordo de la respondoj miksita), kun klariga noto post ĉiu respondo („Sekva demando“, „Refari la teston“); fine, indikoj al la sekcioj de la eseo respondaj al la malĝustaj respondoj.
- Maldika leg-progresa strio supre (kaŝita dum presado).
- Butono „↑“ por reiri al la supro de la paĝo; elementoj aperas iom post iom dum rulumado.
- Butono „Hela etoso / Nokta etoso“ en la kapo (la nokta etoso restas la defaŭlta; la elekto estas konservata en `localStorage`, se la retumilo permesas).
- Bildo por socia antaŭvido (`nemurirea-og.png`) por kunhavigo.

## Uzogvido

1. Legu la eseon rulumante la paĝon, aŭ uzu la ligilojn en la kapo (Artikolo, La horloĝoj, La jardeko, La testo, Senmorteco).
2. En la sekcio „Provu vian sciencan instinkton“, elektu respondon por ĉiu demando; aperas la klariga noto.
3. Premu „Sekva demando“ por daŭrigi; fine premu „Refari la teston“ por rekomenci.
4. La sekcio „Fontoj kaj plia legado“ enhavas la ligilojn al la citataj fontoj (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobel-premio, arXiv, GlycanAge).
5. La butono „↑“ revenigas vin al la supro.

## Privateco kaj reto

- Loke: la sola valoro konservata en `localStorage` estas la elekto de etoso (ŝlosilo `nemurirea.tema`); `sessionStorage` kaj IndexedDB ne estas uzataj, kaj la rezulto de la testo ne estas konservata.
- Reto: mi trovis neniujn alvokojn de `fetch` nek eksterajn skriptojn aŭ tiparojn; la paĝo ŝargiĝas el unu sola dosiero (plus la bildo `nemurirea-og.png`, uzata nur kiel socia antaŭvido).
- La eksteraj ligiloj (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) malfermiĝas nur se vi alklakas ilin. La piedlinio diras „Unu sola dosiero, senrete, sen telemetrio“.

## Ruli loke / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo; la eseo kaj la testo funkcias sen interreto. La ligiloj en „Fontoj kaj plia legado“ postulas interreton.

## Revizio de la fontoj (27.10.2026)

La eseo estis verkita la 14-an de julio 2026 kaj ne estis reverkita. La longviveco estas rapide evoluanta kampo: tio, kio estas skribita ĉi tie, povas esti preterpasita de novaj studoj. Sube estas la fontoj, kiujn eblis efektive kontroli la 27-an de oktobro 2026 (dato de ĉi tiu revizio).

- [Milan Longevity Summit 2026 — programo (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Kontrolite 27.10.2026: 20–23 majo 2026, Allianz MiCo, Milano; Alberto Beretta prezidas la sciencan komitaton kaj estas scienca direktoro de la Fondaĵo SoLongevity; Thomas Südhof faras ĉefprelegon (22 majo).
- [Dica33 — programo de la eldono 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Kontrolite 27.10.2026 (artikolo de 22.04.2026): konfirmas la datojn 20–23 majo 2026 kaj la ĉeeston de Thomas Südhof, priskribita kiel Nobel-premiito pri medicino en 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Kontrolite 27.10.2026: ~300 milionoj da laboratoriaj testoj de pli ol unu miliono da virinoj (Clalit/Israelo kaj NHANES/Usono). Laŭ ScienceAlert (13.10.2026) la studo intertempe aperis en Nature Medicine (DOI 10.1038/s41591-026-04614-0) — konfirmenda en la paĝo de la revuo; la nivelo „antaŭpublikigaĵo“ en la kontrola reĝimo ankoraŭ ne estas ŝanĝita.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Plia legado pri PhenoAge, menciita en la eseo. Kontrolite 27.10.2026, ke la artikolo ekzistas (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Plia legado pri la epigenetika horloĝo (DNA-metiligo). Kontrolite 27.10.2026, ke la artikolo ekzistas (DOI 10.1186/gb-2013-14-10-r115).

Ne remalfermitaj en ĉi tiu revizio (aliro el la labormedio estis limigita): la intervjuo en SmartLiving.ro, la profilo en milanlongevitysummit.org, solongevity.com, glycanage.com kaj la Nobel-paĝo. Ili restas „kontrolendaj de la aŭtoro“; iliaj ligiloj en la supra listo ne estis ŝanĝitaj.

Kompletigenda: 6 el la 29 markitaj asertoj (plejparte en la historia parto: Gilgameŝ, la unua imperiestro de Ĉinio, la alĥemiistoj, Ponce de León, James Bedford) ne havas citatan fonton — vidu la reĝimon „Eseo kun vivantaj fontoj“.

## Kontrolitaj fontoj por la historiaj asertoj (v2.1.0)

### 2.1.0 — 2026-10-27
- Kontrolitaj fontoj por la 6 historiaj asertoj; 3 parte kovritaj, markitaj.


La 6 asertoj, kiuj ne havis fonton en la reĝimo „Eseo kun vivantaj fontoj“, nun havas sekundarajn fontojn kontrolitajn en la reto la 27-an de oktobro 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), listigitajn en „Fontoj kaj legado“ (8 lingvoj; fr/it/es/pt/de/hu estas maŝinaj tradukoj, markitaj).

- Plene kovritaj: Gilgameŝ, Ponce de León, la studo pri maljuniĝo de organoj (NIH).
- PARTE kovritaj (markitaj en la dialogo): hidrargo ĉe la unua imperiestro (la fontoj ne mencias ĝin), alĥemiistoj en Eŭropo kaj en la araba mondo / origino de la moderna kemio (la fonto kovras la eliksiron kaj Ĉinion), „−196 °C“ ĉe Bedford (la fonto diras „teorie“).
- La teksto de la eseo ne estis ŝanĝita. Sekundaraj fontoj ne anstataŭas primarajn fontojn. Novaj testoj: `tests/surse-noi.test.mjs`.

## Historio / Ŝanĝprotokolo

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma grandeco de teksto. Tuŝaj areoj/teksto korektitaj en la aplikaĵo.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 kun 600 000 ripetoj, protekto kontraŭ clickjacking.

### 1.2.2 — 2026-10-22
- Poŝtelefono: la teksto estas almenaŭ 12 px kaj la butonoj kaj kampoj havas pli grandajn tuŝareojn sur mallarĝaj ekranoj.
- Poŝtelefono: korektita la 2 px horizontala superfluo de la kapo (la etosa butono ne plu elstaras sur ekranoj de 360 px); la ligiloj de la referenca listo havas pli grandajn tuŝareojn.

### 1.1.0 — 2026-10-14
- Savkopio kaj etikedado de datumoj (fff-kit).

### 1.0.0 — 12 oktobro 2026
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (piedlinio).

### 11.10.2026 (tria ĝisdatigo) — 11 oktobro 2026
- Laŭvola hela etoso (butono en la kapo; kontrasto kontrolita per axe en ambaŭ etosoj, sur labortablo kaj poŝtelefono); la nokta etoso restas la defaŭlta.
- CSP: `connect-src 'none'`.

### 11.10.2026 (dua ĝisdatigo) — 11 oktobro 2026
- Testo: la aro estis plilongigita de 5 al 10 demandoj (ĉiuj bazitaj sur la teksto de la eseo); ĉiu rondo hazarde tiras 5, do refarado ne plu ripetas la samajn demandojn; la rezulto indikas la sekciojn relegendajn.
- Leg-progresa strio.

### 11.10.2026 — 11 oktobro 2026
- La testo: la ordo de la respondaj opcioj estas miksita por ĉiu demando kaj ĉiu refarado (la ĝusta respondo ne plu estas preskaŭ ĉiam la dua opcio).
- Aldonita strikta Content-Security-Policy (skripto kun haŝo, neniuj retaj konektoj); kontrolo per axe sen malobservoj.

## Licenco

MIT — vidu la dosieron `LICENSE`. La piedlinio de la aplikaĵo diras: „© 2026 Centrul STRING · Teksto kaj aranĝo: Alexio“.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf. La aplikaĵo mencias Centrul STRING (CSPCF) kiel eldoninton de la serio Nemurirea en la kadro de Atlantykron 2026.

## Angla resumo

NEMURIREA estas unudosiera eseo en la rumana lingvo pri la biologiaj maljuniĝaj horloĝoj kaj la scienco de la longviveco (parto de la serio Nemurirea, Atlantykron 2026), kun mallonga plurelekta kvizo. Bazita sur intervjuo kun prof. Alberto Beretta kaj datumoj de la Milan Longevity Summit 2026. Neniu stokado en la retumilo kaj neniuj eksteraj petoj estis trovitaj; ĝi estas informa, ne kuracista konsilo.
