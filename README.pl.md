# NEMURIREA — Wiek, który pisze nasz biologiczny los

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna · **Offline:** pełne dla eseju i quizu; linki w sekcji „Źródła i dalsza lektura” wymagają internetu

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Interaktywny esej o zegarach biologicznych i nauce o długowieczności, część serii Nemurirea, Atlantykron 2026.

**Aplikacja online:** https://chiuta.github.io/Nemurirea/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

NEMURIREA to strona z esejem w jednym pliku HTML, podpisana przez Alexia, datowana na 14.07.2026 (około 9 minut czytania). Wychodzi od wywiadu, który Elena Oceanu przeprowadziła z prof. dr. Alberto Berettą, opublikowanego na SmartLiving.ro, oraz od danych przedstawionych na Milan Longevity Summit 2026; tekst zaznacza, że idee naukowe należą do Beretty i cytowanych badaczy, a interpretacja i struktura do autora eseju. Esej ma charakter informacyjny i edukacyjny i nie stanowi porady medycznej (oświadczenie zawarte w aplikacji).

## Funkcje

- **Esej z żywymi źródłami (v2.0.0):** tryb weryfikacji łączy 29 twierdzeń ze źródłami z listy samego eseju, z poziomem zaufania według typu źródła (pierwotne/oficjalne, preprint bez recenzji, wtórne, interes komercyjny, brak podanego źródła, opinia autora); okno dialogowe o tym, co można, a czego nie można wywnioskować, osobny znacznik „sprawdziłem to” oraz rejestr w formacie CSV. Linki pokazują przypisanie w eseju, a nie niezależną weryfikację; to nie jest porada medyczna.
- Esej w sekcjach: „Marzenie sprzed dziesięciu tysięcy lat” (oś czasu od Gilgamesza po krionikę), „Prawdziwe zegary” (zegar epigenetyczny, GlycanAge, zegary proteomiczne), „Trzy odkrycia z Milan Longevity Summit 2026”, „Decydująca dekada”, „Jak odróżnić naukę od marketingu”, „Sprawdź swój naukowy instynkt”, „Prawdziwa nieśmiertelność”, „Źródła i dalsza lektura”.
- Nawigacja w nagłówku: Artykuł, Zegary, Dekada, Test, Nieśmiertelność.
- Test naukowego instynktu: pięć pytań losowanych z dziesięciu (wielokrotny wybór, kolejność odpowiedzi przetasowana) z wyjaśnieniem po każdej odpowiedzi („Następne pytanie”, „Powtórz test”); na końcu wskazówki do sekcji eseju odpowiadających błędnym odpowiedziom.
- Cienki pasek postępu czytania u góry (ukryty podczas drukowania).
- Przycisk „↑” powrotu na początek strony; elementy pojawiają się stopniowo podczas przewijania.
- Przycisk „Motyw jasny / Motyw nocny” w nagłówku (motyw nocny pozostaje domyślny; wybór jest zapisywany w `localStorage`, jeśli przeglądarka na to pozwala).
- Obraz podglądu w mediach społecznościowych (`nemurirea-og.png`) do udostępniania.

## Instrukcja obsługi

1. Czytaj esej, przewijając stronę, lub użyj linków w nagłówku (Artykuł, Zegary, Dekada, Test, Nieśmiertelność).
2. W sekcji „Sprawdź swój naukowy instynkt” wybierz odpowiedź na każde pytanie; pojawi się wyjaśnienie.
3. Naciśnij „Następne pytanie”, aby kontynuować; na końcu naciśnij „Powtórz test”, aby zacząć od nowa.
4. Sekcja „Źródła i dalsza lektura” zawiera linki do cytowanych źródeł (SmartLiving.ro, Milan Longevity Summit, SoLongevity, Nagroda Nobla, arXiv, GlycanAge).
5. Przycisk „↑” przenosi z powrotem na górę.

## Prywatność i sieć

- Lokalnie: jedyną wartością zapisywaną w `localStorage` jest wybór motywu (klucz `nemurirea.tema`); `sessionStorage` i IndexedDB nie są używane, a wynik testu nie jest zapisywany.
- Sieć: nie znalazłem wywołań `fetch` ani zewnętrznych skryptów czy czcionek; strona ładuje się z jednego pliku (plus obraz `nemurirea-og.png`, używany tylko jako podgląd w mediach społecznościowych).
- Linki zewnętrzne (smartliving.ro, milanlongevitysummit.org, solongevity.com, nobelprize.org, arxiv.org, glycanage.com, centrulstring.ro) otwierają się tylko po kliknięciu. Stopka głosi „Jeden plik, offline, bez telemetrii”.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; esej i test działają bez internetu. Linki w sekcji „Źródła i dalsza lektura” wymagają internetu.

## Przegląd źródeł (27.10.2026)

Esej został napisany 14 lipca 2026 roku i nie był przepisywany. Długowieczność to dziedzina szybko się rozwijająca: to, co tu napisano, może zostać wyprzedzone przez nowe badania. Poniżej źródła, które faktycznie dało się sprawdzić 27 października 2026 roku (data tego przeglądu).

