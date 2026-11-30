# NEMURIREA — Epoka që shkruan fatin tonë biologjik

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 22.11.2026

**Statusi:** i qëndrueshëm · **Offline:** i plotë për esenë dhe kuizin; lidhjet te „Burimet dhe leximet e mëtejshme“ kërkojnë internet

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ese interaktive për orët biologjike dhe shkencën e jetëgjatësisë, pjesë e serisë Nemurirea, Atlantykron 2026.

**Aplikacioni online:** https://chiuta.github.io/Nemurirea/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

NEMURIREA është një faqe eseje në një skedar të vetëm HTML, e nënshkruar nga Alexio, e datuar 14/07/2026 (rreth 9 minuta lexim). Fillon nga intervista që Elena Oceanu zhvilloi me prof. dr. Alberto Beretta, botuar në SmartLiving.ro, dhe nga të dhënat e paraqitura në Milan Longevity Summit 2026; teksti thekson se idetë shkencore u përkasin Berettës dhe studiuesve të cituar, ndërsa interpretimi dhe struktura i përkasin autorit të esesë. Eseja është informuese dhe edukative dhe nuk përbën këshillë mjekësore (deklaratë e bërë në aplikacion).

## Veçoritë

- **Ese me burime të gjalla (v2.0.0):** një mënyrë verifikimi lidh 29 pohime me burimet në listën e vetë esesë, me nivel besueshmërie sipas llojit të burimit (parësor/zyrtar, parabotim i pavlerësuar, dytësor, interes tregtar, pa burim të cituar, mendim i autorit); një dialog për atë që mund dhe s’mund të nxirret si përfundim, një shenjë personale „e kam kontrolluar“ dhe një regjistër CSV. Lidhjet tregojnë atribuimin e esesë, jo verifikim të pavarur; nuk është këshillë mjekësore.
- Ese në seksione: „Ëndrra dhjetëmijëvjeçare“ (një kronologji nga Gilgameshi te krionika), „Orët e vërteta“ (ora epigjenetike, GlycanAge, orët proteomike), „Tri zbulime nga Milan Longevity Summit 2026“, „Dekada vendimtare“, „Si ta dallosh shkencën nga marketingu“, „Provo instinktin tënd shkencor“, „Pavdekësia e vërtetë“, „Burimet dhe leximet e mëtejshme“.
- Navigimi në krye: Artikulli, Orët, Dekada, Testi, Pavdekësia.
- Testi i instinktit shkencor: pesë pyetje të zgjedhura rastësisht nga dhjetë (me zgjedhje të shumëfishtë, renditja e përgjigjeve e përzier), me një shënim shpjegues pas çdo përgjigjeje („Pyetja tjetër“, „Ribëje testin“); në fund, referime te seksionet e esesë që u përgjigjen përgjigjeve të gabuara.
- Shirit i hollë i ecurisë së leximit në krye (i fshehur gjatë printimit).
- Butoni „↑“ për t’u kthyer në krye të faqes; elementët shfaqen gradualisht gjatë lëvizjes.
- Butoni „Tema e çelët / Tema e natës“ në krye (tema e natës mbetet e parazgjedhura; zgjedhja ruhet në `localStorage`, nëse shfletuesi e lejon).
- Imazh pamjeje paraprake për rrjetet sociale (`nemurirea-og.png`) për ndarje.

## Udhëzues përdorimi

1. Lexoni esenë duke lëvizur faqen, ose përdorni lidhjet në krye (Artikulli, Orët, Dekada, Testi, Pavdekësia).
2. Në seksionin „Provo instinktin tënd shkencor“, zgjidhni një përgjigje për çdo pyetje; shfaqet shënimi shpjegues.
3. Shtypni „Pyetja tjetër“ për të vazhduar; në fund shtypni „Ribëje testin“ për të nisur nga e para.
4. Seksioni „Burimet dhe leximet e mëtejshme“ përmban lidhjet te burimet e cituara (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Çmimi Nobel, arXiv, GlycanAge).
5. Butoni „↑“ ju çon përsëri në krye.

## Privatësia dhe rrjeti

- Lokalisht: e vetmja vlerë e ruajtur në `localStorage` është zgjedhja e temës (çelësi `nemurirea.tema`); `sessionStorage` dhe IndexedDB nuk përdoren, dhe rezultati i testit nuk ruhet.
- Rrjeti: nuk gjeta thirrje `fetch` as skripte apo shkronja të jashtme; faqja ngarkohet nga një skedar i vetëm (plus imazhi `nemurirea-og.png`, përdorur vetëm si pamje paraprake për rrjetet sociale).
- Lidhjet e jashtme (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) hapen vetëm nëse klikoni mbi to. Fundfaqja thotë „Një skedar i vetëm, offline, pa telemetri“.

## Ekzekutimi lokalisht / offline

Shkarkoni `index.html` dhe hapeni në një shfletues; eseja dhe testi funksionojnë pa internet. Lidhjet te „Burimet dhe leximet e mëtejshme“ kërkojnë internet.

## Rishikimi i burimeve (27.10.2026)

Eseja u shkrua më 14 korrik 2026 dhe nuk është rishkruar. Jetëgjatësia është një fushë që ndryshon shpejt: ajo që shkruhet këtu mund të tejkalohet nga studime të reja. Më poshtë janë burimet që mund të kontrolloheshin realisht më 27 tetor 2026 (data e këtij rishikimi).

