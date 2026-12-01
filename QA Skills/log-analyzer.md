Przydatny przy analizie:
- logów z CI/CD
- raportów narzędzi do analizy statystycznej
- wyników testów regresji

Wyposaża Claude'a we:
1. wzorce znanych defektów specyficznych dla Twojego projektu np. timeout w konkretnej usłudze mikroserwisowej, charakterystyczna sygnatura błędu
2. priorytety triage'u - które klasy defektów są blokerami, a które można odłożyć na później
3. format raportu podsumowującego anomalie w przystępnej formie dla interesariuszy

Może zawierać folder `known-patters/` z przykładami fałszywych alarmów i prawdziwych defektów z historii projektu. Na tej podstawie Claude uczy się rozróżniać rzeczy istotne od tych nieważnych i z każdą iteracją staje się lepszy. 