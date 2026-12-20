# 🛡️ MediaGuard dla Joomla 5 / 6

**MediaGuard** to zaawansowany, wydajny i ultralekki dodatek systemowy zaprojektowany w celu zapewnienia bezkompromisowej ochrony struktur katalogów oraz zasobów w natywnym **Menedżerze Mediów Joomla (com_media)**.

Zbudowany ściśle w oparciu o nowoczesną architekturę obiektową **PSR-4**, wstrzykiwanie zależności (`services/provider.php`) oraz `SubscriberInterface`, gwarantuje maksymalne bezpieczeństwo i kontrolę nad interfejsem bez obciążania procesora serwera ani pamięci RAM przeglądarki.

---

## 🚀 Główne funkcje i architektura hybrydowa

* **Niezawodna tarcza REST API (ochrona po stronie serwera):** MediaGuard działa bezpośrednio na poziomie routingu (`onAfterRoute`), przechwytując asynchroniczne żądania sieciowe generowane przez oparty na Vue.js Menedżer Mediów. Wykrywa i bezwzględnie blokuje destrukcyjne żądania HTTP `POST`, `PUT` oraz `DELETE` wymierzone w strefy chronione — w tym katalogi zawierające kropkę w nazwie (np. `backup.2026`) oraz spreparowane ścieżki API pozbawione ukośnika po dwukropku adaptera. Nawet jeśli użytkownik obejdzie interfejs graficzny, serwer natychmiast przerywa operację twardym statusem `403 Forbidden`.
* **Dwuwarstwowy wizualny system obrony (CSS akcelerowany sprzętowo):**
  * **Stan 1: Zamknięta strefa chroniona (Kłódka 🔒):** Foldery wpisane w konfiguracji są całkowicie zablokowane. Pola wyboru (checkboxy) oraz menu akcji („trzy kropki”) zostają usunięte. Wewnątrz folderu górny pasek narzędzi jest wyłączony, strefa przesyłania plików metodą „przeciągnij i upuść” (Drag & Drop) jest zneutralizowana, a na górze wyświetlany jest czerwony baner ostrzegawczy.
  * **Stan 2: Korytarz dostępu (Tarcza 🛡️):** Dodatek automatycznie analizuje ścieżki katalogów i wykrywa foldery nadrzędne prowadzące do głęboko zagnieżdżonych stref chronionych. Zabezpiecza foldery-rodziców przed usunięciem lub zmianą nazwy (ukrywając ich pola wyboru oraz opcje usuwania i zmiany nazwy), pozostawiając jednocześnie pełną możliwość przesyłania plików oraz zarządzania zwykłymi plikami i niechronionymi podfolderami wewnątrz nich.
* **Inteligentna blokada Drag & Drop:** Każda nieuprawniona próba upuszczenia plików do zablokowanej strefy jest przechwytywana i zatrzymywana na najwyższym poziomie hierarchii zdarzeń obiektu `window` (faza *capturing*). Przerywa to proces wysyłania natychmiast, zanim przeglądarka nawiąże połączenie z serwerem, oszczędzając transfer i zapobiegając błędom 403.
* **0% obciążenia CPU w stanie spoczynku:** Brak ciężkich pętli przeliczających układ strony. Modyfikacje interfejsu są obsługiwane natywnie przez lekki arkusz stylów w połączeniu ze zmiennymi CSS (`style.setProperty`), wykorzystując akcelerację sprzętową przeglądarki dla maksymalnej płynności działania.
* **Pełna kompatybilność z nowymi generacjami Joomla:** Działa stabilnie w środowiskach **Joomla 5.x** oraz **Joomla 6.x** w oparciu o nowoczesną rejestrację dostawcy usług, bez żadnych zależności od warstwy kompatybilności wstecznej (Legacy).

---

## 📸 Zrzuty ekranu

### 1. Panel konfiguracji dodatku
![Panel konfiguracji dodatku](docs/images/1-configuration-110.png)
*Widok panelu administracyjnego wtyczki MediaGuard.*

---

### 2. Frontend – Menedżer Mediów – Widok siatki (Katalog główny)
![Frontend - Menedżer Mediów - Widok siatki](docs/images/2-folder-images-grid.png)
*Frontend – Media Manager – widok siatki. Folder głównny `images` zawierający foldery wolne, chronione (kłódka) oraz leżące na ścieżce do folderu chronionego (tarcza).*

---

### 3. Frontend – Menedżer Mediów – Widok siatki (Folder chroniony)
![Frontend - Menedżer Mediów - Widok siatki (Folder chroniony)](docs/images/3-protected-folder-grid.png)
*Frontend – Media Manager – widok siatki. Folder chroniony `headers`. Brak przycisków akcji – zamiast nich wyświetlana jest treść komunikatu o nałożonej ochronie. Wszystkie foldery i pliki wewnątrz folderu chronionego również są chronione.*

