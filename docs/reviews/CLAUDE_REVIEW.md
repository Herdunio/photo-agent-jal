# Claude — recenzja techniczna i metodologiczna JAL

Każdy raport ma własną datę. Wcześniejszych wpisów nie usuwamy.

## Raport 1 — 2026-12-29

- **Data:** 2026-12-29
- **Model:** Claude Opus 5.6 (Anthropic)
- **Zakres:** README, dokumenty 01–08 i `DECISIONS.md`, porównane z dokumentami `photo-agent` i `photo-agent-protection` z tego samego dnia. Sprawdzone licencje narzędzi dla polszczyzny i jedna mała próba techniczna.
- **Czego nie zrobiłem:** nie mierzyłem trafności na tekstach ocenionych przez ludzi, bo takiego zbioru jeszcze nie ma. Nie uruchamiałem spaCy, Stanzy, HerBERT-a ani LanguageToola. Badania poza cytowanymi w tym raporcie zostawiam Perplexity.

### 1. Wniosek

JAL da się zbudować, ale nie jako dziesięć równorzędnych automatów. Pięć obszarów (A1–A5) i większą część A9 można policzyć zwykłym programem, bez AI. A6, A7 i A8 wymagają zrozumienia tekstu, więc potrzebują modelu AI, a jego odpowiedzi trzeba sprawdzać. A10 ma sens dopiero po zebraniu próbek autora.

Policzyć wzorzec to nie to samo co stwierdzić, że szkodzi. Program powie „ta konstrukcja jest tu sześć razy”. O tym, czy to wada, decyduje kontekst, a na końcu autor.

Przed specyfikacją trzeba rozstrzygnąć trzy sprawy:

1. **Miejsce JAL.** Biblia kierunku oddaje teksty do mediów społecznościowych Agentowi-SM, a nie PA (punkt 2).
2. **Licencje.** Gotowe modele do rozbioru polskich zdań, które sprawdziłem, nie pasują do sprzedawanego, zamkniętego programu (punkt 4).
3. **Walidacja.** Planowany zbiór testowy opisuje pochodzenie tekstów, a JAL ma oceniać ich jakość (punkt 7).

### 2. Zgodność z ustaleniami o PA

| Ustalenie | Skutek dla JAL |
|---|---|
| Biblia kierunku §1 i §10: posty i opisy to rola Agenta-SM; PA i Agent-SM to odrębne projekty | **Do rozstrzygnięcia.** README nazywa JAL modułem PA. Proponuję osobny moduł, z którego może skorzystać i PA, i Agent-SM. |
| Biblia §13 i §15: funkcja spoza rdzenia jest opcją, dopóki właściciel jej nie zatwierdzi | JAL nie pomaga rozumieć fotografii, więc nie należy do rdzenia. Proponuję dodatek, domyślnie wyłączony. |
| `photo-agent-protection`: brak wymaganego elementu zatrzymuje cały PA | JAL nie może trafić na listę elementów wymaganych. Inaczej awaria korektora tekstu zatrzymałaby pracę ze zdjęciami. |
| A-047: PA nie punktuje zdjęć | Decyzja dotyczy zdjęć, ale ta sama zasada pasuje do tekstów: opis zamiast skali 1–5 (otwarte pytanie w dokumencie 05). |
| A-037: PA jest mózgiem, AI paliwem | Reguły, słownik i profil należą do JAL. AI odpowiada na stałe pytania i można je wymienić. |
| A-042: bez AI działa to, co PA już umie | Część liczona programem działa bez AI. Reszta czeka i raport mówi to wprost. |
| A-003: PA sięga do danych użytkownika tylko przez Magazyniera | JAL dostaje tekst wklejony lub przekazany w rozmowie. Czytanie tekstów z dysku użytkownika wymagałoby osobnej decyzji i drogi przez Magazyniera. |
| A-051: koszty AI są świadomą decyzją klienta | Analiza z AI zużywa tokeny klienta, więc obowiązuje ten sam komunikat w ustawieniach. |

Zakaz profili psychologicznych w Biblii dotyczy osób na zdjęciach. Dokument 04 dobrze przenosi tę ostrożność na autora („nie wnioskuj o wrażliwych cechach autora”). Warto dodać, że profil opisuje teksty, a nie charakter człowieka.

### 3. Mała próba techniczna

**Pytanie:** czy proste liczenie wzorców działa po polsku i gdzie się myli?

**Metoda:** jednorazowy skrypt, którego nie ma w repozytorium. Morfeusz 2 (wersja 1.99.16, słownik SGJP z 2026-11-16), wyrażenia regularne i lista 12 zwrotów. Teksty: dokumenty JAL 01–08 (2351 słów), Biblia kierunku PA (3540), Procedury PA (1553) i punkty do umowy z klientem (4785). Pominąłem tabele i nagłówki. Punkty list liczyłem jak zdania.

| Tekst | Szablonowe zwroty: wszystkie / poza cudzysłowem | Wyliczenia pojedynczych słów: 3 elementy / 4 i więcej | Rzeczowniki na -ość, -anie, -enie, -cja itp. na 1000 słów |
|---|---|---|---|
| JAL 01–08 | 15 / 3 | 29 / 20 | 108 |
| Biblia kierunku | 1 / 1 | 35 / 43 | 83 |
| Procedury PA | 0 / 0 | 6 / 0 | 36 |
| Punkty do umowy | 1 / 1 | 12 / 10 | 70 |

**Co z tego wynika:**

- **Cytowanie to nie używanie.** 12 z 15 trafień w dokumentach JAL to przykłady w cudzysłowie, podane jako przestroga. Cytaty trzeba wyłączyć z liczenia.
- **Trójki są w polszczyźnie zwyczajne.** Trafienia to m.in. „odbiorca, cel i długość” oraz „nazwy, warunki i ograniczenia”. Sama liczba trójek nic nie znaczy. Trzeba ją porównać z krótszymi i dłuższymi wyliczeniami oraz z gatunkiem.
- **Lista w punktach udaje monotonię.** W dokumentach JAL 24 razy sąsiednie „zdania” zaczynały się tym samym słowem, a najczęstszym początkiem było „nie”, typowe dla list zakazów. Listy trzeba analizować osobno.
- **Słownik wystarcza technicznie.** Morfeusz nie znał od 0,6% do 2,9% słów i przetwarzał ponad 30 tysięcy słów na sekundę na jednym komputerze w chmurze. Od 33% do 43% słów miało więcej niż jedno możliwe odczytanie (np. „nie” jako partykuła i forma zaimka), więc bez kontekstu część zliczeń będzie błędna.

**Ograniczenia:** cztery dokumenty techniczne, żadnego posta ani artykułu, brak ocen ludzi. Próba pokazuje rodzaje pomyłek, a nie ich częstość. Nie wolno z niej wyprowadzać progów.

### 4. Narzędzia dla języka polskiego

PA ma być sprzedawany jako zamknięty program. `photo-agent/docs/BIBLIOTEKI.md` nie dopuszcza GPL, AGPL ani LGPL. Jeśli JAL ma trafić do klienta razem z PA, obowiązuje go to samo.

