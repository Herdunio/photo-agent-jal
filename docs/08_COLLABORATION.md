# JAL — Zasady współpracy modeli i recenzentów

## Cel

Repozytorium jest wspólnym punktem odniesienia. Każdy uczestnik wnosi odrębną wartość; nie przepisuje całego opracowania własnym stylem.

## Zasady dla wszystkich

1. Przeczytaj README i dokumenty 01–07 przed recenzją.
2. Nie zmieniaj celu modułu bez uzasadnienia.
3. Nie traktuj JAL jako detektora autorstwa AI.
4. Oddzielaj fakty, wnioski i hipotezy.
5. Twierdzenia naukowe popieraj weryfikowalnymi źródłami.
6. Wskazuj ograniczenia, błędy metodologiczne i ryzyko fałszywych alarmów.
7. Nie nadpisuj cudzych uwag — dopisuj własne raporty.
8. Przy sprzeciwie wskaż dokument, fragment, argument i alternatywę.
9. Nie deklaruj testów, których nie przeprowadzono.
10. Nie dodawaj kodu produkcyjnego przed uzgodnieniem specyfikacji i kontraktu.

## ChatGPT — GPT-6

**Rola:** autor opracowania bazowego, opiekun spójności koncepcji i redaktor dokumentacji.

Zakres: utrzymywanie spójności celu i granic JAL; synteza recenzji; dokumentowanie zgodności i rozbieżności; aktualizacja dokumentacji po uzgodnieniu; kontrola, by moduł wspierał autora, a nie oceniał jego tożsamość lub autorstwo.

Pierwotne opracowanie nie jest niepodważalne. ChatGPT ma korygować własne założenia, jeśli źródła lub recenzje wykażą ich słabość.

**Plik raportu:** docs/reviews/CHATGPT_REVIEW.md

## Claude — recenzja techniczna i metodologiczna

Zbadaj:
1. Czy dziesięć obszarów da się przełożyć na mierzalne sygnały?
2. Które sygnały powinny być deterministyczne, a które modelowe?
3. Jak wykrywać składnię, strukturę i powtórzenia bez nadmiaru false positive?
4. Jak zaprojektować profil autora i profile gatunkowe?
5. Jakie są wymagania dotyczące próbek, normalizacji i porównywalności?
6. Jak rozdzielić ocenę jakości od wykrywania wzorców kojarzonych z AI?
7. Jak zaprojektować format wyników, API i testy?
8. Jak zapewnić prywatność, lokalne przetwarzanie i kontrolę profili?
9. Jakie biblioteki i narzędzia NLP dla polskiego warto sprawdzić?
10. Jakie ograniczenia obliczeniowe i zależności występują?

Dostarcz: ocenę wykonalności; architekturę logiczną; tabelę sygnał → metoda → ograniczenia → ryzyko false positive; propozycję kontraktu wejścia/wyjścia; plan testów; listę decyzji wymagających danych.

**Plik raportu:** docs/reviews/CLAUDE_REVIEW.md

## Perplexity — research i weryfikacja źródeł

Zbadaj:
1. Stan badań nad stylometrią i identyfikacją cech autora.
2. Ograniczenia detektorów AI, szczególnie dla polskiego.
3. Wpływ parafrazy, redakcji, tłumaczenia i współautorstwa.
4. Metody pomiaru różnorodności składni, redundancji, konkretności i spójności.
5. Korpusy, benchmarki i narzędzia NLP dla polszczyzny.
6. Zmiany wzorców między generacjami modeli.
7. Uprzedzenia językowe, gatunkowe i kulturowe.
8. Badania nad użytecznością wyjaśnialnych sugestii.
9. Metody kalibracji pewności i walidacji.
10. Publikacje podważające przyjęte hipotezy JAL.

Dostarcz bibliografię z DOI lub stabilnymi URL, streszczenia metod i wyników, ograniczenia źródeł, znaczenie dla JAL, typ publikacji oraz listę hipotez do odrzucenia lub zawężenia. Nie przedstawiaj wyników anglojęzycznych jako automatycznie prawdziwych dla polskiego.

**Plik raportu:** docs/reviews/PERPLEXITY_RESEARCH.md

## Właściciel PA

Właściciel rozstrzyga priorytety, zakres, integrację, politykę danych i przejście do implementacji. Dostarcza kontekst działania PA i zatwierdza zmiany architektury.

## Procedura

1. Każdy recenzent pracuje niezależnie i zapisuje datowany raport.
2. Raport zawiera zakres, ustalenia, źródła, ograniczenia, rekomendacje i pytania.
3. Podczas pierwszej recenzji nie zmieniaj dokumentów bazowych.
4. Po zebraniu raportów ChatGPT przygotowuje syntezę: zgodności, rozbieżności, nowe propozycje i decyzje dla właściciela.
5. Dokumenty bazowe aktualizujemy dopiero po akceptacji.
6. Istotne zmiany zapisujemy w docs/DECISIONS.md.

## Szablon raportu

- Data:
- Model / narzędzie / wersja:
- Zakres:
- Najważniejsze ustalenia:
- Błędy lub ryzyka:
- Źródła i dowody:
- Rekomendowane zmiany:
- Rozbieżności:
- Pytania do właściciela PA:

## Ważne

Opinia modelu nie jest źródłem naukowym. Modele mają wyszukiwać, analizować i krytykować, ale twierdzenia o stanie badań muszą prowadzić do weryfikowalnych publikacji.
