MCP Claude może komunikować się z zewnętrznymi serwisami:
- czytać plik z repozytorium
- aktualizować strony wiki
- zapisywać dokumenty w firmowym repozytorium
- reagować na wydarzenia w pipeline CI/CD

### Figma
Figma dostępna przez MCP pozwala Claudowi porównać zrzuty ekranu z implementacji z makietami designerów i generować raporty o rozbieżnościach. Skill `design-qa` może zawierać reguły tolerancji i listę komponentów wymagających szczególnej uwagi.

### Notion i Box (dokumentacja testowa)
Claude dzięki integracji z Box może transformować logi testowe w ustrukturyzowane dokumenty przechowywane bezpośrednio w firmowym repozytorium plików - raporty z testów regresji, Test Evidence dla audytów, cotygodniowe podsumowania jakości.

Notion pozwala na utrzymywanie żywej dokumentacji testowej. Może automatycznie aktualizować strony z wynikami testów, dodawać nowe przypadki testowe odkryte podczas eksploracji i synchronizować status defektów z Jirą. 

### Github Actions

Skill `ci-guard` można podpiąć pod pipeline jako hook. Dzięki temu przy każdym żądaniu PR narzędzie przeanalizuje zmiany w krytycznych modułach i dobierze zestaw testów regresji pod konkretny zakres kodu (risk-based testing).
