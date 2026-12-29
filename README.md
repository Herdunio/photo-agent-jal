# JAL — Jakość i autentyczność języka

JAL to niezależny moduł koncepcyjny Photo-Agenta (PA), wspierający ocenę i poprawę jakości tekstu przy jednoczesnym poszanowaniu indywidualnego stylu autora.

**Główna zasada: poprawiać jakość tekstu, nie ujednolicać autora.**

JAL nie jest detektorem AI ani automatycznym korektorem. Analizuje cechy tekstu, wskazuje konkretne fragmenty, wyjaśnia problem i proponuje opcjonalne poprawki. Nie wydaje werdyktu o autorstwie.

## Dziesięć obszarów analizy

1. Powtarzalne schematy zdań i składni.
2. Mechaniczne użycie charakterystycznych słów i zwrotów.
3. Sztuczne kontrasty.
4. Mechaniczna reguła trzech.
5. Nadmiernie regularna struktura tekstu.
6. Puste interpretacje i pozorna głębia.
7. Nadmiar abstrakcji i języka promocyjnego.
8. Niedostatek konkretów.
9. Szablonowe wstępy, przejścia i zakończenia.
10. Odchylenie od indywidualnego profilu stylu autora.

## Dokumentacja

- [Cel, zakres i granice](docs/01_PURPOSE_AND_SCOPE.md)
- [Zasady jakości języka](docs/02_PRINCIPLES.md)
- [Ramy analizy](docs/03_ANALYSIS_FRAMEWORK.md)
- [Profil indywidualnego stylu](docs/04_STYLE_PROFILE.md)
- [Model oceny](docs/05_SCORING_MODEL.md)
- [Badania i rejestr ustaleń](docs/06_RESEARCH_AND_FINDINGS.md)
- [Roadmapa](docs/07_ROADMAP.md)
- [Współpraca modeli](docs/08_COLLABORATION.md)
- [Recenzje](docs/reviews/README.md)
- [Rejestr decyzji](docs/DECISIONS.md)

## Status

**Opracowanie koncepcyjne / research.** To nie jest jeszcze specyfikacja implementacyjna. Metody, wagi, progi i kontrakt integracyjny wymagają recenzji oraz walidacji.

## Zasady bezpieczeństwa interpretacji

- Żaden pojedynczy wskaźnik nie dowodzi użycia AI.
- Poprawna gramatyka, formalność ani pojedyncze słowo nie są samodzielnym dowodem.
- Wynik opisuje cechy tekstu, nie autora.
- Każde wskazanie powinno mieć przykład i uzasadnienie.
- Użytkownik zachowuje kontrolę nad zmianami.
- Bez odpowiedniego profilu autora moduł nie ocenia odchylenia od jego stylu.

## Autor opracowania bazowego

**ChatGPT — GPT-6 (OpenAI)**  
Opracowanie koncepcyjne i dokumentacja bazowa.  
Recenzje i dalsze prace: Claude, Perplexity oraz właściciel projektu PA.

Licencja, stos technologiczny, interfejs i integracja z głównym PA pozostają do decyzji właściciela projektu.