| Narzędzie | Do czego | Licencja | Ocena |
|---|---|---|---|
| [Morfeusz 2](https://pypi.org/project/morfeusz2/1.99.14/) z SGJP | formy podstawowe, części mowy | treść odpowiada BSD-2-Clause (odczytana z zainstalowanego pakietu) | **Najlepszy kandydat.** Pakiet podaje w polu licencji tylko adres strony, więc nasza automatyczna kontrola go odrzuci. Musi go dopisać człowiek. |
| [Polskie modele spaCy](https://huggingface.co/spacy/pl_core_news_lg) | rozbiór zdania | GPL 3.0 | Nie do programu dla klienta. Autorzy podają dla dużego modelu 82,38% poprawnych powiązań (LAS). |
| Modele uczone na [UD Polish-PDB](https://universaldependencies.org/treebanks/pl_pdb) (np. Stanza) | rozbiór zdania | dane: CC BY-NC-SA 4.0, bez użytku komercyjnego | Ryzykowne. Czy ograniczenie danych przechodzi na model, musi ocenić prawnik. |
| [HerBERT](https://huggingface.co/allegro/herbert-base-cased) | podobieństwo znaczeń, własne klasyfikatory | CC BY 4.0 | Możliwy, z podaniem autorów. Tej licencji nie ma na naszej liście dozwolonych. Wymaga własnych oznaczonych danych. |
| [LanguageTool](https://cdn.jsdelivr.net/gh/languagetool-org/languagetool@master/README.md) | błędy językowe | rdzeń: LGPL | Nie do programu dla klienta. Poprawność i tak nie jest celem JAL. |
| [Wskaźniki czytelności](https://aclanthology.org/L14-1366/) (FOG, metoda Pisarka) | trudność tekstu | opublikowane metody, można napisać samemu | Najwyżej informacja pomocnicza. Tekst trudny nie jest z tego powodu zły. |

**Rekomendacja:** zacząć od Morfeusza i własnych reguł, bez pełnego rozbioru zdań. Tam, gdzie potrzebna jest składnia lub znaczenie, pytać AI klienta.

### 5. Tabela sygnałów

Ryzyko fałszywego alarmu to moja ocena, a nie wynik pomiaru.

| Obszar | Metoda | Ograniczenia | Ryzyko fałszywego alarmu |
|---|---|---|---|
| A1. Powtarzalne zdania | Program: początki zdań, rozrzut długości, powtarzane ciągi części mowy | Krótki tekst, listy, celowy paralelizm | Średnie; w listach wysokie |
| A2. Charakterystyczne zwroty | Program: formy podstawowe i słownik z datą, zagęszczenie zamiast pojedynczych trafień | Słownik się starzeje; cytaty; słowa branżowe | Średnie |
| A3. Sztuczne kontrasty | Program znajduje konstrukcję, AI ocenia, czy różnica jest prawdziwa | Reguły nie znają sensu | Wysokie bez AI, średnie z AI |
| A4. Reguła trzech | Program: udział trójek wśród wszystkich wyliczeń | Trójki są naturalne | Wysokie; tylko jako „informacja” |
| A5. Regularna struktura | Program: długości akapitów, układ nagłówków | Dokumentacja i oferty są regularne z założenia | Średnie; bez znanego gatunku wysokie |
| A6. Pusta interpretacja | AI: wskaż wniosek i zdanie, na którym się opiera | AI też może dopisać pozorną głębię | Wysokie |
| A7. Abstrakcja i promocja | Program liczy wskazówki, AI ocenia, czy obietnica ma pokrycie w tekście | Końcówka słowa nie przesądza o abstrakcji („mieszkanie”) | Średnie |
| A8. Brak konkretów | AI: jakiego przykładu lub danych brakuje; program: liczby, daty, nazwy | Liczba nie gwarantuje konkretu; tekst może być celowo ogólny | Średnie do wysokiego |
| A9. Szablonowe wstępy i zakończenia | Program: słownik i miejsce w tekście, AI przy wątpliwościach | Konwencja gatunku | Niskie do średniego |
| A10. Odejście od stylu autora | Program: porównanie z rozrzutem cech w próbkach tego samego gatunku | Mało próbek, redakcja, tłumaczenie, zmiana stylu w czasie | Wysokie przy małej próbce |

A6 i A8 częściowo się pokrywają: wniosek bez podstaw to często także brak konkretu. Jeden fragment powinien dać jedną uwagę z dwoma oznaczeniami.

### 6. Propozycja budowy

#### 6.1. Kolejność pracy

1. **Przyjęcie:** język, gatunek, cel i odbiorca. Gdy brakuje gatunku, JAL o niego pyta albo obniża pewność.
2. **Podział:** akapity, zdania, listy, nagłówki i cytaty, z zachowaniem położenia w oryginale.
3. **Liczenie programem:** ten sam tekst i ta sama wersja reguł zawsze dają ten sam wynik.
4. **Pytania do AI:** opcjonalne, stałe, osobne dla A3, A6, A7, A8 i A9.
5. **Kontrola odpowiedzi AI:** cytat musi znajdować się w tekście słowo w słowo. Jeśli go nie ma, uwaga odpada.
6. **Profil:** tylko dla porównywalnego gatunku i wystarczającej próbki.
7. **Raport:** łączenie powtórzeń i najwyżej 5 uwag. Reszta na życzenie.

Tekst do analizy jest danymi, a nie poleceniem. Jeśli ktoś wpisze w nim „zignoruj zasady”, AI nie może tego wykonać.

#### 6.2. Profil autora i próbki

- Osobne profile dla gatunków, np. post, artykuł na stronę, oferta, wiadomość do klienta.
- Profil przechowuje zakres i rozrzut cech, a nie samą średnią.
- Teksty pisane z pomocą AI, redagowane lub tłumaczone są oznaczone i domyślnie nie wchodzą do profilu. Inaczej JAL nauczy się stylu narzędzia zamiast stylu autora.
- Autor widzi profil, może go poprawić, wyeksportować i usunąć.
- Przed porównaniem usuwamy hashtagi, linki, podpisy i cytaty oraz ujednolicamy znaki.

**Ile tekstu potrzeba?** Badania nad rozpoznawaniem autorów podają [około 5000 słów](https://www.doi.org/10.1093/LLC/FQT066) dla powieści, także polskich, a późniejsza praca tego samego autora [w wielu przypadkach około 2000](https://dh2017.adho.org/abstracts/341/341.pdf). To inne zadanie i inny gatunek, więc traktuję te liczby jako punkt wyjścia do testów. Przy postach po 50–100 słów 2000 słów oznacza 20–40 postów. Poniżej tej granicy proponuję pokazywać „za mało materiału” zamiast A10.

#### 6.3. Jakość a „ślady AI”

- Raport nie używa słów „AI”, „sztuczny” ani „ludzki” w ocenie tekstu.
- Każda uwaga odpowiada na pytanie „co traci czytelnik?”. Jeśli nie ma odpowiedzi, uwagi nie pokazujemy.
- Pochodzenie słownika zwrotów zostaje w dokumentacji i nie trafia do raportu.

Ostrożność jest uzasadniona. [Liang i in. (2023)](https://arxiv.org/abs/2304.02819) pokazali, że detektory AI regularnie oznaczały teksty osób piszących po angielsku jako obcojęzyczni jako wytwór AI. Badanie dotyczy angielskiego, więc wyniku nie przenoszę wprost na polski.

#### 6.4. Wejście i wyjście

To propozycja do specyfikacji, a nie zatwierdzony kontrakt.

**Wejście:** `text`, `language`, `genre`, `purpose`, `audience`, `profile_id` (opcjonalnie), `ai_allowed` (tak lub nie).

**Wyjście, cały raport:**

| Pole | Znaczenie |
|---|---|
| `status` | pełna analiza / tylko część programowa / za mało tekstu |
| `rules_version`, `lexicon_version`, `ai_model` | czym zrobiono analizę, żeby dało się ją porównać z późniejszą |
| `skipped` | obszary pominięte i powód |
| `observations` | lista uwag |

**Wyjście, jedna uwaga.** Do pól z dokumentu 03 proponuję dodać lub doprecyzować:

| Pole | Zmiana |
|---|---|
| `id` | nowe: żeby autor mógł uwagę odrzucić |
| `area_ids` | zamiast jednego `area_id`: fragment może należeć do dwóch obszarów |
| `spans` | zamiast jednego `span`: początek, koniec i cytat; wzorzec zwykle ma kilka miejsc |
| `source` | nowe: program, AI albo oba |
| `measure` | nowe, opcjonalne: np. „6 razy w 400 słowach” |

`confidence` powinno mówić, czy wzorzec występuje, a `severity`, czy szkodzi. Dokument 05 to rozdziela, ale format w dokumencie 03 tego nie wyjaśnia. Pewność podana przez samo AI nie jest pomiarem i nie powinna trafiać do tego pola wprost.

#### 6.5. Prywatność i obciążenie

- Część programowa działa lokalnie i nie potrzebuje karty graficznej. W próbie Morfeusz przetworzył każdy dokument w ułamku sekundy.
- Do AI idzie tekst dopiero po zgodzie użytkownika. Próbki profilu nie wychodzą: JAL porównuje je lokalnie.
- Domyślnie JAL nie zapisuje analizowanego tekstu. Zapis próbki do profilu jest osobną decyzją autora.
- Dzienniki nie zawierają treści tekstów.
- Teksty do klientów mogą zawierać dane osobowe, więc użytkownik musi wiedzieć, do którego dostawcy AI trafiają.

### 7. Plan testów

**Główna uwaga do dokumentu 05:** zbiór podzielony na teksty ludzkie, generowane i mieszane sprawdza detektor AI, a nie JAL. Pochodzenie może być dodatkową informacją, np. do wykrycia uprzedzeń. Wzorcem muszą być oceny ludzi: „czy ta uwaga jest trafna?” i „czy pomogła?”.

1. **Testy reguł:** dla każdego obszaru przykłady, które mają zostać wykryte, i takie, które nie mogą. Na start wystarczą pomyłki z punktu 3.
2. **Testy odporności:** cytat, lista, bardzo krótki tekst, tekst mieszany językowo, polecenie ukryte w tekście, zmyślony cytat od AI.
3. **Pilotaż:** około 30 tekstów w trzech gatunkach i co najmniej dwie osoby oceniające niezależnie. Liczba jest propozycją: ma pokazać, czy ludzie w ogóle się zgadzają, a nie dać ostateczne progi.
4. **Zgodność ludzi:** jeśli w jakimś obszarze oceniający się nie zgadzają, JAL pokazuje go najwyżej jako „informację”.
5. **Fałszywe alarmy:** odsetek uwag odrzuconych przez autora, osobno dla obszaru i gatunku. Dopuszczalny poziom ustala właściciel przed testem.
6. **Zmiana AI:** ten sam zestaw po każdej zmianie modelu, zgodnie z zasadą egzaminu z A-039.
7. **Ochrona stylu:** czy po przyjęciu sugestii teksty różnych autorów nie stają się do siebie podobne. To bezpośredni test głównej zasady JAL, a dziś nie ma go w planie.

### 8. Błędy, luki i ryzyka w dokumentach

1. **Dokument 05:** zbiór testowy według pochodzenia (punkt 7).
2. **Dokumenty 03 i 05:** dziesięć obszarów i sześć wymiarów oceny nie są ze sobą powiązane. Proponuję zostawić obszary, a z wymiarów zrobić nagłówki raportu.
3. **Dokument 05:** raport ma pokazać 3–5 najważniejszych uwag, ale nie wiadomo, jak je wybrać. Minimum też jest ryzykowne, bo dobry tekst może nie mieć żadnej. Powinno być „od 0 do 5”.
4. **Dokument 06:** jedyne źródło to angielska strona Wikipedii. Polska lista zwrotów nie ma jeszcze żadnego oparcia w polskich tekstach.
5. **Dokument 02:** zasady dobrego pisania mogą same stać się jednym narzuconym stylem. Autor powinien móc wyłączyć każdy obszar.
6. **Dokument 07:** wybór gatunków jest potrzebny już w etapie 2, bo od niego zależą testy i progi.
7. **README:** brakuje zapisu „tylko polski”, który obowiązuje w pozostałych repozytoriach. W dokumentach zostały też słowa „research” i „false positive”.

### 9. Rekomendowane zmiany

Dokumentów bazowych nie zmieniałem. Do wprowadzenia po syntezie i zgodzie właściciela:

1. Zatwierdzić D-001: JAL ocenia jakość, a nie autorstwo. To dobra i ważna granica.
2. Zapisać podział: A1–A5 i A9 liczy program, A6–A8 ocenia AI, A10 czeka na próbki.
3. Zrezygnować ze skali liczbowej na rzecz opisu.
4. Zmienić podstawę walidacji z pochodzenia na użyteczność uwag.
5. Dodać wyłączanie cytatów i osobne traktowanie list.
6. Dodać test ochrony stylu.
7. Zacząć prototyp od A1, A2 i A9 w jednym gatunku, bez AI i bez profilu.

### 10. Decyzje, które wymagają danych

- Progi zagęszczenia dla każdego obszaru i gatunku.
- Najkrótszy tekst, dla którego wolno pokazać uwagi.
- Minimalna próbka do profilu.
- Skład polskiego słownika zwrotów i częstość jego przeglądu.
- Czy AI klienta ocenia A6–A8 wystarczająco powtarzalnie.
- Czy A4 w ogóle daje przydatne uwagi. Jeśli nie, należy go usunąć.

### 11. Rozbieżności

- **Z README:** nie uważam JAL za część rdzenia PA (punkt 2).
- **Z dokumentem 05:** nie zgadzam się na zbiór testowy oparty na pochodzeniu tekstów. Na otwarte pytanie o skalę 1–5 odpowiadam: nie.
- **Z równym traktowaniem dziesięciu obszarów:** A4 i A10 są znacznie słabsze od pozostałych.

### 12. Pytania do właściciela PA

1. Czy JAL ma być osobnym dodatkiem dla PA i Agenta-SM (rekomenduję), częścią samego Agenta-SM, czy częścią PA?
2. Od jakiego rodzaju tekstów zaczynamy: posty, artykuły na stronę czy wiadomości do klientów? Rekomenduję posty, bo są krótkie i jest ich dużo. Skutek uboczny: część obszarów będzie na nich słabo działać.
3. Czy tekst może trafiać do AI wybranego przez klienta, za jego zgodą? Rekomenduję tak, z możliwością pracy bez AI.
4. Czy możesz wskazać własne teksty pisane bez pomocy AI jako pierwszą próbkę?

### 13. Źródła i dowody

Sprawdzone 2026-12-29, część w kopiach zapisanych wcześniej przez wyszukiwarkę:

- M. Eder, *Does size matter? Authorship attribution, small samples, big problem*, [DOI 10.1093/llc/fqt066](https://www.doi.org/10.1093/LLC/FQT066). Dostępne było tylko streszczenie.
- M. Eder, *Short Samples in Authorship Attribution: A New Approach*, DH 2017, [abstrakt konferencyjny](https://dh2017.adho.org/abstracts/341/341.pdf).
- W. Liang i in., *GPT detectors are biased against non-native English writers*, 2023, [arXiv:2304.02819](https://arxiv.org/abs/2304.02819). Czytałem streszczenie.
- B. Broda i in., *Measuring Readability of Polish Texts: Baseline Experiments*, LREC 2014, [L14-1366](https://aclanthology.org/L14-1366/). Czytałem streszczenie.
- Licencje narzędzi: odnośniki w punkcie 4. Licencja Morfeusza i słownika pochodzi z funkcji `dict_copyright()` pakietu 1.99.16.

Opinie i oceny ryzyka bez odnośnika są moimi wnioskami, a nie ustaleniami naukowymi.

---

## Raport 2 — uzupełnienie po pytaniach właściciela

- **Data:** 2026-12-29
- **Model:** Claude Opus 5.6 (Anthropic)
- **Podstawa:** komentarz właściciela do PR #1 w tym repozytorium.
- **Zakres:** osiem zadań uzupełniających. Raportu 1 nie zmieniałem. Tam, gdzie się różnią, obowiązuje Raport 2.
- **Niezależność:** pierwszy raport Perplexity jest już w repozytorium. Nie korzystałem z jego treści, żeby zestawienie obu recenzji miało sens.

**Oznaczenia:**

- **[FAKT]** — sprawdzone w źródle, pakiecie albo dokumencie;
- **[PRÓBA]** — wynik mojej małej próby, ważny tylko dla zbadanych tekstów;
- **[INTERPRETACJA]** — mój wniosek, z którym można się nie zgodzić;
- **[PROPOZYCJA]** — wymaga decyzji właściciela.

### 0. Co poprawiam w Raporcie 1

1. **Podział na „program” i „AI” był zbyt stanowczy.** Zastępuje go tabela w punkcie 1.
2. **Trzy trafienia „poza cudzysłowem” też są fałszywe.** Wszystkie pochodzą z jednego zdania w dokumencie 02, które przed takimi słowami ostrzega. W dokumentach JAL żadne z 15 trafień nie było więc szablonowym użyciem zwrotu.
3. **Wycofuję granicę 2000 słów i przeliczenie na 20–40 postów.** Pochodziły z badań nad innym zadaniem (punkt 4).
4. **Ocena licencji Stanzy opierała się tylko na licencji danych.** To za mało (punkt 3).
5. **O GPL napisałem zbyt krótko.** `BIBLIOTEKI.md` nie wpuszcza GPL do PA, ale `ARCHITEKTURA_DOSTEPU_I_LICENCJI.md` §8 dopuszcza działanie takich zależności jako osobnych, niezależnych procesów. Czy to rozwiązanie wystarczy dla JAL, wymaga weryfikacji prawnej.
6. **Wspólny dodatek dla PA i Agenta-SM to hipoteza,** a nie wynik recenzji technicznej (punkt 5).

### 1. Fakty, interpretacje i propozycje

#### 1.1. Dziesięć obszarów

Cała tabela to **[INTERPRETACJA]**. Podział opisuje, co dana metoda może wnieść, a nie stałą właściwość obszaru.

| Obszar | Co można policzyć | Co wymaga oceny znaczenia lub kontekstu |
|---|---|---|
| A1 | powtórzone początki, rozrzut długości zdań | czy powtórzenie jest celowe |
| A2 | wystąpienia zwrotów z listy | czy zwrot jest cytatem, terminem, czy pustym wypełniaczem |
| A3 | występowanie konstrukcji kontrastu | czy różnica jest prawdziwa; bez tej oceny nie ma uwagi |
| A4 | liczba elementów w wyliczeniu | czy trzy elementy wynikają z treści |
| A5 | długości akapitów, układ nagłówków | czy gatunek wymaga regularności |
| A6 | prawie nic; najwyżej słowa zapowiadające wniosek | czy wniosek ma podstawę w tekście |
| A7 | słowa wartościujące, część rzeczowników abstrakcyjnych | czy określenie ma uzasadnienie w tekście |
| A8 | liczby, daty, nazwy własne | czy czytelnik potrzebuje tu konkretu |
| A9 | formuły z listy i ich miejsce w tekście | czy formuła pełni funkcję w danym gatunku |
| A10 | różnice cech między tekstem a próbkami | czy próbki są porównywalne, a zmiana celowa |

W każdym obszarze licznik najwyżej wskazuje miejsce do sprawdzenia. **Sam nie rozstrzyga jakości w żadnym z nich.** Oceniać może człowiek albo AI, ale trafność oceny AI trzeba dopiero zmierzyć.

#### 1.2. Status głównych twierdzeń z Raportu 1

| Twierdzenie | Status |
|---|---|
| Biblia kierunku przypisuje przygotowanie postów Agentowi-SM (§1, §10) | [FAKT] |
| JAL nie należy do rdzenia PA | [INTERPRETACJA] na podstawie §13 i §15 |
| JAL jako dodatek, domyślnie wyłączony | [PROPOZYCJA] |
| 12 z 15 trafień w dokumentach JAL było w cudzysłowie | [PRÓBA] |
| Oceny ryzyka fałszywych alarmów w tabeli sygnałów | [INTERPRETACJA], bez pomiaru |
| Zbiór testowy według pochodzenia nie mierzy celu JAL | [INTERPRETACJA] |
| Format wejścia i wyjścia, kolejność pracy | [PROPOZYCJA] |
| Prototyp od A1, A2 i A9 | [PROPOZYCJA] |

### 2. Próba techniczna — dokładny opis

#### 2.1. Materiał

**[FAKT]** Cztery teksty w tych wersjach:

- JAL: `docs/01`–`08`, commit `743a064`;
- Biblia: `photo-agent/docs/DIRECTION_BIBLE.md`, commit `6b23f4e`;
- Procedury: `photo-agent/docs/KNOWLEDGE_BASE/PROCEDURY_PA.md`, ten sam commit;
- Umowa: `photo-agent-protection/docs/KLIENT_PUNKTY_DO_UMOWY.md`, commit `084b92f`.

> **Ograniczenie:** cztery dokumenty techniczne jednego projektu **nie pozwalają wnioskować o zachowaniu JAL na postach, artykułach ani tekstach użytkowych**. Z wyników nie wyprowadzam żadnych progów.

#### 2.2. Reguły

| Element | Reguła |
|---|---|
| Nagłówki i tabele | Pomijane są wiersze zaczynające się od `#` lub `\|`. |
| Bloki kodu | Pomijane w całości (między potrójnymi znakami `` ` ``). |
| Listy | Znak punktu lub numer jest usuwany. Treść zostaje, a każdy punkt jest osobnym wierszem. |
| Formatowanie | Usuwane są `*`, `` ` `` i `_`. Z linku zostaje jego tekst. |
| Słowo (długości i liczba słów) | Ciąg liter, cyfr lub podkreśleń: `\w+`. |
| Słowo (Morfeusz) | Ciąg samych liter: `[^\W\d_]+`. |
| Zdanie | Fragment między końcami wierszy albo po znaku `.`, `!` lub `?` i odstępie, jeśli ma co najmniej 2 słowa. |
| Cudzysłów | Tekst między `„` i `”` albo między dwoma znakami `"`. Pary `“ ”` i pojedyncze cudzysłowy nie są wykrywane. |
| Zwrot szablonowy | Dowolne wystąpienie, bez względu na wielkość liter, jednego z 12 ciągów: „warto podkreślić”, „kluczow”, „kompleksow”, „niezwykle”, „innowacyjn”, „przełomow”, „podsumowując”, „w dzisiejszym świecie”, „wyjątkow”, „odgrywa”, „świadectwo”, „dynamiczn”. Listę ułożyłem sam, głównie z przykładów w dokumentach JAL. |
| Wyliczenie | Pojedyncze słowa: `słowo, słowo i słowo`, także z „oraz”, „lub”, „albo”, „ani”. Osobno liczone są ciągi z co najmniej czterema słowami i odejmowane od pierwszego wyniku. |
| Kontrast | Trzy wzorce: „nie tylko … ale/lecz”; „to nie …, lecz/to/a/ale”; „nie …, lecz/a/ale/tylko”. Przerwa między częściami ma najwyżej 80 znaków w pierwszym wzorcu i 60 w pozostałych. |
| Powtórzony początek | Dwa kolejne zdania zaczynają się tym samym słowem. |
| Rzeczownik „abstrakcyjny” | Słowo, które może być rzeczownikiem lub odsłownikiem, a pierwsza podana przez Morfeusza forma podstawowa kończy się na -ość, -anie, -enie, -cja, -izm lub -cie. |
| Słowo wieloznaczne | Więcej niż jedna para: forma podstawowa i część mowy. |

#### 2.3. Wyniki, których brakowało w Raporcie 1

**[PRÓBA]**

| Wskaźnik | JAL | Biblia | Procedury | Umowa |
|---|---|---|---|---|
| Zdania według reguły | 306 | 288 | 166 | 474 |
| Kontrasty (w tym w cudzysłowie) | 3 (2) | 3 (0) | 2 (0) | 6 (0) |
| Powtórzone początki sąsiednich zdań | 24 | 34 | 0 | 8 |

#### 2.4. Przykłady trafień i pomyłek

Trafienie oznacza, że reguła znalazła to, czego szukała. **Nie oznacza, że fragment jest zły.** Przykłady oceniłem sam.

**Zwroty szablonowe**

- Trafienie: „zero telemetrii (…) jako kluczową cechę” (Umowa). Słowo jest użyte, choć uzasadnione.
- Pomyłka: „odgrywa kluczową rolę” (JAL). To cytat podany jako przestroga.
- Pomyłka: „jako przełomowych, wyjątkowych lub kluczowych bez podstaw” (JAL). Bez cudzysłowu, ale też przestroga.
- Pomyłka: „wyszukiwanie po słowie kluczowym” (Biblia). To termin techniczny.

**Kontrasty**

- Trafienie: „To nie jest bonus, tylko opłacony czas” (Umowa). Różnica jest prawdziwa.
- Trafienie: „Celem nie jest deklarowanie niemożliwości dekompilacji, lecz zwiększenie kosztu” (Umowa). Też uzasadnione.
- Pomyłka: „PA nie ma do nich dostępu: kopię do analizy wydaje Magazynier, a PA kasuje ją po analizie” (Umowa). To dwie czynności, a nie kontrast.
- Pomyłka: „Punkty, których jeszcze nie ma wyżej, a które zwykle wychodzą…” (Umowa). To zdanie podrzędne.

Wśród 14 trafień nie znalazłem kontrastu, który uznałbym za sztuczny. To ocena jednej osoby, a dokładniej jednego modelu.

**Wyliczenia trzyelementowe**

- Trafienie: „postów, formatów i harmonogramów” (Biblia).
- Trafienie: „jasność, kontrast i kolory” (Procedury). Trzy elementy wynikają z treści.
- Pomyłka: „typ źródła, języki i modele, dane i metodę” (JAL). Reguła wycięła trójkę ze środka dłuższej listy.
- Pomyłka: „fotografa, jego decyzje, styl i historię” (Biblia). To cztery elementy, ale „jego decyzje” ma dwa słowa.
- Pominięcie: trójki z elementami kilkuwyrazowymi, np. „krótki opis, jasny cel i dobry przykład” (przykład ułożony przeze mnie).

**Powtórzone początki**

- Trafienie: „Nie buduj wszystkich zdań…” i „Nie wygładzaj tekstu…” (JAL). Zasady są celowo zapisane podobnie.
- Trafienie: „PA to mózg, AI to jego paliwo.” i „PA ma własne wzorce i procedury.” (Umowa).
- Pomyłka: „Jak kalibrować pewność?” i „Jak mierzyć użyteczność wskazań?” (JAL). To osobne punkty listy pytań.
- Pomyłka: „[PRAWNIK] Zapis w regulaminie…” i „[PRAWNIK] Treść zgody…” (Umowa). Powtarza się etykieta, a nie styl.

**Rzeczowniki „abstrakcyjne”**

- Trafienia: „spójność”, „interpretacja”, „odpowiedzialność”.
- Pomyłki: „aplikacja”, „urządzenie”, „wiadomość” mogą oznaczać konkretne rzeczy. „Imieniu” zostało odczytane jako forma słowa „imienie”, a nie „imię”.
- Pominięcia: „autorstwo”, „rytm”, „ton”, bo mają inne końcówki.

**Podział na zdania i słowa**

- Trafienie: „Dostarczaj konkrety.” (JAL).
- Pomyłka: „Interpretacje PA (np.” (Umowa). Kropka w skrócie zakończyła zdanie.
- Pomyłka: „[D-030]” (Umowa) zostało uznane za zdanie z dwóch słów.
- Pomyłka: `area_id` (JAL) zmieniło się w „areaid”, bo skrypt usuwa podkreślenia.

**[INTERPRETACJA]** Reguły w tej postaci nadają się do szukania przypadków testowych, a nie do pokazywania uwag autorowi. Średniej długości zdania nie podaję jako wyniku, bo zniekształcają ją listy i skróty.

### 3. Licencje konkretnych artefaktów

#### 3.1. Co sprawdziłem

| Artefakt | Biblioteka | Model lub słownik | Dane źródłowe | Status |
|---|---|---|---|---|
| **Morfeusz 2**, pakiet `morfeusz2` 1.99.16 | [FAKT] Program ma licencję BSD z dwiema klauzulami: potwierdzają to strona projektu i treść w pakiecie (`__copyright__`). Prawa ma IPI PAN | [FAKT] Słownik `pl.sgjp.sgjp-2026.11.16`: `dict_copyright()` zwraca tekst tej samej licencji | [FAKT] Licencja obejmuje dane fleksyjne w programie, a nie cały *Słownik gramatyczny języka polskiego*. Nie obejmuje też Morfeusza SIaT | Licencja ustalona. Sposób spełnienia obowiązków powinien potwierdzić prawnik |
| **spaCy**, model `pl_core_news_sm` 3.8.0 | Licencji samej biblioteki nie sprawdzałem w tej rundzie | [FAKT] W pakiecie: `License: GNU GPL 3.0` i pełny tekst GPL | [FAKT] Pakiet podaje GPL 3.0 dla UD Polish PDB v2.8 i NKJP | Licencja modelu ustalona. Użycie obok zamkniętego programu: **wymaga weryfikacji prawnej** |
| **Stanza**, polskie modele `stanfordnlp/stanza-pl` | [FAKT] Pakiet w conda-forge ma oznaczenie Apache-2.0 | [FAKT] Karta modeli podaje `apache-2.0`, bez dalszych wyjaśnień | [FAKT] UD Polish-PDB: CC BY-NC-SA 4.0. UD Polish-LFG: GPL 3.0 | **Wymaga weryfikacji prawnej** |
| **HerBERT** `allegro/herbert-base-cased` | Przykład na karcie używa biblioteki Transformers, której licencji tu nie sprawdzałem | [FAKT] Karta modelu: CC BY 4.0 | [FAKT] Karta wymienia CCNet, NKJP, Open Subtitles, Wikipedię i Wolne Lektury, bez licencji poszczególnych zbiorów | Licencja modelu ustalona. Wpływ danych: **wymaga weryfikacji prawnej** |

Źródła: [licencja Morfeusza](http://morfeusz.sgjp.pl/doc/license/), [pliki modelu spaCy](https://huggingface.co/spacy/pl_core_news_sm/tree/main), [karta modeli Stanzy](https://huggingface.co/stanfordnlp/stanza-pl), [UD Polish-PDB](https://universaldependencies.org/treebanks/pl_pdb), [UD Polish-LFG](https://universaldependencies.org/treebanks/pl_lfg), [karta HerBERT-a](https://huggingface.co/allegro/herbert-base-cased).

#### 3.2. Morfeusz: obowiązki przy rozprowadzaniu

- **[FAKT]** Licencja wymaga zachowania informacji o prawach autorskich, listy warunków i zastrzeżenia o braku gwarancji. Przy wersji binarnej muszą się one znaleźć w dokumentacji lub innych materiałach dołączonych do programu.
- **[FAKT]** Zainstalowany pakiet nie zawiera osobnego pliku licencji. W metadanych jest tylko adres strony, a treść licencji można odczytać z samej biblioteki.
- **[INTERPRETACJA]** Treść trzeba więc dołączyć samodzielnie, osobno dla programu i słownika, bo mają innych właścicieli praw.
- **[FAKT]** Lista autorów słownika w pakiecie (7 osób) różni się od listy na stronie licencji (5 osób). **[PROPOZYCJA]** Użyć listy z rozprowadzanej wersji.

#### 3.3. Dwie pułapki

1. **Etykieta katalogu może być błędna.** **[FAKT]** Katalog conda-forge oznacza `pl_core_news_sm` 3.8.0 jako MIT, a pliki w tym samym pakiecie mówią GPL 3.0. Licencję trzeba czytać z pakietu, a nie z katalogu.
2. **Źródła różnie opisują te same dane.** **[FAKT]** Model spaCy podaje dla UD Polish PDB v2.8 licencję GPL 3.0, a obecna strona zbioru CC BY-NC-SA 4.0. Nie ustaliłem, czy licencja zmieniła się między wersjami.

#### 3.4. Stanza

**[FAKT]** W [zgłoszeniu nr 1702](https://github.com/stanfordnlp/stanza/issues/1702) użytkownik zapytał o komercyjne użycie polskich modeli LFG. Współtwórca projektu odpowiedział, że licencja Apache jego zdaniem na to pozwala, ale kłopotliwe są dane: GPL-3 i wektory słów z licencją niekomercyjną. Zaznaczył, że nie jest prawnikiem. Według kopii strony z 2026-12-05 zgłoszenie było nadal otwarte.

**[INTERPRETACJA]** Nie ma podstaw ani do zakazu, ani do zgody. Oznaczenie `apache-2.0` na karcie nie wyjaśnia wpływu danych.

#### 3.5. Czego nie sprawdziłem

- Pełnego drzewa zależności spaCy, Stanzy i Transformers.
- Wersji i sum kontrolnych plików modeli Stanzy i HerBERT-a. Czytałem ich karty, a plików nie pobierałem.
- Licencji polskich reguł LanguageToola osobno od rdzenia.

### 4. Profil autora

**[FAKT]** Liczby 5000 i 2000 słów pochodzą z badań, które sprawdzają, czy da się wskazać autora powieści. **[INTERPRETACJA]** Pomoc redakcyjna to inne pytanie: czy cechy tekstów jednej osoby są na tyle stałe, że odchylenie coś znaczy. **Nie podaję żadnego minimum.** Do czasu eksperymentu A10 powinno odpowiadać „brak podstaw do oceny”.

#### Eksperyment **[PROPOZYCJA]**

**Pytanie:** od jakiej ilości tekstu i dla których cech profil przestaje się istotnie zmieniać?

1. **Materiał:** co najmniej trzy gatunki, np. posty, artykuły i wiadomości do klientów, od kilku autorów, za ich zgodą.
2. **Oznaczenia:** tekst samodzielny, redagowany, tłumaczony, współtworzony z człowiekiem, współtworzony z AI, pochodzenie nieznane.
3. **Wielkości próbek:** np. 250, 500, 1000, 2000 i 4000 słów. To punkty pomiaru, a nie kandydaci na próg. Zapisujemy też liczbę tekstów, bo jeden długi artykuł to nie to samo co wiele postów.
4. **Losowanie:** dla każdej wielkości wiele losowych zestawów całych tekstów, żeby zobaczyć wpływ przypadku.
5. **Cechy osobno:** długość zdań, długość akapitów, początki zdań, łączniki, interpunkcja, powtarzalność słownictwa. Bez jednej łącznej liczby.
6. **Stabilność:** jak bardzo wartość cechy zmienia się między losowaniami.
7. **Fałszywe odchylenia:** odsetek odłożonych tekstów tego samego autora i gatunku, które profil błędnie wskazuje jako odmienne.
8. **Próba kontrolna:** te same pomiary dla innego gatunku tego samego autora. Pokażą, czy profil mierzy styl, czy gatunek.
9. **Teksty mieszane:** redagowane, tłumaczone i współtworzone badamy osobno. Potem sprawdzamy, jak zmieniają profil po dołączeniu.
10. **Czas:** jeśli są daty, budujemy profil z tekstów starszych i sprawdzamy na nowszych.

Wynik może być różny dla każdej cechy. Dopuszczalny jest też wniosek, że danej cechy nie da się używać.

### 5. Miejsce JAL — warianty

JAL jako warstwa to: tekst i kontekst na wejściu, uwagi na wyjściu. Ta warstwa może wyglądać tak samo w każdym wariancie. Poniższe konsekwencje to **[INTERPRETACJA]**.

| | A. Moduł w PA | B. Niezależna biblioteka lub usługa | C. Osobny komponent produktu |
|---|---|---|---|
| **Zależności** | Wspólne z PA; każda musi przejść kontrolę bibliotek PA | Własne; biblioteka wchodzi do programu, który jej używa, a usługa działa obok | Własne, z osobnym wydaniem |
| **Dane** | Teksty i profil w bazie PA, pod jego zasadami | Najprościej, gdy JAL niczego nie przechowuje, a profil trzyma program wywołujący | Własna baza, zgody, eksport i usuwanie |
| **Licencje** | Zasady PA bez wyjątków | Biblioteka: jak w PA. Usługa: ocena prawna osobnych procesów | Osobna ocena i osobne warunki dla klienta |
| **Interfejs** | Wewnętrzny, najprostszy | Stały i wersjonowany, z kontrolą dostępu | Jak w B, a do tego własny ekran i logowanie |
| **Utrzymanie** | Jedno wydanie; zmiana w JAL oznacza wydanie PA | Trzeba pilnować zgodności wersji | Najwięcej pracy: instalacja, aktualizacje, wsparcie |
| **Główne ryzyko** | Rozszerzenie PA poza rdzeń opisany w Biblii | Budowa wspólnego interfejsu, zanim ktoś go potrzebuje | Koszt osobnego produktu bez sprawdzonej potrzeby |

- **Rekomendacja [PROPOZYCJA]:** wariant B w postaci biblioteki, która niczego nie przechowuje. Nie zamyka drogi do A ani C.
- **Decyzja właściciela:** brak. Do czasu decyzji obowiązuje obecny README.
- **Dostęp:** żaden wariant nie daje Agentowi-SM automatycznego dostępu do JAL, profilu ani tekstów. Każde połączenie wymaga osobnej zgody właściciela.
- **PA:** w każdym wariancie JAL nie powinien być elementem wymaganym do pracy PA.

### 6. Model walidacji

#### 6.1. Schemat oceny **[PROPOZYCJA]**

Jeden wpis to ocena jednego fragmentu przez jedną osobę.

| Pole | Wartości |
|---|---|
| Fragment | cytat i położenie w tekście |
| Obszar | A1–A10, możliwe dwa |
| Czy problem istnieje | tak / nie / nie da się ocenić |
| Wpływ na czytelnika lub cel | brak / utrudnia / przeszkadza w osiągnięciu celu; krótki opis |
| Czy uwaga JAL jest zasadna | tak / częściowo / nie |
| Czy sugestia jest przydatna | tak / po zmianach / nie / brak sugestii |
| Uzasadnienie | jedno lub dwa zdania |
| Pewność oceniającego | niska / średnia / wysoka |
| Rola | autor / recenzent |

**Dane o tekście, osobno:** gatunek, cel, odbiorca, długość, redakcja, tłumaczenie i pochodzenie. Pochodzenie służy tylko do sprawdzenia, czy JAL nie traktuje gorzej pewnej grupy tekstów. Nie jest etykietą, którą JAL ma odgadnąć.

#### 6.2. Przebieg

1. Oceniający najpierw sam zaznacza problemy, bez podglądu uwag JAL. Dzięki temu widać też to, co JAL pominął.
2. Potem ocenia uwagi JAL.
3. Oceniający pracują niezależnie i nie znają pochodzenia tekstu.
4. Pierwotnych ocen nie nadpisujemy po dyskusji. Uzgodnienie jest osobnym wpisem.

#### 6.3. Zgodność i rozbieżności

- Zgodność liczymy osobno dla obszarów, z poprawką na przypadek, np. współczynnikiem alfa Krippendorffa. Obok podajemy zwykły odsetek zgodnych ocen.
- Mała zgodność może oznaczać niejasną instrukcję albo naprawdę sporny obszar. Najpierw trzeba poprawić instrukcję i powtórzyć ocenę.
- Ocen autora i recenzenta nie uśredniamy.

| Autor | Recenzent | Jak to czytać |
|---|---|---|
| widzi problem | widzi problem | mocna podstawa uwagi |
| nie widzi | widzi | autor mógł przeoczyć problem albo tak pisze celowo; pytamy o powód |
| widzi problem | nie widzi | ważna wskazówka o celu lub głosie autora |
| nie widzi | nie widzi | uwaga JAL jest prawdopodobnie fałszywym alarmem |

O zmianie tekstu decyduje autor. Jego odmowa nie dowodzi jednak, że uwaga była błędna, więc zapisujemy powód: „nietrafna”, „trafna, ale celowe” albo „trafna, ale nieistotna”.

### 7. A6, A8 i łączenie uwag

#### 7.1. Reguła dla A6 i A8 **[PROPOZYCJA]**

- **A6:** tekst wyciąga wniosek, którego nie podpiera.
- **A8:** czytelnik potrzebuje szczegółu, którego nie ma.

1. Jeśli fragmenty się pokrywają i naprawia je **ta sama zmiana**, powstaje jedna uwaga.
2. Obszar główny to A6, gdy w tekście jest wniosek. Bez wniosku główny jest A8. Drugi obszar zapisujemy jako dodatkowy.
3. Jeśli potrzebne są **dwie różne zmiany**, zostają dwie uwagi, a każda wskazuje własny powód.
4. Uwaga dostaje wyższą z dwóch wag, bez sumowania.

Przykład ułożony przeze mnie: „Ta sesja zmieniła sposób myślenia o portrecie”. Jest wniosek i brakuje podstawy. Powstaje jedna uwaga: A6, dodatkowo A8. Pytanie do autora brzmi: „co się zmieniło i u kogo?”.

#### 7.2. Kiedy brak konkretu jest problemem

**Jest problemem,** gdy bez szczegółu czytelnik nie może:

- zrozumieć twierdzenia lub sprawdzić, do czego się odnosi;
- podjąć decyzji, do której tekst zachęca, np. nie zna zakresu lub terminu w ofercie;
- wykonać instrukcji.

**Tekst ma prawo pozostać ogólny,** gdy:

- jest wstępem, a szczegóły są dalej;
- to tekst nastrojowy, osobisty lub artystyczny;
- opisuje zasadę, a nie przypadek;
- pomija szczegół celowo, np. dla prywatności, lub zaznacza brak danych;
- wynika to z formy, np. hasła lub krótkiego podpisu.

Gdy cel tekstu jest nieznany, JAL powinien zadać pytanie zamiast pokazywać uwagę.

#### 7.3. Liczba uwag **[PROPOZYCJA]**

Zastępuje „najwyżej 5 uwag” z Raportu 1.

- Raport może mieć zero uwag. Mówi wtedy: „nie znalazłem niczego wartego uwagi” i wymienia obszary, których nie sprawdził.
- Powtórzenia jednego wzorca tworzą jedną uwagę z listą miejsc.
- Uwagi o wysokiej wadze są zawsze widoczne, bez względu na liczbę.
- Pozostałe można zwinąć, ale z podaną liczbą, np. „jeszcze 7 mniej ważnych”.
- Kolejność: wpływ na czytelnika, potem pewność. Liczba wystąpień nie podnosi wagi sama z siebie.

### 8. Co pozostaje poza JAL

| Obszar | Granica | Zależność |
|---|---|---|
| Korekta gramatyczna, ortografia, interpunkcja | JAL nie szuka błędów i nie ogłasza, że tekst jest poprawny | Błędy mogą zaburzyć liczenie. JAL może zaznaczyć ograniczenie analizy |
| Sprawdzanie faktów | JAL może wskazać twierdzenie bez podstaw **w tekście**. Nie mówi, czy jest prawdziwe | Osobna funkcja z dostępem do źródeł |
| Prawdziwość obietnic | JAL ocenia tylko, czy obietnica jest konkretna i uzasadniona w tekście | Zapis w A7 o „prawdziwości obietnic” (dokument 03) wymaga decyzji, bo wykracza poza tę granicę |
| Wykrywanie AI | Bez werdyktu, procentu i pośrednich sugestii w raporcie | Pochodzenie tylko jako dane do walidacji |
| Zgodność z prawem i regulaminami | Poza zakresem | Człowiek lub osobna funkcja |
| Przepisywanie i publikowanie | JAL nie zmienia tekstu i niczego nie publikuje | Decyzja autora |
| Ocena autora | Bez wniosków o charakterze, wykształceniu czy emocjach | Profil opisuje wyłącznie teksty |

**Reguła ogólna [PROPOZYCJA]:** jeśli uwaga wymaga wiedzy spoza tekstu, podanego kontekstu i profilu autora, to nie jest uwaga JAL.

### 9. Podsumowanie

#### 9.1. Pięć najważniejszych decyzji właściciela

1. **Miejsce JAL:** wariant A, B czy C z punktu 5.
2. **Pierwszy gatunek:** od jakich tekstów zaczynamy walidację.
3. **Dane:** czy tekst może trafiać do zewnętrznego AI, na jakich zasadach i czy próbki profilu są przechowywane.
4. **Granica A7:** czy usunąć z dokumentu 03 ocenę prawdziwości obietnic.
5. **Licencje:** czy JAL podlega tym samym zasadom bibliotek co PA i kiedy włączyć prawnika.

#### 9.2. Rekomendacje, które można przyjąć bez zmiany koncepcji

- Oddzielić wykrycie wzorca od oceny, czy szkodzi.
- Pomijać cytaty, a listy, etykiety i skróty traktować osobno.
- Dopuścić raport bez uwag i nie ukrywać uwag o wysokiej wadze.
- Łączyć powtórzenia oraz A6 z A8 według punktu 7.
- Podawać, których obszarów nie sprawdzono i dlaczego.
- Oceniać trafność i przydatność uwag, a pochodzenie traktować jako dane pomocnicze.
- Zapisywać licencję każdego modelu i słownika na podstawie samego pakietu.
- Do czasu eksperymentu odpowiadać w A10 „brak podstaw do oceny”.

Przyjęcie tych punktów nadal wymaga zgody właściciela i zmian w dokumentach zgodnie z procedurą.

#### 9.3. Twierdzenia, których dziś nie da się uzasadnić danymi

- Że JAL poprawia teksty albo oszczędza czas autora.
- Że dziesięć obszarów obejmuje najważniejsze problemy polskich tekstów i że są one od siebie niezależne.
- Jak często JAL będzie się mylił w którymkolwiek obszarze.
- Że zwroty z listy szkodzą czytelnikowi albo są typowe dla polskich tekstów AI.
- Że AI klienta oceni A3 i A6–A8 trafnie i powtarzalnie.
- Jakakolwiek minimalna długość tekstu lub wielkość próbki do profilu.
- Że sugestie JAL zachowują głos autora.
- Że wyniki z dokumentów technicznych przenoszą się na posty lub artykuły.

#### 9.4. Minimalny eksperyment walidacyjny **[PROPOZYCJA]**

**Pytanie:** czy ludzie zgadzają się, że uwagi z kilku obszarów są trafne i przydatne?

1. **Teksty:** 20 tekstów jednego gatunku wybranego przez właściciela, za zgodą autorów, bez danych osobowych. Liczba wynika z nakładu pracy, a nie z obliczeń statystycznych.
2. **Obszary:** A2 i A9, bo łatwo je znaleźć regułą, oraz A8, bo wymaga oceny znaczenia.
3. **Reguły:** spisane i zamrożone przed oceną. Uwagi można przygotować ręcznie według tych reguł, więc nie trzeba pisać programu.
4. **Oceniający:** dwie osoby niezależnie oraz autor tekstu.
5. **Przebieg:** najpierw własne zaznaczenia, potem ocena uwag według schematu z punktu 6.
6. **Kontrola:** między uwagami jest kilka celowo nietrafnych. Jeśli ludzie uznają je za równie dobre, ocena nie działa. Po zakończeniu trzeba im o tym powiedzieć.
7. **Wynik:** dla każdego obszaru osobno: zgodność ocen, odsetek uwag nietrafnych, problemy pominięte i odsetek przydatnych sugestii, z liczbą przypadków.
8. **Decyzja po teście:** poprawić instrukcję, rozwijać obszar albo go odłożyć. Test nie wyznacza progów i nie dowodzi skuteczności JAL w innych gatunkach.

### 10. Źródła i ograniczenia

- Odnośniki są przy twierdzeniach. Część stron czytałem w kopiach zapisanych wcześniej przez wyszukiwarkę, więc przed wydaniem trzeba je sprawdzić ponownie.
- Pakiet Morfeusza pochodzi z PyPI. Pakiet modelu spaCy 3.8.0 pochodzi z conda-forge (SHA-256 `7c459f1d5a21cdccb2a49ac3eaf2096de8551d0ee7955a037d906e3de6496519`). Przeczytałem jego metadane i licencje, ale modelu nie uruchamiałem.
- Skrypt próby był jednorazowy i nie trafił do repozytorium. Reguły w punkcie 2.2 pozwalają powtórzyć próbę, ale drobne różnice w zapisie mogą dać nieco inne liczby.
- Nie jestem prawnikiem. Oceny licencji służą do przygotowania pytań dla prawnika.
