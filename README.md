# Zupdata CSV Export — pobieranie

Publiczne wydania samodzielnego programu **Zupdata CSV Export** (Windows, jeden plik `.exe`, bez instalacji .NET).

Program łączy się z bazą **MySQL** (nie z SQL Server) i pozwala wyeksportować wybraną tabelę do pliku CSV.

## Pobieranie

Najnowszy plik (v0.1): [ZupdataCsvExport.exe](https://github.com/VashaTS/zupdata-csv-export-download/releases/download/v0.1/ZupdataCsvExport.exe)

Link jest publiczny — nie wymaga logowania do GitHub.

## Jak używać

1. Uruchom `ZupdataCsvExport.exe`.
2. W razie potrzeby popraw host, port (domyślnie **3306**), nazwę bazy, użytkownika i hasło. Domyślne wartości pochodzą z konfiguracji starszej aplikacji i można je zmienić.
3. **Sprawdź dostępność** — program rozwiąże nazwę hosta w DNS i sprawdzi połączenie TCP na porcie MySQL. Ping ICMP nie jest wymagany.
4. **Połącz** — po zalogowaniu pojawi się lista tabel.
5. Wybierz tabelę. **Pobierz podgląd** pokazuje pierwsze 100 wierszy. **Zapisz jako CSV** zapisuje całą tabelę (UTF-8 z BOM).

## Sieć i zapora

Komputer z programem musi mieć sieć do serwera MySQL (ta sama sieć, VPN albo trasa, z której korzysta starsza aplikacja).

- Otwarty port **TCP 3306** (albo inny port wpisany w programie) z komputera do serwera MySQL.
- Nazwa hosta musi dać się rozwiązać w DNS (albo wpisz od razu adres IP).
- Zapora i konfiguracja MySQL muszą dopuszczać połączenie z tego komputera.
- Windows może przy pierwszym uruchomieniu pokazać ostrzeżenie SmartScreen (plik nie jest podpisany): **Więcej informacji** → **Uruchom mimo to**. Zapora Windows może też zapytać o zgodę na dostęp do sieci — należy zezwolić.

Kod źródłowy nie jest w tym repozytorium.