- [Milan Longevity Summit 2026 — program (PDF)](https://www.cdi.it/wp-content/uploads/2026/05/Milan-Longevity-Summit-2026.pdf) — Sprawdzono 27.10.2026: 20–23 maja 2026, Allianz MiCo, Mediolan; Alberto Beretta przewodniczy komitetowi naukowemu i jest dyrektorem naukowym Fundacji SoLongevity; Thomas Südhof wygłasza wykład inauguracyjny (22 maja).
- [Dica33 — program edycji 2026](https://www.dica33.it/notizie/40014/longevity-summit-milano-quattro-giorni-per-ridisegnare.asp) — Sprawdzono 27.10.2026 (artykuł z 22.04.2026): potwierdza daty 20–23 maja 2026 oraz obecność Thomasa Südhofa, opisanego jako laureat Nagrody Nobla w dziedzinie medycyny z 2013 roku.
- [Pridham, Hayut, …, Alon — Dynamics of menopause from deconvolution of millions of lab tests](https://arxiv.org/abs/2511.05906) — Sprawdzono 27.10.2026: ~300 milionów badań laboratoryjnych od ponad miliona kobiet (Clalit/Izrael i NHANES/USA). Według ScienceAlert (13.10.2026) badanie ukazało się od tego czasu w Nature Medicine (DOI 10.1038/s41591-026-04614-0) — do potwierdzenia na stronie czasopisma; poziom „preprint” w trybie weryfikacji nie został jeszcze zmieniony.
- [Levine et al. (2018), Aging 10(4):573–591](https://doi.org/10.18632/aging.101414) — Dalsza lektura o PhenoAge, wspomnianym w eseju. Sprawdzono 27.10.2026, że praca istnieje (DOI 10.18632/aging.101414).
- [Horvath (2013), Genome Biology 14:R115](https://doi.org/10.1186/gb-2013-14-10-r115) — Dalsza lektura o zegarze epigenetycznym (metylacja DNA). Sprawdzono 27.10.2026, że praca istnieje (DOI 10.1186/gb-2013-14-10-r115).

Nie otwarto ponownie w tym przeglądzie (dostęp ze środowiska roboczego był ograniczony): wywiadu na SmartLiving.ro, profilu na milanlongevitysummit.org, solongevity.com, glycanage.com i strony Nobla. Pozostają „do sprawdzenia przez autora”; ich linki na powyższej liście nie zostały zmienione.

Do uzupełnienia: 6 z 29 oznaczonych twierdzeń (głównie w części historycznej: Gilgamesz, pierwszy cesarz Chin, alchemicy, Ponce de León, James Bedford) nie ma podanego źródła — zob. tryb „Esej z żywymi źródłami”.

## Zweryfikowane źródła dla twierdzeń historycznych (v2.1.0)

### 2.1.0 — 2026-10-27
- Zweryfikowane źródła dla 6 twierdzeń historycznych; 3 częściowo pokryte, oznaczone.


6 twierdzeń, które nie miały źródła w trybie „Esej z żywymi źródłami”, ma teraz źródła wtórne sprawdzone w sieci 27 października 2026 (Britannica, Smithsonian Magazine, New World Encyclopedia, Wikipedia, NIH Research Matters), wymienione w sekcji „Źródła i lektura” (8 języków; fr/it/es/pt/de/hu to tłumaczenia maszynowe, oznaczone).

- W pełni pokryte: Gilgamesz, Ponce de León, badanie starzenia się narządów (NIH).
- CZĘŚCIOWO pokryte (oznaczone w oknie dialogowym): rtęć u pierwszego cesarza (źródła o niej nie wspominają), alchemicy w Europie i świecie arabskim / pochodzenie nowoczesnej chemii (źródło dotyczy eliksiru i Chin), „−196 °C” u Bedforda (źródło mówi „teoretycznie”).
- Tekst eseju nie został zmieniony. Źródła wtórne nie zastępują źródeł pierwotnych. Nowe testy: `tests/surse-noi.test.mjs`.

## Historia / Dziennik zmian

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu. Cele dotykowe/tekst poprawione w aplikacji.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.2 — 2026-10-22
- Mobile: tekst ma co najmniej 12 px, a przyciski i pola mają większe cele dotykowe na wąskich ekranach.
- Mobile: naprawiono 2-pikselowe przepełnienie poziome nagłówka (przycisk motywu nie wystaje już na ekranach 360 px); linki na liście odnośników mają większe cele dotykowe.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i oznaczanie danych (fff-kit).

### 1.0.0 — 12 października 2026
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (stopka).

### 11.10.2026 (trzecia aktualizacja) — 11 października 2026
- Opcjonalny motyw jasny (przycisk w nagłówku; kontrast sprawdzony za pomocą axe w obu motywach, na komputerze i na telefonie); motyw nocny pozostaje domyślny.
- CSP: `connect-src 'none'`.

### 11.10.2026 (druga aktualizacja) — 11 października 2026
- Test: zestaw rozszerzono z 5 do 10 pytań (wszystkie oparte na tekście eseju); każda runda losuje 5, więc powtórzenie nie powtarza już tych samych pytań; wynik wskazuje sekcje do ponownego przeczytania.
- Pasek postępu czytania.

### 11.10.2026 — 11 października 2026
- Test: kolejność opcji odpowiedzi jest tasowana dla każdego pytania i każdego powtórzenia (poprawna odpowiedź nie jest już prawie zawsze drugą opcją).
- Dodano ścisłą Content-Security-Policy (skrypt z hashem, brak połączeń sieciowych); kontrola axe bez naruszeń.

## Licencja

MIT — zob. plik `LICENSE`. Stopka aplikacji głosi: „© 2026 Centrul STRING · Tekst i układ: Alexio”.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Aplikacja wymienia Centrul STRING (CSPCF) jako wydawcę serii Nemurirea w ramach Atlantykronu 2026.

## Streszczenie po angielsku

NEMURIREA to jednoplikowy esej w języku rumuńskim o zegarach starzenia biologicznego i nauce o długowieczności (część serii Nemurirea, Atlantykron 2026), z krótkim quizem wielokrotnego wyboru. Oparty na wywiadzie z prof. Alberto Berettą i danych z Milan Longevity Summit 2026. Nie stwierdzono użycia pamięci przeglądarki ani zewnętrznych żądań; ma charakter informacyjny, nie jest poradą medyczną.
