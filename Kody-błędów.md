# Kody błędów
*Tu są zamieszczane autorskie kody błędów użyte w aplikacji. Źródło: `Domain/Const/ErrorCodes.cs`.*

## Autoryzacja / Auth
| Kod      | Znaczenie                                                              |
|----------|------------------------------------------------------------------------|
| AUTH_001 | **Nieprawidłowy email lub hasło**                                      |
| AUTH_002 | **Email niepotwierdzony**                                              |
| AUTH_003 | **Nieprawidłowy lub wygasły refresh token**                            |
| AUTH_004 | **Konto tymczasowo zablokowane po zbyt wielu nieudanych logowaniach**  |
| AUTH_005 | **Konto zbanowane**                                                    |

## Walidacja / Validation
| Kod     | Znaczenie                                  |
|---------|--------------------------------------------|
| VAL_001 | **Błąd danych wejściowych/walidacji**      |
| VAL_002 | **Nieprawidłowy numer strony**             |
| VAL_003 | **Nieprawidłowy rozmiar strony**           |

## Podstawowe / Common
| Kod           | Znaczenie                                                   |
|---------------|-------------------------------------------------------------|
| COMMON_001    | **Nieprawidłowa operacja**                                  |
| COMMON_002    | **Nie znaleziono danych**                                   |
| COMMON_003    | **Zły request**                                             |
| COMMON_004    | **Błąd serwera**                                            |
| COMMON_005    | **Zbyt wiele żądań (rate limit)**                           |
| COMMON_006    | **Nieprawidłowy identyfikator (pusty GUID)**                |
| ACCESS_DENIED | **Brak dostępu**                                            |

## Użytkownik / User
| Kod     | Znaczenie                                          |
|---------|----------------------------------------------------|
| USR_001 | **Nieprawidłowe imię**                             |
| USR_002 | **Nieprawidłowe nazwisko**                         |
| USR_003 | **Nieprawidłowe bio**                              |
| USR_004 | **Nieprawidłowy adres email**                      |
| USR_005 | **Email jest już zajęty**                          |
| USR_006 | **Nowy email jest taki sam jak obecny**            |
| USR_007 | **Email już istnieje** (obecnie nieużywany)        |
| USR_008 | **Nie znaleziono użytkownika**                     |

## Podróże / Trip
| Kod      | Znaczenie                                                           |
|----------|---------------------------------------------------------------------|
| TRIP_001 | **Nieprawidłowy rok w filtrze**                                     |
| TRIP_002 | **Nieprawidłowy tytuł podróży**                                     |
| TRIP_003 | **Nieprawidłowy opis podróży**                                      |
| TRIP_004 | **Nieprawidłowy zakres dat podróży**                                |
| TRIP_005 | **Nieprawidłowe odcinki podróży (segments)**                        |
| TRIP_006 | **Nieprawidłowy punkt trasy**                                       |
| TRIP_007 | **Nieprawidłowy środek transportu**                                 |
| TRIP_008 | **Nieprawidłowa geometria/przebieg trasy**                          |
| TRIP_009 | **Nieprawidłowy dystans odcinka**                                   |
| TRIP_010 | **Niezgodność punktów początkowych i końcowych trasy z miejscami**  |
| TRIP_011 | **Nieprawidłowe punkty pośrednie (waypoints)**                      |

## Weryfikacja / Verification
| Kod     | Znaczenie                                          |
|---------|----------------------------------------------------|
| VER_001 | **Nieprawidłowy kod weryfikacyjny**                |
| VER_002 | **Kod weryfikacyjny wygasł**                       |
| VER_003 | **Przekroczono limit prób**                        |
| VER_004 | **Nieprawidłowy lub wygasły token resetu hasła**   |

## Miejsca / Place
| Kod       | Znaczenie                                                          |
|-----------|--------------------------------------------------------------------|
| PLACE_001 | **Nieprawidłowe zapytanie wyszukiwania miejsca**                   |
| PLACE_002 | **Nieprawidłowe dane podczas rozwiązywania/zapisywania miejsca**   |
| PLACE_003 | **Nie znaleziono kraju dla podanego miejsca**                      |

## Bany i zgłoszenia / Ban & Report
| Kod     | Znaczenie                                   |
|---------|---------------------------------------------|
| BAN_001 | **Treść zgłoszenia jest pusta**             |
| BAN_002 | **Treść zgłoszenia jest za długa**          |
| BAN_003 | **Treść zgłoszenia jest za krótka**         |
| BAN_004 | **Nie znaleziono zgłoszenia**               |
| BAN_005 | **Zgłoszenie zostało już rozpatrzone**      |
| BAN_006 | **Użytkownik jest już zbanowany**           |
| BAN_007 | **Nieprawidłowy czas trwania bana**         |
| BAN_008 | **Niedozwolony czas trwania bana**          |
| BAN_009 | **Użytkownik nie jest zbanowany**           |

## Stan systemu / Health
| Kod        | Znaczenie                               |
|------------|-----------------------------------------|
| HEALTH_001 | **Baza danych jest niedostępna**        |