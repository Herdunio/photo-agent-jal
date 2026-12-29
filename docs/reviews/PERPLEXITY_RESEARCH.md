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
