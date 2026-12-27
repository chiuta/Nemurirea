# CHANGELOG

Format: SemVer (MAJOR.MINOR.PATCH). Intrările mai vechi sunt copiate din README (secțiunea „History / Changelog”), neschimbate.

## 2.3.2 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.3.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.3.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## 2.2.5 — 2026-12-13

SEO: adresă canonică pe domeniul propriu, Open Graph și Twitter complete, JSON-LD, robots.txt și sitemap.xml (Article); descrierea paginii adusă sub 160 de caractere; og:image cu adresă absolută.

## 2.2.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.2.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.2.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.2.1 — 2026-11-15

- New: social-sharing buttons (vertical, on the left edge; no external scripts, plain links opened only on click); the magnifier zoom and “fit screen” bar returns to the right edge, vertically centred; fixed overlapping layout at high zoom (panels sized in vh/vw no longer overflow the screen).

## 2.2.0 — 2026-11-15

- New: accessibility on every screen — the “Aa” button (text size, high contrast, no animations, readable text, underlined links, read aloud), a “Back to top” arrow and “Skip to content”; the window always fits the screen; the magnifier zoom and “fit screen” controls now sit on the left edge (fff-kit 1.6.0).

## 2.1.8 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.1.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.1.0 — 2026-10-27 (anterior: 2.0.1)

Surse pentru cele 6 afirmații fără sursă (partea istorică):
- 8 surse secundare noi (S8–S15), verificate pe web la 27.10.2026: Britannica (Qin Shi Huang, elixir, Ponce de León, criogenie), Smithsonian Magazine, New World Encyclopedia (Ghilgameș), Wikipedia (James Bedford), NIH Research Matters (studiul Nature 2023 despre îmbătrânirea organelor). Afișate în „Surse și lecturi” (8 limbi; fr/it/es/pt/de/hu = traducere automată, marcată), tip nou „Enciclopedie / presă de popularizare”, nivel S.
- Modul de verificare: b011, b020, b026 acoperite; b014, b017, b023 cu acoperire PARȚIALĂ, semnalată în chip și în dialog (mercurul nu apare în surse; sursa despre elixir nu acoperă Europa/lumea arabă; „−196 °C” e „teoretic” în sursă).
- Nota „De completat” rescrisă: rămân de verificat cauza morții (mercur), originea chimiei moderne și −196 °C pentru Bedford. Textul eseului nu s-a modificat.
- Teste: `tests/surse-noi.test.mjs` (nou), `tests/surse-vii.test.mjs` actualizat.

---

## 2.0.1 — 2026-10-27 (anterior: 2.0.0)

Revizuire a surselor (doar texte; eseul din 14.07.2026 nu a fost rescris):
- Bloc nou „Revizuirea surselor · 27 octombrie 2026” în secțiunea „Surse și lecturi” (8 limbi) și secțiune echivalentă în README (8 limbi), cu data revizuirii și cu sursele efectiv verificate pe web la această dată: programul Milan Longevity Summit 2026 (PDF) și dica33.it (Beretta, Südhof, 20–23 mai 2026, Milano); preprintul arXiv 2511.05906 (Pridham, Hayut, …, Alon) și semnalarea publicării în Nature Medicine (conform ScienceAlert, de confirmat pe pagina revistei); lecturi suplimentare Levine et al. 2018 (PhenoAge) și Horvath 2013 (ceasul epigenetic), verificate că există (DOI).
- Marcaje „de completat / de verificat de autor”: interviul SmartLiving.ro, profilul și site-urile Milan Longevity Summit / SoLongevity / GlycanAge și fișa Nobel nu au putut fi redeschise la această revizuire; 6 dintre cele 29 de afirmații nu au sursă citată.
- Adăugat „Stare: stabil” și „Offline” în README. Nu s-a schimbat nicio logică și niciun nivel de încredere din modul de verificare.

---

## Istoric anterior (din README.md)

#### 1.2.4 — 2026-10-22

fff-kit 1.1.4: touch targets and minimum text size. Touch targets/text fixed in the app.

#### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 with 600,000 iterations, anti-clickjacking protection.

#### 1.2.2 — 2026-10-22
- Mobile: text is at least 12 px and buttons and fields have larger touch targets on narrow screens.
- Mobile: fixed the 2 px horizontal overflow of the header (the theme button no longer sticks out on 360 px screens); reference-list links have larger touch targets.

#### 1.1.0 — 2026-10-14
- Backup and data labelling (fff-kit).

#### 1.0.0 — 12 October 2026
- The version and the last-updated date are shown in the app (footer).

#### 11.10.2026 (third update) — 11 October 2026
- Optional light theme (button in the header; contrast checked with axe in both themes, on desktop and mobile); the night theme remains the default.
- CSP: `connect-src 'none'`.

#### 11.10.2026 (second update) — 11 October 2026
- Test: the set was extended from 5 to 10 questions (all based on the essay's text); each round draws 5 at random, so retaking no longer repeats the same questions; the result points to the sections to reread.
- Reading-progress bar.

#### 11.10.2026 — 11 October 2026
- The test: the order of the answer options is shuffled for every question and every retake (the correct answer is no longer almost always the second option).
- Added a strict Content-Security-Policy (script with hash, no network connections); axe check with no violations.
