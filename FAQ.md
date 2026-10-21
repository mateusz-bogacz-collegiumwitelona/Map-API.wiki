---
title: FAQ
---
#### **1. Aplikacja nie chce się uruchomić lub rzuca błędami o braku konfiguracji / braku połączenia z bazą**

* **Przyczyna:** Brak pliku `.env`. Domyślnie w repozytorium znajduje się tylko plik szablonowy.
* **Rozwiązanie:** Sklonuj plik `.env.example` i zmień jego nazwę na `.env`. Upewnij się, że plik nazywa się dokładnie `.env` (bez żadnych ukrytych rozszerzeń, np. `.env.txt`). Aplikacja czyta zmienne środowiskowe właśnie z tego pliku.

#### **2. Pojawiają się błędy autoryzacji (np. 401 Unauthorized), nie można się zalogować lub serwer rzuca błędem przy generowaniu tokenu**

* **Przyczyna:** W pliku `.env` brakuje klucza (sekretu) JWT, który jest niezbędny do szyfrowania i odszyfrowywania sesji użytkowników.
* **Rozwiązanie:** Wygeneruj klucz JWT za pomocą odpowiedniej strony (np. https://jwtsecretkeygenerator.com/) i wklej go w pliku `.env` w odpowiednim miejscu pod zmienną `ASPNETCORE_JWT_KEY`.
* **Ważne:** Po każdej zmianie w pliku `.env` (w tym po dodaniu klucza JWT) musisz zrestartować serwer (w VS lub Dockerze), aby aplikacja zaczytała nowe wartości!
