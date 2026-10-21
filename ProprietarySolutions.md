---
title: Autorskie rozwiązania
---
# Customowe rozwiązania w projekcie Backend

Na tej stronie znajduje się opis niestandardowych rozwiązań zaimplementowanych w projekcie.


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

### 2.4 AppDbContext

Główna konfiguracja bazy danych aplikacji. Pełni rolę pośrednika między kodem C# a bazą danych – Entity Framework Core wykorzystuje go do rozpoznawania istniejących tabel, relacji między nimi oraz sposobu mapowania obiektów na rekordy w bazie.

### 2.5 Seeder

Seeder odpowiedzialny za wstawianie danych testowych do bazy.

### 2.6 DependencyInjection.cs

Plik konfigurujący warstwę infrastruktury. Rejestruje połączenie z bazą danych oraz mechanizm uwierzytelniania (Identity) w kontenerze Dependency Injection, dzięki czemu pozostałe części aplikacji mogą z nich korzystać.

---

## 3. Domain

Modele bazodanowe aplikacji i enumy.

---

## 4. Services

Warstwa biznesowa aplikacji, zawierająca kluczowe elementy logiki systemu.


### 4.2 Helpers

Pliki pomocnicze:

- **`BasicHelper.cs`** – podstawowy helper zawierający metodę weryfikującą uprawnienia administratora oraz standaryzujący nazwy przy operacji soft delete.
- **`EquipmentQueryExtension.cs`** – metody sortowania, filtrowania i wyszukiwania dla encji Equipment.
- **`UserQueryExtension.cs`** – metody sortowania i wyszukiwania dla encji Users.
- **`PaginationHelper.cs`** – metody wspierające paginację danych.

### 4.3 DependencyInjection.cs

Plik odpowiedzialny za rejestrację serwisów w kontenerze Dependency Injection. Dzięki temu aplikacja wie, jakie implementacje należy tworzyć oraz w jakim cyklu życia (lifetime) mają one działać.

## 5 Email (do zrobienia)

Konfiguracja mechanizmu mailingu:

- **`Templates`** – folder z szablonami HTML wykorzystywanymi w wiadomościach e-mail.
- **`EmailBackgroundWorker.cs`** – background worker pobierający wiadomości z kolejki i wysyłający je przez SMTP.
- **`EmailQueue.cs`** – obsługa kolejki FIFO dla wiadomości e-mail.
- **`EmailSender.cs`** – główny plik odpowiedzialny za komunikację i wysyłkę wiadomości.
