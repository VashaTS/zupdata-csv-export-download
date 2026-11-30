# Zupdata CSV Export — pobieranie

Publiczne wydania samodzielnego programu **Zupdata CSV Export** (Windows, jeden plik `.exe`, bez instalacji .NET).

Program łączy się z bazą **MySQL** (nie z SQL Server) i pozwala wyeksportować wybraną tabelę do pliku CSV.

## Pobieranie

Najnowszy plik (v0.3, **32-bit**): [ZupdataCsvExport-x86.exe](https://github.com/VashaTS/zupdata-csv-export-download/releases/download/v0.3/ZupdataCsvExport-x86.exe)

Link jest publiczny — nie wymaga logowania do GitHub.

Ta wersja jest 32-bitowa, żeby mogła użyć 32-bitowego sterownika MySQL ODBC (widocznego w 32-bitowym administratorze źródeł danych, `odbcad32.exe`). 64-bitowy sterownik ODBC nie będzie w niej widoczny.

Poprzednie wersje (64-bit): [v0.2](https://github.com/VashaTS/zupdata-csv-export-download/releases/download/v0.2/ZupdataCsvExport.exe), [v0.1](https://github.com/VashaTS/zupdata-csv-export-download/releases/download/v0.1/ZupdataCsvExport.exe)

## Jak używać

1. Uruchom `ZupdataCsvExport-x86.exe`. W tytule okna powinno być „Zupdata CSV Export (32-bit)”.
2. W razie potrzeby popraw host, port (domyślnie **3306**), nazwę bazy, użytkownika i hasło. Domyślne wartości pochodzą z konfiguracji starszej aplikacji i można je zmienić.
3. Wybierz **Tryb połączenia**:
   - **MySqlConnector (domyślny)**
   - **MySqlConnector (zgodność ze starym serwerem)** — gdy serwer działa od lat (MySQL 5.6/5.7, bez TLS) i pojawia się błąd 1045
   - **ODBC (sterownik MySQL ODBC)** — wymaga zainstalowanego **32-bitowego** MySQL Connector/ODBC (zgodnego z tą wersją programu). Instalator: https://dev.mysql.com/downloads/connector/odbc/
4. Opcjonalnie wklej własny, pełny ciąg połączenia (zaawansowane), jeśli znasz dokładny ciąg ze starszej aplikacji. Wybierz wtedy pasujący tryb.
5. **Sprawdź dostępność** — program rozwiąże nazwę hosta w DNS i sprawdzi połączenie TCP na porcie MySQL. Ping ICMP nie jest wymagany.
6. **Połącz** — po zalogowaniu pojawi się lista tabel. W logu widać użyty ciąg połączenia z zamaskowanym hasłem.
7. Wybierz tabelę. **Pobierz podgląd** pokazuje pierwsze 100 wierszy. **Zapisz jako CSV** zapisuje całą tabelę (UTF-8 z BOM).

## Sieć i zapora

Komputer z programem musi mieć sieć do serwera MySQL (ta sama sieć, VPN albo trasa, z której korzysta starsza aplikacja).

- Otwarty port **TCP 3306** (albo inny port wpisany w programie) z komputera do serwera MySQL.
- Nazwa hosta musi dać się rozwiązać w DNS (albo wpisz od razu adres IP).
- Zapora i konfiguracja MySQL muszą dopuszczać połączenie z tego komputera.
- Windows może przy pierwszym uruchomieniu pokazać ostrzeżenie SmartScreen (plik nie jest podpisany): **Więcej informacji** → **Uruchom mimo to**. Zapora Windows może też zapytać o zgodę na dostęp do sieci — należy zezwolić.

Kod źródłowy nie jest w tym repozytorium.
