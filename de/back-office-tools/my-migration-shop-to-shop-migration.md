---
title: My Migration - Dokumentation und Benutzerhandbuch des PrestaShop-Migrationsmoduls
sidebar:
  label: My Migration - Dokumentation und Benutzerhandbuch des PrestaShop-Migrationsmoduls
description: Anleitung zur Konfiguration und Fehlerbehebung für Shops, die My Migration bereits besitzen und Daten von einem PrestaShop-Shop in einen anderen übertragen.
---

> ⚠️ **Notice:** This is the offizielle Dokumentation für das PrestaShop-Modul.
> - 🛒 **Die vollständige kommerzielle Spezifikation, den Changelog und die Kaufoption finden Sie auf der offiziellen Produktseite auf MyPresta.eu:** [Modul My Migration - shop to shop migration auf MyPresta.eu kaufen](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Offizielles Online-Dokumentationsportal:** [Interaktive Dokumentation auf MyPresta.eu lesen](https://mypresta.eu/docs/de/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Anforderungen

My Migration wird in zwei Shops installiert: im alten Shop, aus dem Sie die Daten holen, und im neuen Shop, in den Sie die Daten übertragen.

- PrestaShop 1.7.0.0 bis PrestaShop 9. Die beiden Shops dürfen unterschiedliche Versionen haben, zum Beispiel 1.7 im alten und 9 im neuen Shop.
- PHP 7.0 oder neuer, mindestens jedoch die PHP-Version, die Ihre PrestaShop-Version verlangt.
- cURL auf dem Server des neuen Shops. Fehlt cURL, liest das Modul den alten Shop über den PHP-Adresszugriff (`allow_url_fopen`). Fehlt beides, ist der Import gesperrt.
- Die ZIP-Erweiterung brauchen Sie, um Paketdateien zu erstellen, hochzuladen und herunterzuladen, Plugins zu installieren und ein Backup als eine ZIP-Datei herunterzuladen. Eine direkte Verbindung zwischen den Shops funktioniert ohne ZIP.
- Empfohlen sind ein PHP-Speicherlimit von 256M oder mehr und eine maximale Ausführungszeit von mindestens 30 Sekunden.
- Dieselbe Version von My Migration in beiden Shops. Eine abweichende Version wird vor dem Import als Warnung angezeigt.
- Kein anderes Modul ist erforderlich.
- Ohne direkte Verbindung zwischen den Servern übertragen Sie die Daten mit einer Paketdatei, die Sie im alten Shop herunterladen und im neuen Shop hochladen.

Der Import läuft in kleinen Stapeln, daher stößt auch ein großer Katalog nicht an das PHP-Zeitlimit. Er dauert umso länger, je mehr Produkte, Bilder und Bestellungen es gibt. Bilder und Dateien werden in kleineren Stapeln übertragen als Datensätze. Der neue Shop braucht genug freien Speicherplatz für die Bilder und Dateien des alten Shops. Die Prüfung vor dem Import vergleicht den freien Platz mit der Größe der zu übertragenden Daten.

## 2. Installation

1. Öffnen Sie in beiden Shops **Module** und dann **Modul-Manager**.
2. Laden Sie die ZIP-Datei des Moduls hoch und klicken Sie auf **Installieren**.
3. Klicken Sie bei **My Migration** auf **Konfigurieren**. Die erste Seite fragt nach der Rolle des Shops.

My Migration fügt keinen Eintrag ins linke Menü ein. Die gesamte Arbeit findet auf der Konfigurationsseite statt. Die Installation leert den Cache des Shops nicht.

![Auswahl der Rolle](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

Sie deaktivieren das Modul mit dem Schalter im **Modul-Manager**. Solange das Modul deaktiviert ist, funktionieren die vom Import erstellten 301-Weiterleitungen nicht, und Kunden und Mitarbeiter mit einem Passwort aus dem alten Shop können sich nicht anmelden.

Zum Entfernen klicken Sie auf **Deinstallieren** und bestätigen. Die Deinstallation entfernt die Rolle, die Verbindung, die Zuordnungen, den Importverlauf, die Daten zum Rückgängigmachen, die 301-Weiterleitungen und die Plugin-Einstellungen. Die Leseadresse des alten Shops funktioniert nicht mehr, weil ihr Token gelöscht wird. Bereits importierte Daten bleiben im Shop. Backup-Dateien, Pakete, hochgeladene Pakete und installierte Plugins bleiben auf dem Server. Auch die Transformationsregeln und die Einstellung der Update-Prüfung bleiben erhalten. Nach einer erneuten Installation startet das Modul ohne Rolle und mit leerem Verlauf. Frühere Importe lassen sich dann nicht mehr rückgängig machen.

## 3. Konfiguration und tägliche Arbeit

Die Bildschirmfotos stammen aus einem englischen Backoffice. Im Text stehen die Beschriftungen, die Sie im deutschen Backoffice sehen.

Eine Migration überträgt immer Daten von Shop A (Quelle) nach Shop B (Ziel). Der gesamte Ablauf:

1. Öffnen Sie in beiden Shops **Konfigurieren** und wählen Sie die Rolle. Der alte Shop ist **Dieser Shop ist die Quelle**, der neue Shop ist **Dieser Shop ist das Ziel**.
2. Öffnen Sie im Quellshop **Verbindung**, schalten Sie **Lese-API** ein, klicken Sie auf **Speichern** und kopieren Sie die **Leseadresse**.
3. Öffnen Sie im Zielshop **Verbindung**, fügen Sie die Adresse ein und klicken Sie auf **Verbinden**. Wenn sich die Shops nicht erreichen, erstellen Sie im Quellshop unter **Paket exportieren** ein Paket, laden es herunter und im Zielshop unter **Oder eine Paketdatei verwenden** wieder hoch.
4. Öffnen Sie im Zielshop **Zuordnung**. Entscheiden Sie nur über die Elemente, die nicht automatisch zugeordnet wurden: Sprachen, Währungen und Shops.
5. Optional: Öffnen Sie **Regeln** und legen Sie Änderungen fest, die beim Import passieren sollen, zum Beispiel eine Preismultiplikation.
6. Öffnen Sie **Umfang**. Wählen Sie Daten, Filter und Optionen. Klicken Sie zuerst auf **Testlauf starten**. Er zeigt, was passieren würde, und ändert nichts.
7. Klicken Sie auf **Import starten**. Der Reiter **Import** zeigt den Fortschritt. Lassen Sie ihn geöffnet, bis der Auftrag fertig ist.
8. Prüfen Sie den Bericht und die Fehler. Wiederholen Sie fehlgeschlagene Datensätze. Wenn etwas schiefgegangen ist, machen Sie den Import unter **Import** oder **Verlauf** rückgängig.
9. Schalten Sie zum Schluss die **Lese-API** im Quellshop aus.

Der Quellshop wird nie verändert. Nur der Zielshop schreibt Daten. Am Ende stehen die Daten im Zielshop, ein Bericht im **Verlauf** und, wenn **301-Weiterleitungen erstellen** eingeschaltet bleibt, Weiterleitungen von den alten Adressen auf die neuen Seiten.

### 3.1 Rolle des Shops

Öffnen Sie **Module**, **Modul-Manager**, **My Migration**, **Konfigurieren**. Solange keine Rolle gewählt ist, zeigt die obere Leiste **Rolle** mit **Ausgewählt: Nicht ausgewählt**, und die Seite zeigt zwei Karten.

| Auswahl | Zu Beginn | Wirkung |
|---|---|---|
| **Dieser Shop ist die Quelle** | nicht gewählt | Der Shop, AUS dem Sie umziehen. Das Modul veröffentlicht eine private Adresse nur zum Lesen, geschützt durch ein geheimes Token. Über diese Adresse liest der Zielshop Katalog, Kunden, Bestellungen, Einstellungen und Dateien (Produktbilder, Anhänge, Logos). In diesem Shop wird nichts gelöscht, geändert oder gesperrt. Wählen Sie diese Karte im aktuellen (alten) Shop, der während der Migration unverändert weiterlaufen soll. |
| **Dieser Shop ist das Ziel** | nicht gewählt | Der Shop, IN den Sie umziehen. Er holt die Daten und Dateien und speichert sie hier. Sie fügen die Adresse aus dem Quellshop ein, und das Modul prüft die Verbindung. Sprachen, Währungen, Shops, Versanddienste und Status werden mit dem Vorhandenen abgeglichen, sodass nichts doppelt angelegt wird. Sie wählen, was übertragen wird, bis hin zu einzelnen Datentypen, und starten den Import. Er läuft in kleinen Stapeln und kann pausiert, fortgesetzt und rückgängig gemacht werden. |

Klicken Sie auf **Rolle speichern**. Die Seite zeigt **Rolle gespeichert.** und öffnet den Reiter **Anleitung**. Ohne gewählte Karte erscheint **Wählen Sie, ob dieser Shop die Quelle oder das Ziel ist.**

Unter den Karten zeigt der Kasten **So funktioniert eine Migration** die vier Schritte: Modul in beiden Shops installieren, verbinden, zuordnen und Umfang wählen, importieren.

Die Rolle ändern Sie später über das Feld **Rolle** in der oberen Leiste. Das Modul fragt **Das Ändern der Rolle löscht die gespeicherte Verbindung. Fortfahren?** Ein Rollenwechsel löscht die gespeicherte Verbindung und Zuordnung. Bereits importierte Daten bleiben erhalten.

### 3.2 Obere Leiste und Hilfe

Die obere Leiste zeigt den Modulnamen, das Feld **Rolle** und die Reiter der gewählten Rolle. **Updates** steht immer rechts. Im Zielshop bedeutet ein grüner Punkt bei **Verbindung**, **Zuordnung** und **Import**, dass der Schritt erledigt ist.

Jeder Reiter hat unten rechts die Schaltfläche **Hilfe**. Sie öffnet ein Fenster mit den Abschnitten **Was diese Seite tut** und **Was zu konfigurieren ist** für den geöffneten Reiter. Die Zeile unter der Leiste beschreibt den Reiter in einem Satz.

### 3.3 Quellshop: Anleitung

![Anleitung im Quellshop](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

Die **Checkliste für den Quellshop** zeigt den Stand jedes Schritts: **Gewählte Rolle: Quelle**, **Lese-API einschalten** (mit **API ist aktiv**, sobald erledigt), **Leseadresse kopieren**, **Optional: Passwortschlüssel teilen** und **Zum Zielshop wechseln**. Die Schaltfläche **Verbindung öffnen** führt zum nächsten Schritt.

Unter der Liste erklärt die Seite, was übertragen wird, was vor dem Start zu tun ist, die zusätzlichen Werkzeuge, was nicht übertragen wird, wie das Rückgängigmachen funktioniert und was nach dem Import zu tun ist. Dieselben Themen beschreiben die Kapitel 3.7 bis 3.13.

### 3.4 Quellshop: Verbindung

![Verbindung im Quellshop](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

Dieses Formular legt fest, ob der Zielshop die Daten dieses Shops lesen darf.

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Lese-API** | Nein | Erlaubt dem Zielshop, die Daten dieses Shops zu lesen. Schalten Sie sie nach der Migration aus. Ist sie aus, kann sich der Zielshop weder verbinden noch einen Import fortsetzen. |
| **Passwortschlüssel freigeben** | Nein | Der Zielshop prüft mit diesem Schlüssel die alten Passwörter, sodass Kunden und Mitarbeiter ihre Passwörter behalten. Schalten Sie ihn ein, wenn Konten mit dem alten Passwort funktionieren sollen. Ist er aus, müssen Kunden und Mitarbeiter im neuen Shop die Funktion zum Zurücksetzen des Passworts nutzen. |
| **Leseadresse** | nach der Installation gefüllt | Die Adresse, die Sie im Zielshop einfügen. **Kopieren** legt sie in die Zwischenablage. Die Adresse enthält ein geheimes Token. Geben Sie sie nur an den Zielshop weiter. |
| **Adresse erneuern** | Schaltfläche | Erstellt ein neues Token. Die alte Adresse funktioniert sofort nicht mehr. Die Seite zeigt **Adresse erneuert. Bitte erneut kopieren.** Fügen Sie die neue Adresse im Zielshop ein. |

Klicken Sie auf **Speichern**. Die Seite zeigt **Einstellungen gespeichert.** Ist der Quellshop im Wartungsmodus, tragen Sie die IP-Adresse des Zielservers unter **Shopparameter**, **Allgemein**, **Wartung** ein.

### 3.5 Quellshop: Paket exportieren

![Paket exportieren](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Nutzen Sie ein Paket, wenn der Zielserver den Quellshop nicht erreicht, zum Beispiel bei einem Shop auf einem lokalen Rechner oder hinter einer Firewall. Ein Paket ist eine ZIP-Datei mit den Daten und Dateien dieses Shops. Es entsteht in kleinen Schritten und funktioniert daher auch für große Shops.

**Zu übertragende Daten** funktionieren wie im Reiter **Umfang** des Zielshops (Kapitel 3.11): **Gesamter Shop**, Gruppen und **Details** mit einzelnen Datentypen. Auch die **Exportfilter** sind dieselben. Sprachen und Währungen sind immer enthalten.

Klicken Sie auf **Paket erstellen**. Die Seite zeigt **Das Paket wird erstellt.** und einen Fortschrittsbalken. Lassen Sie die Seite offen, bis **Das Paket ist bereit** erscheint.

![Fertiges Paket](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Element | Wirkung |
|---|---|
| **Herunterladen** | Lädt die ZIP-Datei herunter. Laden Sie sie im Zielshop unter **Verbindung**, **Oder eine Paketdatei verwenden** hoch. |
| **Pakete** | Alle erstellten Pakete mit **Datum**, **Status**, **Datensätze** und **Größe**. |
| **Öffnen** | Zeigt den Fortschritt oder das Ergebnis dieses Pakets. |
| **Löschen** | Löscht nach der Frage **Paket löschen?** die Paketdateien vom Server. |

Fehlt die ZIP-Erweiterung, belässt das Modul das Paket als Ordner auf dem Server und zeigt **Das Paket ist ein Ordner**. Kopieren Sie den Ordner auf den Zielserver (zum Beispiel per FTP) und geben Sie dort seinen Pfad an.

Ohne gewählte Daten zeigt **Paket erstellen** die Meldung **Wählen Sie mindestens einen Datentyp für die Übertragung aus.**

### 3.6 Quellshop: Plugins

![Plugins](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

Ein Plugin ergänzt Daten, die PrestaShop standardmäßig nicht hat, zum Beispiel die Daten eines Drittanbietermoduls. Dasselbe Plugin muss in beiden Shops installiert und eingeschaltet sein.

| Element | Wirkung |
|---|---|
| **Plugin hochladen (.zip)** | Installiert ein Plugin aus einer ZIP-Datei. Das Modul weist vorher darauf hin, dass ein Plugin PHP-Code mit denselben Rechten wie der Shop ist. Installieren Sie nur Plugins von MyPresta.eu oder von einem vertrauenswürdigen Entwickler und erstellen Sie vorher ein Backup. |
| **Plugin-Katalog prüfen** | Lädt die Plugin-Liste von MyPresta.eu. Installierbare Plugins erscheinen unter **Zur Installation verfügbar** mit **Installieren**. Eine neuere Version zeigt **Aktualisieren**. Vor der ersten Prüfung steht dort **Der Katalog wurde noch nicht geprüft.** |
| **Übertragung ein** / **Übertragung aus** | Schaltet die Daten des Plugins ein oder aus. Im Quellshop bedeutet das Export, im Zielshop Import. |
| **Plugin-Einstellungen** | Öffnet die Einstellungen des Plugins, falls vorhanden. Sonst erscheint **Dieses Plugin hat keine Einstellungen.** |
| **Plugin deinstallieren** | Entfernt die Plugin-Dateien vom Server. Daten früherer Importe bleiben im Shop, aber dieses Plugin kann nicht mehr für das Rückgängigmachen verwendet werden. |

Alle Schaltflächen arbeiten ohne Neuladen der Seite. Der Kasten **Müssen Sie einen nicht standardmäßigen Datensatz migrieren?** führt zu **Kontaktieren Sie uns**, wenn Sie ein Plugin für Ihre Daten brauchen.

### 3.7 Zielshop: Anleitung

![Anleitung im Zielshop](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

Die **Checkliste für den Zielshop** zeigt **Gewählte Rolle: Ziel**, **Mit der Quelle verbinden**, **Sprachen, Währungen und Shops zuordnen**, **Umfang und Optionen wählen** und **Import ausführen**. Jeder Schritt hat eine Schaltfläche, die seinen Reiter öffnet. Grün heißt erledigt.

Die Seite erklärt außerdem:

- **Was übertragen wird**: Dateien reisen mit ihren Datensätzen: Produktbilder und Miniaturen, Anhänge, Dateien virtueller Produkte, Bilder von Kategorien, Marken, Lieferanten und Geschäften, CMS-Bilder, Uploads aus Personalisierungen und Dateien des Kundenservice.
- **Bevor Sie beginnen**: vollständiges Backup des Zielshops, dieselbe Modulversion in beiden Shops, der Zielserver muss die Quelle erreichen, genug Speicherplatz.
- **Nicht übertragen**: Themes, Moduldateien und Daten anderer Module (außer ein Plugin übernimmt sie), Geheimnisse aus der Konfiguration (SMTP- und Zahlungspasswörter, API-Schlüssel, Shop-Domains). Passwörter von Kunden und Mitarbeitern werden übertragen. Ein Kunde, dessen E-Mail-Adresse im Zielshop schon existiert, wird übersprungen, nicht ersetzt.
- **Nach dem Import**: Fehler prüfen und fehlgeschlagene Datensätze wiederholen, Cache leeren, Suchindex neu aufbauen, Miniaturen neu erzeugen, wenn sich Bildgrößen geändert haben, Weiterleitungsdatei herunterladen und die API der Quelle ausschalten.

### 3.8 Zielshop: Verbindung

![Verbindung im Zielshop](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

Der Abschnitt **Quellshop** verbindet diesen Shop mit der Quelle.

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Quelladresse** | leer | Fügen Sie die im Quellshop kopierte Adresse ein (Reiter **Verbindung**). Sie muss mit http:// oder https:// beginnen. |
| **SSL-Zertifikat überprüfen** | Ja | Lassen Sie es eingeschaltet. Schalten Sie es nur aus, wenn die Quelle ein selbstsigniertes oder abgelaufenes Zertifikat hat und Sie der Verbindung vertrauen. |

Klicken Sie auf **Verbinden**. Das Modul liest die Übersicht der Quelle: PrestaShop-Version, Sprachen, Währungen, Shops und Anzahl der Datensätze. Die Seite zeigt **Verbunden.** und einen grünen Kasten mit dem Shopnamen, der PrestaShop-Version und **Die Daten sind bereit für den Import.** Vor der ersten Verbindung steht dort **Nicht verbunden**.

Der Abschnitt **Oder eine Paketdatei verwenden** ist der zweite Weg:

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Paketdatei (ZIP)** | leer | Die im Quellshop unter **Paket exportieren** erstellte ZIP-Datei. Große Dateien werden in Teilen gesendet, das PHP-Upload-Limit spielt keine Rolle. Nach dem Hochladen erscheint **Hochgeladen. Klicken Sie auf „Dieses Paket verwenden“.** |
| **Pfad auf dem Server** | leer | Statt Hochladen: der vollständige Pfad einer Paket-ZIP oder eines entpackten Paketordners, den Sie auf diesen Server gelegt haben (zum Beispiel per FTP). |

Klicken Sie auf **Dieses Paket verwenden**. Die Seite zeigt **Verbunden.** Ab jetzt ist das Paket die Quelle des Imports.

### 3.9 Zielshop: Zuordnung

![Zuordnung](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

Die Zuordnung verknüpft Sprachen, Währungen und Shops der Quelle mit den vorhandenen, damit der Import keine Duplikate anlegt. Elemente mit demselben ISO-Code werden automatisch zugeordnet und nicht aufgeführt. Ist alles zugeordnet, zeigt die Seite **Alles ist zugeordnet**.

Was nicht zugeordnet werden konnte, steht im Formular **Zuzuordnende Elemente**:

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Sprachen** | **Erstellen** | Wählen Sie eine vorhandene Sprache dieses Shops oder **Erstellen**, um sie beim Import anzulegen. |
| **Währungen** | **Erstellen** | Wählen Sie eine vorhandene Währung oder **Erstellen**. |
| **Shops**, **Methode** | **Einem bestehenden Shop zuordnen** | **Einem bestehenden Shop zuordnen** schreibt die Daten des Quellshops in den unter **Zielshop** gewählten Shop. **Neuen Shop erstellen** legt beim Import einen neuen Shop an. |
| **Domain**, **SSL-Domain**, **Pfad** | leer | Nur bei **Neuen Shop erstellen**. Tragen Sie die Domain nur ein, wenn Sie einen neuen Shop anlegen. |

Klicken Sie auf **Speichern**. Die Seite zeigt **Zuordnung gespeichert.** und öffnet **Umfang**.

**Alle Zuordnungen** zeigt jedes Paar für Sprachen, Währungen, Shops, Kundengruppen, Bestellstatus, Versanddienste, Steuerregelgruppen und Mitarbeiterprofile. **Zugeordnet** heißt, dass ein vorhandenes Element dieses Shops verwendet wird. **Wird erstellt** heißt, dass das Element beim Import angelegt wird.

**Gespeicherte Zuordnungen** ist das Gedächtnis des Moduls. Es merkt sich, welcher Datensatz der Quelle welchem Datensatz dieses Shops entspricht. So vermeidet es Duplikate und erhält Beziehungen, etwa bleibt eine Bestellung bei ihrem Kunden.

| Schaltfläche | Wirkung |
|---|---|
| **Zuordnungen zu bestehenden Datensätzen löschen** | Vergisst die Zuordnungen zu Datensätzen, die hier schon vorher existierten. Von früheren Importen erstellte Datensätze und deren Rückgängigmachen bleiben unberührt. Der nächste Import ordnet sie neu zu. Nutzen Sie dies, wenn ein Datensatz fehlt oder ein Import etwas übersprungen hat. |
| **Alle gespeicherten Zuordnungen löschen** | Vergisst jede Zuordnung dieser Quelle, auch zu Datensätzen früherer Importe. Diese Importe lassen sich nicht mehr rückgängig machen, und der nächste Import legt die Datensätze erneut an, Duplikate sind möglich. Nur für einen kompletten Neustart. |

Nach beiden Schaltflächen erscheint **Gespeicherte Zuordnungen gelöscht.**

Der Abschnitt **Profile ohne Berechtigungen** erscheint, wenn Mitarbeiterprofile dieses Shops keine Berechtigungen haben, zum Beispiel nach einem früheren Rückgängigmachen. Ihre Mitarbeiter kommen nicht ins Backoffice. **Berechtigungen aus der Quelle kopieren** überträgt die Berechtigungen der passenden Quellprofile auf diese leeren Profile. Profile mit Berechtigungen und das Administratorprofil bleiben unverändert. Die Seite meldet, in wie viele Profile die Berechtigungen kopiert wurden.

### 3.10 Zielshop: Regeln

![Regeln](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Regeln ändern Werte während des Imports. Sie wirken auf jeden Datensatz kurz vor dem Speichern in diesem Shop, in der Reihenfolge der Liste.

Klicken Sie auf **Regel hinzufügen** und füllen Sie den Eintrag aus:

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| Kontrollkästchen | aktiviert | Die Regel wird angewendet. Entfernen Sie den Haken, um die Regel zu behalten, aber nicht anzuwenden. |
| **Datentyp** | - | Welche Daten die Regel ändert, zum Beispiel Produkte oder Kunden. |
| **Gilt für** | **Spalte** | **Spalte** ändert ein Feld des Datensatzes. **Übersetzter Text** ändert einen Text in allen Sprachen, etwa einen Produktnamen. |
| **Feld** | leer | Der Feldname. Die Liste schlägt die Felder dieses Shops für den gewählten Datentyp vor. |
| **Operation** | **Setzen auf** | Was mit dem Wert geschieht. |
| **Wert** | leer | Der Wert für die Operation. |

| Operation | Wert | Ergebnis |
|---|---|---|
| **Setzen auf** | **Neuer Wert** | Ersetzt den Wert durch Ihre Eingabe. |
| **Text ersetzen** | **Suchen**, **Ersetzen durch** | Ersetzt einen Textteil. |
| **Voranstellen** | **Text** | Fügt Text vorne an, etwa ein Präfix der Artikelnummer. |
| **Anhängen** | **Text** | Fügt Text am Ende an. |
| **Multiplizieren mit** | **Faktor, z. B. 1.23** | Multipliziert eine Zahl, etwa einen Preis. |
| **Runden** | **Dezimalstellen, z. B. 2** | Rundet eine Zahl. |
| **Wert ändern** | **alt=neu; alt2=neu2** | Ersetzt die genannten Werte durch andere. |
| **Datensatz bei Übereinstimmung überspringen** | **Regulärer Ausdruck** | Importiert einen Datensatz nicht, wenn sein Wert passt. Diese Regeln prüfen die Originalwerte. |

Klicken Sie auf **Regeln speichern**. Die Seite zeigt **Regeln gespeichert.** Das Papierkorbsymbol entfernt eine Regel. **Regeln exportieren** speichert die Regeln in eine Datei, **Regeln importieren** liest eine solche Datei in einem anderen Shop ein. Eine Datei ohne Regeln führt zu **Diese Datei enthält keine Regeln.** Ein Testlauf zeigt Beispiele für die Änderungen jeder Regel.

### 3.11 Zielshop: Umfang

Der Reiter **Umfang** legt fest, was übertragen wird, und startet den Import. Ohne Verbindung zeigt er **Verbinden Sie zuerst den Quellshop.**

#### 3.11.1 Prüfungen vor dem Import

![Prüfungen und zu übertragende Daten](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Prüfungen vor dem Import** testen diesen Server und die Quelle: PHP-Version, Speicherlimit, maximale Ausführungszeit, cURL, ZIP, Schreibrechte der Ordner (img, upload, download und Datenordner des Moduls), freien Speicherplatz im Verhältnis zur Datenmenge, strikten Datenbankmodus, PrestaShop-Versionen, Modulversion der Quelle, Plugins der Quelle und Antwortzeit der Quelle. Grün ist in Ordnung, Gelb ist eine Warnung, Rot sperrt den Import. **Erneut prüfen** wiederholt den Test. Eine fehlgeschlagene Prüfung sperrt den Import. Einen Testlauf können Sie trotzdem starten.

#### 3.11.2 Zu übertragende Daten

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Gesamter Shop** | Nein | Alle Shopdaten. Schalten Sie es aus, um Gruppen zu wählen. |
| **Katalog** | Nein | Produkte, Kategorien, Marken, Eigenschaften, Attribute und Bilder. |
| **Lager** | Nein | Lagerbestände, Lager, Lagerorte und Lieferantenbestellungen. |
| **Versand** | Nein | Versanddienste, Zonen, Länder und Steuern. |
| **CMS** | Nein | Inhaltskategorien, Seiten und ihre Bilder. |
| **Kunden** | Nein | Konten, Gruppen und Adressen. |
| **Warenkorbregeln und Preise** | Nein | Gutscheine, Sonderpreise und Gruppenrabatte. |
| **Anpassung** | Nein | Personalisierungsfelder der Produkte und Kundeneingaben. |
| **Bestellungen** | Nein | Bestellungen, Status, Gutschriften und Rücksendungen. |
| **Mitarbeiter** | Nein | Backoffice-Konten und Berechtigungsprofile. |
| **Multishop** | Nein | Shopgruppen, Shops und ihre URLs. |
| **Einstellungen** | Nein | Konfiguration, SEO, Kontakte, Module und Webservice. |
| **Module** | Nein | Daten anderer Module, die in beiden Shops installiert sind: Newsletter-Abonnenten, Produktbewertungen und Wunschlisten. |
| **Nicht-Standard-Funktionen** | Nein | Daten aus Plugins. Dasselbe Plugin muss im Quellshop installiert sein. Die Gruppe erscheint, wenn ein Plugin eingeschaltet ist. |

**Details** öffnet eine Gruppe, damit Sie einzelne Datentypen ankreuzen. **Ausgewählte Datentypen** zählt die Auswahl. Sprachen und Währungen werden immer übertragen. Datentypen, die ein anderer gewählter Typ braucht, kommen automatisch dazu. Gruppen mit **Enthalten** werden von **Bestellungen** benötigt: Eine Bestellung verweist auf Kunde, Adressen, Produkte, Versanddienste und Personalisierungsfelder, daher sind diese Gruppen gesperrt, solange **Bestellungen** eingeschaltet ist. Schalten Sie **Bestellungen** aus, um sie frei zu wählen. Ohne Auswahl erscheint **Wählen Sie mindestens einen Datentyp für die Übertragung aus.**

#### 3.11.3 Einstellungen einer Gruppe

Das Zahnradsymbol neben einer Gruppe öffnet **Einstellungen dieses Umfangs**. Diese Optionen steuern, wie einzelne Datentypen importiert werden:

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Als inaktiv importieren** | Nein | Produkte, Kategorien, CMS-Seiten, Warenkorbregeln, Versanddienste, Kunden- und Mitarbeiterkonten werden ausgeschaltet angelegt, damit Sie sie prüfen können, bevor sie sichtbar oder nutzbar sind. |
| **Passwörter** | **Alte Passwörter beibehalten** | Kunden und Mitarbeiter. **Alte Passwörter beibehalten** übernimmt die Passwort-Hashes, die alten Passwörter funktionieren, wenn der Passwortschlüssel freigegeben ist. **Passwort-Reset erzwingen** sperrt die alten Passwörter, jede Person muss ihr Passwort zurücksetzen. |
| **Wenn die E-Mail-Adresse hier bereits existiert** | **Fehler melden und nicht ersetzen** | Kunden und Mitarbeiter. **Mit dem bestehenden Konto verknüpfen** verbindet das Quellkonto mit dem Konto dieses Shops. **Stillschweigend überspringen** überspringt es ohne Fehler. |
| **Newsletter- und Angebots-Einwilligung** | **Einwilligung beibehalten** | **Einwilligung zurücksetzen** entfernt die Einwilligung, die Kunden müssen erneut zustimmen (DSGVO). |
| **E-Mail-Präfix** | leer | Wird jeder neuen Kunden-E-Mail vorangestellt, zum Beispiel „test-“ in einem Testshop, damit keine echte Person eine Nachricht erhält. Leer lassen, um die Adressen zu behalten. |
| **Gelöschte Adressen überspringen** | Ja | Vom Kunden oder vom Shop gelöschte Adressen (sie bleiben nur für alte Bestellungen in der Datenbank) werden nicht importiert. |
| **Produkte ohne Artikelnummer überspringen** | Nein | Produkte ohne Artikelnummer werden nicht importiert. |
| **Nur das Titelbild** | Nein | Nur das Titelbild jedes Produkts wird importiert. Schneller und kleiner. |
| **Abgelaufene Preise überspringen** | Ja | Sonderpreise mit abgelaufenem Enddatum werden nicht importiert. |
| **Mengen** | **Mengen importieren** | **Alle Mengen auf Null setzen** legt den Bestand mit null an. |
| **Unter Kategorie-ID anhängen** | leer | Kategorien, die in der Quelle direkt unter Startseite liegen, werden unter dieser Kategorie angehängt. Leer lassen für Startseite. |
| **Abgelaufene Warenkorbregeln überspringen** | Ja | Warenkorbregeln mit abgelaufenem Enddatum werden nicht importiert. |
| **Wenn die Bestellreferenz bereits vergeben ist** | **Fehler melden und Bestellung überspringen** | **Mit geänderter Referenz importieren** importiert die Bestellung mit geänderter Referenz. |
| **Fehlende Datensätze erstellen** | Ja | Zonen, Länder, Bundesländer und Steuern. Ausgeschaltet werden nur vorhandene Datensätze zugeordnet. Es entsteht nichts Neues, die Konfiguration dieses Shops bleibt unverändert. |
| **SuperAdmin-Profile nicht importieren** | Ja | Das SuperAdmin-Profil der Quelle wird dem SuperAdmin-Profil dieses Shops zugeordnet. Es wird nie angelegt, geändert oder überschrieben. |
| **SuperAdmin-Mitarbeiter nicht importieren** | Ja | Konten mit SuperAdmin-Profil in der Quelle werden übersprungen, damit kein Administrator versehentlich ersetzt oder hinzugefügt wird. Der Mitarbeiter, der den Import ausführt, wird nie geändert. |
| **Diese Einstellungen niemals überschreiben** | Liste geschützter Einstellungen | Ein Name pro Zeile, * steht für beliebigen Text. Diese Einstellungen ändert der Import nie: Mailserver, Shop-E-Mail, Standardsprache, -währung und -land, Zahlungs- und API-Schlüssel. |

Mit **Schutz** markierte Optionen schützen Konten und Einstellungen dieses Shops. Beim Ausschalten fragt das Modul **Diesen Schutz deaktivieren?** Klicken Sie nur dann auf **Deaktivieren**, wenn Sie die Folgen kennen und ein Backup haben.

#### 3.11.4 Nicht-Standard-Funktionen

![Plugins im Reiter Umfang](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

Dieser Kasten listet die Plugins dieses Shops und ihren Zustand im Quellshop, zum Beispiel **Quellshop: Plugin ist installiert**, **Quellshop: andere Version des Plugins** oder **Quellshop: Das Plugin ist NICHT installiert oder nicht aktiviert, daher gibt es nichts zu importieren.** Die Schaltflächen funktionieren wie im Reiter **Plugins** (Kapitel 3.6). Beim Einschalten eines Plugins, das die Quelle nicht hat, fragt das Modul nach. Sie können **Trotzdem aktivieren** wählen, übertragen wird aber erst etwas, wenn der Quellshop das Plugin hat.

#### 3.11.5 Exportfilter

![Exportfilter](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

Die Filter wirken im Quellshop, es werden also nur passende Datensätze und ihre Dateien gesendet. Ein leeres Feld bedeutet keinen Filter.

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Bestellungen ab** | leer | Nur Bestellungen ab diesem Tag. Gutschriften, Rücksendungen, Kundenservice-Nachrichten und Lagerbewegungen anderer Bestellungen werden ebenfalls übersprungen. |
| **Bestellungen bis** | leer | Nur Bestellungen bis zu diesem Tag. |
| **Nur aktive Produkte** | Nein | Überspringt deaktivierte Produkte samt Kombinationen, Bildern, Dateien und Preisen. |
| **Produkte geändert seit** | leer | Nur Produkte, die ab diesem Tag geändert wurden. |
| **Nur Kategorien des Quellshops** | keine | Importiert nur Produkte, die den angekreuzten Kategorien des Quellshops zugeordnet sind, samt Bildern, Kombinationen und Preisen. Unterkategorien sind automatisch enthalten. Bestellungen und Warenkörbe mit übersprungenen Produkten werden ohne diese Verknüpfung importiert. Nutzen Sie **Kategorien durchsuchen**, **Alle aufklappen**, **Alle zuklappen** und **Löschen**. Leer lassen für alle Kategorien. |

#### 3.11.6 Importoptionen

![Importoptionen](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

Der Kasten **So funktioniert das Rückgängigmachen** erinnert daran, was ein Rückgängigmachen leisten kann und was nicht (Kapitel 3.12).

| Feld | Zu Beginn | Wirkung |
|---|---|---|
| **Nur fehlende Elemente importieren** | Nein | Fügt nur hinzu, was es in diesem Shop noch nicht gibt. Vorhandene Elemente (gleiche Artikelnummer, gleicher Name, gleiche E-Mail oder Bestellnummer) werden zugeordnet und nicht verändert, ebenso ihre Bilder, Kombinationen und Adressen. **Bestehende Datensätze überschreiben** wird in diesem Modus ignoriert. |
| **301-Weiterleitungen erstellen** | Ja | Alte Adressen von Produkten, Kategorien, CMS-Seiten, Marken und Lieferanten des Quellshops leiten auf die neuen Adressen in diesem Shop weiter, Suchmaschinen und alte Links funktionieren weiter. Die Weiterleitungen entstehen am Ende des Imports, ein Rückgängigmachen entfernt sie. |
| **Zuerst sichern** | Ja | Vor dem ersten Datensatz werden die betroffenen Tabellen in eine Datei gesichert und jede überschriebene Datei zur Seite gelegt. Ein Rückgängigmachen legt die Dateien zurück, das Backup laden Sie im **Verlauf** herunter. Bei großen Shops kostet das Zeit und Speicherplatz. Ein vollständiges Backup des gesamten Shops bleibt am sichersten. |
| **Bereits existierende IDs überspringen** | Nein | Für jedes Element prüft der Import, ob dieser Shop schon ein Element mit derselben ID hat. Wenn ja, wird es nicht importiert und das vorhandene vertritt es in den Beziehungen. Nützlich, wenn Sie Daten in mehreren Runden übertragen und die Nummerierung behalten wollen. |
| **Ursprüngliche IDs beibehalten** | Nein | Behält die IDs des Quellshops (Produkte, Kunden, Bestellungen, Kategorien usw.), etwa beim Umzug eines Shops, wenn die Nummerierung wichtig ist. Am besten in einem leeren Shop. Ist eine ID belegt, erhält der Datensatz eine neue ID und der Import protokolliert das. Sprachen, Währungen, Shops, Stamm- und Startkategorie sowie zugeordnete Elemente behalten die IDs dieses Shops. |
| **Bestehende Datensätze überschreiben** | Nein | Aus: vorhandene Datensätze bleiben und werden übersprungen. Ein: sie werden durch die Quelldaten ersetzt. Ein Rückgängigmachen stellt die vorherigen Werte wieder her, aber keine überschriebenen Dateien. |
| **Stapelgröße** | 20 Datensätze | Datensätze pro Anfrage (1-100). Auf einem langsamen Server verringern. Bilder und Dateien verwenden immer kleinere Stapel. |

**Testlauf starten** zeigt, was angelegt, zugeordnet, übersprungen oder in Konflikt wäre, und ändert nichts. **Import starten** startet den echten Import und öffnet den Reiter **Import**. Ist eine Prüfung fehlgeschlagen, erscheint **Einige Prüfungen sind fehlgeschlagen. Beheben Sie sie (siehe Prüfungen über den Optionen) oder führen Sie zuerst einen Testlauf durch.**

### 3.12 Zielshop: Import

![Import und Bericht](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

Der Reiter **Import** zeigt den Auftrag: **Testlauf** oder **Import**, Status, Fortschrittsbalken und **Importplan** mit allen Datentypen in Importreihenfolge. **erforderlich für** erklärt, warum ein Typ hinzugefügt wurde. Ein Warnsymbol mit Zahl zeigt Probleme bei diesem Typ an. Ein Klick darauf zeigt sie.

| Schaltfläche | Wirkung |
|---|---|
| **Pausieren** / **Fortsetzen** | Hält den Auftrag an und setzt ihn fort. Schließt sich die Seite oder bricht die Verbindung ab, erscheint **Verbindung zum Backoffice verloren. Setzen Sie den Import fort.** Öffnen Sie den Reiter erneut und klicken Sie auf **Fortsetzen**. |
| **Rückgängig machen** | Öffnet **Diesen Import rückgängig machen?** mit den Listen **Wird gelöscht (durch diesen Import erstellt)** und **Wird auf den Zustand vor dem Import zurückgesetzt**. Bestätigen Sie mit **Rückgängig machen**. Ein Fortschrittsbalken zeigt die Arbeit und endet mit **Rollback abgeschlossen**. |
| **Rollback fortsetzen** | Erscheint nach einem unterbrochenen Rückgängigmachen und setzt es fort. |
| **Fehlgeschlagene Datensätze wiederholen** | Sendet nur die Datensätze mit Fehler erneut. Gibt es keine, erscheint **Es gibt keine fehlgeschlagenen Datensätze zum Wiederholen.** |

**Fehler** listet die Probleme mit Datentyp und Ursache, zum Beispiel dass eine E-Mail-Adresse in diesem Shop schon existiert. **ID-Hinweise** listet Datensätze, die ihre ursprüngliche ID nicht behalten konnten, weil sie vergeben war. Die Beziehungen blieben erhalten.

So funktioniert das Rückgängigmachen:

- Es löscht die Datensätze, die der Import angelegt hat.
- Datensätze, die der Import in vorhandenen Daten geändert oder entfernt hat (möglich mit **Bestehende Datensätze überschreiben**), werden auf den Stand vor dem Import zurückgesetzt.
- Datensätze, die schon vorher existierten und unberührt blieben, sowie später hinzugefügte Daten bleiben wie sie sind.
- Ein Datensatz, von dem etwas außerhalb des Imports abhängt (etwa ein Produkt in einer später eingegangenen Bestellung), bleibt erhalten und wird protokolliert.
- Überschriebene Dateien (zum Beispiel Bilder) stellt das Rückgängigmachen nicht wieder her. **Zuerst sichern** speichert sie, **Backup wiederherstellen** legt sie zurück.

Nach dem Auftrag erscheint der Bericht: **Testlauf-Bericht** oder **Importbericht**, mit **Dauer** und den Kacheln **Verarbeitete Datensätze**, **Erstellt** (**Würden erstellt**), **Bestehenden zugeordnet** (**Würden zugeordnet**), **Aktualisiert**, **Übersprungen** (**Würden übersprungen**), **Konflikte** und **Fehler**. Jede Gruppe hat eine Tabelle nach Datentypen.

| Element | Wirkung |
|---|---|
| **Echten Import mit diesen Einstellungen starten** | Startet nach einem Testlauf den echten Import mit denselben Daten und Optionen. |
| **Weiterleitungen (CSV)** | Lädt die Liste der alten und neuen Adressen herunter. |
| **301-Weiterleitungen** | Zeigt, wie viele Weiterleitungen **Aktiv** oder **Ausgeschaltet** sind. **Ausschalten** und **Einschalten** ändern das. Die Links .htaccess und nginx laden die Weiterleitungen als Serverregeln herunter. |
| **Beispiele für durch Ihre Regeln geänderte Werte** | Zeigt einige Werte vor und nach jeder Regel. |
| **Überprüfung** | **Überprüfung starten** vergleicht Anzahl und Werte der Datensätze mit der Quelle und sucht nach Bestellungen ohne Kunden, fehlenden Bildern und Dateien sowie Produkten ohne Kategorie. Ergebnis: **Alle Prüfungen bestanden**, **Prüfung empfohlen** oder **Probleme gefunden**. **Erneut ausführen** wiederholt sie. |
| **Neuer Import** | Öffnet **Umfang** für den nächsten Import. |

### 3.13 Zielshop: Verlauf

![Verlauf](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Importverlauf** zeigt jeden Import, den neuesten zuerst, mit **Datum**, **Quelle**, **Status**, **Datensätze**, **Fehler**, **Dauer** und **Aktionen**. Ein Testlauf ist als **Testlauf** markiert. Die Liste zeigt auch **Ursprüngliche IDs beibehalten** und **Verwendete Exportfilter**, wenn sie genutzt wurden. Ohne Importe steht dort **Noch keine Importe**.

| Aktion | Wirkung |
|---|---|
| **Bericht anzeigen** | Zeigt den Bericht dieses Imports wie im Reiter **Import**. |
| **Rückgängig machen** | Macht den Import rückgängig, mit derselben Liste und Frage wie im Reiter **Import**. |
| **Backup** | Lädt das Backup dieses Imports herunter (erstellt mit **Zuerst sichern**). |
| **Backup wiederherstellen** | Öffnet **Shop aus dem Backup wiederherstellen?** mit der Liste der Tabellen. Diese Tabellen werden auf den Stand vor dem Import zurückgesetzt. Alles, was danach in ihnen hinzugefügt oder geändert wurde (zum Beispiel neue Bestellungen oder Kunden), geht verloren, und die Datensätze dieses Imports werden entfernt. Überschriebene Dateien werden zurückgelegt. Das lässt sich nicht rückgängig machen. Klicken Sie auf **Wiederherstellen**. Die Arbeit endet mit **Wiederherstellung abgeschlossen**. |
| **Löschen** | Fragt **Aus dem Verlauf entfernen?** Der Eintrag verschwindet und der Import kann nicht mehr rückgängig gemacht werden. Die importierten Daten bleiben im Shop. Die Seite zeigt **Aus dem Verlauf entfernt.** Ein laufender Import kann nicht entfernt werden. |

Status: **Läuft**, **Pausiert**, **Abgeschlossen**, **Fehlgeschlagen**, **Rollback läuft**, **Zurückgesetzt**.

### 3.14 Updates

![Updates](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

Der Reiter **Updates** prüft bei MyPresta.eu, ob es eine neuere Modulversion gibt. **Automatische Benachrichtigungen** schaltet den Hinweis auf eine neue Version im Backoffice ein oder aus. Klicken Sie auf **Speichern**, um die Wahl zu behalten. **Jetzt prüfen** prüft sofort und zeigt **Das Modul ist auf dem neuesten Stand!** oder **Neue Version verfügbar!** Die Prüfung meldet nur die Version. Das neue Paket laden und installieren Sie selbst.

## 4. Frontoffice

My Migration zeigt Kunden auf Produktseite, Warenkorb und Kundenkonto nichts an.

Nach einem Import mit **301-Weiterleitungen erstellen** landet ein Kunde oder eine Suchmaschine, die eine alte Adresse des Quellshops öffnet (Produkt, Kategorie, CMS-Seite, Marke oder Lieferant), auf der neuen Seite dieses Shops. Sie können die Weiterleitungen pro Import im Bericht aus- und einschalten.

Wurde der Passwortschlüssel freigegeben und steht **Passwörter** auf **Alte Passwörter beibehalten**, melden sich Kunden und Mitarbeiter mit ihrem alten Passwort an. Bei der ersten erfolgreichen Anmeldung speichert der Shop das Passwort erneut in seinem eigenen Format. Mit **Passwort-Reset erzwingen** setzen sie ihr Passwort zurück.

Die **Leseadresse** des Quellshops ist nur für den Zielshop gedacht. Im Browser geöffnet zeigt sie eine kurze technische Antwort:

| Was Sie sehen | Was zu tun ist |
|---|---|
| **Die Migrations-API ist deaktiviert.** | Schalten Sie im Quellshop unter **Verbindung** die **Lese-API** ein und klicken Sie auf **Speichern**. |
| **Ungültiges Token.** | Die Adresse ist unvollständig oder wurde erneuert. Kopieren Sie sie erneut im Quellshop. |
| **Der Passwortschlüssel ist nicht freigegeben.** | Schalten Sie im Quellshop **Passwortschlüssel freigeben** ein, wenn Konten ihre Passwörter behalten sollen. |

## 5. Probleme

**Der Zielshop zeigt „Fügen Sie die vollständige Adresse mit dem Token ein, beginnend mit http:// oder https://.“**
Das Adressfeld ist leer oder unvollständig. Kopieren Sie im Quellshop die ganze **Leseadresse** mit **Kopieren** und fügen Sie sie erneut ein.

**Nach „Verbinden“ erscheint „Verbindung zur Quelle fehlgeschlagen“.**
Der Zielserver erreicht die Quelle nicht. Prüfen Sie, ob die **Lese-API** eingeschaltet ist, ob die Adresse vollständig ist und ob Wartungsmodus, Firewall oder HTTP-Authentifizierung die Quelle sperren. Tragen Sie im Wartungsmodus die IP des Zielservers im Quellshop ein. Erreichen sich die Server gar nicht, nutzen Sie **Paket exportieren** und **Oder eine Paketdatei verwenden**.

**Die Quelle hat ein selbstsigniertes oder abgelaufenes Zertifikat.**
Schalten Sie **SSL-Zertifikat überprüfen** im Zielshop nur aus, wenn Sie der Verbindung vertrauen.

**„Einige Prüfungen sind fehlgeschlagen. Beheben Sie sie (siehe Prüfungen über den Optionen) oder führen Sie zuerst einen Testlauf durch.“**
Eine rote Prüfung im Reiter **Umfang** sperrt den Import. Geben Sie den genannten Ordnern Schreibrechte, schaffen Sie Speicherplatz oder bitten Sie den Hoster um cURL. Klicken Sie dann auf **Erneut prüfen**.

**„Die ZIP-Erweiterung fehlt auf diesem Server. Entpacken Sie das Paket und geben Sie den Ordner an.“**
Entpacken Sie das Paket am Computer, laden Sie den Ordner per FTP hoch und tragen Sie seinen Pfad unter **Pfad auf dem Server** ein.

**„Dies ist kein My Migration-Paket (manifest.json fehlt).“ oder „Die Datei ist kein gültiges ZIP-Paket.“**
Die Datei stammt nicht aus **Paket exportieren** oder wurde bei der Übertragung beschädigt. Laden Sie sie im Quellshop erneut herunter.

**„Das Paket enthält unsichere Pfade.“**
Die ZIP-Datei enthält Pfade außerhalb des Paketordners. Erstellen Sie im Quellshop ein neues Paket.

**Der Import stoppt mit „Verbindung zum Backoffice verloren. Setzen Sie den Import fort.“**
Der Tab wurde geschlossen, der Rechner ging in den Ruhezustand oder die Sitzung ist abgelaufen. Öffnen Sie **Import** und klicken Sie auf **Fortsetzen**.

**Bei Kunden erscheint „Die Adresse ... existiert bereits in diesem Shop. Das Konto wurde nicht ersetzt.“**
Im Zielshop gibt es ein Konto mit dieser E-Mail-Adresse. Stellen Sie in den Einstellungen der Gruppe **Kunden** die Option **Wenn die E-Mail-Adresse hier bereits existiert** auf **Mit dem bestehenden Konto verknüpfen** oder **Stillschweigend überspringen** und importieren Sie erneut. Oder lassen Sie das bestehende Konto unverändert.

**Ein Import überspringt einen Datensatz, der importiert werden sollte, oder ein Datensatz fehlt.**
Das Modul kennt noch eine alte Zuordnung. Öffnen Sie **Zuordnung**, klicken Sie auf **Zuordnungen zu bestehenden Datensätzen löschen** und starten Sie den Import erneut.

**Nach einem Rückgängigmachen kommen Mitarbeiter nicht ins Backoffice.**
Ihr Profil hat die Berechtigungen verloren. Öffnen Sie **Zuordnung** und nutzen Sie unter **Profile ohne Berechtigungen** die Schaltfläche **Berechtigungen aus der Quelle kopieren**.

**Nach dem Import fehlen Bilder.**
Prüfen Sie die Liste **Fehler** und das Ergebnis der **Überprüfung**, klicken Sie dann auf **Fehlgeschlagene Datensätze wiederholen**. Erzeugen Sie die Miniaturen unter **Design**, **Bildeinstellungen** neu, wenn die Bildgrößen der Shops abweichen.

**Alte Links zeigen nach dem Import eine 404-Seite.**
Prüfen Sie im Bericht, ob die **301-Weiterleitungen** **Aktiv** sind und das Modul eingeschaltet ist. Weiterleitungen gibt es nur für Importe mit **301-Weiterleitungen erstellen**.

**„Wählen Sie mindestens einen Datentyp für die Übertragung aus.“**
Schalten Sie **Gesamter Shop** oder eine Gruppe ein, oder kreuzen Sie unter **Details** mindestens einen Datentyp an.

**„Dieser Import kann nicht entfernt werden, während er läuft.“**
Pausieren Sie den Import oder warten Sie, bis er endet, und klicken Sie dann auf **Löschen**.

**Ein Plugin zeigt „Quellshop: Das Plugin ist NICHT installiert oder nicht aktiviert, daher gibt es nichts zu importieren.“**
Installieren Sie dasselbe Plugin im Quellshop unter **Plugins**, schalten Sie **Übertragung ein** und verbinden Sie sich unter **Verbindung** erneut.

## 6. Für Entwickler

### 6.1 Überblick

Hauptklasse `Mymigration` in `mymigration.php`, Version `1.4.0`, Listenname **My Migration**, Autor `MyPresta`, Tab `administration`, `ps_versions_compliancy` `1.7.0.0` bis `9.99.99`, `need_instance` 0, `bootstrap` true.

Die Konfigurationsseite (`getContent`) rendert `MymigrationAdminBo`. Die Rolle steht in `MYMIGRATION_ROLE` (`source` / `target`). Die Quelle stellt den Front-Controller `api` bereit, geschützt durch ein Token. Das Ziel liest ihn mit `MymigrationClient` (cURL, Stream als Ausweichlösung) über `MymigrationSourceFactory` oder liest einen Paketordner mit `MymigrationPackageSource`. Aufträge (`MymigrationJob`) laufen in Schritten, die `admin.js` per AJAX beim Controller `AdminMymigration` aufruft. `MymigrationImporter` schreibt die Datensätze, `MymigrationMap` hält die Zuordnung Quell-ID zu Ziel-ID, `MymigrationSchema::write` führt das Journal für das Rückgängigmachen.

### 6.2 Dateien

```
mymigration.php                      Hauptklasse, install, uninstall, Hook, renderTemplate()
config.xml                           Moduldaten
classes/bootstrap.php                Klassenlader
classes/Admin/MymigrationAdminBo.php alle Backoffice-Reiter, Formulare, AJAX, Hilfetexte
classes/Job/MymigrationJob.php       Aufträge, Schritte, Pause, Fortsetzen, Rollback, Wiederherstellung
classes/Transfer/MymigrationExporter.php   liest Daten in der Quelle (API und Paket)
classes/Transfer/MymigrationImporter.php   schreibt Daten im Ziel
classes/Transfer/MymigrationPlanner.php     Plan des Testlaufs
classes/Plan/MymigrationCatalog.php  Definition jedes Datentyps (Tabelle, pk, lang, shop, Dateien)
classes/Plan/MymigrationGraph.php    Auflösung der Abhängigkeiten
classes/Plan/MymigrationPreflight.php     Prüfungen vor dem Import
classes/Plan/MymigrationScopeOptions.php  Optionen je Datentyp (Passwörter, inaktiv, ...)
classes/Map/MymigrationMap.php       Zuordnung Quell-ID -> Ziel-ID
classes/Rules/MymigrationRules.php   Transformationsregeln
classes/Security/MymigrationToken.php     API-Token und Leseadresse
classes/Security/MymigrationPasswordBridge.php  Prüfung alter Passwort-Hashes
classes/Source/*.php                 API-Quelle, Paketquelle, Factory
classes/Http/MymigrationClient.php   HTTP-Client
classes/Util/MymigrationBackup.php   Tabellen-Backup und Wiederherstellung
classes/Util/MymigrationPackage.php  Schreiben des Exportpakets
classes/Util/MymigrationRedirects.php     301-Weiterleitungen
classes/Util/MymigrationVerifier.php      Überprüfung nach dem Import
classes/Util/MymigrationFiles.php    Dateikopien, Sicherung überschriebener Dateien, Ordnerschutz
classes/Util/MymigrationImageSets.php     Bildtypen und Miniaturen
classes/Plugin/MymigrationPlugins.php     Plugin-Verwaltung und Katalog
classes/Plugin/MymigrationPluginBase.php  Basisklasse der Plugins
controllers/admin/AdminMymigrationController.php  AJAX: Schritte, Uploads, Downloads, Plugins
controllers/front/api.php            Lese-API des Quellshops
override/classes/Customer.php, Employee.php   Anmeldung mit alten Passwort-Hashes
sql/install.sql, sql/uninstall.sql   Tabellen
upgrade/upgrade-1.1.0.php ... 1.4.0  Upgrades
views/templates/admin/*.tpl          Reiter und Felder
views/js/admin.js, views/css/admin.css    Skripte und Stile des Backoffice
lib/UpdatesChecker.php               Update-Prüfung von MyPresta
translations/*.php                   Übersetzungen
```

### 6.3 Controller

- `AdminMymigration` (`AdminMymigrationController`): versteckter Tab (`id_parent` -1), Name **My Migration**, wird bei der Installation angelegt und bei der Deinstallation gelöscht. Er bedient die AJAX-Aktionen der Aufträge (Schritt, Pause, Fortsetzen, Überprüfung, Vorschau und Schritte von Rollback und Wiederherstellung, Spalten, Schrittprotokoll), den Paket-Upload in Teilen (`packageChunk`), Plugin-Aktionen (`plugin`, darunter `box`, das die aktualisierte Plugin-Liste liefert) und Downloads (`downloadPackage`, Backup, Weiterleitungen mit `format` `csv`, `htaccess` oder `nginx`).
- `api` (Front, `index.php?fc=module&module=mymigration&controller=api&token=...`): Parameter `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`); `filters` als JSON. Antwortet mit JSON und `X-Robots-Tag: noindex`. 403, wenn `MYMIGRATION_API_ENABLED` 0 ist oder `key` bei `MYMIGRATION_EXPOSE_KEY` 0 angefragt wird, 401 bei falschem Token, 404 bei unbekanntem Typ, unbekannter Datei oder Aktion, 500 mit Meldung bei Ausnahmen.
- Die Reiter der Konfigurationsseite wählt `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` wählt einen Auftrag, `view` einen Bericht im Verlauf, `recheck=1` wiederholt die Prüfungen.

### 6.4 Hooks

- `actionDispatcherBefore`: Im Frontoffice sendet `MymigrationRedirects::handle()` die für den aktuellen Pfad gespeicherten 301-Weiterleitungen. Im Backoffice tut er nichts.

Das Modul stellt keine eigenen Hooks bereit. Es hat keine Methoden `enable()` oder `disable()`. Plugins erweitern es über die Methoden von `MymigrationPluginBase`: `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Overrides

- `Customer::getByEmail()` und `Employee::getByEmail()`: Schlägt die normale Prüfung fehl, prüft `MymigrationPasswordBridge` das Passwort mit dem alten Cookie-Schlüssel der Quelle (`MYMIGRATION_SOURCE_COOKIE_KEY`). Bei Erfolg wird der Hash im Format dieses Shops neu gespeichert. Nur aktiv, wenn das Modul eingeschaltet ist.

### 6.6 Datenbank

| Tabelle | Inhalt |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, Sperrfelder, `message`, Datumsfelder. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = vom Import angelegt, 0 = vorhandenem Datensatz zugeordnet), `id_job`, `note`. Eindeutig über `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Rollback-Journal: `id_job`, `kind`, `tbl`, `data` (vorherige Zeile). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (eindeutig), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

Die Deinstallation löscht alle fünf Tabellen. Fehlende Spalten älterer Versionen ergänzt `ensureSchema()` beim Öffnen der Konfigurationsseite. Dateien liegen in `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`), Plugins in `var/mymigration/plugins/` im Shop-Stammverzeichnis. Jeder Datenordner erhält eine `index.php` und, wo Apache sie liest, eine sperrende `.htaccess`. Die Deinstallation löscht nur `var/manifest.json`.

### 6.7 Schlüssel und Übersetzungen

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `MYMIGRATION_ROLE` | nicht gesetzt | `source` oder `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | Lese-API der Quelle. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Passwortschlüssel freigeben. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | bei Installation erzeugt | API-Token und sein Hash. |
| `MYMIGRATION_SOURCE_URL` | nicht gesetzt | Leseadresse oder `package:` mit Ordnerpfad. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | nicht gesetzt | Aus der Quelle gelesener Passwortschlüssel. |
| `MYMIGRATION_SSL_VERIFY` | 1, wenn nicht vorhanden | SSL-Zertifikat überprüfen. |
| `MYMIGRATION_BATCH` | 20 | Stapelgröße. |
| `MYMIGRATION_OVERWRITE` | 0 | Bestehende Datensätze überschreiben. |
| `MYMIGRATION_MAPS` | nicht gesetzt | Gespeicherte Zuordnung (JSON). |
| `MYMIGRATION_RULES` | nicht gesetzt | Transformationsregeln (JSON). Bleibt nach der Deinstallation. |
| `MYMIGRATION_PREFLIGHT` | nicht gesetzt | Zwischenspeicher der Prüfungen. Bleibt nach der Deinstallation. |
| `MYMIGRATION_REDIRECTS` | nicht gesetzt | Zustand der Weiterleitungen. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | nicht gesetzt | Plugin-Einstellungen und Katalog-Cache (12 Stunden). |
| `MYMIGRATION_GUARD` | nicht gesetzt | Modulversion, für die der Ordnerschutz lief. |
| `mypresta_updates` | 1 | Update-Benachrichtigungen. Bleibt nach der Deinstallation. |

Ein Rollenwechsel löscht `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` und `var/manifest.json`.

Übersetzungen liegen in `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). Eine neue Sprache fügen Sie mit `translations/{iso}.php` oder unter **International**, **Übersetzungen** hinzu. Die Feldbeschreibungen stehen in `MymigrationAdminBo` (`desc` des HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) und in `MymigrationScopeOptions::definitions()`. Namen und Beschreibungen der Plugins stammen aus dem Plugin und dem Katalog.

### 6.8 Erweiterung

Das Frontoffice hat keine Templates, im Theme gibt es nichts zu überschreiben. Neue Datentypen kommen über Plugins: ein Ordner mit `plugin.json` (Scopes mit `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files` sowie Einstellungen) und einer Klasse `MymigrationPlugin_<slug>`, die `MymigrationPluginBase` erweitert. Installiert wird in beiden Shops aus einer ZIP-Datei oder aus dem Katalog. Die Backoffice-Templates werden über `renderTemplate()` per Dateipfad gerendert, was in jeder PrestaShop-Version ab 1.7.0 funktioniert.

## 7. Hilfe

Modulseite: [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

Für Fragen zu diesem Modul melden Sie sich in Ihrem Kundenkonto auf [mypresta.eu](https://mypresta.eu) an, öffnen das Kontaktformular und wählen das Thema **Support for paid modules**. Bei diesem Thema weist das Formular darauf hin, dass eine Anmeldung erforderlich ist. Nach der Anmeldung wählen Sie dieses Modul aus Ihrer Kaufhistorie.
