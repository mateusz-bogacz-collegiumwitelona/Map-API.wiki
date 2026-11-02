### Na tej stronie znajduje się opis niestandardowych rozwiązań zaimplementowanych w projekcie.


---

## 1. API

### 1.1 Configurations

Katalog zawiera pliki konfiguracyjne projektu API:

- **`CookieConfiguration.cs`** – konfiguracja obsługi ciasteczek (cookies).
- **`SwaggerConfiguration.cs`** – konfiguracja dokumentacji Swagger.
- **`CorsConfiguration.cs`** - konfiguracja CORS.
- **`DatabaseMigrationConfiguration.cs`** - konfiguracja automatycznej migracji i seedowania 
- **`FluentValidationConfiguration.cs`** - konfiguracja bibioteki Fluent Validation (validatory)
- **`HealthCheckConfiguration.cs`** - konfiguracja sprawdzania stanu aplikacji i podpiętych komponentów (bazy danych itp)
- **`LoggingConfiguration.cs`** - konfiguracja loggingu aplikacji 
- **`RoutingConfiguration.cs`** - konfiguracja działania routingu 

### 1.2 Mappers (do stworzenia)

Katalog zawiera mapery. Kluczowy plik znajdujący się w nim:

- **`DependencyInjection.cs`** – plik odpowiedzialny za rejestrację wszystkich maperów w kontenerze Dependency Injection. Dzięki temu nie trzeba deklarować ich bezpośrednio w `Program.cs` – wystarczy zarejestrować je w tym jednym miejscu.

### 1.3 Middlewares (do stworzenia)

Katalog zawiera middleware'y używane w aplikacji. Obecnie znajduje się tu jeden plik:

- **`GlobalExceptionHandler.cs`** – globalny handler wyjątków dla całej aplikacji. Przechwytuje podstawowe błędy i mapuje je na nasz Result Pattern.

### 1.4 Transformers (do stworzenia)

Katalog zawiera pliki z danymi testowymi wykorzystywanymi przez Swaggera. Zamiast wpisywać dane logowania bezpośrednio w komentarzach Swaggera, zostały one zebrane w tym miejscu w formie agregatów.

---

## 2. Infrastructure

### 2.1 Const
Folder zawierający stałe wykożystywane przez całą apkikacje.
Obecnie znajdują się tam takie pliki : 
- **`GeoConst.cs`** - stałe potrzebne do działania silnika Geo (na razie tylko jest ustawiony podstawowy SRID);

### 2.3 Factory

Katalog zawiera fabrykę tworzącą pozorowane (fake) połączenie do bazy danych, umożliwiające tworzenie migracji bez konieczności uruchamiania Dockera.

### 2.4 Interceptors
Zawiera interceptory EF Core — mechanizmy działające jak middleware dla bazy danych, które przechwytują operacje zapisu (`SaveChanges`) przed ich wykonaniem. Pozwalają one na automatyczne i scentralizowane modyfikowanie stanu encji, dzięki czemu unikamy powtarzalnej logiki w serwisach biznesowych.

Obecnie mamy jeden taki interceptor — `SoftDeleteInterceptor.cs`, który obsługuje:
* **Soft Delete:** Wywołanie `_context.Remove(entity)` nie usuwa fizycznie wiersza z bazy danych — interceptor zamienia operację na aktualizację (`EntityState.Modified`), ustawiając flagi `IsDeleted = true` oraz `DeletedAt`.
* **Auditing:** Automatycznie uzupełnia pola audytowe (`CreatedAt`, `UpdatedAt`) przy dodawaniu i modyfikacji encji implementujących `IAuditableEntity`.

> **Uwaga:** Interceptor działa na poziomie Change Trackera i metody `SaveChanges()`. Masowe operacje bezpośrednio w bazie (np. `ExecuteDeleteAsync()`, `ExecuteUpdateAsync()`) omijają Change Tracker, a tym samym nie uruchamiają logiki interceptora.

### 2.5 AppDbContext

Główna konfiguracja bazy danych aplikacji. Pełni rolę pośrednika między kodem C# a bazą danych – Entity Framework Core wykorzystuje go do rozpoznawania istniejących tabel, relacji między nimi oraz sposobu mapowania obiektów na rekordy w bazie.

### 2.6 Seeder

Seeder odpowiedzialny za wstawianie danych testowych do bazy.

### 2.7 DependencyInjection.cs

Plik konfigurujący warstwę infrastruktury. Rejestruje połączenie z bazą danych oraz mechanizm uwierzytelniania (Identity) w kontenerze Dependency Injection, dzięki czemu pozostałe części aplikacji mogą z nich korzystać.

---

## 3. Domain

Modele bazodanowe aplikacji i enumy.

---

## 4. Services

Warstwa biznesowa aplikacji, zawierająca kluczowe elementy logiki systemu.

## 5 Email (do zrobienia)

Konfiguracja mechanizmu mailingu:

- **`Templates`** – folder z szablonami HTML wykorzystywanymi w wiadomościach e-mail.
- **`EmailBackgroundWorker.cs`** – background worker pobierający wiadomości z kolejki i wysyłający je przez SMTP.
- **`EmailQueue.cs`** – obsługa kolejki FIFO dla wiadomości e-mail.
- **`EmailSender.cs`** – główny plik odpowiedzialny za komunikację i wysyłkę wiadomości.
