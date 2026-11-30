# NEMURIREA — Das Alter, das unser biologisches Schicksal schreibt

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch** · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Version:** 2.2.3 · **Zuletzt aktualisiert:** 2026-11-22

**Status:** stabil · **Offline:** vollständig für Essay und Test; die Links unter „Quellen und weiterführende Lektüre“ brauchen Internet

Oberflächensprachen: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaktiver Essay über biologische Uhren und die Wissenschaft der Langlebigkeit, in der Reihe Nemurirea, Atlantykron 2026.

**Online-App:** https://chiuta.github.io/Nemurirea/

![Screenshot](screenshot.de.png)

## Was es ist

NEMURIREA ist eine Essay-Seite in einer einzigen HTML-Datei, von Alexio gezeichnet, datiert auf den 14.07.2026 (etwa 9 Minuten Lesezeit). Ausgangspunkt sind das Interview, das Elena Oceanu mit Prof. Dr. Alberto Beretta geführt hat und das auf SmartLiving.ro erschienen ist, sowie die auf dem Milan Longevity Summit 2026 vorgestellten Daten; der Text erklärt, dass die wissenschaftlichen Ideen Beretta und den zitierten Forschenden gehören, während Interpretation und Struktur dem Autor des Essays gehören. Der Essay dient der Information und Bildung und stellt keine medizinische Beratung dar (Hinweis aus der App).

## Funktionen

- Essay in Abschnitten: „Der alte Traum von zehntausend Jahren“ (Zeitleiste von Gilgamesch bis zur Kryonik), „Die wahren Uhren“ (epigenetische Uhr, GlycanAge, Proteom-Uhren), „Drei Entdeckungen vom Milan Longevity Summit 2026“, „Das entscheidende Jahrzehnt“, „Wie man Wissenschaft von Marketing unterscheidet“, „Teste deinen wissenschaftlichen Instinkt“, „Die wahre Unsterblichkeit“, „Quellen und Lektüre“.
- Navigation in der Kopfzeile: Artikel, Die Uhren, Das Jahrzehnt, Der Test, Die Unsterblichkeit.
- Test des wissenschaftlichen Instinkts: fünf zufällig aus zehn gezogene Fragen (Multiple Choice, Antwortreihenfolge gemischt), mit einem erklärenden Hinweis nach jeder Antwort („Nächste Frage“, „Test wiederholen“); am Ende Verweise auf die Essay-Abschnitte, die den falschen Antworten entsprechen.
- Dünne Lesefortschrittsleiste oben (beim Drucken ausgeblendet).
- „↑“-Schaltfläche zum Zurückspringen an den Seitenanfang; Elemente erscheinen beim Scrollen nach und nach.
- Schaltfläche „Helles Thema / Nacht-Thema“ in der Kopfzeile (das Nacht-Thema bleibt Standard; die Wahl wird in `localStorage` gespeichert, falls der Browser es erlaubt).
- Vorschaubild für soziale Netzwerke (`nemurirea-og.png`) zum Teilen.

## Bedienungsanleitung

1. Lies den Essay durch Scrollen oder nutze die Links in der Kopfzeile (Artikel, Die Uhren, Das Jahrzehnt, Der Test, Die Unsterblichkeit).
2. Wähle im Abschnitt „Teste deinen wissenschaftlichen Instinkt“ für jede Frage eine Antwort; der erklärende Hinweis erscheint.
3. Drücke „Nächste Frage“, um fortzufahren; am Ende drückst du „Test wiederholen“, um neu zu beginnen.
4. Der Abschnitt „Quellen und Lektüre“ enthält die Links zu den zitierten Quellen (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nobel Prize, arXiv, GlycanAge).
5. Die „↑“-Schaltfläche bringt dich zurück nach oben.

## Datenschutz und Netzwerk

- Lokal: Der einzige in `localStorage` gespeicherte Wert ist die Themenwahl (Schlüssel `nemurirea.tema`); `sessionStorage` und IndexedDB werden nicht verwendet, und das Testergebnis wird nicht gespeichert.
- Netzwerk: Ich habe keine `fetch`-Aufrufe und keine externen Skripte oder Schriften gefunden; die Seite lädt aus einer einzigen Datei (plus dem Bild `nemurirea-og.png`, das nur als Vorschau für soziale Netzwerke dient).
- Die externen Links (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) öffnen sich nur per Klick. Die Fußzeile erklärt: „Einzelne Datei, offline, ohne Telemetrie“.

## Lokale Ausführung / offline

Lade `index.html` herunter und öffne sie in einem Browser; Essay und Test funktionieren ohne Internet. Die Links unter „Quellen und Lektüre“ benötigen Internet.

## Quellenprüfung (27.10.2026)

Der Essay wurde am 14. Juli 2026 geschrieben und nicht neu verfasst. Die Langlebigkeitsforschung entwickelt sich schnell: Was hier steht, kann durch neue Studien überholt sein. Nachfolgend die Quellen, die am 27. Oktober 2026 (Datum dieser Prüfung) tatsächlich überprüft werden konnten.

