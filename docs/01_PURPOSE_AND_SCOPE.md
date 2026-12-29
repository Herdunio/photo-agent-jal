# JAL — Cel, zakres i granice

## Cel

Jakość i autentyczność języka (JAL) wspiera autora w ocenie tekstu pod kątem konkretności, wartości informacyjnej, naturalności składni, spójności argumentacji, wiarygodności i zgodności z indywidualnym stylem.

Moduł wskazuje miejsca warte uwagi, wyjaśnia dlaczego i proponuje możliwe kierunki poprawy. Nie narzuca jednego „dobrego stylu”.

## Problem

Tekst może być poprawny i uporządkowany, a jednocześnie pozostawać ogólnikowy, przeładowany abstrakcją, powtarzalny, nadmiernie wygładzony lub pełen wniosków bez podstaw. Takie cechy występują w tekstach AI, ale nie są dla nich wyłączne. JAL analizuje cechy tekstu, nie ustala jego pochodzenia.

## Zakres koncepcyjny

- analiza pojedynczego tekstu i zestawu tekstów;
- wykrywanie wzorców zdefiniowanych w dziesięciu obszarach;
- wskazywanie fragmentów i uzasadnianie obserwacji;
- rozróżnianie problemów jakościowych od neutralnych cech gatunku;
- porównanie z profilem autora, jeśli istnieje odpowiednia próbka;
- opcjonalne sugestie zmian, bez automatycznego nadpisywania.

## Poza zakresem

JAL nie powinien:
- wydawać werdyktu „człowiek” / „AI”;
- podawać procentowego prawdopodobieństwa autorstwa AI bez zwalidowanej metody;
- karać za pojedyncze słowa, poprawną gramatykę lub formalny styl;
- wymuszać potoczności, błędów czy celowego chaosu;
- ujednolicać wszystkich autorów;
- uznawać każdej zmiany stylu za błąd;
- weryfikować faktów wyłącznie na podstawie brzmienia tekstu.

## Zasady nadrzędne

1. Autor pozostaje właścicielem głosu.
2. Każde wskazanie musi mieć przykład i uzasadnienie.
3. Gatunek, odbiorca, cel i długość wpływają na ocenę.
4. Moduł ma umieć powiedzieć „brak podstaw do oceny”.
5. Sugestia nie jest poleceniem; decyzja należy do użytkownika.
6. Jakość jest ważniejsza niż wykrywanie „śladów AI”.

## Relacja z PA

JAL powinien być logicznie odseparowany. PA może przekazać tekst, kontekst zadania, gatunek i opcjonalny profil autora. JAL zwraca obserwacje i sugestie. Nie publikuje treści, nie modyfikuje archiwum i nie zmienia danych źródłowych.

Kontrakt integracyjny, format danych i uprawnienia wymagają osobnej decyzji po recenzji architektury PA.

## Kryterium powodzenia

Moduł jest użyteczny, jeśli autor szybciej zauważa ogólniki i powtórzenia, rozumie przyczynę problemu, może poprawić tekst bez utraty własnego tonu i otrzymuje mało fałszywych alarmów. Sama detekcja częstych zwrotów AI nie wystarcza.
