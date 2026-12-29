# Perplexity — research i weryfikacja źródeł JAL

**Data:** 2026-12-29  
**Narzędzie / wersja:** Perplexity (wyszukiwarka + odczyt stron; wersja modelu nieznana)  
**Zakres raportu:** runda 1 — ograniczenia detekcji AI (w tym polski), stronniczość detektorów, odporność na parafrazę, polskie benchmarki. Nie objęto jeszcze: stylometrii, metryk konkretności/spójności/redundancji, kalibracji, badań nad użytecznością sugestii (patrz „Luki").  
**Metoda:** przeczytano abstrakty i fragmenty stron źródłowych; pełne teksty publikacji nie zostały przeanalizowane.

## Raport źródeł

| Publikacja / rok | DOI lub URL | Metoda i język | Wynik | Ograniczenia | Znaczenie dla JAL |
|---|---|---|---|---|---|
| Liang, Yuksekgonul, Mao, Wu, Zou (2023), GPT detectors are biased against non-native English writers, Patterns 4(7):100779 (recenzowana) | doi:10.1016/j.patter.2023.100779 | 7 detektorów GPT; 91 esejów TOEFL i 88 esejów uczniów USA; angielski | Średni odsetek fałszywych alarmów dla TOEFL: 61,3%; eseje native speakerów klasyfikowane prawie bezbłędnie | Mała próba; angielski; detektory z 2023 r. | Uzasadnia D-001/F-001: ryzyko fałszywego oznaczenia zależy od biegłości autora. Nie przenosić liczb na polski. |
| Sadasivan, Kumar, Balasubramanian, Wang, Feizi (2023; TMLR 2025), Can AI-Generated Text be Reliably Detected? | arXiv:2303.11156 | Rekurencyjna parafraza przeciw detektorom (znakowanie wodne, sieci neuronowe, zero-shot, retrieval); angielski | Parafraza istotnie obniża skuteczność detekcji przy niewielkim spadku jakości tekstu | Scenariusz z atakującym; angielski | Zawęża H1: wzorce nie są trwałe po redakcji/parafrazie. |
| Przybyła, Strebeyko, Wróblewska (2025), PolEval 2025 Task 1 Śmigiel | https://aclanthology.org/2025.poleval-main.2/ | Pierwsze zadanie wykrywania tekstu maszynowego dla polskiego; 7 systemów, 3 scenariusze | Najlepsze systemy z treningiem: >90% accuracy na głównym zbiorze; spadek na nowych domenach i generatorach | Dotyczy detekcji pochodzenia, nie jakości | Detekcja w polskim wykonalna, ale słabo się uogólnia; wspiera F-002. |
| Stachura (2025), Perplexity-Driven Contrastive Scoring…; oraz praca o różnicy perplexity (PolEval 2025) | https://aclanthology.org/2025.poleval-main.4/ ; https://aclanthology.org/2025.poleval-main.5/ | Metody zero-shot oparte na perplexity, polskie modele (m.in. PLLuM-12B) | Praca .5: 81,22% accuracy na danych z nieznanymi generatorami | Jedna kampania; szczegółów nie zweryfikowano | Detekcja pochodzenia — poza zakresem JAL; tylko kontekst. |
| CEAID (2026), Benchmark of Multilingual MGT Detection Methods for Central European Languages, ACL Findings 2026 | https://aclanthology.org/2026.findings-acl.1458.pdf | Benchmark: cs, de, hr, hu, pl, sk, sl | Polskie i słoweńskie teksty z social mediów najtrudniejsze do detekcji; transfer międzyjęzykowy obniża skuteczność | Pełnego tekstu nie sprawdzono | Ostrożność wobec krótkich, nieformalnych tekstów (posty SM). |
| Rybak, Mroczkowski, Tracz, Gawlik (2020), KLEJ, ACL 2020, s. 1191–1201 (recenzowana) | doi:10.18653/v1/2020.acl-main.111 | Benchmark rozumienia języka polskiego | Standardowy zestaw oceny modeli dla polskiego | To NLU, nie ocena stylu ani jakości | Dobór modelu bazowego; nie waliduje A1–A10. |
| Przybyła i in. (2025), Śmigiel Dataset | https://aclanthology.org/people/piotr-przybyla/ (wpis autora; zbioru nie zweryfikowano bezpośrednio) | Otwarty zbiór polski do MGT | Pierwszy otwarty zbiór dla polskiego | Zakres, licencja i skład niezweryfikowane | Kandydat na próbki testowe po sprawdzeniu licencji i gatunków. |
| Przegląd: LLM i lingwistyka sądowa (2025), preprint | https://arxiv.org/html/2512.06922 | Przegląd | Stronniczość detektorów, ataki adversarialne i dokumenty hybrydowe jako słabe punkty | Preprint; przegląd | Tło dla ryzyka współautorstwa człowiek–AI. |

## Wnioski i rekomendacje

1. **F-001 — wsparte pośrednio.** Detektory mają wysoki odsetek fałszywych alarmów dla autorów nie-native (Liang 2023) i są podatne na parafrazę (Sadasivan). Dla polskiego brak badania stronniczości — to luka, nie dowód braku problemu.
2. **F-002 (gatunek) — wsparte.** Spadek skuteczności na nowych domenach i generatorach (Śmigiel, CEAID). Rekomendacja: walidować każdy sygnał A1–A10 osobno per gatunek.
3. **Odporność w czasie.** Katalog sygnałów wersjonować i datować.
4. **Jakość a pochodzenie.** Znaleziona literatura polska dotyczy detekcji pochodzenia; nie znaleziono polskich badań walidujących A1–A10 jako miary jakości. Traktować A1–A10 jako hipotezy do walidacji na własnych danych.
5. **Krótkie teksty SM.** CEAID wskazuje je jako najtrudniejsze; zgodne z zasadą z docs/03 o niskiej pewności dla krótkich tekstów.

## Hipotezy do odrzucenia lub zawężenia

- **H1:** „Wzorce AI są stabilne po redakcji/parafrazie” — zawęzić.
- **H2:** „Wyniki angielskie przenoszą się na polski” — odrzucić jako założenie domyślne.
- **H3:** „Jedna lista sygnałów działa dla wszystkich gatunków” — zawęzić do profili gatunkowych.

## Luki (kolejna runda)

- Stylometria polskiego i stabilność cech między gatunkami.
- Miary konkretności, spójności, redundancji, różnorodności składni.
- Polskie narzędzia NLP i ich licencje.
- Kalibracja pewności; badania nad użytecznością wyjaśnialnych sugestii.
- Wpływ tłumaczenia i współautorstwa.

## Pytania do właściciela PA

1. Który gatunek jest priorytetem w v1: posty SM, opisy zdjęć, teksty dłuższe?
2. Czy autorzy to głównie native speakerzy polskiego?
3. Czy zatwierdzasz kolejną rundę researchu według listy luk?

---

# Raport 2 — pogłębienie badań po recenzji technicznej Claude

**Data:** 2026-12-29  
**Narzędzie / wersja:** Perplexity (wyszukiwarka + odczyt stron; wersja modelu nieznana)  
**Podstawa:** README, dokumenty 01–08, DECISIONS.md, recenzja Claude (Raport 1 z 2026-12-29) oraz Raport 1 Perplexity powyżej, który nie został zmieniony.  
**Metoda i zastrzeżenia:** czytano abstrakty i fragmenty stron; fragmenty pełnego tekstu odczytano tylko dla Z3 i Z19. Typy źródeł: [R] recenzowane, [P] preprint, [K] materiały lub abstrakty konferencyjne, [W] popularne lub wtórne. Wyniki angielskie, niemieckie i francuskie nie są przenoszone na polski. Nie podaję progów liczbowych; liczby poniżej to wyniki cytowanych badań, nie zalecenia dla JAL. Fakty, interpretacje i rekomendacje są rozdzielone. Oznaczenia [Z…] odsyłają do listy źródeł na końcu.

## 1. Stabilność indywidualnego stylu

**Fakty**

- Weryfikacja autorstwa pogarsza się przy zmianie gatunku. W benchmarku AVShift (jedna niemiecka platforma: fora, recenzje, opowiadania) model LLM miał F1 0,89 dla recenzji i tracił ok. 0,2 F1 po treningu na innym gatunku. Po ujednoliceniu długości (500 słów) i liczby próbek wyniki międzygatunkowe wynosiły 0,67–0,68 [Z3, P].
- Ten sam preprint: średnia „stabilność” cech ręcznych 0,22 (mediana 0,25), 80% cech ze stabilnością dodatnią, ale brak uniwersalnego zestawu stabilnych cech — zależy od pary gatunków. Wśród najmniej stabilnych była średnia długość wiadomości [Z3, P].
- Dryf w czasie: dla recenzji F1 spadło z 0,90 (odstęp 0–12 miesięcy) do 0,69 (9–10 lat). W tym zbiorze nie zaobserwowano istotnego spadku związanego z „erą AI” [Z3, P].
- Zmienność między autorami jest większa niż wewnątrz autora, a styl zwykle zmienia się płynnie w ciągu życia [Z4, R], także stopniowo, bez skoku [Z5, R]. Dryf jest specyficzny dla autora [Z40, P; Z41]. Styl zależy od tła, gatunku, okresu, tematu, formy i odbiorcy [Z7, R].
- Minimalna próbka w atrybucji: od 2 500 słów (łacina) do ok. 5 000 (większość korpusów, w tym polskie powieści) [Z1, R]. Abstrakt konferencyjny tego samego autora podaje poniżej 2 000 słów dla nowej metody (100 angielskich i 100 polskich powieści) [Z2, K]. To zadanie atrybucji na powieściach, nie analiza krótkich tekstów użytkowych.
- Odporność cech na gatunek, temat i czas była w 2013 r. postulatem, a wpływ gatunku — słabo zbadany [Z6, K]. Istnieje badanie wpływu zmiany domeny na grupy cech (słowa funkcyjne, złożoność i różnorodność leksykalna, czytelność, morfologia, n-gramy POS) [Z8, K]; jego wyników nie czytałem.

**Interpretacje**

- Wyniki wspierają zasadę z docs/04 (osobne profile gatunkowe, brak założenia stałości) i punkt 6.2 recenzji Claude.
- Dryf zaczyna się wcześnie (w AVShift duży spadek już po pierwszym roku), więc profil wymaga daty próbek.
- Podobieństwo bez identyfikacji autora: literatura mierzy je głównie dla atrybucji. Miara stabilności cechy z Z3 (zmienność wewnątrz autora względem zmienności między autorami) pozwala oceniać cechy bez wskazywania osoby, ale wymaga zewnętrznego korpusu wielu autorów w tym samym gatunku. Nie znalazłem badania walidującego porównanie z własnym profilem jako narzędzie redakcyjne.

**Brak:** polskich badań stabilności stylu jednej osoby między gatunkami użytkowymi i internetowymi.

## 2. Jakość tekstu

| Obszar | Źródło | Wynik | Ograniczenia |
|---|---|---|---|
| Konkretność | Z9, Z10 [R] | Klasyfikator zdań ogólnych i szczegółowych; korpus zdań z wiadomości oznaczonych przez sędziów | Angielski, newsy; autorzy zapowiadają osobną klasę dla niektórych braków konkretu, bo ogólność bywa uzasadniona kontekstem |
| Pusta interpretacja | Z11 [R] | Zdania z losowo zestawionych modnych słów były oceniane jako głębokie; odbiorcy różnią się podatnością | Zdania sztuczne, nie teksty naturalne; angielski; brak metody automatycznego wykrywania w tekście naturalnym |
| Spójność | Z12 [R] | 26 wskaźników spójności z Coh-Metrix nie różnicowało esejów wysoko i nisko ocenionych i nie korelowało z ocenami; najlepiej przewidywały jakość złożoność składniowa, różnorodność leksykalna (MTLD) i częstość słów | Eseje, angielski; wynik negatywny dla spójności mierzonej wskaźnikami powierzchniowymi |
| Różnorodność / redundancja | Z13 [R] | MTLD jako jedyny z porównanych wskaźników nie zależał od długości tekstu | Angielski; mierzy różnorodność leksykalną, nie redundancję treści; nie znalazłem walidowanej miary redundancji informacyjnej |
| Ton / formalność | Z14 [R] | Ludzkie oceny formalności w czterech gatunkach i model predykcji; wyniki zależne od gatunku | Angielski; formalność nie jest tożsama z adekwatnością tonu |
| Czytelność | Z15, Z16 [R] | Wzory czytelności często zawodzą: średnia skuteczność wskazywania trudnych pytań ankietowych poniżej 50%, duże rozbieżności między wzorami; krytyka trafności (długość zdania i słowa słabo przewidują zrozumienie) | Krytyka głównie z angielskiego; polskie wskaźniki: Z39 (za recenzją Claude, nie weryfikowałem) |

Naturalność: nie znalazłem zweryfikowanej metody pomiaru. Z17 i Z18 opisują odmienność tekstów LLM, a nie jakość.

**Interpretacje**

- Odróżnianie problemu od zabiegu: żadne źródło nie podaje metody automatycznej. Źródła wskazują, że potrzebny jest kontekst (gatunek, cel: Z10, Z14), więc rozstrzygać może tylko autor lub człowiek oceniający.
- Z12 ostrzega, że wskaźnik „brzmiący jak jakość” (spójność) może nie korelować z ocenami ekspertów. Dotyczy to A5 i ewentualnych miar spójności.

## 3. Użyteczność uwag redakcyjnych

**Fakty**

- Meta-analiza informacji zwrotnej (607 efektów, 23 663 obserwacji): średnio poprawa (d = 0,41), ale ponad jedna trzecia interwencji pogorszyła wyniki; skuteczność malała, gdy uwaga przesuwała się z zadania ku osobie [Z20, R]. To nie jest badanie pisania.
- Automatyczna informacja zwrotna w pisaniu: meta-analiza 26 badań (2 468 uczestników) g = 0,861 [Z21, R]; inna meta-analiza g = 0,55 z istotną heterogenicznością [Z22, R]; meta-synteza 11 przeglądów: skuteczność dla warstwy powierzchniowej (gramatyka, pisownia), ograniczona dla wyższego poziomu (np. argumentacja) [Z23, R]. Badania dotyczą uczniów i studentów; przeniesienie na dorosłych autorów tekstów użytkowych nie jest zweryfikowane.
- Uzasadnienia zmian oceniano jako pomocne w badaniu współpracy przy pisaniu [Z24, R]; to deklaracje, nie pomiar efektu.
- Zgodność ocen: Z25 opisuje alfę Krippendorffa, pi Scotta i kappę Cohena i wskazuje, że ważone współczynniki typu alfa mogą być odpowiedniejsze, ale ich interpretacja jest trudniejsza [R].
- Ludzie też się nie zgadzają: przegląd brytyjski uznaje brak zgodności ocen esejów za fakt historyczny, zależny m.in. od jakości próbki [Z26]; w korpusie PERSUADE oceniający uznawali bardzo różne profile pisania za równie skuteczne [Z27, R]; eksperci, AI i nauczyciele kładli nacisk na różne konstrukty [Z32, R].
- Sędziowie AI: niska zgodność wewnętrzna między uruchomieniami [Z28, R]; w tym samym badaniu zgodność ekspertów była największa dla spójności, mniejsza dla płynności, najmniejsza dla trafności. Zgodność LLM z ludźmi niższa niż ludzi między sobą [Z29, P]; korelacje sędziów LLM z ludźmi w jednym audycie .47–.56 [Z30, P]. Przeciwnie: porównania parami dały akceptowalną rzetelność dla ekspertów, crowdsourcingu i GPT-4o na 90 esejach arabskich [Z31, R]. Wyniki mieszane, żadne dla polskiego.

**Interpretacje**

- Im wyższy poziom uwagi (A6–A8: argumentacja, treść), tym słabsze dowody korzyści (Z23) i niższa zgodność ocen (Z26–Z30). To obszar, w którym założenie „uwaga pomaga” jest najmniej poparte.
- Odrzucenie uwagi przez autora (miara z recenzji Claude) jest sygnałem trafności tylko częściowo, bo autor może odrzucić uwagę trafną. Nie znalazłem badania sprawdzającego tę miarę. Zgodność autor–recenzent warto raportować osobno od zgodności recenzent–recenzent.
- Uwagi o tekście, nie o osobie (Z20) — spójne z D-001.

**Brak:** badań pomiaru pomocności uwag dla dorosłych autorów tekstów użytkowych, w tym po polsku.

## 4. Polszczyzna

| Zasób lub badanie | Zawartość | Znaczenie i ograniczenia |
|---|---|---|
| KWJP, LREC 2026 [Z33, R] | Korpus odniesienia; tylko teksty redagowane; wyłączono teksty mówione i internetowe (ok. 15% NKJP); typy: fikcja, non-fiction, publicystyka | Publicystyka tak; fora, blogi i posty nie wchodzą — brak podstawy dla SM |
| plTenTen [Z34, W] | Korpus webowy; część Polish Web 2019 z adnotacją gatunku (m.in. blog, dyskusja, wiadomości) | Warunki licencji niezweryfikowane |
| Korpus PLLuM [Z35, P] | Dokumenty pogrupowane wg stylu funkcjonalnego i kanału, głównie źródła internetowe | Zasób do trenowania modeli; dostępność nie sprawdzona |
| Analiza tekstów 4 LLM-ów po polsku, LingVaria 2026 [Z36, R] | Ręczna analiza, typologia błędów, tematy maturalne | Tylko abstrakt; teksty maszynowe, nie jakość tekstów ludzkich |
| AMU-GEC [Z37, R] | Benchmark poprawności gramatycznej, teksty rodzimych użytkowników, adnotacja językoznawców | Poprawność, nie styl ani jakość |
| Rejestr internetowy: komentarze YouTube PL i CZ 2021–2023 [Z38, R] | Analiza rejestru, klastrowanie stylistyczne | Tylko abstrakt |

**Interpretacja:** nie znalazłem polskiego korpusu tekstów użytkowych z ocenami jakości lub konkretności, polskiej walidowanej miary redundancji ani spójności, ani badań walidujących A1–A10. Detekcja AI (Raport 1) i poprawność (Z37) nie są jakością. Narzędzia i licencje opisał Claude (punkt 4 jego recenzji); nie powtarzam.

## 5. Kontrargumenty wobec A1–A10

| Obszar | Znalezione dowody | Ocena |
|---|---|---|
| A1 | Nie znalazłem badań o wpływie monotonii składniowej na czytelnika ani walidacji miar | Brak dowodów; do walidacji |
| A2 | 15 mln streszczeń PubMed: 900 słów o nadmiernej częstości po 2013 r., z czego 45,2% to słowa stylistyczne, nagły wzrost po upowszechnieniu LLM [Z18, R]; LLM preferują określone struktury i słabiej oddają zmienność gatunkową [Z17, R] | Zjawisko istnieje, słownik się starzeje (potrzebna data). Dotyczy angielskiego i streszczeń; mierzy częstość w tekstach z LLM, nie szkodę dla czytelnika |
| A3 | Pilot [Z19, P]: formuła „nie X, lecz Y” ok. dwukrotnie częstsza w tekstach LLM w oratorstwie, rzadsza w nieformalnych odpowiedziach, na poziomie ludzkim w argumentacji, publicystyce i tekstach encyklopedycznych; po korekcie na wielokrotne testy żaden z dwóch wyników nie byłby istotny. Detektor: precyzja 0,82 na tekstach modeli, 0,17 na ludzkich; zgodność adnotatorów kappa 0,35 (włoski zbiór walidacyjny) | Sama konstrukcja jest zwykła u ludzi; bez oceny sensu kontrastu precyzja niska (zgodne z oceną Claude). Mała próba, angielski |
| A4 | Nie znalazłem recenzowanych badań, że mechaniczna reguła trzech obniża jakość. Wzmianki o optimum trzech w perswazji pochodzą z materiału popularnego [Z42, W] | Brak uzasadnienia naukowego |
| A5 | Wskaźniki spójności nie korelowały z ocenami [Z12, R]; nie znalazłem badań o regularności długości akapitów | Brak dowodów; ryzyko, że miara nie mierzy jakości |
| A6 | Zjawisko istnieje u odbiorców [Z11, R]; brak metod wykrywania w tekstach naturalnych; sędziowie AI mało powtarzalni [Z28–Z30] | Uzasadniony problem, niepotwierdzona metoda |
| A7 | Styl LLM: rzeczownikowy, gęsty informacyjnie, źle dopasowany do gatunku [Z17, R]; częstość słów i złożoność składniowa przewidywały oceny esejów [Z12, R] | Częściowe, angielski; polskie wskaźniki (końcówki -ość, -anie) niezwalidowane |
| A8 | Z9, Z10 | Najlepiej opisany operacyjnie (angielski); ogólność bywa celowa |
| A9 | Nie znalazłem badań walidujących szablonowe wstępy i zakończenia jako wadę jakości | Brak dowodów |
| A10 | Z1–Z8, Z40 | Podstawy metody są, lecz w zadaniu atrybucji; warunki: gatunek, czas, długość próbki |

**Interpretacja:** najbardziej podatne na subiektywność są A6, A7 i A8 (zgodność ocen ludzi niska lub zależna od konstruktu: Z26, Z27, Z32). Najsłabiej udokumentowane są A1, A4, A5 i A9.

## Podsumowanie Raportu 2

### Pięć najważniejszych nowych ustaleń

1. Stabilność stylu zależy od pary gatunków i od czasu; brak uniwersalnego zestawu stabilnych cech (Z3; preprint, niemiecki).
2. Dowody korzyści z automatycznych uwag są słabsze dla poziomu argumentacji niż dla poprawek powierzchniowych (Z23), a informacja zwrotna w ogóle pogarsza wyniki w ponad jednej trzeciej interwencji (Z20).
3. Ludzie i sędziowie AI słabo zgadzają się w subiektywnych wymiarach jakości, a sędziowie AI są mało powtarzalni (Z26–Z30); porównania parami dały dobre wyniki w jednym badaniu (Z31).
4. Wskaźniki „brzmiące jak jakość” — spójność Coh-Metrix i wzory czytelności — mają udokumentowane słabe powiązanie z ocenami ludzi (Z12, Z15, Z16).
5. Wzorce kojarzone z LLM (słownictwo, konstrukcja „nie X, lecz Y”) są mierzalne, ale zależą od rejestru i języka, a precyzja na tekstach ludzkich bywa niska (Z18, Z19).

### Obszary z najlepszym uzasadnieniem (interpretacja)

- A10 jako metoda porównania (Z1–Z8), pod warunkiem gatunku, czasu i długości próbki.
- A8 (konkretność): najlepiej opisane operacyjnie (Z9, Z10).
- A2: istnienie zjawiska i potrzeba datowania słownika (Z17, Z18), bez dowodu szkody.

### Wymagają zmiany, zawężenia lub walidacji

- A3: zawęzić do przypadków, gdy druga część nie wnosi rozróżnienia; ocena sensu poza regułami (Z19).
- A1, A4, A5, A9: brak znalezionych dowodów; walidacja na własnych danych lub rezygnacja (decyzja właściciela).
- A6, A7: problem realny (Z11, Z17), ale metoda i powtarzalność nieudowodnione.

### Czego nadal nie możemy uzasadnić

- Że którykolwiek wzorzec A1–A10 obniża jakość tekstu dla polskiego czytelnika.
- Że istnieje polska lista zwrotów A2 i A9 oparta na korpusie.
- Że końcówki rzeczownikowe mierzą abstrakcję po polsku.
- Że sędziowie AI oceniają A6–A8 powtarzalnie po polsku.
- Że reguła trzech lub regularna struktura są wadą.
- Jakichkolwiek progów liczbowych (zagęszczenie, długość tekstu, rozmiar próbki) dla polskich tekstów użytkowych.
- Że przyjęcie uwagi przez autora oznacza poprawę tekstu.

### Badania do wykonania w ramach JAL (propozycje do decyzji właściciela)

1. Pilot adnotacji: co najmniej dwóch niezależnych oceniających, polskie teksty w kilku gatunkach, zgodność per obszar (alfa Krippendorffa z przedziałami ufności, Z25), osobno dla „wzorzec występuje” i „wzorzec szkodzi”.
2. Test powtarzalności sędziego AI: ten sam tekst wielokrotnie i na różnych wersjach modelu, porównanie z ludźmi (Z28, Z30).
3. Ślepe porównanie par tekstów (przed i po uwadze) przez czytelników metodą porównań parami (Z31) jako miara pomocności niezależna od decyzji autora.
4. Analiza stabilności cech na własnych próbkach per para gatunków (miara jak w Z3) z zewnętrznym korpusem wielu autorów.
5. Bazowe częstości wzorców A2, A3, A4 i A9 w polskich tekstach ludzkich sprzed 2022 r. w gatunkach docelowych (np. KWJP lub korpus webowy po sprawdzeniu licencji), zanim jakikolwiek próg trafi do specyfikacji.
6. Test ochrony stylu (recenzja Claude, punkt 7.7).

### Porównanie z recenzją Claude

- Zgodne: wzory czytelności jako informacja pomocnicza (Z15, Z16); ostrożność wobec A4 i A10; brak progów bez danych; pilot z ludźmi.
- Uzupełnienia: wynik negatywny dla spójności (Z12), niska powtarzalność sędziów AI (Z28), dryf czasowy stylu (Z3), zależność formuły „nie X, lecz Y” od rejestru (Z19).
- Uwaga do źródeł: wartość poniżej 2 000 słów pochodzi z abstraktu konferencyjnego (Z2), a ok. 5 000 z artykułu (Z1); oba dotyczą atrybucji powieści.

### Pozostałe luki

- Polskie badania stabilności stylu, redundancji, spójności i naturalności.
- Wpływ tłumaczenia i współautorstwa na wskaźniki.
- Kalibracja pewności.

## Lista źródeł Raportu 2 (sprawdzone 2026-12-29)

- Z1 [R] Eder (2015), Does size matter? Authorship attribution, small samples, big problem, DSH 30(2):167–182, doi:10.1093/llc/fqt066
- Z2 [K] Eder (2017), Short samples in authorship attribution: a new approach, abstrakt DH2017, https://dh2017.adho.org/abstracts/341/341.pdf
- Z3 [P] When Writing Style Drifts: Benchmarking Authorship Verification under Distribution Shifts in Genre, Time and the AI-Era, arXiv:2608.17979
- Z4 [R] The Evolution of the Idiolect over the Lifetime: French 19th Century Literature, Cultural Analytics, https://culturalanalytics.org/article/749/galley/644/download/
- Z5 [R] Ross (2019), Tracking the Evolution of Literary Style via Dirichlet–Multinomial Change Point Regression, JRSS A 183(1), https://academic.oup.com/jrsssa/article/183/1/149/7056315
- Z6 [K] Daelemans (2013), Explanation in Computational Stylometry, https://www.clips.uantwerpen.be/~walter/papers/2013/d13.pdf
- Z7 [R] Stylometry and forensic science: A literature review (2024), https://pmc.ncbi.nlm.nih.gov/articles/PMC11707938/
- Z8 [K] Stylometrics Features Under Domain Shift: Do They Really Context-Independent?, doi:10.1007/978-3-030-60276-5_28
- Z9 [R] Louis, Nenkova (2011), Automatic identification of general and specific sentences by leveraging discourse annotations, https://aclanthology.org/I11-1068/
- Z10 [R] Louis, Nenkova (2012), A Corpus of General and Specific Sentences from News, https://aclanthology.org/L12-1384.pdf
- Z11 [R] Pennycook i in. (2015), On the reception and detection of pseudo-profound bullshit, Judgment and Decision Making 10(6):549–563, doi:10.1017/S1930297500006999
- Z12 [R] McNamara, Crossley, McCarthy (2010), Linguistic Features of Writing Quality, doi:10.1177/0741088309351547
- Z13 [R] McCarthy, Jarvis (2010), MTLD, vocd-D, and HD-D, Behavior Research Methods 42:381–392, doi:10.3758/brm.42.2.381
- Z14 [R] Pavlick, Tetreault (2016), An Empirical Analysis of Formality in Online Communication, TACL 4:61–74, doi:10.1162/tacl_a_00083
- Z15 [R] Lenzner (2014), Are Readability Formulas Valid Tools for Assessing Survey Question Difficulty?, doi:10.1177/0049124113513436
- Z16 [R] Readability formulas in the new millennium: What's the use?, doi:10.1145/344599.344638
- Z17 [R] Reinhart i in. (2025), Do LLMs write like humans? Variation in grammatical and rhetorical styles, PNAS 122(8), doi:10.1073/pnas.2422455122
- Z18 [R] Kobak i in. (2025), Delving into LLM-assisted writing in biomedical publications through excess vocabulary, Science Advances 11, doi:10.1126/sciadv.adt3813
- Z19 [P] Boggia (2026), Artificial Epanorthosis, arXiv:2607.21498
- Z20 [R] Kluger, DeNisi (1996), Psychological Bulletin 119(2):254–284, doi:10.1037/0033-2909.119.2.254
- Z21 [R] Zhai, Ma (2023), The Effectiveness of Automated Writing Evaluation on Writing Quality: A Meta-Analysis, doi:10.1177/07356331221127300
- Z22 [R] Fleckenstein, Liebenow, Meyer (2023), Automated feedback and writing: a multi-level meta-analysis, doi:10.3389/frai.2023.1162454
- Z23 [R] A meta-synthesis of automatic writing evaluation research (2026), doi:10.1007/s11423-026-10601-6
- Z24 [R] Why „why”? The Importance of Communicating Rationales for Edits in Collaborative Writing (CHI 2023), doi:10.1145/3544548.3581345
- Z25 [R] Artstein, Poesio (2008), Inter-Coder Agreement for Computational Linguistics, Computational Linguistics 34(4):555–596, doi:10.1162/coli.07-034-R2
- Z26 Meadows, Billington, A review of the literature on marking reliability (raport dla organu rządowego Wielkiej Brytanii), https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/605569/0505_Meadows_and_Billington_CERP_RP.pdf
- Z27 [R] Distinguishing Effective Writing Styles in the PERSUADE Corpus, Journal of Writing Research, https://www.jowr.org/jowr/article/download/1491/1000
- Z28 [R] Rating Roulette: Self-Inconsistency in LLM-As-A-Judge Frameworks, EMNLP Findings 2025, https://aclanthology.org/2025.findings-emnlp.1361.pdf
- Z29 [P] LLMs Do Not Grade Essays Like Humans, arXiv:2603.23714
- Z30 [P] LLM Judges as Raters: A Pre-Registered Audit…, arXiv:2608.29517
- Z31 [R] Comparative judgment and writing quality: reliability and validity across expert, peer, crowdsourced, and LLM-generated judgments (2026), https://link.springer.com/article/10.1186/s40468-026-00456-2
- Z32 [R] Kim (2026), Examining Human–AI Disagreement in EFL Writing Assessment, doi:10.26803/ijlter.25.11.2
- Z33 [R] The Corpus of Contemporary Polish — a New Reference Corpus with Rich Syntactic Annotations, LREC 2026, https://aclanthology.org/2026.lrec-1.907.pdf
- Z34 [W] plTenTen, Sketch Engine, https://www.sketchengine.eu/pltenten-polish-corpus/
- Z35 [P] PLLuM: A Family of Polish Large Language Models, arXiv:2511.03823
- Z36 [R] Linguistic Evaluation of Large Language Models: Error Typologies from Polish Matura Exam Responses, LingVaria 2026, https://doaj.org/article/aa2492a8be284c94bef2759a4f38d207
- Z37 [R] AMU-GEC: A Polish Native Speaker Grammatical Error Correction Benchmark, EMNLP Findings 2026, https://aclanthology.org/2026.findings-emnlp.895.pdf
- Z38 [R] Polish and Czech YouTube comments 2021–2023 (rejestr internetowy), doi:10.1515/lpp-2024-0026
- Z39 [R] Broda i in. (2014), Measuring Readability of Polish Texts: Baseline Experiments, LREC 2014, https://aclanthology.org/L14-1366/ (za recenzją Claude)
- Z40 [P] Authorship identification under domain shift: a survey of stylistic measures and learned author representations, arXiv:2310.00436
- Z41 [typ niepotwierdzony] „I am too old for this style!” A stylometric benchmark of age effect on authorship attribution, https://anthology.ach.org/volumes/vol0003/i-am-too-old-for-this-style-stylometric-benchmark/10.63744@By09x5ZX3yWX.pdf
- Z42 [W] How to Speak Persuasively: The Old Art of Rhetoric, and What Studies Found (materiał popularny, niezweryfikowany), https://www.hacksvitae.com/life-hack/how-to-speak-persuasively-the-old-art-of-rhetoric-and-what-studies-found