---

### 4. Frontend – Menedżer Mediów – Widok siatki (Korytarz dostępu / Folder nadrzędny)
![Frontend - Menedżer Mediów - Widok siatki (Folder nadrzędny)](docs/images/4-parents-folder-grid.png)
*Frontend – Media Manager – widok siatki. Folder `sampledata` leżący na ścieżce do folderu chronionego `cassiopeia`. Pozostałe foldery i pliki wewnątrz niego nie są chronione.*

---

### 5. Frontend – Menedżer Mediów – Widok listy (Katalog główny)
![Frontend - Menedżer Mediów - Widok listy](docs/images/5-folder-images-list.png)
*Frontend – Media Manager – widok listy. Folder głównny `images` zawierający foldery wolne, chronione (kłódka) oraz leżące na ścieżce do folderu chronionego (tarcza).*

---

### 6. Frontend – Menedżer Mediów – Widok listy (Folder chroniony)
![Frontend - Menedżer Mediów - Widok listy (Folder chroniony)](docs/images/6-protected-folder-list.png)
*Frontend – Media Manager – widok listy. Folder chroniony `headers`. Brak przycisków akcji – zamiast nich wyświetlana jest treść komunikatu o nałożonej ochronie. Wszystkie foldery i pliki wewnątrz folderu chronionego również są chronione.*

---

### 7. Backend – Menedżer Mediów – Widok siatki (Zaplecze)
![Backend - Menedżer Mediów - Widok siatki](docs/images/7-folder-images-backend.png)
*Backend – Media Manager – widok siatki. Folder głównny `images` zawierający foldery wolne, chronione (kłódka) oraz leżące na ścieżce do folderu chronionego (tarcza).*

---

### 8. Porównanie menu kontekstowego (5 stanów elementów)
![Porównanie menu kontekstowego](docs/images/8-details.png)
*Menu rozwijane dla pięciu typów elementów:*
1. *Folder wolny (wszystkie opcje dostępne)*
2. *Folder chroniony (kłódka – brak opcji menu)*
3. *Folder leżący na ścieżce do chronionego (tarcza – brak opcji menu)*
4. *Plik w strefie wolnej (wszystkie opcje dostępne)*
5. *Plik w strefie chronionej (kłódka – brak opcji zapisu i modyfikacji)*

---

## 📦 Struktura katalogów paczki instalacyjnej (ZIP)

Aby instalacja przebiegła bezproblemowo, finalne archiwum `mediaguard.zip` musi zawierać poniższe pliki i foldery bezpośrednio w katalogu głównym paczki (bez dodatkowego folderu nadrzędnego):

```text
mediaguard.zip
├── language/
│   ├── en-GB/
│   │   ├── plg_system_mediaguard.ini          - Oficjalne tłumaczenie konfiguracji (angielski UK)
│   │   └── plg_system_mediaguard.sys.ini      - Oficjalne tłumaczenie systemowe/instalatora (angielski UK)
│   └── pl-PL/
│       ├── plg_system_mediaguard.ini          - Oficjalne tłumaczenie konfiguracji (polski)
│       └── plg_system_mediaguard.sys.ini      - Oficjalne tłumaczenie systemowe/instalatora (polski)
├── media/
│   ├── mediaguard.css                         - Kaskadowe reguły stylów CSS ochrony wizualnej
│   └── mediaguard.js                          - Asynchroniczny menedżer front-end (MutationObserver)
├── services/
│   └── provider.php                           - Nowoczesny dostawca usług (Dependency Injection)
├── src/
│   └── Extension/
│       └── Mediaguard.php                     - Główna logika zaplecza wtyczki i filtr REST API
└── mediaguard.xml                             - Manifest instalacyjny rozszerzenia (standard J5/J6)

```

---

## 🛠️ Instalacja i konfiguracja

