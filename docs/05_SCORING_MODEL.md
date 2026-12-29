# JAL — Model oceny i prezentacji wyników

## Status

Propozycja koncepcyjna do walidacji. Nie implementować wag ani progów jako ostatecznych przed testami na oznaczonym zbiorze.

## Zasada

JAL nie powinien generować jednej liczby opisującej „ludzkość” tekstu. Taka ocena byłaby myląca i mogłaby zostać odczytana jako prawdopodobieństwo autorstwa AI.

## Proponowane wymiary

1. **Konkretność** — czy tekst dostarcza obserwacji, przykładów i informacji?
2. **Spójność argumentacji** — czy wnioski wynikają z przesłanek?
3. **Naturalność i różnorodność składni** — czy struktura nie jest nadmiernie mechaniczna?
4. **Ekonomia języka** — czy tekst unika powtórzeń i pustych wypełniaczy?
5. **Adekwatność tonu** — czy język odpowiada celowi i odbiorcy?
6. **Zgodność z profilem autora** — tylko przy wystarczającej próbce porównawczej.

Naturalność nie oznacza nieregularności, a różnorodność nie jest celem samym w sobie.

## Poziomy obserwacji

- Informacja — cecha zauważona, niekoniecznie problem.
- Niska — niewielkie osłabienie lub pojedynczy przykład.
- Średnia — powtarzalny wzorzec wpływający na czytelność lub wartość tekstu.
- Wysoka — wyraźny, wielokrotny problem wymagający uwagi autora.

Pewność obserwacji jest osobna od wagi problemu. Moduł może być pewny, że wzorzec występuje, ale niepewny, czy jest niepożądany w danym gatunku.

## Raport

1. Krótkie podsumowanie.
2. Najważniejsze 3–5 obserwacji, nie lista wszystkich drobiazgów.
3. Cytowany fragment.
4. Wyjaśnienie problemu.
5. Kontekst, który może usprawiedliwiać konstrukcję.
6. Opcjonalna sugestia.
7. Ograniczenia analizy.

## Agregacja

Nie sumuj mechanicznie wszystkich wykrytych cech. Uwzględniaj długość tekstu, gatunek i kontekst. Łącz powtarzające się wskazania tego samego wzorca. Nie pozwól, aby pojedyncze słowa zdominowały wynik. Brak profilu autora nie może obniżać pozostałych wymiarów.

## Walidacja

Przygotuj zbiór tekstów o znanym pochodzeniu: samodzielnie napisanych, redagowanych, generowanych, mieszanych i tłumaczonych. Uwzględnij różne gatunki i długości. Kilku recenzentów powinno oznaczać teksty według jawnych kryteriów. Mierz zgodność oceniających, fałszywe alarmy i użyteczność sugestii.

## Otwarte pytania

- Opis jakościowy, skala 1–5 czy zakres?
- Jak kalibrować pewność?
- Jak mierzyć użyteczność wskazań?
- Jak unikać uprzedzeń wobec słabiej reprezentowanych języków?
- Które wskaźniki powinny być deterministyczne, a które modelowe?