- [Milan Longevity Summit 2026 — Programm (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Geprüft am 27.10.2026: 20.–23. Mai 2026, Allianz MiCo, Mailand; Alberto Beretta leitet das wissenschaftliche Komitee und ist wissenschaftlicher Direktor der SoLongevity Foundation; Thomas Südhof hält einen Eröffnungsvortrag (22. Mai).
- [Dica33 — Programm der Ausgabe 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Geprüft am 27.10.2026 (Artikel vom 22.04.2026): bestätigt die Termine 20.–23. Mai 2026 und die Teilnahme von Thomas Südhof, beschrieben als Medizin-Nobelpreisträger 2013.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Geprüft am 27.10.2026: ~300 Millionen Laborwerte von über einer Million Frauen (Clalit/Israel und NHANES/USA). Laut ScienceAlert (13.10.2026) ist die Studie inzwischen in Nature Medicine erschienen (DOI 10.1038/s41591-026-04614-0) — auf der Zeitschriftenseite zu bestätigen; die Stufe „Preprint“ im Prüfmodus wurde noch nicht geändert.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Weiterführende Lektüre zu PhenoAge, im Essay erwähnt. Am 27.10.2026 geprüft, dass der Artikel existiert (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Weiterführende Lektüre zur epigenetischen Uhr (DNA-Methylierung). Am 27.10.2026 geprüft, dass der Artikel existiert (DOI 10.1186/gb-2013-14-10-r115).

Bei dieser Prüfung nicht erneut geöffnet (der Zugriff aus der Arbeitsumgebung war eingeschränkt): das SmartLiving.ro-Interview, das Profil auf milanlongevitysummit.org, solongevity.com, glycanage.com und die Nobel-Seite. Sie bleiben „vom Autor zu prüfen“; ihre Links in der obigen Liste wurden nicht geändert.

Zu ergänzen: 6 der 29 markierten Aussagen (vor allem im historischen Teil: Gilgamesch, der erste Kaiser Chinas, die Alchemisten, Ponce de León, James Bedford) haben keine angegebene Quelle — siehe den Modus „Essay mit lebendigen Quellen“.

## Verified sources for the historical claims (v2.1.0)

### 2.1.0 — 2026-10-27
- Verified sources for the 6 historical claims; 3 partly covered, flagged.


_(English only; not yet translated into this language. Machine translation intentionally not added to avoid errors in technical statements.)_

The 6 claims that had no source in the “Essay with living sources” mode now have secondary sources checked on the web on 27 Oct 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), listed in “Sources and reading” (8 languages; fr/it/es/pt/de/hu are machine translations, marked).

- Fully covered: Gilgamesh, Ponce de León, the organ-aging study (NIH).
- PARTLY covered (flagged in the dialog): mercury for the first emperor (the sources do not mention it), alchemists in Europe and the Arab world / origin of modern chemistry (the source covers the elixir and China), “−196 °C” for Bedford (the source says “theoretically”).
- The essay text was not changed. Secondary sources do not replace primary sources. New tests: `tests/surse-noi.test.mjs`.

## Verlauf / Changelog

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: Touch-Ziele und Mindestschriftgröße. Touch-Ziele/Text in der App korrigiert.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 mit 600.000 Iterationen, Schutz vor Clickjacking.

### 1.2.2 — 2026-10-22
- Mobil: Der Text ist mindestens 12 px groß, und Schaltflächen und Felder haben auf schmalen Bildschirmen größere Touch-Flächen.
- Mobil: Der horizontale Überlauf der Kopfzeile von 2 px wurde behoben (die Themenschaltfläche ragt auf 360-px-Bildschirmen nicht mehr heraus); Links in Literaturlisten haben größere Touch-Flächen.

### 1.1.0 — 2026-10-14
- Datensicherung und Datenkennzeichnung (fff-kit).

### 1.0.0 — 12. Oktober 2026
- Version und Datum der letzten Aktualisierung werden in der App angezeigt (Fußzeile).

### 11.10.2026 (dritte Aktualisierung) — 11. Oktober 2026
- Optionales helles Thema (Schaltfläche in der Kopfzeile; Kontrast mit axe in beiden Themen geprüft, auf Desktop und Mobilgerät); das Nacht-Thema bleibt Standard.
- CSP: `connect-src 'none'`.

### 11.10.2026 (zweite Aktualisierung) — 11. Oktober 2026
- Test: Der Fragenpool wurde von 5 auf 10 Fragen erweitert (alle auf dem Text des Essays beruhend); jede Runde zieht 5 zufällig, sodass eine Wiederholung nicht mehr immer dieselben Fragen bringt; das Ergebnis nennt die Abschnitte zum Nachlesen.
- Lesefortschrittsleiste.

### 11.10.2026 — 11. Oktober 2026
- Der Test: Die Reihenfolge der Antwortoptionen wird bei jeder Frage und jeder Wiederholung gemischt (die richtige Antwort ist nicht mehr fast immer die zweite Option).
- Eine strikte Content-Security-Policy wurde hinzugefügt (Skript mit Hash, keine Netzwerkverbindungen); axe-Prüfung ohne Verstöße.

## Lizenz

MIT — siehe Datei `LICENSE`. Die Fußzeile der App nennt: „© 2026 Centrul STRING · Text und Montage: Alexio“.

## Autor

Alexio — Alexandru-Ionuț Chiuță, Kontakt: alexio@trom.tf. Die App nennt das Centrul STRING (CSPCF) als Herausgeber der Reihe Nemurirea im Rahmen von Atlantykron 2026.

## Zusammenfassung
NEMURIREA ist ein rumänischsprachiger Essay in einer einzigen Datei über biologische Alterungsuhren und die Wissenschaft der Langlebigkeit (Teil der Reihe Nemurirea, Atlantykron 2026) mit einem kurzen Multiple-Choice-Quiz. Grundlage sind ein Interview mit Prof. Alberto Beretta und Daten des Milan Longevity Summit 2026. Es wurden weder Browser-Speicher noch externe Anfragen gefunden; informativ, keine medizinische Beratung.
