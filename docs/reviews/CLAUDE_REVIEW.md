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
