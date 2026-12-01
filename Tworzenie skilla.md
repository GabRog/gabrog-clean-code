Plugin `Skill Creator` ma 4 tryby:
1. Create
2. Eval
3. Improve
4. Benchmark

Pod spodem pracują wyspecjalizowane agenty:
1. Executor uruchamia skill na przykładowych promptach
2. Grader ocenia wyniki względem oczekiwań
3. Comparator robi ślepe porównanie A/B między wersjami
4. Analyzer sugeruje konkretne usprawnienia

Wywołanie komendą `/skill-creator`.

Przykład prompta:
	Popraw mój skill log-analyzer na podstawie tych przypadków testowych

Krok 1. Utwórz forlder skilla
W zależności od lokalizacji skill obejmie projektu w ramach danej ścieżki np. jeśli chcę mieć skill we wszystkich projektach, wówczas powinnam go umieścić w katalogi domowym: `~/.claude/.skills`.

Krok 2. Utworzenie SKILL.md

Przykład:
```
---
name: mobile-testing
description: >
Strategia i procedury testowania aplikacji mobilnych (iOS/Android).
Użyj gdy: piszesz testy dla aplikacji mobilnej, tworzysz test plan dla nowej funkcji mobilnej, analizujesz raporty z crashlytics, lub gdy pytanie dotyczy testowania na urządzeniach.
---

## Strategia testowania mobilnego

### Podział środowisk testowych
- **Urządzenia fizyczne** (priorytet): iPhone 15 Pro (iOS 17), Samsung Galaxy S23 (Android 14) — testy krytycznej ścieżki 11 Claude Skills dla testerów
- **Emulatory**: Xcode Simulator, Android Studio AVD — testy regresji
- **Farma urządzeń**: BrowserStack — testy kompatybilności przed releasem
  
### Obowiązkowe obszary testowe dla każdej funkcji
1. Orientacja ekranu (portrait/landscape)
2. Przerywanie sesji (połączenie telefoniczne, powiadomienie
systemowe)
3. Zachowanie przy słabym połączeniu (tryb lotniczy, throttling 3G)
4. Deep linki i Universal Links
5. Uprawnienia systemowe (kamera, lokalizacja, powiadomienia)
   
### Znane pułapki (Gotchas)
- Na iOS 17+ gesty swipe mogą kolidować z systemową nawigacją — zawsze testuj na prawdziwym urządzeniu
- Android 14 zmienił obsługę uprawnień do zdjęć — sprawdź `READ_MEDIA_IMAGES`
- Animacje systemowe zakłócają asercje czasowe — wyłącz je w opcjach dewelopera

### Format raportu z testów mobilnych
**Środowisko**: [urządzenie, system operacyjny, wersja aplikacji]
**Scenariusz**: [opis]
**Kroki**: [lista numerowana]
**Wynik oczekiwany / rzeczywisty**
**Załączniki**: [zrzut ekranu / nagranie / logi Crashlytics]
```

Krok 3. Dodanie zasobów pomocniczych

```
mobile-testing/
├── SKILL.md # Główne instrukcje
├── templates/
│ ├── test-plan-template.md # Szablon test planu
│ └── bug-report-mobile.md # Szablon raportu dla bugów mobilnych
├── known-issues/
│ └── ios17-known-quirks.md # Dokumentacja znanych zachowań
└── scripts/
 └── reset-simulator.sh # Skrypt czyszczący stan symulatora
```

Krok 4. Przetestowanie skilla

```
# Wywołanie jawne
/mobile-testing napisz test plan dla nowej funkcji logowania biometrycznego
# Wywołanie automatyczne — Claude rozpozna kontekst
Mam nową funkcję Face ID w aplikacji iOS. Co powinienem przetestować?
```

Krok 5. Iteracje i rozwijanie

Najcenniejsza sekcja dla każdego skilla to Gotchas, czyli lista rzeczy, która zaskoczyła Claude (lub testera wykonującego) podczas rzeczywistej pracy. Warto dodać do skilla nowe obserwacje - wówczas gromadzimy wiedzę ekspercką. 