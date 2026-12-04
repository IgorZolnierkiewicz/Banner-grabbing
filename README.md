# TCP / HTTP Banner Grabber

Prosty skrypt w Pythonie (`socket`, `sys`) służący do pobierania banerów usług sieciowych (np. HTTP, FTP, SSH lub lokalnych testowych usług). Łączy się z podanym hostem i portem z ustawionym limitem czasu, próbuje pobrać odpowiedź serwera i wypisuje ją w terminalu.

## Funkcje
- Obsługa argumentów z wiersza poleceń (`sys.argv`: host oraz port).
- Ustawienie limitu czasu połączenia/odczytu (`timeout`), aby skrypt nie zawieszał się na nieodpowiadających portach.
- Obsługa połączeń TCP (`socket`) i próba odczytania banera powitalnego lub nagłówków odpowiedzi.
- Bezpieczne zamykanie gniazda oraz obsługa błędów połączenia.

## Uruchomienie i test lokalny
1. Uruchom skrypt, podając adres IP/host oraz port:
   ```bash
   python3 main.py 127.0.0.1 2121
   ```
2. Możesz przetestować go np. na lokalnym honeypocie nasłuchującym na porcie `2121` lub na innej lokalnej usłudze testowej:
   ```bash
   python3 main.py 127.0.0.1 80
   ```

## Uwagi i ograniczenia
- Narzędzie służy wyłącznie do celów edukacyjnych oraz testów na własnych zasobach lub w środowisku lokalnym.
- Niektóre usługi nie wysyłają banera od razu po połączeniu i wymagają wysłania konkretnego payloadu/komendy (np. zapytania HTTP).
- Brak wielowątkowości — skanuje pojedynczy cel w danym wywołaniu.
