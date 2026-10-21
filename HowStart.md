# Uruchomienie i obsługa projektu

## Wymagania wstępne

Aby uruchomić projekt lokalnie, będziesz potrzebować:

- [Docker](https://www.docker.com/) oraz Docker Compose
- [.NET SDK](https://dotnet.microsoft.com/download) (wymagane m.in. do uruchamiania migracji lokalnie)

---

## Kroki uruchomienia

### 1. Konfiguracja zmiennych środowiskowych
W głównym katalogu projektu skopiuj szablon zmiennych środowiskowych `.env.example` i utwórz z niego plik `.env`:

```bash
cp .env.example .env
```
### 2. **Zbudowanie i uruchomienie kontenerów**
Uruchom całe środowisko (Baza danych, Redis, MailPit oraz samo API) za pomocą komendy:
```bash
docker-compose up -d --build
```
## Migracja bazy danych

Zarządzanie strukturą bazy danych odbywa się za pomocą narzędzia `dotnet ef`. Aby utworzyć nową migrację, wykonaj poniższą komendę w głównym folderze projektu (w miejscu, gdzie znajduje się rozwiązanie .slnx):

```
dotnet ef migrations add <NazwaMigracji> --project Infrastructure --startup-project Api
```

**Uwaga**: Upewnij się, że kontenery (w tym baza postgis) są uruchomione, jeśli Twoje migracje wymagają połączenia z bazą podczas ich generowania.

# Dane logowania (środowisko testowe)

## Admin: 

* Login: `admin@example.pl`
* Hasło: `Admin123!` 

## Private User: 

* Login: `private@example.pl`
* Hasło: `Private123!` 

## Public User: 

* Login: `public@example.pl`
* Hasło: `Public123!` 


# Dostępy Lokalne

| Adress | Opis |
|--------|------|
| `http://localhost:8080/swagger/index.html` | Link do dokumentacji swagger |
| `http://localhost:5173/` | Postawowy adres frontendu |
| `http://localhost:8025/` | Dostęp do MailPit |
