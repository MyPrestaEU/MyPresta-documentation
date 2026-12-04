---
title: My Migration - dokumentacja i instrukcja obsługi modułu migracji PrestaShop
sidebar:
  label: My Migration - dokumentacja i instrukcja obsługi modułu migracji PrestaShop
description: Instrukcja konfiguracji i rozwiązywania problemów dla osób, które mają już moduł My Migration i przenoszą dane z jednego sklepu PrestaShop do drugiego.
---

> ⚠️ **Notice:** This is the oficjalna dokumentacja modułu PrestaShop.
> - 🛒 **Pełną specyfikację handlową, changelog oraz możliwość zakupu znajdziesz na oficjalnej karcie produktu na MyPresta.eu:** [Kup moduł My Migration - shop to shop migration na MyPresta.eu](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Oficjalny hub dokumentacyjny online:** [Czytaj interaktywną dokumentację na MyPresta.eu](https://mypresta.eu/docs/pl/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Wymagania

Moduł My Migration instalujesz w dwóch sklepach: w starym, z którego przenosisz dane, i w nowym, do którego je przenosisz.

- PrestaShop od 1.7.0.0 do PrestaShop 9. Sklepy mogą mieć różne wersje, na przykład 1.7 w starym sklepie i 9 w nowym.
- PHP 7.0 lub nowszy, a do tego co najmniej wersja PHP, której wymaga Twoja wersja PrestaShop.
- cURL na serwerze nowego sklepu. Gdy cURL nie ma, moduł czyta stary sklep zwykłym odczytem adresów PHP (`allow_url_fopen`). Gdy nie ma żadnego z nich, import jest zablokowany.
- Rozszerzenie Zip jest potrzebne do tworzenia, wgrywania i pobierania paczek, do instalowania wtyczek i do pobrania kopii zapasowej w jednym pliku zip. Bezpośrednie połączenie sklepów działa bez Zip.
- Zalecany limit pamięci PHP to 256M lub więcej. Zalecany maksymalny czas wykonania skryptu to co najmniej 30 sekund.
- Ta sama wersja My Migration w obu sklepach. Inna wersja jest pokazana jako ostrzeżenie przed importem.
- Inne moduły nie są potrzebne.
- Gdy serwery nie widzą się nawzajem, przeniesiesz dane plikiem paczki: pobierasz go w starym sklepie i wgrywasz w nowym.

Import przebiega małymi porcjami, więc duży katalog nie przekracza limitu czasu PHP. Trwa tym dłużej, im więcej jest produktów, zdjęć i zamówień. Zdjęcia i pliki idą mniejszymi porcjami niż rekordy. Nowy sklep potrzebuje wolnego miejsca na dysku na zdjęcia i pliki starego sklepu. Test przed importem porównuje wolne miejsce z rozmiarem danych do przeniesienia.

## 2. Instalacja

1. W obu sklepach otwórz **Moduły**, potem **Menedżer modułów**.
2. Wgraj plik zip modułu i kliknij **Zainstaluj**.
3. Kliknij **Konfiguruj** przy **My Migration**. Pierwsza strona pyta o rolę sklepu.

My Migration nie dodaje pozycji w menu po lewej. Cała praca odbywa się na stronie konfiguracji modułu. Instalacja nie czyści pamięci podręcznej sklepu.

![Wybór roli](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

Moduł wyłączysz przełącznikiem w **Menedżerze modułów**. Gdy moduł jest wyłączony, przekierowania 301 utworzone przez import nie działają, a klienci i pracownicy, którzy nadal mają hasło ze starego sklepu, nie zalogują się.

Moduł usuniesz przyciskiem **Odinstaluj**. Odinstalowanie usuwa rolę, połączenie, mapowania, historię importów, dane do wycofania, przekierowania 301 i ustawienia wtyczek. Adres do odczytu starego sklepu przestaje działać, bo token zostaje usunięty. Zaimportowane dane zostają w sklepie. Pliki kopii zapasowych, paczki, wgrane paczki i zainstalowane wtyczki zostają na serwerze. Reguły zmian i ustawienie sprawdzania aktualizacji też zostają. Po ponownej instalacji moduł startuje bez roli i z pustą historią. Wcześniejszych importów nie da się już wycofać.

## 3. Konfiguracja i praca w zapleczu

Zrzuty ekranu pochodzą z zaplecza w języku angielskim. W tekście podajemy napisy, które widzisz w polskim zapleczu.

Migracja zawsze przenosi dane ze sklepu A (źródło) do sklepu B (cel). Cały proces wygląda tak:

1. W obu sklepach otwórz **Konfiguruj** i wybierz rolę. Stary sklep to **Ten sklep jest źródłem**, nowy sklep to **Ten sklep jest celem**.
2. W sklepie źródłowym otwórz **Połączenie**, włącz **API odczytu**, kliknij **Zapisz** i skopiuj **Adres do odczytu**.
3. W sklepie docelowym otwórz **Połączenie**, wklej adres i kliknij **Połącz**. Gdy sklepy się nie widzą, utwórz paczkę w sklepie źródłowym w **Eksport paczki**, pobierz ją i wgraj w sklepie docelowym w sekcji **Lub użyj pliku paczki**.
4. W sklepie docelowym otwórz **Mapowanie**. Zdecyduj tylko o elementach, których moduł nie dopasował sam: językach, walutach i sklepach.
5. Opcjonalnie otwórz **Reguły** i dodaj zmiany, które mają się wykonać w trakcie importu, na przykład pomnożenie cen.
6. Otwórz **Zakres**. Wybierz dane, filtry i opcje. Najpierw kliknij **Uruchom próbny import**. Pokaże, co by się stało, i niczego nie zmieni.
7. Kliknij **Rozpocznij import**. Zakładka **Import** pokazuje postęp. Nie zamykaj jej, dopóki zadanie się nie skończy.
8. Sprawdź raport i błędy. Ponów nieudane rekordy. Gdy coś poszło źle, wycofaj import z zakładki **Import** albo **Historia**.
9. Na koniec wyłącz **API odczytu** w sklepie źródłowym.

Sklep źródłowy nigdy nie jest zmieniany. Dane zapisuje tylko sklep docelowy. Proces kończy się danymi w sklepie docelowym, raportem w **Historii** i, gdy zostawisz włączone **Utwórz przekierowania 301**, przekierowaniami ze starych adresów na nowe strony.

### 3.1 Rola sklepu

Otwórz **Moduły**, **Menedżer modułów**, **My Migration**, **Konfiguruj**. Dopóki rola nie jest wybrana, pasek u góry pokazuje **Rola** z napisem **Wybrano: Nie wybrano**, a strona pokazuje dwie karty.

| Wybór | Na starcie | Co robi |
|---|---|---|
| **Ten sklep jest źródłem** | nie wybrano | Sklep, Z KTÓREGO przenosisz dane. Moduł publikuje prywatny adres tylko do odczytu, chroniony tajnym tokenem. Sklep docelowy czyta przez ten adres katalog, klientów, zamówienia, ustawienia i pliki (zdjęcia produktów, załączniki, logo). W tym sklepie nic nie jest usuwane, zmieniane ani blokowane. Wybierz tę kartę w obecnym (starym) sklepie, gdy ma on działać bez zmian w trakcie migracji. |
| **Ten sklep jest celem** | nie wybrano | Sklep, DO KTÓREGO przenosisz dane. Pobiera dane i pliki i zapisuje je u siebie. Wklejasz adres ze sklepu źródłowego, a moduł sprawdza połączenie. Języki, waluty, sklepy, przewoźnicy i statusy są dopasowywane do tego, co już jest, więc nic się nie dubluje. Wybierasz, co przenieść, aż do pojedynczych typów danych, i uruchamiasz import. Import idzie małymi porcjami i można go wstrzymać, wznowić i wycofać. |

Kliknij **Zapisz rolę**. Strona pokaże **Zapisano rolę.** i otworzy zakładkę **Instrukcja**. Jeśli klikniesz **Zapisz rolę** bez wyboru karty, zobaczysz **Wybierz, czy ten sklep jest źródłem, czy celem.**

Pod kartami ramka **Jak działa migracja** pokazuje cztery kroki: instalacja modułu w obu sklepach, połączenie, mapowanie i wybór zakresu, import.

Rolę zmienisz później, klikając pole **Rola** na górnym pasku. Moduł zapyta **Zmiana roli wyczyści zapisane połączenie. Kontynuować?** Zmiana roli czyści zapisane połączenie i mapowanie. Zaimportowane dane zostają.

### 3.2 Górny pasek i pomoc

Górny pasek pokazuje nazwę modułu, pole **Rola** i zakładki dla wybranej roli. **Aktualizacje** są zawsze po prawej. W sklepie docelowym zielona kropka przy **Połączenie**, **Mapowanie** i **Import** oznacza, że krok jest zrobiony.

Na każdej zakładce w prawym dolnym rogu jest przycisk **Pomoc**. Otwiera panel z sekcjami **Co robi ta strona** i **Co skonfigurować** dla otwartej zakładki. Linia pod paskiem opisuje otwartą zakładkę jednym zdaniem.

### 3.3 Sklep źródłowy: Instrukcja

![Instrukcja w sklepie źródłowym](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

**Lista kontrolna dla sklepu źródłowego** pokazuje stan każdego kroku: **Wybrana rola: źródło**, **Włącz API odczytu** (z napisem **API jest włączone**, gdy jest gotowe), **Skopiuj adres odczytu**, **Opcjonalnie: udostępnij klucz haseł** i **Przejdź do sklepu docelowego**. Przycisk **Otwórz Połączenie** prowadzi do następnego kroku.

Pod listą strona opisuje, co jest przenoszone, co zrobić przed startem, dodatkowe narzędzia, czego moduł nie przenosi, jak działa wycofanie i co zrobić po imporcie. Te same tematy opisują rozdziały 3.7 do 3.13 tej instrukcji.

### 3.4 Sklep źródłowy: Połączenie

![Połączenie w sklepie źródłowym](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

Ten formularz decyduje, czy sklep docelowy może czytać dane tego sklepu.

| Pole | Na starcie | Co robi |
|---|---|---|
| **API odczytu** | Nie | Pozwala sklepowi docelowemu czytać dane tego sklepu. Wyłącz je po zakończeniu migracji. Gdy jest wyłączone, sklep docelowy nie połączy się i nie dokończy importu. |
| **Udostępnij klucz haseł** | Nie | Sklep docelowy sprawdza tym kluczem stare hasła, więc klienci i pracownicy zachowują swoje hasła. Włącz, gdy konta mają działać ze starym hasłem. Gdy jest wyłączone, klienci i pracownicy w nowym sklepie muszą użyć opcji przypomnienia hasła. |
| **Adres do odczytu** | uzupełniony po instalacji | Adres, który wklejasz w sklepie docelowym. **Kopiuj** umieszcza go w schowku. Adres zawiera tajny token. Przekaż go tylko sklepowi docelowemu. |
| **Odnów adres** | przycisk | Tworzy nowy token. Stary adres od razu przestaje działać, więc nikt, kto go ma, nie odczyta sklepu. Strona pokaże **Adres został odnowiony. Skopiuj go ponownie.** Wklej nowy adres w sklepie docelowym. |

Kliknij **Zapisz**. Strona pokaże **Zapisano ustawienia.** Gdy sklep źródłowy jest w trybie konserwacji, dopisz adres IP serwera docelowego do listy IP w **Parametry sklepu**, **Ogólne**, **Konserwacja**.

### 3.5 Sklep źródłowy: Eksport paczki

![Eksport paczki](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Paczki użyj, gdy serwer docelowy nie może połączyć się ze sklepem źródłowym, na przykład gdy sklep działa na komputerze lokalnym albo za zaporą. Paczka to plik zip z danymi i plikami tego sklepu. Powstaje małymi krokami, więc działa także dla dużych sklepów.

**Dane do przeniesienia** działają tak samo jak w zakładce **Zakres** sklepu docelowego (rozdział 3.11): **Cały sklep**, grupy i **Szczegóły** z pojedynczymi typami danych. **Filtry eksportu** też są takie same. Języki i waluty są dodawane zawsze.

Kliknij **Utwórz paczkę**. Strona pokaże **Paczka jest w trakcie tworzenia.** i pasek postępu. Nie zamykaj strony, dopóki nie pojawi się **Paczka jest gotowa**.

![Gotowa paczka](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Element | Co robi |
|---|---|
| **Pobierz** | Pobiera plik zip. Wgraj go w sklepie docelowym w **Połączenie**, **Lub użyj pliku paczki**. |
| **Paczki** | Wszystkie utworzone paczki z kolumnami **Data**, **Status**, **Rekordy** i **Rozmiar**. |
| **Otwórz** | Pokazuje postęp albo wynik tej paczki. |
| **Usuń** | Po pytaniu **Usunąć paczkę?** kasuje pliki paczki z serwera. |

Gdy na serwerze nie ma rozszerzenia Zip, moduł zostawia paczkę jako folder i pokazuje **Paczka jest folderem**. Skopiuj ten folder na serwer docelowy (na przykład przez FTP) i podaj jego ścieżkę w sklepie docelowym.

Gdy klikniesz **Utwórz paczkę** bez wybranych danych, zobaczysz **Wybierz co najmniej jeden typ danych do przeniesienia.**

### 3.6 Sklep źródłowy: Wtyczki

![Wtyczki](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

Wtyczka dodaje dane, których PrestaShop nie ma w standardzie, na przykład dane modułu innej firmy. Ta sama wtyczka musi być zainstalowana i włączona w obu sklepach.

| Element | Co robi |
|---|---|
| **Prześlij wtyczkę (.zip)** | Instaluje wtyczkę z pliku zip. Moduł najpierw ostrzega, że wtyczka to kod PHP działający z tymi samymi uprawnieniami co sklep. Instaluj tylko wtyczki z MyPresta.eu albo od zaufanego programisty i najpierw zrób kopię zapasową. |
| **Sprawdź katalog wtyczek** | Pobiera listę wtyczek z MyPresta.eu. Wtyczki do zainstalowania pojawiają się w sekcji **Dostępne do instalacji** z przyciskiem **Zainstaluj**. Nowsza wersja pokazuje **Aktualizuj**. Przed pierwszym sprawdzeniem strona pokazuje **Katalog nie został jeszcze sprawdzony.** |
| **Transfer włączony** / **Transfer wyłączony** | Włącza albo wyłącza dane wtyczki. W sklepie źródłowym oznacza to eksport danych, w docelowym ich import. |
| **Ustawienia wtyczki** | Otwiera ustawienia wtyczki, jeśli je ma. W przeciwnym razie pokazuje **Ta wtyczka nie ma ustawień.** |
| **Odinstaluj wtyczkę** | Usuwa pliki wtyczki z serwera. Dane zapisane przez wcześniejsze importy zostają w sklepie, ale tej wtyczki nie da się już użyć do wycofania. |

Wszystkie przyciski działają bez przeładowania strony. Ramka **Potrzebujesz zmigrować niestandardowy zestaw danych?** prowadzi do **Skontaktuj się z nami**, gdy potrzebujesz wtyczki dla swoich danych.

### 3.7 Sklep docelowy: Instrukcja

![Instrukcja w sklepie docelowym](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

**Lista kontrolna dla sklepu docelowego** pokazuje **Wybrana rola: cel**, **Połącz ze źródłem**, **Dopasuj języki, waluty i sklepy**, **Wybierz zakres i opcje** i **Uruchom import**. Każdy krok ma przycisk, który otwiera jego zakładkę. Zielony kolor oznacza, że krok jest gotowy.

Strona opisuje też:

- **Co jest przenoszone**: pliki idą razem z rekordami: zdjęcia produktów i miniatury, załączniki, pliki produktów wirtualnych, zdjęcia kategorii, marek, dostawców i sklepów, obrazki CMS, pliki z personalizacji i pliki z obsługi klienta.
- **Zanim zaczniesz**: zrób pełną kopię zapasową sklepu docelowego, użyj tej samej wersji modułu w obu sklepach, upewnij się, że serwer docelowy widzi źródło, i zostaw wolne miejsce na dysku.
- **Nieprzenoszone**: szablony, pliki modułów i dane innych modułów (chyba że obsługuje je wtyczka), tajne dane z konfiguracji (hasła SMTP i płatności, klucze API, domeny sklepu). Hasła klientów i pracowników są przenoszone. Klient, którego e-mail już istnieje w sklepie docelowym, jest pomijany, a nie nadpisywany.
- **Po imporcie**: sprawdź błędy i ponów nieudane rekordy, wyczyść pamięć podręczną, przebuduj indeks wyszukiwania, wygeneruj miniatury, jeśli zmieniłeś rozmiary zdjęć, pobierz plik przekierowań i wyłącz API w sklepie źródłowym.

### 3.8 Sklep docelowy: Połączenie

![Połączenie w sklepie docelowym](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

Sekcja **Sklep źródłowy** łączy ten sklep ze źródłem.

| Pole | Na starcie | Co robi |
|---|---|---|
| **Adres źródłowy** | puste | Wklej adres skopiowany w sklepie źródłowym (zakładka **Połączenie**). Musi zaczynać się od http:// albo https://. |
| **Weryfikuj certyfikat SSL** | Tak | Zostaw włączone. Wyłącz tylko wtedy, gdy źródło ma certyfikat samopodpisany albo wygasły, a Ty ufasz temu połączeniu. |

Kliknij **Połącz**. Moduł odczyta podsumowanie źródła: wersję PrestaShop, języki, waluty, sklepy i liczbę rekordów. Strona pokaże **Połączono.** i zieloną ramkę z nazwą sklepu, wersją PrestaShop i napisem **Dane są gotowe do zaimportowania.** Przed pierwszym połączeniem ramka pokazuje **Niepołączono**.

Sekcja **Lub użyj pliku paczki** to druga droga:

| Pole | Na starcie | Co robi |
|---|---|---|
| **Plik paczki (zip)** | puste | Plik zip utworzony w sklepie źródłowym w **Eksport paczki**. Duże pliki są wysyłane w częściach, więc limit wgrywania PHP nie ma znaczenia. Po wgraniu strona pokaże **Przesłano. Kliknij Użyj tej paczki.** |
| **Ścieżka na serwerze** | puste | Zamiast wgrywania: pełna ścieżka do pliku zip paczki albo do rozpakowanego folderu paczki, który umieściłeś na tym serwerze (na przykład przez FTP). |

Kliknij **Użyj tej paczki**. Strona pokaże **Połączono.** Od teraz paczka jest źródłem importu.

### 3.9 Sklep docelowy: Mapowanie

![Mapowanie](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

Mapowanie dopasowuje języki, waluty i sklepy źródła do tych, które już są w tym sklepie, żeby import nie tworzył duplikatów. Elementy z tym samym kodem ISO są dopasowywane automatycznie i nie pojawiają się na liście. Gdy wszystko jest dopasowane, strona pokazuje **Wszystko jest dopasowane**.

Gdy czegoś nie udało się dopasować, pokazuje to formularz **Elementy do dopasowania**:

| Pole | Na starcie | Co robi |
|---|---|---|
| **Języki** | **Utwórz** | Wybierz istniejący język tego sklepu albo **Utwórz**, żeby dodać język w trakcie importu. |
| **Waluty** | **Utwórz** | Wybierz istniejącą walutę albo **Utwórz**, żeby ją dodać. |
| **Sklepy**, **Metoda** | **Przypisz do istniejącego sklepu** | **Przypisz do istniejącego sklepu** zapisuje dane sklepu źródłowego do sklepu wybranego w polu **Sklep docelowy**. **Utwórz nowy sklep** dodaje nowy sklep w trakcie importu. |
| **Domena**, **Domena SSL**, **Ścieżka** | puste | Tylko przy **Utwórz nowy sklep**. Domenę wpisz wyłącznie wtedy, gdy tworzysz nowy sklep. |

Kliknij **Zapisz**. Strona pokaże **Zapisano mapowanie.** i otworzy **Zakres**.

**Wszystkie mapowania** pokazuje każdą parę dla języków, walut, sklepów, grup klientów, statusów zamówień, przewoźników, grup reguł podatkowych i profili pracowników. **Dopasowano** oznacza, że import użyje istniejącego elementu tego sklepu. **Zostanie utworzone** oznacza, że element zostanie dodany w trakcie importu.

**Zapisane dopasowania** to pamięć modułu. Moduł pamięta, który rekord źródła odpowiada któremu rekordowi tego sklepu. Dzięki temu unika duplikatów i zachowuje powiązania, na przykład zamówienie zostaje przy swoim kliencie.

| Przycisk | Co robi |
|---|---|
| **Wyczyść dopasowania do istniejących rekordów** | Zapomina dopasowania do rekordów, które były w tym sklepie wcześniej. Rekordy utworzone przez wcześniejsze importy i ich wycofanie zostają bez zmian. Następny import dopasuje je ponownie. Użyj, gdy brakuje rekordu albo import pominął coś, czego nie powinien. |
| **Wyczyść wszystkie zapisane dopasowania** | Zapomina wszystkie dopasowania tego źródła, także do rekordów utworzonych przez wcześniejsze importy. Tych importów nie da się już wycofać, a następny import doda rekordy jeszcze raz, więc mogą powstać duplikaty. Użyj tylko wtedy, gdy zaczynasz od nowa. |

Po obu przyciskach strona pokaże **Wyczyszczono zapisane dopasowania.**

Sekcja **Profile bez uprawnień** pojawia się, gdy profile pracowników w tym sklepie nie mają uprawnień, na przykład po wcześniejszym wycofaniu importu. Ich pracownicy nie wejdą do zaplecza. **Kopiuj uprawnienia ze źródła** kopiuje uprawnienia odpowiadających profili ze źródła na te puste profile. Profile, które mają uprawnienia, i profil administratora zostają bez zmian. Strona pokaże komunikat o liczbie profili, do których skopiowano uprawnienia.

### 3.10 Sklep docelowy: Reguły

![Reguły](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Reguły zmieniają wartości w trakcie importu. Działają na każdym rekordzie tuż przed zapisem w tym sklepie, w kolejności z listy.

Kliknij **Dodaj regułę** i uzupełnij wpis:

| Pole | Na starcie | Co robi |
|---|---|---|
| pole wyboru | zaznaczone | Reguła jest używana. Odznacz, żeby zachować regułę, ale jej nie stosować. |
| **Typ danych** | - | Które dane zmienia reguła, na przykład produkty albo klientów. |
| **Dotyczy** | **Kolumna** | **Kolumna** zmienia pole rekordu. **Przetłumaczony tekst** zmienia tekst we wszystkich językach, na przykład nazwę produktu. |
| **Pole** | puste | Nazwa pola. Lista podpowiada pola tego sklepu dla wybranego typu danych. |
| **Operacja** | **Ustaw na** | Co zrobić z wartością. |
| **Wartość** | puste | Wartość dla operacji. |

| Operacja | Wartość | Skutek |
|---|---|---|
| **Ustaw na** | **Nowa wartość** | Zastępuje wartość wpisaną przez Ciebie. |
| **Zamień tekst** | **Szukaj**, **Zamień na** | Zamienia fragment tekstu. |
| **Dopisz na początku** | **Tekst** | Dodaje tekst z przodu, na przykład prefiks indeksu. |
| **Dopisz na końcu** | **Tekst** | Dodaje tekst na końcu. |
| **Pomnóż przez** | **Współczynnik, np. 1.23** | Mnoży liczbę, na przykład cenę. |
| **Zaokrąglij** | **Miejsca po przecinku, np. 2** | Zaokrągla liczbę. |
| **Zmień wartość** | **stara=nowa; stara2=nowa2** | Zamienia wymienione wartości na inne. |
| **Pomiń rekord, jeśli pasuje** | **Wyrażenie regularne** | Nie importuje rekordu, którego wartość pasuje. Reguły pomijania sprawdzają wartości oryginalne. |

Kliknij **Zapisz reguły**. Strona pokaże **Zapisano reguły.** Ikona kosza usuwa regułę. **Eksportuj reguły** zapisuje reguły do pliku. **Importuj reguły** wczytuje taki plik w innym sklepie. Plik bez reguł pokazuje **Ten plik nie zawiera reguł.** Próbny import pokazuje przykłady zmian każdej reguły.

### 3.11 Sklep docelowy: Zakres

Zakładka **Zakres** decyduje, co zostanie przeniesione, i uruchamia import. Dopóki sklep nie jest połączony, pokazuje **Najpierw połącz sklep źródłowy.**

#### 3.11.1 Testy przed importem

![Testy i dane do przeniesienia](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Testy przed importem** sprawdzają ten serwer i źródło: wersję PHP, limit pamięci, maksymalny czas wykonania, cURL, Zip, prawa zapisu do folderów (img, upload, download i folder danych modułu), wolne miejsce w porównaniu z danymi do przeniesienia, tryb ścisły bazy danych, wersje PrestaShop, wersję modułu w źródle, wtyczki w źródle i czas odpowiedzi źródła. Zielony znak jest w porządku, żółty to ostrzeżenie, czerwony blokuje import. **Sprawdź ponownie** powtarza test. Nieudany test blokuje import. Próbny import nadal możesz uruchomić.

#### 3.11.2 Dane do przeniesienia

| Pole | Na starcie | Co robi |
|---|---|---|
| **Cały sklep** | Nie | Wszystkie dane sklepu. Wyłącz, żeby wybrać grupy. |
| **Katalog** | Nie | Produkty, kategorie, marki, cechy, atrybuty i zdjęcia. |
| **Magazyny** | Nie | Stany magazynowe, magazyny, lokalizacje i zamówienia dostaw. |
| **Dostawa** | Nie | Przewoźnicy, strefy, kraje i podatki. |
| **CMS** | Nie | Kategorie treści, strony i ich obrazki. |
| **Klienci** | Nie | Konta, grupy i adresy. |
| **Kody rabatowe i ceny** | Nie | Kupony, ceny specyficzne i rabaty grup. |
| **Personalizacja** | Nie | Pola personalizacji produktów i wpisy klientów. |
| **Zamówienia** | Nie | Zamówienia, statusy, korekty i zwroty. |
| **Pracownicy** | Nie | Konta zaplecza i profile uprawnień. |
| **Multistore** | Nie | Grupy sklepów, sklepy i ich adresy URL. |
| **Ustawienia** | Nie | Konfiguracja, SEO, kontakty, moduły i webservice. |
| **Moduły** | Nie | Dane innych modułów zainstalowanych w obu sklepach: subskrybenci newslettera, opinie o produktach i listy życzeń. |
| **Funkcje niestandardowe** | Nie | Dane dodawane przez wtyczki. Ta sama wtyczka musi być w sklepie źródłowym. Grupa pojawia się, gdy wtyczka jest włączona. |

**Szczegóły** otwierają grupę, żeby zaznaczyć pojedyncze typy danych. **Wybrane typy danych** liczą zaznaczone typy. Języki i waluty są przenoszone zawsze. Typy danych, których potrzebuje inny wybrany typ, są dodawane automatycznie. Grupy oznaczone **Dołączone** są wymagane przez **Zamówienia**: zamówienie wskazuje klienta, adresy, produkty, przewoźników i pola personalizacji, więc te grupy są zablokowane, dopóki **Zamówienia** są włączone. Wyłącz **Zamówienia**, żeby wybrać je dowolnie. Gdy nic nie jest zaznaczone, import pokaże **Wybierz co najmniej jeden typ danych do przeniesienia.**

#### 3.11.3 Ustawienia grupy

Ikona koła zębatego przy grupie otwiera **Ustawienia tego zakresu**. Te opcje zmieniają sposób importu pojedynczych typów danych:

| Pole | Na starcie | Co robi |
|---|---|---|
| **Importuj jako nieaktywne** | Nie | Produkty, kategorie, strony CMS, kody rabatowe, przewoźnicy, konta klientów i pracowników są tworzone jako wyłączone, żeby można je sprawdzić, zanim staną się widoczne albo używane. |
| **Hasła** | **Zachowaj stare hasła** | Klienci i pracownicy. **Zachowaj stare hasła** zachowuje skróty haseł, więc stare hasła działają, gdy klucz haseł jest udostępniony. **Wymuś reset hasła** blokuje stare hasła i każda osoba musi skorzystać z przypomnienia hasła. |
| **Gdy e-mail już istnieje** | **Zgłoś błąd i nie podmieniaj** | Klienci i pracownicy. **Dopasuj do istniejącego konta** łączy konto ze źródła z kontem tego sklepu. **Pomiń bez komunikatu** pomija je bez błędu. |
| **Zgoda na newsletter i oferty** | **Zachowaj zgodę** | **Wyczyść zgodę** usuwa zgodę, więc klienci muszą zgodzić się ponownie (RODO). |
| **Prefiks e-maila** | puste | Dopisywany przed każdym nowym adresem e-mail klienta, na przykład "test-" w sklepie testowym, żeby żadna prawdziwa osoba nie dostała wiadomości. Zostaw puste, żeby zachować adresy. |
| **Pomiń usunięte adresy** | Tak | Adresy usunięte przez klienta albo sklep (zostają w bazie tylko dla starych zamówień) nie są importowane. |
| **Pomiń produkty bez indeksu** | Nie | Produkty z pustym indeksem nie są importowane. |
| **Tylko zdjęcie główne** | Nie | Importowane jest tylko zdjęcie główne każdego produktu. Szybciej i mniej danych. |
| **Pomiń wygasłe ceny** | Tak | Ceny specyficzne, których data końca minęła, nie są importowane. |
| **Ilości** | **Importuj ilości** | **Ustaw wszystkie ilości na zero** tworzy stany magazynowe z zerem. |
| **Podepnij pod kategorię o ID** | puste | Kategorie, które w sklepie źródłowym są bezpośrednio pod Strona główna, trafiają pod tę kategorię. Zostaw puste, żeby trafiły pod Strona główna. |
| **Pomiń wygasłe reguły koszyka** | Tak | Kody rabatowe, których data końca minęła, nie są importowane. |
| **Gdy numer zamówienia jest zajęty** | **Zgłoś błąd i pomiń zamówienie** | **Importuj ze zmienionym numerem** importuje zamówienie ze zmienionym numerem referencyjnym. |
| **Twórz brakujące rekordy** | Tak | Strefy, kraje, regiony i podatki. Gdy wyłączone, dopasowywane są tylko rekordy, które już są w tym sklepie. Nic nowego nie powstaje, więc konfiguracja sklepu zostaje bez zmian. |
| **Nie importuj profili SuperAdmin** | Tak | Profil SuperAdmin ze źródła jest dopasowany do profilu SuperAdmin tego sklepu. Nigdy nie jest tworzony, zmieniany ani nadpisywany. |
| **Nie importuj pracowników SuperAdmin** | Tak | Konta z profilem SuperAdmin w źródle są pomijane, więc żaden administrator nie zostanie przypadkiem podmieniony ani dodany. Pracownik, który uruchamia import, nigdy nie jest zmieniany. |
| **Nigdy nie nadpisuj tych ustawień** | lista chronionych ustawień | Jedna nazwa w wierszu, znak * oznacza dowolny tekst. Tych ustawień sklepu import nigdy nie zmienia: serwer poczty, e-mail sklepu, domyślny język, waluta i kraj, klucze płatności i API. |

Opcje oznaczone **Ochrona** chronią konta i ustawienia tego sklepu. Wyłączenie jednej z nich wywołuje pytanie **Wyłączyć tę ochronę?** Kliknij **Wyłącz** tylko wtedy, gdy znasz skutek i masz kopię zapasową.

#### 3.11.4 Funkcje niestandardowe

![Wtyczki w zakładce Zakres](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

Ta ramka pokazuje wtyczki tego sklepu i ich stan w sklepie źródłowym, na przykład **Sklep źródłowy: wtyczka jest zainstalowana**, **Sklep źródłowy: inna wersja wtyczki** albo **Sklep źródłowy: wtyczka NIE jest zainstalowana lub nie jest włączona, więc nie ma czego importować.** Przyciski działają tak jak w zakładce **Wtyczki** (rozdział 3.6). Włączenie wtyczki, której nie ma źródło, wywołuje pytanie. Możesz kliknąć **Włącz mimo to**, ale nic nie zostanie przeniesione, dopóki sklep źródłowy nie będzie miał tej wtyczki.

#### 3.11.5 Filtry eksportu

![Filtry eksportu](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

Filtry działają w sklepie źródłowym, więc wysyłane są tylko pasujące rekordy i ich pliki. Puste pole oznacza brak filtra.

| Pole | Na starcie | Co robi |
|---|---|---|
| **Zamówienia od** | puste | Tylko zamówienia złożone tego dnia lub później. Korekty, zwroty, wątki obsługi klienta i ruchy magazynowe innych zamówień też są pomijane. |
| **Zamówienia do** | puste | Tylko zamówienia złożone tego dnia lub wcześniej. |
| **Tylko aktywne produkty** | Nie | Pomija wyłączone produkty razem z ich kombinacjami, zdjęciami, plikami i cenami. |
| **Produkty zmienione od** | puste | Tylko produkty zmienione tego dnia lub później. |
| **Tylko kategorie sklepu źródłowego** | brak | Importowane są tylko produkty przypisane do zaznaczonych kategorii sklepu źródłowego, razem ze zdjęciami, kombinacjami i cenami. Podkategorie są dołączane automatycznie. Zamówienia i koszyki, które wskazują pominięte produkty, są importowane bez tego powiązania. Użyj **Szukaj kategorii**, **Rozwiń wszystko**, **Zwiń wszystko** i **Wyczyść**. Zostaw puste dla wszystkich kategorii. |

#### 3.11.6 Opcje importu

![Opcje importu](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

Ramka **Jak działa wycofywanie** przypomina, co wycofanie cofa, a czego nie (rozdział 3.12).

| Pole | Na starcie | Co robi |
|---|---|---|
| **Importuj tylko brakujące elementy** | Nie | Dodaje tylko to, czego jeszcze nie ma w tym sklepie. Elementy, które już są (ten sam indeks, nazwa, e-mail albo numer zamówienia), są dopasowywane i zostają bez zmian, tak samo ich zdjęcia, kombinacje i adresy. W tym trybie **Nadpisz istniejące rekordy** jest ignorowane. |
| **Utwórz przekierowania 301** | Tak | Stare adresy produktów, kategorii, stron CMS, marek i dostawców ze sklepu źródłowego przekierowują na nowe adresy w tym sklepie, więc wyszukiwarki i stare linki dalej działają. Przekierowania powstają na końcu importu, a wycofanie je usuwa. |
| **Najpierw utwórz kopię zapasową** | Tak | Przed zapisem pierwszego rekordu tabele, których dotknie import, są zapisywane do pliku, a każdy plik nadpisywany przez import jest odkładany na bok. Wycofanie przywraca pliki, a kopię pobierzesz w **Historii**. Na dużych sklepach wydłuża to import i zajmuje miejsce na dysku. Pełna kopia całego sklepu nadal jest najbezpieczniejsza. |
| **Pomiń istniejące ID** | Nie | Dla każdego elementu import sprawdza, czy ten sklep ma już element o tym samym ID. Jeśli tak, element nie jest importowany, a istniejący zastępuje go w powiązaniach. Przydaje się, gdy przenosisz dane w kilku turach i chcesz zachować numerację. |
| **Zachowaj oryginalne ID** | Nie | Zachowuje ID ze sklepu źródłowego (produkty, klienci, zamówienia, kategorie i inne), na przykład gdy przenosisz sklep i numeracja ma znaczenie. Działa najlepiej na pustym sklepie. Gdy ID jest zajęte, rekord dostaje nowe ID, a import to zapisuje. Języki, waluty, sklepy, kategoria główna i strona główna oraz dopasowane elementy zachowują ID tego sklepu. |
| **Nadpisz istniejące rekordy** | Nie | Wyłączone: rekordy, które już są w tym sklepie, zostają i są pomijane. Włączone: są zastępowane danymi ze źródła. Wycofanie przywróci poprzednie wartości, ale nie nadpisane pliki. |
| **Rozmiar paczki** | 20 rekordów | Liczba rekordów na jedno zapytanie (1-100). Zmniejsz na wolnym serwerze. Zdjęcia i pliki zawsze idą mniejszymi porcjami. |

**Uruchom próbny import** pokazuje, co zostałoby utworzone, dopasowane, pominięte albo byłoby w konflikcie, i niczego nie zmienia. **Rozpocznij import** uruchamia właściwy import i otwiera zakładkę **Import**. Gdy jakiś test się nie powiódł, strona pokaże **Niektóre testy nie powiodły się. Napraw je (zobacz testy nad opcjami) lub najpierw uruchom próbny import.**

### 3.12 Sklep docelowy: Import

![Import i raport](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

Zakładka **Import** pokazuje zadanie: **Próbny przebieg** albo **Import**, status, pasek postępu i **Plan importu** ze wszystkimi typami danych w kolejności importu. **wymagane przez** wyjaśnia, dlaczego typ został dodany. Znak ostrzeżenia z liczbą oznacza problemy w danym typie. Kliknij go, żeby je zobaczyć.

| Przycisk | Co robi |
|---|---|
| **Wstrzymaj** / **Wznów** | Zatrzymuje i wznawia zadanie. Gdy strona się zamknie albo połączenie zostanie przerwane, zobaczysz **Utracono połączenie z panelem administracyjnym. Wznów import.** Otwórz zakładkę ponownie i kliknij **Wznów**. |
| **Wycofaj** | Otwiera okno **Cofnąć ten import?** z listami **Zostanie usunięte (utworzone przez ten import)** i **Zostanie przywrócone do stanu sprzed importu**. Potwierdź przyciskiem **Wycofaj**. Pasek postępu pokazuje pracę i kończy się napisem **Cofanie zmian zakończone**. |
| **Kontynuuj wycofywanie** | Pojawia się, gdy wycofanie zostało przerwane. Dokończa je. |
| **Ponów nieudane rekordy** | Wysyła ponownie tylko rekordy zakończone błędem. Gdy takich nie ma, strona pokaże **Brak nieudanych rekordów do ponowienia.** |

**Błędy** pokazują problemy z typem danych i przyczyną, na przykład że adres e-mail już istnieje w tym sklepie. **Uwagi dotyczące ID** pokazują rekordy, które nie mogły zachować oryginalnego ID, bo było zajęte. Powiązania zostały zachowane.

Jak działa wycofanie:

- Usuwa rekordy, które utworzył import.
- Rekordy, które import zmienił albo usunął w istniejących danych (możliwe przy włączonym **Nadpisz istniejące rekordy**), wracają do stanu sprzed importu.
- Rekordy, które były wcześniej i których import nie dotknął, oraz dane dodane po imporcie zostają bez zmian.
- Rekord, od którego zależy coś spoza importu (na przykład produkt w zamówieniu, które przyszło później), zostaje i jest zapisany w logu.
- Wycofanie nie przywraca nadpisanych plików (na przykład zdjęć). Zapisuje je **Najpierw utwórz kopię zapasową**, a przywraca **Przywróć kopię zapasową**.

Po zakończeniu pojawia się raport: **Raport z próbnego przebiegu** albo **Raport z importu**, z **Czasem trwania** i kafelkami **Przetworzone rekordy**, **Utworzono** (**Zostałoby utworzonych**), **Dopasowano do istniejących** (**Zostałoby dopasowanych**), **Zaktualizowano**, **Pominięto** (**Zostałoby pominiętych**), **Konflikty** i **Błędy**. Każda grupa ma tabelę z podziałem na typy danych.

| Element | Co robi |
|---|---|
| **Uruchom właściwy import z tymi ustawieniami** | Po próbnym przebiegu uruchamia właściwy import z tymi samymi danymi i opcjami. |
| **Przekierowania (CSV)** | Pobiera listę starych i nowych adresów. |
| **Przekierowania 301** | Pokazuje, ile przekierowań jest **Aktywne** albo **Wyłączone**. **Wyłącz** i **Włącz** to zmieniają. Linki .htaccess i nginx pobierają przekierowania jako reguły serwera. |
| **Przykłady wartości zmienionych przez Twoje reguły** | Pokazuje kilka wartości przed i po każdej regule. |
| **Weryfikacja** | **Uruchom weryfikację** porównuje liczbę rekordów i ich wartości ze źródłem i szuka zamówień bez klienta, brakujących zdjęć i plików oraz produktów bez kategorii. Wynik to **Wszystkie testy zaliczone**, **Wymaga sprawdzenia** albo **Znaleziono problemy**. **Uruchom ponownie** powtarza weryfikację. |
| **Nowy import** | Otwiera **Zakres** dla kolejnego importu. |

### 3.13 Sklep docelowy: Historia

![Historia](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Historia importów** pokazuje każdy import, od najnowszego, z kolumnami **Data**, **Źródło**, **Status**, **Rekordy**, **Błędy**, **Czas trwania** i **Akcje**. Próbny przebieg jest oznaczony **Próbny przebieg**. Lista pokazuje też **Zachowano oryginalne ID** i **Użyto filtrów eksportu**, gdy były użyte. Bez importów strona pokazuje **Brak importów**.

| Akcja | Co robi |
|---|---|
| **Zobacz raport** | Pokazuje raport importu, tak jak w zakładce **Import**. |
| **Wycofaj** | Wycofuje import, z tą samą listą i pytaniem co w zakładce **Import**. |
| **Kopia zapasowa** | Pobiera kopię zapasową tego importu (utworzoną przez **Najpierw utwórz kopię zapasową**). |
| **Przywróć kopię zapasową** | Otwiera okno **Przywrócić sklep z kopii zapasowej?** z listą tabel. Tabele wracają do stanu sprzed importu. Wszystko, co dodano albo zmieniono w nich po imporcie (na przykład nowe zamówienia lub klienci), zostanie utracone, a rekordy tego importu usunięte. Nadpisane pliki wracają na miejsce. Tego nie da się cofnąć. Kliknij **Przywróć**. Praca kończy się napisem **Przywracanie zakończone**. |
| **Usuń** | Pyta **Usunąć z historii?** Wpis znika z listy i importu nie da się już wycofać. Zaimportowane dane zostają w sklepie. Strona pokaże **Usunięto z historii.** Trwającego importu nie da się usunąć. |

Statusy: **W trakcie**, **Wstrzymano**, **Zakończono**, **Niepowodzenie**, **Cofanie zmian**, **Cofnięto**.

### 3.14 Aktualizacje

![Aktualizacje](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

Zakładka **Aktualizacje** sprawdza w MyPresta.eu, czy jest nowsza wersja modułu. **Powiadomienia automatyczne** włączają albo wyłączają komunikat o nowej wersji w zapleczu. Kliknij **Zapisz**, żeby zachować wybór. **Sprawdź teraz** sprawdza od razu i pokazuje **Moduł jest aktualny!** albo **Dostępna nowa wersja!** Sprawdzenie tylko informuje o wersji. Nową paczkę pobierasz i instalujesz sam.

## 4. Front sklepu

My Migration nie pokazuje klientom niczego na stronie produktu, w koszyku ani na koncie.

Po imporcie z włączonym **Utwórz przekierowania 301** klient albo wyszukiwarka, która otworzy stary adres sklepu źródłowego (produkt, kategorię, stronę CMS, markę albo dostawcę), trafia na nową stronę w tym sklepie. Przekierowania możesz wyłączyć i włączyć dla każdego importu w raporcie.

Gdy klucz haseł był udostępniony, a **Hasła** są ustawione na **Zachowaj stare hasła**, klienci i pracownicy logują się starym hasłem. Przy pierwszym udanym logowaniu sklep zapisuje hasło ponownie w swoim formacie. Przy **Wymuś reset hasła** korzystają z przypomnienia hasła.

**Adres do odczytu** sklepu źródłowego jest przeznaczony tylko dla sklepu docelowego. Otwarty w przeglądarce pokazuje krótką odpowiedź techniczną:

| Co widać | Co zrobić |
|---|---|
| **API migracji jest wyłączone.** | Włącz **API odczytu** w zakładce **Połączenie** sklepu źródłowego i kliknij **Zapisz**. |
| **Nieprawidłowy token.** | Adres jest niepełny albo został odnowiony. Skopiuj go ponownie w sklepie źródłowym. |
| **Klucz haseł nie jest udostępniony.** | Włącz **Udostępnij klucz haseł** w sklepie źródłowym, jeśli konta mają zachować hasła. |

## 5. Problemy

**Sklep docelowy pokazuje "Wklej pełny adres z tokenem, zaczynający się od http:// lub https://."**
Pole adresu jest puste albo niepełne. Skopiuj cały **Adres do odczytu** przyciskiem **Kopiuj** w sklepie źródłowym i wklej go ponownie.

**Po kliknięciu Połącz pojawia się "Nie udało się połączyć ze źródłem".**
Serwer docelowy nie może połączyć się ze źródłem. Sprawdź, czy **API odczytu** jest włączone, czy adres jest pełny i czy źródła nie blokuje tryb konserwacji, zapora albo autoryzacja HTTP. W trybie konserwacji dopisz IP serwera docelowego do listy IP sklepu źródłowego. Gdy serwery w ogóle się nie widzą, użyj **Eksport paczki** i **Lub użyj pliku paczki**.

**Źródło ma certyfikat samopodpisany albo wygasły.**
Wyłącz **Weryfikuj certyfikat SSL** w sklepie docelowym tylko wtedy, gdy ufasz temu połączeniu.

**"Niektóre testy nie powiodły się. Napraw je (zobacz testy nad opcjami) lub najpierw uruchom próbny import."**
Czerwony test w zakładce **Zakres** blokuje import. Nadaj prawa zapisu wskazanym folderom, zwolnij miejsce na dysku albo poproś hosting o cURL. Potem kliknij **Sprawdź ponownie**.

**"Na tym serwerze brakuje rozszerzenia zip. Rozpakuj paczkę i podaj ścieżkę do folderu."**
Rozpakuj paczkę na komputerze, wgraj folder przez FTP i podaj jego ścieżkę w polu **Ścieżka na serwerze**.

**"To nie jest paczka My Migration (brak pliku manifest.json)." albo "Plik nie jest prawidłową paczką ZIP."**
Plik nie pochodzi z **Eksport paczki** albo uszkodził się przy przesyłaniu. Pobierz go ponownie w sklepie źródłowym.

**"Paczka zawiera niebezpieczne ścieżki."**
Zip zawiera ścieżki prowadzące poza folder paczki. Utwórz nową paczkę w sklepie źródłowym.

**Import staje i pokazuje "Utracono połączenie z panelem administracyjnym. Wznów import."**
Karta została zamknięta, komputer przeszedł w uśpienie albo sesja wygasła. Otwórz **Import** i kliknij **Wznów**.

**Przy klientach pojawia się "Ten adres ... już istnieje w sklepie. Konto nie zostało zastąpione."**
W sklepie docelowym jest konto z tym adresem e-mail. W ustawieniach grupy **Klienci** ustaw **Gdy e-mail już istnieje** na **Dopasuj do istniejącego konta** albo **Pomiń bez komunikatu** i zaimportuj ponownie. Możesz też zostawić istniejące konto bez zmian.

**Import pomija rekord, który powinien zaimportować, albo brakuje rekordu.**
Moduł pamięta stare dopasowanie. Otwórz **Mapowanie**, kliknij **Wyczyść dopasowania do istniejących rekordów** i uruchom import ponownie.

**Po wycofaniu pracownicy nie mogą wejść do zaplecza.**
Ich profil stracił uprawnienia. Otwórz **Mapowanie** i w sekcji **Profile bez uprawnień** użyj **Kopiuj uprawnienia ze źródła**.

**Po imporcie brakuje zdjęć.**
Sprawdź listę **Błędy** i wynik **Weryfikacji**, potem kliknij **Ponów nieudane rekordy**. Wygeneruj miniatury w **Wygląd**, **Ustawienia zdjęć**, jeśli rozmiary zdjęć w sklepach się różnią.

**Stare linki pokazują stronę 404 po imporcie.**
Sprawdź w raporcie, czy **Przekierowania 301** są **Aktywne** i czy moduł jest włączony. Przekierowania istnieją tylko dla importów z włączonym **Utwórz przekierowania 301**.

**"Wybierz co najmniej jeden typ danych do przeniesienia."**
Włącz **Cały sklep**, grupę albo zaznacz co najmniej jeden typ danych w **Szczegółach**.

**"Tego importu nie można usunąć w trakcie jego trwania."**
Wstrzymaj import albo poczekaj na jego koniec, potem kliknij **Usuń**.

**Wtyczka pokazuje "Sklep źródłowy: wtyczka NIE jest zainstalowana lub nie jest włączona, więc nie ma czego importować."**
Zainstaluj tę samą wtyczkę w sklepie źródłowym w zakładce **Wtyczki**, włącz **Transfer włączony** i połącz się ponownie w zakładce **Połączenie**.

## 6. Dla developera

### 6.1 Przegląd

Klasa główna `Mymigration` w `mymigration.php`, wersja `1.4.0`, nazwa na liście **My Migration**, autor `MyPresta`, zakładka `administration`, `ps_versions_compliancy` od `1.7.0.0` do `9.99.99`, `need_instance` 0, `bootstrap` true.

Stronę konfiguracji (`getContent`) renderuje `MymigrationAdminBo`. Rola jest w `MYMIGRATION_ROLE` (`source` / `target`). Źródło wystawia kontroler frontu `api` chroniony tokenem. Cel czyta go przez `MymigrationClient` (cURL, awaryjnie strumień) za pośrednictwem `MymigrationSourceFactory` albo czyta folder paczki przez `MymigrationPackageSource`. Zadania (`MymigrationJob`) działają krokami wywoływanymi przez AJAX z `admin.js` do kontrolera `AdminMymigration`. `MymigrationImporter` zapisuje rekordy, `MymigrationMap` trzyma mapę ID źródła na ID celu, `MymigrationSchema::write` prowadzi dziennik do wycofania.

### 6.2 Pliki

```
mymigration.php                      klasa główna, install, uninstall, hook, renderTemplate()
config.xml                           metadane modułu
classes/bootstrap.php                ładowanie klas
classes/Admin/MymigrationAdminBo.php zakładki zaplecza, formularze, obsługa AJAX, teksty pomocy
classes/Job/MymigrationJob.php       zadania, kroki, pauza, wznowienie, wycofanie, przywrócenie
classes/Transfer/MymigrationExporter.php   odczyt danych w źródle (API i paczka)
classes/Transfer/MymigrationImporter.php   zapis danych w celu
classes/Transfer/MymigrationPlanner.php     plan próbnego przebiegu
classes/Plan/MymigrationCatalog.php  definicje typów danych (tabela, pk, lang, shop, pliki)
classes/Plan/MymigrationGraph.php    rozwijanie zależności
classes/Plan/MymigrationPreflight.php     testy przed importem
classes/Plan/MymigrationScopeOptions.php  opcje typów danych (hasła, nieaktywne, ...)
classes/Map/MymigrationMap.php       mapa ID źródło -> cel
classes/Rules/MymigrationRules.php   reguły zmian
classes/Security/MymigrationToken.php     token API i adres do odczytu
classes/Security/MymigrationPasswordBridge.php  sprawdzanie starych skrótów haseł
classes/Source/*.php                 źródło API, źródło paczki, fabryka
classes/Http/MymigrationClient.php   klient HTTP
classes/Util/MymigrationBackup.php   kopia i przywracanie tabel
classes/Util/MymigrationPackage.php  zapis paczki eksportu
classes/Util/MymigrationRedirects.php     przekierowania 301
classes/Util/MymigrationVerifier.php      weryfikacja po imporcie
classes/Util/MymigrationFiles.php    kopiowanie plików, kopia nadpisanych plików, ochrona folderów
classes/Util/MymigrationImageSets.php     typy zdjęć i miniatury
classes/Plugin/MymigrationPlugins.php     menedżer wtyczek i katalog
classes/Plugin/MymigrationPluginBase.php  klasa bazowa wtyczek
controllers/admin/AdminMymigrationController.php  AJAX: kroki, wgrywanie, pobieranie, wtyczki
controllers/front/api.php            API odczytu sklepu źródłowego
override/classes/Customer.php, Employee.php   logowanie starym skrótem hasła
sql/install.sql, sql/uninstall.sql   tabele
upgrade/upgrade-1.1.0.php ... 1.4.0  aktualizacje
views/templates/admin/*.tpl          zakładki i pola
views/js/admin.js, views/css/admin.css    skrypty i style zaplecza
lib/UpdatesChecker.php               sprawdzanie aktualizacji MyPresta
translations/*.php                   tłumaczenia
```

### 6.3 Kontrolery

- `AdminMymigration` (`AdminMymigrationController`): ukryta zakładka (`id_parent` -1), nazwa **My Migration**, tworzona przy instalacji i usuwana przy odinstalowaniu. Obsługuje akcje AJAX zadań (krok, pauza, wznowienie, weryfikacja, podgląd i kroki wycofania, podgląd i kroki przywracania, kolumny, log kroku), wgrywanie paczki w częściach (`packageChunk`), akcje wtyczek (`plugin`, w tym akcja `box`, która zwraca odświeżoną listę wtyczek) oraz pobieranie (`downloadPackage`, kopia zapasowa, przekierowania z `format` `csv`, `htaccess` albo `nginx`).
- `api` (front, `index.php?fc=module&module=mymigration&controller=api&token=...`): parametr `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`); `filters` jako JSON. Odpowiada JSON z nagłówkiem `X-Robots-Tag: noindex`. 403, gdy `MYMIGRATION_API_ENABLED` to 0 albo gdy pytanie o `key` przychodzi przy `MYMIGRATION_EXPOSE_KEY` równym 0, 401 przy złym tokenie, 404 dla nieznanego typu, pliku albo akcji, 500 z komunikatem przy wyjątku.
- Zakładki strony konfiguracji wybiera parametr `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` wskazuje zadanie, `view` raport w historii, `recheck=1` powtarza testy.

### 6.4 Hooki

- `actionDispatcherBefore`: na froncie `MymigrationRedirects::handle()` wysyła przekierowania 301 zapisane dla bieżącej ścieżki. W zapleczu nic nie robi.

Moduł nie wystawia własnych hooków. Nie ma metod `enable()` ani `disable()`. Wtyczki rozszerzają go metodami `MymigrationPluginBase`: `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Nadpisania

- `Customer::getByEmail()` i `Employee::getByEmail()`: gdy zwykłe sprawdzenie hasła się nie uda, hasło jest weryfikowane przez `MymigrationPasswordBridge` starym kluczem cookie źródła (`MYMIGRATION_SOURCE_COOKIE_KEY`). Po sukcesie skrót jest zapisywany ponownie w formacie tego sklepu. Działa tylko przy włączonym module.

### 6.6 Baza

| Tabela | Zawartość |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, pola blokady, `message`, daty. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = utworzony przez import, 0 = dopasowany do istniejącego), `id_job`, `note`. Unikalne `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Dziennik wycofania: `id_job`, `kind`, `tbl`, `data` (poprzedni wiersz). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (unikalny), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

Odinstalowanie usuwa wszystkie pięć tabel. Brakujące kolumny ze starszych wersji `ensureSchema()` dopisuje przy otwarciu strony konfiguracji. Pliki leżą w `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`), a wtyczki w `var/mymigration/plugins/` w katalogu głównym sklepu. Każdy folder danych dostaje `index.php`, a tam, gdzie Apache go czyta, blokujący `.htaccess`. Odinstalowanie kasuje tylko `var/manifest.json`.

### 6.7 Klucze i tłumaczenia

| Klucz | Domyślnie | Znaczenie |
|---|---|---|
| `MYMIGRATION_ROLE` | brak | `source` albo `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | API odczytu w źródle. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Udostępnianie klucza haseł. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | tworzone przy instalacji | Token API i jego skrót. |
| `MYMIGRATION_SOURCE_URL` | brak | Adres do odczytu albo `package:` ze ścieżką folderu. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | brak | Klucz haseł odczytany ze źródła. |
| `MYMIGRATION_SSL_VERIFY` | 1, gdy brak | Weryfikacja certyfikatu SSL. |
| `MYMIGRATION_BATCH` | 20 | Rozmiar porcji. |
| `MYMIGRATION_OVERWRITE` | 0 | Nadpisywanie istniejących rekordów. |
| `MYMIGRATION_MAPS` | brak | Zapisane mapowanie (JSON). |
| `MYMIGRATION_RULES` | brak | Reguły zmian (JSON). Odinstalowanie go nie usuwa. |
| `MYMIGRATION_PREFLIGHT` | brak | Pamięć testów. Odinstalowanie go nie usuwa. |
| `MYMIGRATION_REDIRECTS` | brak | Stan przekierowań. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | brak | Ustawienia wtyczek i pamięć katalogu (12 godzin). |
| `MYMIGRATION_GUARD` | brak | Wersja modułu, dla której zabezpieczono foldery. |
| `mypresta_updates` | 1 | Powiadomienia o aktualizacjach. Odinstalowanie go nie usuwa. |

Zmiana roli usuwa `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` i `var/manifest.json`.

Tłumaczenia są w `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). Nowy język dodasz plikiem `translations/{iso}.php` albo w **Międzynarodowy**, **Tłumaczenia**. Opisy pól są w `MymigrationAdminBo` (`desc` w HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) i w `MymigrationScopeOptions::definitions()`. Nazwy i opisy wtyczek pochodzą z wtyczki i z katalogu.

### 6.8 Rozszerzanie

Front nie ma szablonów, więc w motywie nie ma czego nadpisywać. Nowe typy danych dodaje się wtyczkami: folder z `plugin.json` (zakresy z `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files` oraz ustawienia) i klasą `MymigrationPlugin_<slug>` dziedziczącą po `MymigrationPluginBase`. Wtyczkę instaluje się w obu sklepach z pliku zip albo z katalogu. Szablony zaplecza są renderowane po ścieżce pliku przez `renderTemplate()`, co działa w każdej wersji PrestaShop od 1.7.0.

## 7. Pomoc

Strona modułu: [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

Aby zapytać o ten moduł, zaloguj się na konto klienta na [mypresta.eu](https://mypresta.eu), przejdź do formularza kontaktu i wybierz temat **Support for paid modules**. Przy tym temacie formularz informuje, że logowanie jest wymagane. Po zalogowaniu wybierz ten moduł z historii zakupów.
