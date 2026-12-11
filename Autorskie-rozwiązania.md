### Na tej stronie znajduje się opis niestandardowych rozwiązań zaimplementowanych w projekcie.


---

## 1. API

### 1.1 Configurations

Katalog zawiera pliki konfiguracyjne projektu API:

- **`AuthenticationConfiguration.cs`** – konfiguracja uwierzytelniania JWT Bearer, weryfikacja aktywności konta oraz automatyczne odblokowywanie po wygaśnięciu bana.
- **`AuthorizationConfiguration.cs`** – definicja polityk autoryzacji opartych na rolach (`User`, `Admin`).
- **`CorsConfiguration.cs`** – konfiguracja polityki CORS dla frontendu.
- **`DatabaseMigrationConfiguration.cs`** – konfiguracja automatycznego aplikowania migracji EF Core oraz uruchamiania seedera bazy danych.
- **`FluentValidationConfiguration.cs`** – konfiguracja automatycznej walidacji FluentValidation oraz niestandardowego formatu odpowiedzi błędu (`ValidationResultFactory`).
- **`HealthCheckConfiguration.cs`** – konfiguracja monitorowania stanu aplikacji oraz połączenia z bazą danych.
- **`LoggingConfiguration.cs`** – konfiguracja logowania za pomocą biblioteki Serilog (konsola oraz dzienne pliki logów).
- **`RateLimitingConfiguration.cs`** – konfiguracja limitowania zapytań (rate limiting) z podziałem na polityki (`Auth`, `EmailResend`, `Report`, `TripWrite`, `PlaceResolve`).
- **`RoutingConfiguration.cs`** – konfiguracja routingu aplikacji (wymuszanie małych liter w adresach URL).
- **`SwaggerConfiguration.cs`** – konfiguracja OpenAPI i Swagger UI wraz z obsługą autoryzacji Bearer JWT oraz przykładami żądań.

### 1.2 Mappers

Katalog zawiera mapery oparte na bibliotece `Riok.Mapperly` (generowane w czasie kompilacji), odpowiadające za konwersję obiektów żądań HTTP (`Request`) na komendy warstwy serwisowej (`Command`) wraz z normalizacją danych wejściowych:

- **`Helper/BaseMapper.cs`** – abstrakcyjna klasa bazowa dla maperów udostępniająca współdzielone metody pomocnicze do czyszczenia i formatowania ciągów znaków (`Trim`, `ToLowerCase` oraz normalizacja imion i nazwisk za pomocą `NameCaseFormatter`).
- **`AuthMapper.cs`** – mapowanie żądań logowania, rejestracji, potwierdzania adresu e-mail oraz ponownego wysyłania kodu weryfikacyjnego.
- **`UserMapper.cs`** – mapowanie żądań edycji profilu użytkownika oraz inicjowania i potwierdzania zmiany adresu e-mail.
- **`AdminAccountMapper.cs`** – mapowanie żądań tworzenia, edycji oraz ustawiania nowego hasła dla kont administratorów.
- **`BanMapper.cs`** – mapowanie żądań zgłaszania użytkowników, rozpatrywania zgłoszeń oraz nakładania blokad (banów).
- **`ListMapper.cs`** – mapowanie parametrów paginacji, wyszukiwania i sortowania dla list podstawowych, użytkowników, zgłoszeń oraz list uproszczonych.
- **`PlaceMapper.cs`** – mapowanie wyszukiwania miejsc oraz rozwiązywania lokalizacji (konwersja współrzędnych geograficznych na obiekt przestrzenny `Point` z odpowiednim SRID przy użyciu `NetTopologySuite`).
- **`TripMapper.cs`** – mapowanie tworzenia/edycji wycieczek, punktów i odcinków trasy, konwersja typów transportu na `TransportTypeEnum` oraz zaokrąglanie dystansu odcinków.
- **`DependencyInjection.cs`** – rejestracja wszystkich klas maperów w kontenerze DI jako `Singleton`.

### 1.3 Middlewares 

Katalog zawiera middleware'y używane w aplikacji. Obecnie znajduje się tu jeden plik:

- **`GlobalExceptionHandler.cs`** – globalny handler wyjątków dla całej aplikacji. Przechwytuje podstawowe błędy i mapuje je na nasz Result Pattern.

### 1.4 Transformers 

Katalog zawiera pliki z danymi testowymi wykorzystywanymi przez Swaggera. Zamiast wpisywać dane logowania bezpośrednio w komentarzach Swaggera, zostały one zebrane w tym miejscu w formie agregatów.

### 1.5 Controllers

Katalog zawierający kontrolery które definiują endpointy. 
- **`Base\BaseController.cs`** - abstrakcyjna klasa definująca metodę pobierania id użytkownika z claim's oraz mapująca odpowiedzi.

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

## 5. Email

Konfiguracja oraz obsługa mechanizmu wysyłki wiadomości transakcyjnych e-mail (bezpośrednia wysyłka z przełączaniem dostawcy w zależności od środowiska):

- **`Options`** – klasy konfiguracyjne (`EmailOptions`, `SmtpProviderOptions`, `BrevoProviderOptions`) oraz walidator `EmailOptionsValidation` weryfikujący poprawność ustawień przy starcie aplikacji.
- **`Templates`** – folder z szablonami HTML i tekstowymi wykorzystywanymi w wiadomościach e-mail (`EmailTemplates`, `EmailContent`).
- **`EmailServiceBase.cs`** – klasa bazowa implementująca `IEmailService`, dostarczająca gotowe metody wysyłki powiadomień (weryfikacja rejestracji, zmiana adresu e-mail, reset hasła, blokada konta).
- **`SmtpEmailService.cs`** – implementacja wysyłki wiadomości za pośrednictwem protokołu SMTP (wykorzystywana lokalnie z Mailpit).
- **`BrevoEmailService.cs`** – implementacja wysyłki wiadomości za pośrednictwem REST API usługi Brevo (wykorzystywana w środowisku produkcyjnym).
- **`DependencyInjection.cs`** – rejestracja opcji, walidacji `ValidateOnStart` oraz wybór odpowiedniego dostawcy (`Smtp` lub `Brevo`) na podstawie konfiguracji.
