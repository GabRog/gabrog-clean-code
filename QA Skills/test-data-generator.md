Może zawierać:
- specyfikę schematów danych specyficznych dla projektu (np. format id użytkowników, reguły walidacji numerów kart...)
- bibliotekę szablonów dla typowych scenariuszy (happy path, dane brzegowe, dane nieprawidłowe)
- instrukcję generowania dla konkretnych frameworków (faker.js)

Przykładowy prompt:

```
Wygeneruj 50 rekordów testowych dla modułu rejestracji użytkownika. Uwzględnĳ przypadki brzegowe: pola puste, maksymalna długość, znaki specjalne w imieniu, nieprawidłowe adresy email. Wynik zwróć jako JSON kompatybilny z naszą bazą PostgreSQL.
```

Wewnątrz skilla montuję wtedy schemat folderu /schemas