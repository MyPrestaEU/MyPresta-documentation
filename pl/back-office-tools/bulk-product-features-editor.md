---
title: Masowa edycja cech produktów - dokumentacja i instrukcja użytkownika
sidebar:
  label: Masowa edycja cech produktów - dokumentacja i instrukcja użytkownika
description: Instrukcja konfiguracji i rozwiązywania problemów dla sklepów, które mają już moduł Masowa edycja cech produktów.
---

> ⚠️ **Notice:** This is the oficjalna dokumentacja modułu PrestaShop.
> - 🛒 **Pełną specyfikację handlową, changelog oraz możliwość zakupu znajdziesz na oficjalnej karcie produktu na MyPresta.eu:** [Kup moduł Bulk Product Features Editor na MyPresta.eu](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Oficjalny hub dokumentacyjny online:** [Czytaj interaktywną dokumentację na MyPresta.eu](https://mypresta.eu/docs/pl/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Wymagania

Ten moduł masowej edycji cech produktów działa wewnątrz PrestaShop i nie wymaga dodatkowych narzędzi zewnętrznych.

- PrestaShop od 1.7.6.0 do PrestaShop 9. PrestaShop 1.7, PrestaShop 8 i PrestaShop 9 korzystają z tej samej paczki oraz tych samych ekranów zaplecza.
- Wersja PHP wymagana przez zainstalowane wydanie PrestaShop, ze standardowym rozszerzeniem JSON oraz sterownikiem bazy danych używanym przez sklep.
- Rozszerzenie cURL (lub obsługa odczytu zdalnych adresów) jest potrzebne wyłącznie w zakładce **Aktualizacje** do sprawdzenia, czy pojawiła się nowsza wersja modułu.
- Żaden inny moduł nie jest wymagany.
- Żadne zewnętrzne konto ani klucz API nie są potrzebne.

Duże katalogi są przetwarzane w kolejnych partiach po 100 produktów na żądanie, dzięki czemu masowa edycja cech produktów w PrestaShop kończy się bez przekroczenia limitu czasu wykonywania PHP. Pozostaw stronę **Uruchom** otwartą, dopóki pasek postępu nie dojdzie do 100%.

## 2. Instalacja

1. W zapleczu otwórz **Moduły**, a następnie **Menedżer modułów**.
2. Wgraj archiwum zip modułu i kliknij **Instaluj**.
3. Znajdź moduł na liście w **Menedżerze modułów** i kliknij **Konfiguruj**. Strona otwiera się na zakładce **Operacja**. Na górnym pasku są również **Produkty**, **Uruchom**, **Historia** oraz **Aktualizacje**.
4. Moduł nie dodaje osobnej pozycji w lewym menu PrestaShop. Zawsze otwierasz go przez **Moduły**, **Menedżer modułów**, **Konfiguruj**.
5. Sama instalacja nie czyści pamięci podręcznej sklepu. Natomiast po zakończeniu każdego zadania zmiany cech lub cofania moduł automatycznie czyści cache Smarty.

Aby czasowo wyłączyć moduł, użyj opcji wyłączenia w **Menedżerze modułów**. Zapisane zestawy opcji, szablony warunków produktów oraz historia zadań zostają w bazie i po ponownym włączeniu działają tak samo.

Aby usunąć moduł, kliknij **Odinstaluj** i potwierdź. Odinstalowanie usuwa własną historię uruchomień, zapisane zestawy opcji, szablony warunków oraz ustawienia konfiguracyjne modułu. Cechy zapisane już przy produktach w katalogu sklepu zostają w pełni nienaruszone. Ponowna instalacja startuje z pustą historią i pustą listą szablonów.

## 3. Konfiguracja i praca w zapleczu

Praca z modułem przebiega w trzech krokach na górnym pasku nawigacji, uzupełnionych o historię zadań:

1. W zakładce **Operacja** określasz, co ma się zmienić: dodawanie cech do wielu produktów (w tym utworzenie nowej cechy wielojęzycznej), podmiana wartości cech albo masowe usuwanie całych cech, wybranych wartości lub wszystkich cech. Wszystkie trzy działania możesz połączyć w jednym zadaniu.
2. W zakładce **Produkty** budujesz drzewo warunków, które wskazuje konkretne produkty do zmiany, albo zostawiasz pusty edytor, aby objąć cały katalog.
3. W zakładce **Uruchom** sprawdzasz podsumowanie, uruchamiasz podgląd zmian bez zapisu lub testujesz pojedynczy produkt, a następnie startujesz przetwarzanie partiami.
4. W zakładce **Historia** przeglądasz ostatnie 50 zadań i jednym kliknięciem **Cofnij** przywracasz poprzednie wartości cech produkt po produkcie.

Otwórz **Moduły**, **Menedżer modułów**, znajdź moduł i kliknij **Konfiguruj**. Pasek informacyjny pod menu wyjaśnia aktywny krok. Zrzuty ekranu w tej instrukcji pochodzą z angielskiego zaplecza; w polskiej wersji PrestaShop etykiety odpowiadają nazwom podanym poniżej.

### 3.1. Operacja

![Zapisane zestawy opcji](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

Ekran jest po angielsku. W tej instrukcji to zakładka **Operacja**.

W zakładce **Operacja** zapisujesz powtarzalne konfiguracje oraz wybierasz jedno lub więcej działań dla bieżącego zadania. Gdy połączysz kilka działań naraz, moduł najpierw wykonuje usuwanie, następnie dodawanie, a na końcu zamianę, więc nowo dodane lub podmienione wartości nie zostaną usunięte w tym samym przebiegu.

![Kafle działań](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Kliknij wybrane działanie (**Dodaj cechy**, **Zastąp cechy**, **Usuń cechy**), aby je zaznaczyć. Panel jego ustawień otwiera się bezpośrednio pod spodem.

![Ustawienia dodawania cech](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Dodaj nową cechę](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Ustawienia zamiany cech](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Ustawienia usuwania cech](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Pole | Na starcie | Co robi |
|---|---|---|
| **Zapisane zestawy opcji** | Pusta lista | Pokazuje zapisane konfiguracje działań z datą utworzenia i zmiany. Przycisk **Wczytaj** ładuje ustawienia do formularza, **Zmień nazwę** zmienia nazwę wewnętrzną, **Aktualizuj bieżącymi ustawieniami** nadpisuje zapisany zestaw, a **Usuń** go kasuje. |
| **Nazwa wewnętrzna** | Puste | Nazwa robocza używana przy zapisie zestawu przyciskiem **Zapisz jako szablon**. Jest widoczna tylko w zapleczu. |
| **Dodaj cechy** | Odznaczone | Dodaje wybrane wartości cech albo tworzy nową wielojęzyczną cechę z wartościami dla pasujących produktów. Przycisk **Dodaj kolejny wpis** pozwala dodać wiele niezależnych zestawów z osobną regułą konfliktu. |
| **Wartości cech** | Puste | Wyszukiwarka po nazwie cechy lub wartości. Wybrane wartości pojawiają się pod polem i można je pojedynczo usuwać. |
| **Gdy produkt ma już tę cechę z inną wartością** | Zastąp ją nowymi wartościami | **Zastąp ją nowymi wartościami** nadpisuje dotychczasową wartość tej cechy na produkcie. **Zachowaj jego obecną wartość** pomija produkty, które mają już inną wartość tej cechy. |
| **Dodaj nową cechę** | Ukryte | Otwiera blok definiowania nowej cechy z nazwą oraz jedną lub kilkoma wartościami dla każdego aktywnego języka sklepu. Pusty język automatycznie przejmuje nazwę z języka domyślnego. Przycisk **Dodaj wartość cechy** dodaje kolejne wartości, a **Usuń nową cechę** zamyka i czyści blok. |
| **Zastąp cechy** | Odznaczone | Zdejmuje wartości wskazane w **Wartości do zdjęcia** i nakłada **Nowe wartości do nałożenia** w jednym kroku. Obsługuje wiele wpisów (**Dodaj kolejny wpis**) oraz utworzenie nowej cechy jako wartości docelowej. |
| **Gdy produkt nie ma wartości do zdjęcia** | Dodaj nowe wartości | **Dodaj nowe wartości** przypisuje nowe wartości produktom, które nie miały starej wartości. **Nic nie rób** pomija produkty bez starej wartości. |
| **Usuń cechy** | Odznaczone | Usuwa całe cechy, wybrane wartości cech albo wszystkie cechy naraz z pasujących produktów. |
| **Usuń wszystkie cechy z produktów** | Odznaczone | Po zaznaczeniu usuwa każdą cechę z pasujących produktów, a pola **Całe cechy** i **Tylko te wartości cech** przestają obowiązywać. |
| **Całe cechy** | Puste | Usuwa wszystkie wartości przypisane do wskazanych cech na pasujących produktach. |
| **Tylko te wartości cech** | Puste | Usuwa wyłącznie wybrane wartości, pozostawiając pozostałe cechy na produktach bez zmian. |
| **Zapisz i przejdź dalej** | Przycisk | Zapisuje krok Operacja i przechodzi do zakładki **Produkty**, jeśli ustawienia działań są kompletne. |

### 3.2. Produkty

![Warunki produktów](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

Ekran jest po angielsku. W tej instrukcji to zakładka **Produkty**.

Zakładka **Produkty** określa, które pozycje katalogu zostaną zaktualizowane. Możesz łączyć warunki filtrowania produktów w zagnieżdżonych grupach AND/OR do 6 poziomów (do 200 warunków), przeciągać elementy w celu zmiany kolejności, sprawdzać czytelny podgląd **Produkty pasują, gdy**, edytować surowy zapis przyciskiem **Edytuj jako JSON** oraz zapisywać nieograniczoną liczbę filtrów w **Szablony warunków**. Pusty edytor oznacza wszystkie produkty sklepu.

| Pole | Na starcie | Co robi |
|---|---|---|
| **Dodaj warunek** | Przycisk | Dodaje kolejny warunek do grupy. Wybierasz pole, operator i wartość. |
| **Dodaj grupę** | Przycisk | Tworzy zagnieżdżoną grupę warunków łączoną operatorem **AND** lub **OR**. |
| **Pola warunków** | Cena (bez podatku) | Obsługuje 11 pól: **Cena (bez podatku)** (porównania i zakres Od-Do), **Produkt wirtualny**, **Produkt aktywny**, **Cecha produktu** (ma / nie ma), **Wartość cechy** (w / poza), **Tag produktu**, **Atrybut produktu**, **Kategorie**, **Producenci**, **Dostawcy** oraz **Wybrane produkty**. |
| **Produkty pasują, gdy** | Brak warunków | Czytelne podsumowanie całego drzewa warunków, pozwalające zweryfikować logikę przed zapisem. |
| **Edytuj jako JSON** | Zwinięte | Otwiera pole tekstowe z kodem JSON warunków, co pozwala kopiować lub poprawiać złożone reguły z zachowaniem synchronizacji podglądu. |
| **Szablony warunków** | Pusta lista | Zapisuje dowolną liczbę zestawów warunków przez **Nazwa szablonu** i **Zapisz jako szablon**. Każdy wpis ma akcje **Wczytaj do edytora**, **Zmień nazwę**, **Aktualizuj bieżącymi warunkami** i **Usuń**. |
| **Tylko aktywne produkty** | Włączone | Włączone pomija zawsze produkty wyłączone, niezależnie od warunków. Wyłączenie pozwala objąć również produkty nieaktywne. |
| **Zapisz i przejdź dalej** | Przycisk | Zapisuje warunki wyboru i przenosi na zakładkę **Uruchom**. |

### 3.3. Uruchom

![Podgląd uruchomienia](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

Ekran jest po angielsku. W tej instrukcji to zakładka **Uruchom**.

Zakładka **Uruchom** pokazuje podsumowanie planu, sprawdza gotowość do startu, pozwala uruchomić podgląd zmian cech przed zapisem oraz przetestować pojedynczy produkt bez modyfikacji bazy, a potem wykonuje zmianę partiami.

![Sprawdzanie pojedynczego produktu](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Element | Na starcie | Co robi |
|---|---|---|
| **Podsumowanie** | Zapisany plan | Wypisuje po kolei zapisane działania, streszczenie warunków produktów oraz stan opcji **Tylko aktywne produkty**. |
| **Przed uruchomieniem** | 4 punkty kontrolne | Weryfikuje kompletność działań, wybór produktów, istnienie co najmniej jednego pasującego produktu oraz brak innego aktywnego zadania. Przycisk **Uruchom** jest nieaktywny, dopóki wszystkie cztery punkty nie są zielone. |
| **Podgląd (bez zmian)** | Przycisk | Przelicza wszystkie pasujące produkty bez zapisu w bazie. Wyświetla liczniki **Pasujące produkty**, **Zostanie zmienione** i **Już poprawne** oraz tabelę pierwszych 10 przykładowych zmian. |
| **Sprawdź wynik dla konkretnego produktu** | Pusta lista | Pozwala wyszukać produkt po nazwie lub referencji i od razu zobaczyć, jakie zmiany cech wprowadzą zapisane działania. Warunki z kroku Produkty nie są tu sprawdzane i nic nie jest zapisywane. |
| **Uruchom** | Przycisk | Otwiera okno potwierdzenia z listą planowanych działań. Kliknięcie **Uruchom teraz** uruchamia przetwarzanie partiami po 100 produktów z paskiem postępu, czasem oraz licznikami zmian i pominięć. |

### 3.4. Historia

![Historia i cofanie](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

Ekran jest po angielsku. W tej instrukcji to zakładka **Historia**.

Zakładka **Historia** wyświetla ostatnie 50 zadań od najnowszego. Przed zmodyfikowaniem cech produktów moduł zapisuje poprzednie wartości każdego zmienianego produktu w historii. Jeśli zapis danych do cofania się nie powiedzie, dana partia nie wprowadza żadnych zmian.

| Kolumna / Akcja | Co pokazuje lub robi |
|---|---|
| **# / Data / Operacja / Cecha i wartość** | Numer zadania, data uruchomienia, typ operacji oraz czytelny opis zastosowanych zmian cech. |
| **Produkty / Zmienione** | Łączna liczba pasujących produktów oraz liczba faktycznie zmienionych produktów (produkty mające już właściwą wartość są pomijane). |
| **Status** | Stan zadania: w trakcie, zakończone, błąd, cofanie lub cofnięte. |
| **Raport** | Otwiera kartę raportu na zakładce **Uruchom** z końcowymi licznikami **Zmienione** i **Pominięto** oraz ewentualnym komunikatem błędu. |
| **Cofnij** | Dostępne dla zadań zakończonych lub przerwanych z zapisanymi zmianami. Po potwierdzeniu usuwa wartości dodane przez zadanie i przywraca wartości zastąpione lub usunięte partia po partii. Późniejsze ręczne zmiany na tych produktach nie są cofane. |

### 3.5. Aktualizacje

![Aktualizacje modułu](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

Ekran jest po angielsku. W tej instrukcji to zakładka **Aktualizacje**.

| Pole | Na starcie | Co robi |
|---|---|---|
| **Ręczne sprawdzenie** | Przycisk | Kliknij **Sprawdź teraz**, aby sprawdzić, czy dostępna jest nowsza wersja modułu. |
| **Automatyczne powiadomienia** | Włączone | Włącza lub wyłącza okresowe sprawdzanie aktualizacji w zapleczu. Zapisz ustawienie przyciskiem **Zapisz**. |
| **Strona produktu** | Link | Otwiera stronę modułu. |

## 4. Front sklepu

Moduł nie rejestruje żadnych zaczepów na froncie sklepu i nie wyświetla własnego bloku ani szablonu dla klientów. Zaktualizowane cechy zapisują się bezpośrednio w standardowych tabelach cech PrestaShop, więc karta produktu oraz filtry nawigacji fasetowej pokazują nowe wartości od razu po zakończeniu zadania. Instrukcja nie zawiera zrzutu frontu sklepu, ponieważ moduł nie dodaje na nim żadnego własnego elementu.

## 5. Problemy

- **"Działania nie są kompletne. Dokończ krok Operacja."** - Nie zaznaczono żadnego działania albo aktywny wpis nie ma wybranych wartości ani pełnej definicji nowej cechy. Otwórz zakładkę **Operacja**, uzupełnij wpis i kliknij **Zapisz i przejdź dalej**.
- **"Żaden produkt nie spełnia warunków."** - Ustawione warunki na zakładce **Produkty** (albo opcja **Tylko aktywne produkty**) wykluczają cały katalog. Otwórz **Produkty**, popraw warunki, sprawdź **Produkty pasują, gdy** i kliknij **Zapisz i przejdź dalej**.
- **"Trwa inne uruchomienie. Poczekaj, aż się zakończy."** - Dla bezpieczeństwa danych jednocześnie może trwać tylko jedno zadanie lub cofanie. Poczekaj na zakończenie aktywnego zadania. Jeśli karta przeglądarki została zamknięta w trakcie pracy, blokada zwalnia się automatycznie po 15 minutach bez postępu i oznacza przerwane zadanie jako błędne.
- **"Twoja sesja wygasła. Odśwież stronę i spróbuj ponownie."** - Wygasł token sesji zaplecza. Odśwież stronę konfiguracji modułu i powtórz czynność.
- **"Nie udało się zapisać danych do cofania. Dla tej partii nic nie zmieniono."** - Zapis kopii starych wartości w bazie nie powiódł się, więc moduł wstrzymał zapis zmian na produktach. Sprawdź uprawnienia bazy danych i wolne miejsce na dysku, a następnie ponów próbę.
- **"Nie ma jeszcze cech."** - W katalogu sklepu nie utworzono jeszcze żadnych cech. Kliknij **Otwórz Cechy**, aby dodać je w katalogu PrestaShop, albo użyj przycisku **Dodaj nową cechę** w działaniu **Dodaj cechy**.
- **Nowe cechy nie pojawiają się od razu na froncie sklepu** - Moduł czyści cache Smarty po zakończeniu zadania, ale jeśli sklep korzysta z zewnętrznego cache pełnych stron lub indeksu filtrów fasetowych, wyczyść ten cache albo przebuduj indeks filtrów.

## 6. Dla developera

### 6.1. Przegląd

- Klasa główna: `Massfeaturespro` (`massfeaturespro.php`, 245 linii)
- Nazwa techniczna: `massfeaturespro`
- Wersja: `1.0.0`
- Zakładka: `administration`
- Autor: `MyPresta.eu`
- Zgodność: `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Przepływ danych: `MassfeatureproAdminBo` zapisuje aktywny plan JSON w kluczu `MASSFEATURESPRO_PLAN`; `MassfeatureproConditions` przekłada drzewo warunków na zapytanie SQL zwracające ID produktów; `MassfeatureproEngine::evaluate()` wylicza nowy stan cech w pamięci (`remove` -> `add` -> `replace`); `MassfeatureproEngine::apply()` zapisuje najpierw stare wartości w `massfeaturespro_history_item`, a dopiero potem aktualizuje `feature_product`; `MassfeatureproHistory` steruje partiami AJAX po 100 produktów dla zapisu i cofania.

### 6.2. Pliki

- `massfeaturespro.php` - klasa główna modułu, instalacja, odinstalowanie, `ensureSchema()`, routing `getContent()`.
- `classes/MassfeatureproAdminBo.php` - układ zakładek, 5 ekranów, formularz HelperForm, renderowanie szablonów i panel pomocy.
- `classes/MassfeatureproAjax.php` - dispatcher AJAX z weryfikacją tokenu i 12 akcjami `mfp_action`.
- `classes/MassfeatureproConditions.php` - sanityzacja drzewa warunków, 11 definicji pól, generator SQL i etykiety katalogu.
- `classes/MassfeatureproEngine.php` - czysta funkcja wyliczania zmian (`evaluate()`), zapis partii (`apply()`), `preview()` i `checkProduct()`.
- `classes/MassfeatureproHistory.php` - obsługa historii, blokada pojedynczego zadania (`STALE_SECONDS = 900`), `forwardBatch()` i `revertBatch()`.
- `classes/MassfeatureproI18n.php` - pomocnik tłumaczeń korzystający z aktywnej instancji modułu.
- `classes/MassfeatureproPlan.php` - wartości domyślne planu, odczyt POST (`operationsFromPost()`), walidacja i czytelny opis działań.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - zapis i HelperList szablonów warunków.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - zapis i HelperList zapisanych zestawów opcji.
- `lib/searchTool/searchTool.php` - wyszukiwarka AJAX produktów, kategorii, producentów, dostawców, cech i wartości cech.
- `lib/UpdatesChecker.php` - pomocnik sprawdzania aktualizacji `massfeaturesproUpdate`.
- `views/templates/admin/*.tpl` - szablony Smarty powłoki (`tabs.tpl`), 5 zakładek (`tab_*.tpl`), kafli i paneli (`op_*.tpl`) oraz edytora warunków (`conditionBuilder.tpl`).
- `views/js/*.js` oraz `views/css/*.css` - skrypty zaplecza, edytor warunków, szablony opcji, test produktu i style.

### 6.3. Kontrolery

Moduł nie rejestruje osobnych kontrolerów zaplecza ani frontu. Wszystkie ekrany działają pod `AdminModules&configure=massfeaturespro`:

- Parametr zakładki: `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Parametry pomocnicze: `mfp_saved`, `mfp_report`.
- Wywołania AJAX: `ajax=1&mfp_action=<akcja>` wymagające `token` lub `_token` (HTTP `403` przy braku tokenu, `400` dla nieznanej akcji). Akcje: `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Wyszukiwarka AJAX: `ajax=1&searchType=<typ>&q=<fraza>` obsługiwana przez `searchToolmassfeaturespro`.

### 6.4. Hooki

Podczas `install()` moduł nie rejestruje żadnych hooków. Nie wystawia własnych hooków i nie nadpisuje metod `enable()` ani `disable()`.

### 6.5. Nadpisania

Moduł nie zawiera żadnych nadpisań klas ani kontrolerów.

### 6.6. Baza

| Tabela | Zawartość |
|---|---|
| `massfeaturespro_history` | Metadane uruchomień: `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Dane do cofania per produkt i cecha: `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Zapisane szablony warunków produktów: `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Zapisane zestawy opcji kroku Operacja: `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

Metoda `ensureSchema()` uruchamia się przy instalacji oraz przy wejściu w `getContent()`, gdy klucz `MASSFEATURESPRO_SCHEMA` różni się od `Massfeaturespro::SCHEMA_VERSION` (`2`), dodając brakujące kolumny (`changed`, `skipped`, `new_values`). Metoda `uninstall()` usuwa wszystkie cztery tabele.

### 6.7. Klucze i tłumaczenia

- `MASSFEATURESPRO_PLAN` - JSON bieżącego planu kroków Operacja i Produkty (domyślny z `MassfeatureproPlan::defaults()`, usuwany przy odinstalowaniu).
- `MASSFEATURESPRO_SCHEMA` - zapisana wersja schematu (`2`, usuwana przy odinstalowaniu).
- `update_massfeaturespro`, `updatev_massfeaturespro` - znaczniki sprawdzania aktualizacji (usuwane przy odinstalowaniu).
- `mypresta_updates` - globalny przełącznik powiadomień o aktualizacjach (domyślnie `1`, pozostaje po odinstalowaniu).
- Tłumaczenia znajdują się w `translations/{iso}.php` (w paczce `en.php` oraz `pl.php`). Napisy przechodzą przez `$this->l(...)` i `{l s='...' mod='massfeaturespro'}`; teksty JS trafiają przez atrybuty JSON `data-i18n` z `MassfeatureproAdminBo`.

### 6.8. Rozszerzanie

Moduł nie renderuje żadnych szablonów na froncie sklepu, więc motyw nie ma plików do nadpisania. Szablony zaplecza leżą w `views/templates/admin/` i są ładowane po ścieżce pliku w `Massfeaturespro::renderTemplate()` z zapasowym `module:massfeaturespro/...`.

## 7. Pomoc

Strona produktu: [https://mypresta.eu/pl/uslugi/uslugi-administracyjne/masowa-edycja-cech-produktow.html](https://mypresta.eu/pl/uslugi/uslugi-administracyjne/masowa-edycja-cech-produktow.html)

Jeśli potrzebujesz wsparcia technicznego, zaloguj się na konto klienta na [mypresta.eu](https://mypresta.eu), przejdź do kontaktu i wybierz temat **Support for paid modules**. Formularz wymaga zalogowania dla płatnych modułów, a po zalogowaniu wybierzesz ten moduł bezpośrednio z historii zakupów.