- [Milan Longevity Summit 2026 — programi (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Kontrolluar më 27.10.2026: 20–23 maj 2026, Allianz MiCo, Milano; Alberto Beretta kryeson komitetin shkencor dhe është drejtor shkencor i Fondacionit SoLongevity; Thomas Südhof mban fjalën kryesore (22 maj).
- [Dica33 — programi i edicionit 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Kontrolluar më 27.10.2026 (artikulli i 22.04.2026): konfirmon datat 20–23 maj 2026 dhe praninë e Thomas Südhof, të përshkruar si laureat i Nobelit në Mjekësi i vitit 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Kontrolluar më 27.10.2026: ~300 milionë teste laboratorike nga mbi një milion gra (Clalit/Izrael dhe NHANES/SHBA). Sipas ScienceAlert (13.10.2026) studimi që atëherë është botuar në Nature Medicine (DOI 10.1038/s41591-026-04614-0) — për t’u konfirmuar në faqen e revistës; niveli „parabotim“ në mënyrën e verifikimit nuk është ndryshuar ende.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Lexim i mëtejshëm mbi PhenoAge, të përmendur në ese. Kontrolluar më 27.10.2026 që punimi ekziston (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Lexim i mëtejshëm mbi orën epigjenetike (metilimi i ADN-së). Kontrolluar më 27.10.2026 që punimi ekziston (DOI 10.1186/gb-2013-14-10-r115).

Nuk u rihapën në këtë rishikim (qasja nga mjedisi i punës ishte e kufizuar): intervista në SmartLiving.ro, profili në milanlongevitysummit.org, solongevity.com, glycanage.com dhe faqja e Nobelit. Ato mbeten „për t’u kontrolluar nga autori“; lidhjet e tyre në listën e mësipërme nuk u ndryshuan.

Për t’u plotësuar: 6 nga 29 pohimet e shënuara (kryesisht në pjesën historike: Gilgameshi, perandori i parë i Kinës, alkimistët, Ponce de León, James Bedford) nuk kanë burim të cituar — shihni mënyrën „Ese me burime të gjalla“.

## Burime të verifikuara për pohimet historike (v2.1.0)

### 2.1.0 — 2026-10-27
- Burime të verifikuara për 6 pohimet historike; 3 të mbuluara pjesërisht, të shënuara.


6 pohimet që nuk kishin burim në mënyrën „Ese me burime të gjalla“ tani kanë burime dytësore të kontrolluara në internet më 27 tetor 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), të listuara te „Burimet dhe leximet“ (8 gjuhë; fr/it/es/pt/de/hu janë përkthime automatike, të shënuara).

- Plotësisht të mbuluara: Gilgameshi, Ponce de León, studimi i plakjes së organeve (NIH).
- PJESËRISHT të mbuluara (të shënuara në dialog): merkuri te perandori i parë (burimet nuk e përmendin), alkimistët në Evropë dhe në botën arabe / origjina e kimisë moderne (burimi mbulon eliksirin dhe Kinën), „−196 °C“ për Bedfordin (burimi thotë „teorikisht“).
- Teksti i esesë nuk u ndryshua. Burimet dytësore nuk zëvendësojnë burimet parësore. Teste të reja: `tests/surse-noi.test.mjs`.

## Historiku / Ditari i ndryshimeve

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: zona prekjeje dhe madhësia minimale e tekstit. Zonat e prekjes/teksti u rregulluan në aplikacion.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.2 — 2026-10-22
- Celular: teksti është të paktën 12 px dhe butonat e fushat kanë zona prekjeje më të mëdha në ekranet e ngushta.
- Celular: u rregullua tejkalimi horizontal 2 px i kreut (butoni i temës nuk del më jashtë në ekranet 360 px); lidhjet e listës së referencave kanë zona prekjeje më të mëdha.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 1.0.0 — 12 tetor 2026
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (fundfaqja).

### 11.10.2026 (përditësimi i tretë) — 11 tetor 2026
- Temë e çelët opsionale (butoni në krye; kontrasti u kontrollua me axe në të dyja temat, në kompjuter dhe celular); tema e natës mbetet e parazgjedhura.
- CSP: `connect-src 'none'`.

### 11.10.2026 (përditësimi i dytë) — 11 tetor 2026
- Testi: grupi u zgjerua nga 5 në 10 pyetje (të gjitha të bazuara në tekstin e esesë); çdo raund tërheq 5 rastësisht, kështu që ribërja nuk përsërit më të njëjtat pyetje; rezultati tregon seksionet për t’u rilexuar.
- Shiriti i ecurisë së leximit.

### 11.10.2026 — 11 tetor 2026
- Testi: renditja e opsioneve të përgjigjes përzihet për çdo pyetje dhe çdo ribërje (përgjigjja e saktë nuk është më pothuajse gjithmonë opsioni i dytë).
- U shtua një Content-Security-Policy e rreptë (skript me hash, pa lidhje rrjeti); kontrolli axe pa shkelje.

## Licenca

MIT — shihni skedarin `LICENSE`. Fundfaqja e aplikacionit thotë: „© 2026 Centrul STRING · Teksti dhe faqosja: Alexio“.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Aplikacioni përmend Centrul STRING (CSPCF) si botuesin e serisë Nemurirea në kuadër të Atlantykron 2026.

## Përmbledhje në anglisht

NEMURIREA është një ese me skedar të vetëm në gjuhën rumune mbi orët biologjike të plakjes dhe shkencën e jetëgjatësisë (pjesë e serisë Nemurirea, Atlantykron 2026), me një kuiz të shkurtër me zgjedhje të shumëfishtë. Bazuar në një intervistë me prof. Alberto Beretta dhe të dhëna të Milan Longevity Summit 2026. Nuk u gjet asnjë ruajtje në shfletues dhe asnjë kërkesë e jashtme; është informuese, jo këshillë mjekësore.