1. Pobierz skompilowaną paczkę instalacyjną `mediaguard.zip`.
2. Zaloguj się do panelu administracyjnego swojej witryny Joomla.
3. Przejdź do: **System** -> **Instalacja** -> **Rozszerzenia**.
4. Wgraj i zainstaluj archiwum ZIP.
5. Przejdź do: **System** -> **Zarządzanie** -> **Dodatki** i wyszukaj **MediaGuard**.
6. Zmień status dodatku na **Włączony (zielony znacznik)** i kliknij jego nazwę, aby przejść do ustawień.
7. Skonfiguruj następujące parametry:
   * **Foldery chronione (Protected folders):** Wpisz ścieżki docelowych katalogów (np. `images/Layout`) po jednej w każdym wierszu. Dodatek automatycznie ujednolica zapis dla systemowych adapterów pamięci (np. `local-images:/layout`).
   * **Treść komunikatu ostrzegawczego (Alert Message Text):** Wprowadź własny tekst ostrzeżenia wyświetlany na czerwonym górnym pasku wewnątrz zablokowanych stref. Jeśli pole pozostanie puste, użyty zostanie domyślny komunikat systemowy.
   * **Biała lista (Grupy użytkowników):** Wybierz grupy użytkowników zwolnione z ograniczeń ochrony bezpośrednio z natywnej listy grup Joomla. Super Użytkownicy oraz wybrane grupy zachowują pełne prawa zapisu (dotychczasowe zapisy ID grup oddzielonych przecinkami z wersji 1.0.x są automatycznie zachowywane).
   * **Tryb debugowania (Debug Mode):** Przełącznik (`Tak` / `Nie`) wyświetlający w Menedżerze Mediów pasek diagnostyczny z aktywnymi regułami ochrony, grupami użytkownika i dopasowanymi celami. **Na stronach produkcyjnych ustaw opcję `Nie`**.
8. Kliknij **Zapisz i zamknij**.

---

## 🚨 Procedura awaryjnego odblokowania (Fail-Safe)

Jeśli na restrykcyjnym hostingu produkcyjnym wystąpi blokada pamięci podręcznej lub konflikt z innym rozszerzeniem po zmianie reguł zablokuje dostęp do zarządzania mediami, wykonaj poniższe kroki ratunkowe:

1. Zaloguj się do bazy danych serwera za pomocą narzędzia **phpMyAdmin**.
2. Odszukaj tabelę `_extensions` (gdzie `_` oznacza prefiks tabel Twojej bazy danych Joomla).
3. Znajdź wiersz spełniający warunki `element = "mediaguard"` oraz `folder = "system"`.
4. Edytuj ten rekord i zmień wartość w kolumnie **`enabled`** z `1` na **`0`**.
5. Zapisz zmiany. Dodatek zostanie natychmiast odłączony na poziomie rdzenia Joomla, przywracając pełną kontrolę nad zapleczem witryny.

---

## ⚠️ Uwaga dotycząca powrotu do starszej wersji (Downgrade)
Wersja `1.1.0` zmienia wewnętrzny format zapisu dozwolonych grup użytkowników w bazie danych z tekstu rozdzielanego przecinkami na natywną tablicę JSON. Aktualizacja z wersji `1.0.x` do `1.1.0` przebiega w pełni automatycznie. Jeśli jednak kiedykolwiek zechcesz wrócić do starszej wersji (`< 1.1.0`), **musisz najpierw odinstalować wersję `1.1.0`**, a dopiero potem zainstalować starszą paczkę — nie nadpisuj jej bezpośrednio, ponieważ starsze wersje oczekują w bazie danych zwykłego ciągu tekstowego.

---

## 📋 Lista zmian (Changelog)

### [1.1.0] - 2026-12-17
* **Dodano:** Natywny, graficzny wybór grup użytkowników (`usergrouplist`) w ustawieniach dodatku z zachowaniem pełnej kompatybilności wstecznej dla starszych zapisów (ID po przecinku).
* **Dodano:** Pełną ochronę katalogów zawierających kropkę w nazwie (np. `backup.2026`).
* **Dodano:** Automatyczną normalizację oraz ochronę przed spreparowanymi żądaniami API pozbawionymi ukośnika po dwukropku adaptera (np. `local-images:plik.jpg`).
* **Zmieniono:** Przeniesiono rejestrację dodatku w całości do `services/provider.php` z wykorzystaniem wstrzykiwania zależności (DI) i `SubscriberInterface`, usuwając przestarzały plik wejściowy `mediaguard.php` z katalogu głównego.
* **Zmieniono:** Przełączono przechwytywanie żądań na zdarzenie `onAfterRoute` oraz zmieniono wybór trybu debugowania na przełącznik typu `radio`.
* **Zmieniono:** Zastąpiono wyszukiwanie XPath po zmianie nazwy folderu bezpiecznym dopasowaniem `querySelectorAll` (ignorującym wielkość liter) oraz zoptymalizowano globalny nasłuchiwacz kliknięć.
* **Bezpieczeństwo:** Zabezpieczono pasek diagnostyczny debuggera przed atakami DOM XSS poprzez renderowanie ścieżek folderów za pomocą `textContent`.

---

## 📝 Licencja i prawa autorskie
* **Autor:** Marek Gajdziński
* **Licencja:** GNU General Public License v2 lub nowsza.
