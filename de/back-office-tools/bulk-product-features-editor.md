---
title: Masseneditor für Produktmerkmale - Dokumentation und Benutzerhandbuch
sidebar:
  label: Masseneditor für Produktmerkmale - Dokumentation und Benutzerhandbuch
description: Konfigurations- und Fehlerbehebungsanleitung für Shops, die Masseneditor für Produktmerkmale bereits installiert haben.
---

> ⚠️ **Notice:** This is the offizielle Dokumentation für das PrestaShop-Modul.
> - 🛒 **Die vollständige kommerzielle Spezifikation, den Changelog und die Kaufoption finden Sie auf der offiziellen Produktseite auf MyPresta.eu:** [Modul Bulk Product Features Editor auf MyPresta.eu kaufen](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Offizielles Online-Dokumentationsportal:** [Interaktive Dokumentation auf MyPresta.eu lesen](https://mypresta.eu/docs/de/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Anforderungen

Dieses Modul läuft direkt in PrestaShop und ermöglicht es Ihnen, Produktmerkmale massenhaft zu bearbeiten, ohne externe Werkzeuge zu verwenden.

- PrestaShop 1.7.6.0 bis PrestaShop 9. PrestaShop 1.7, PrestaShop 8 und PrestaShop 9 verwenden dasselbe Paket und dieselben Bildschirme im Back Office.
- Die für Ihre PrestaShop-Version erforderliche PHP-Version inklusive Standard-JSON-Unterstützung und dem Datenbanktreiber von PrestaShop.
- cURL (oder serverseitig erlaubte Remote-Abrufe) wird nur im Tab **Updates** für die Versionsprüfung verwendet.
- Kein weiteres Modul ist erforderlich.
- Kein externes Konto und kein API-Schlüssel sind erforderlich.

Große Kataloge werden in aufeinanderfolgenden AJAX-Stapeln mit 100 Artikeln pro Anfrage verarbeitet, damit die Massenbearbeitung ohne PHP-Zeitüberschreitung abgeschlossen wird. Lassen Sie die Seite **Run** geöffnet, bis der Fortschrittsbalken 100% erreicht.

## 2. Installation

1. Öffnen Sie im Back Office **Module**, dann **Module Manager**.
2. Laden Sie das Modul-Archiv hoch und klicken Sie auf **Installieren**.
3. Suchen Sie das Modul im **Module Manager** und klicken Sie auf **Konfigurieren**. Die Seite öffnet sich im Tab **Operation**. Die obere Leiste enthält außerdem **Products**, **Run**, **History** und **Updates**.
4. Das Modul legt keinen eigenen Eintrag im linken PrestaShop-Menü an. Sie öffnen es immer über **Module**, **Module Manager**, **Konfigurieren**.
5. Die Installation leert den Shop-Cache nicht separat. Nach jedem abgeschlossenen Durchlauf oder Undo leert das Modul den Smarty-Cache automatisch.

Zum vorübergehenden Deaktivieren verwenden Sie den Schalter im **Module Manager**. Gespeicherte Aktionssets, Bedingungsvorlagen und der Verlauf bleiben erhalten und stehen nach dem erneuten Aktivieren sofort wieder bereit.

Zum Entfernen klicken Sie auf **Deinstallieren** und bestätigen. Die Deinstallation löscht den Verlauf, gespeicherte Aktionssets, Bedingungsvorlagen und Modul-Einstellungen. Produktmerkmale, die bereits im Katalog gespeichert wurden, bleiben auf allen Artikeln vollständig erhalten. Eine Neuinstallation beginnt mit leerem Verlauf und leeren Vorlagenlisten.

## 3. Konfiguration und Arbeit im Back Office

Der Arbeitsablauf umfasst drei Schritte in der oberen Leiste sowie den Verlauf:

1. Im Tab **Operation** legen Sie die gewünschten Änderungen fest: Merkmale für mehrere Produkte hinzufügen (oder ein mehrsprachiges Merkmal neu anlegen), Merkmalwerte gesammelt ersetzen oder ganze Merkmale, einzelne Werte oder alle Merkmale entfernen. Sie können alle drei Aktionen in einem Durchlauf kombinieren.
2. Im Tab **Products** erstellen Sie im Bedingungseditor die Regeln für passende Produkte oder lassen den Baum leer, um den gesamten Katalog auszuwählen.
3. Im Tab **Run** prüfen Sie die Übersicht, starten eine Vorschau vor dem Speichern oder testen einzelne Artikel ohne Schreibvorgang und führen anschließend die Stapelverarbeitung aus.
4. Im Tab **History** sehen Sie die letzten 50 Durchläufe und machen abgeschlossene Läufe per **Undo** Artikel für Artikel rückgängig.

Öffnen Sie **Module**, **Module Manager**, wählen Sie das Modul und klicken Sie auf **Konfigurieren**. Die Screenshots in diesem Handbuch stammen aus dem englischen Back Office; im Text sind die sichtbaren Beschriftungen angegeben.

### 3.1. Operation

![Saved option sets](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

Der Screenshot zeigt den englischen Tab **Operation**.

Im Tab **Operation** speichern Sie wiederkehrende Aktionssets und wählen eine oder mehrere Aktionen für den aktuellen Lauf. Wenn mehrere Aktionen kombiniert werden, führt das Modul zuerst Entfernen, dann Hinzufügen und zuletzt Ersetzen aus, damit neue Werte nicht im selben Lauf wieder entfernt werden.

![Aktionskarten](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Klicken Sie auf eine Aktionskarte (**Add features**, **Replace features**, **Remove features**), um sie auszuwählen. Das zugehörige Einstellungsfeld öffnet sich direkt darunter.

![Einstellungen Merkmale hinzufügen](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Neues mehrsprachiges Merkmal](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Einstellungen Merkmale ersetzen](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Einstellungen Merkmale entfernen](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Feld | Beim Start | Wirkung |
|---|---|---|
| **Saved option sets** | Leere Liste | Zeigt gespeicherte Aktionssets mit Erstellungs- und Änderungsdatum. Über **Load** laden Sie ein Set ins Formular, über **Rename** ändern Sie den Namen, über **Update** überschreiben Sie es mit den aktuellen Einstellungen und über **Delete** entfernen Sie es. |
| **Internal name** | Leer | Interner Name zum Speichern der aktuellen Aktionen über **Save as template**. Wird nur im Back Office angezeigt. |
| **Add features** | Deaktiviert | Weist passenden Produkten ausgewählte Merkmalwerte zu oder legt ein neues mehrsprachiges Merkmal an. Mit **Add another entry** erstellen Sie mehrere unabhängige Einträge. |
| **Feature values** | Leer | Suche nach Merkmalnamen oder Werten. Gewählte Werte erscheinen als entfernbare Einträge unter dem Feld. |
| **If the product already has this feature with another value** | Replace it with the new values | **Replace it with the new values** ersetzt den vorhandenen Wert dieses Merkmals. **Keep its current value** belässt vorhandene Werte unverändert. |
| **Add new feature** | Ausgeblendet | Öffnet Felder für Name und Werte eines neuen Merkmals in jeder aktiven Shopsprache. Leer gelassene Sprachen übernehmen die Standardsprache. Mit **Add new feature value** fügen Sie weitere Wertzeilen hinzu, mit **Remove new feature** leeren Sie den Block. |
| **Replace features** | Deaktiviert | Entfernt Werte aus **Values to take off** und setzt **New values to put on** ein. Unterstützt mehrere Einträge über **Add another entry** sowie neue Merkmale als Zielwerte. |
| **If the product does not have the values to take off** | Add the new values | **Add the new values** weist die neuen Werte auch Produkten ohne alten Wert zu. **Do nothing** überspringt Produkte ohne alten Wert. |
| **Remove features** | Deaktiviert | Entfernt ganze Merkmale, einzelne Werte oder alle Merkmale der ausgewählten Produkte. |
| **Remove all features from the products** | Deaktiviert | Entfernt alle Merkmale von den passenden Artikeln; die Felder **Whole features** und **Only these feature values** werden dabei inaktiv. |
| **Whole features** | Leer | Löscht sämtliche Werte der ausgewählten Merkmale von passenden Artikeln. |
| **Only these feature values** | Leer | Löscht nur die ausgewählten Werte und behält übrige Merkmale unverändert bei. |
| **Save and continue** | Schaltfläche | Speichert den Schritt Operation und wechselt bei vollständigen Angaben direkt zu **Products**. |

### 3.2. Products

![Produktbedingungen](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

Der Screenshot zeigt den englischen Tab **Products**.

Im Tab **Products** grenzen Sie die betroffenen Artikel ein. Sie können Bedingungen in verschachtelten AND/OR-Gruppen bis zu 6 Ebenen tief (maximal 200 Bedingungen) aufbauen, per Ziehen sortieren, die Klartext-Zusammenfassung **Products match when** prüfen, Regeln über **Edit as JSON** direkt bearbeiten und beliebig viele Filter in **Condition templates** sichern. Ein leerer Editor wählt alle Produkte des Shops aus.

| Feld | Beim Start | Wirkung |
|---|---|---|
| **Add condition** | Schaltfläche | Fügt der Gruppe eine neue Bedingungszeile mit Feld, Operator und Wert hinzu. |
| **Add group** | Schaltfläche | Erstellt eine verschachtelte Gruppe, die über **AND** oder **OR** verknüpft wird. |
| **Bedingungsfelder** | Price (tax excl.) | 11 Felder: **Price (tax excl.)** (Vergleiche und Bereich From/To), **Virtual product**, **Active product**, **Product feature**, **Feature value**, **Product tag**, **Product attribute**, **Categories**, **Manufacturers**, **Suppliers** und **Selected products**. |
| **Products match when** | Keine Bedingungen | Klartext-Vorschau des gesamten Bedingungsbaums zur Kontrolle vor dem Start. |
| **Edit as JSON** | Eingeklappt | Öffnet das Textfeld mit dem JSON-Bedingungsbaum zum Kopieren oder direkten Bearbeiten bei synchroner Vorschau. |
| **Condition templates** | Leere Liste | Speichert unbegrenzt viele Vorlagen über **Template name** und **Save as template** mit den Aktionen **Load**, **Rename**, **Update** und **Delete**. |
| **Only active products** | Aktiv | Aktiviert werden deaktivierte Produkte unabhängig von den Bedingungen ausgeschlossen. Deaktiviert können auch inaktive Produkte ausgewählt werden. |
| **Save and continue** | Schaltfläche | Speichert die Produktbedingungen und wechselt zum Tab **Run**. |

### 3.3. Run

![Vorschau im Tab Run](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

Der Screenshot zeigt den englischen Tab **Run**.

Der Tab **Run** fasst den gespeicherten Plan zusammen, prüft alle Voraussetzungen, bietet eine Vorschau ohne Datenbankänderungen sowie eine Einzelprodukt-Prüfung und startet die Stapelverarbeitung.

![Einzelprodukt prüfen](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Element | Beim Start | Wirkung |
|---|---|---|
| **Summary** | Gespeicherter Plan | Listet alle Aktionen, die Zusammenfassung der Produktbedingungen und die Einstellung **Only active products** auf. |
| **Before you run** | 4 Prüfpunkte | Bestätigt vollständige Aktionen, gesetzte Produktauswahl, mindestens ein passendes Produkt und keinen anderen aktiven Lauf. **Run** bleibt deaktiviert, bis alle vier Punkte grün sind. |
| **Preview (dry run)** | Schaltfläche | Wertet alle passenden Artikel ohne Speichern aus. Zeigt Zähler für **Matching products**, **Will be changed** und **Already right** sowie die ersten 10 Beispieländerungen. |
| **Check the result for a specific product** | Leere Liste | Sucht gezielt einen Artikel nach Name oder Referenz und zeigt die genauen Merkmaländerungen ohne Schreibzugriff. Die Produktbedingungen werden hierbei nicht geprüft. |
| **Run** | Schaltfläche | Öffnet ein Bestätigungsfenster mit dem Aktionsüberblick. Ein Klick auf **Run now** startet die Verarbeitung in Stapeln von 100 Produkten mit Fortschrittsbalken, Zeit sowie Änderungs- und Übersprungen-Zählern. |

### 3.4. History

![Verlauf und Undo](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

Der Screenshot zeigt den englischen Tab **History**.

Der Tab **History** listet die letzten 50 Durchläufe vom neuesten zum ältesten auf. Vor jeder Änderung im Katalog speichert das Modul die bisherigen Merkmalwerte der betroffenen Artikel. Schlägt diese Sicherung fehl, wird für den Stapel nichts geändert.

| Spalte / Aktion | Bedeutung |
|---|---|
| **# / Date / Operation / Feature and value** | Laufnummer, Zeitstempel, Aktionsart und lesbare Übersicht der Merkmaländerungen. |
| **Products / Changed** | Gesamtanzahl passender Produkte und Anzahl tatsächlich geänderter Produkte. |
| **Status** | Status des Durchlaufs: laufend, abgeschlossen, fehlgeschlagen, wird rückgängig gemacht oder rückgängig gemacht. |
| **Report** | Öffnet die Berichtskarte im Tab **Run** mit den Zählern **Changed** und **Skipped** sowie eventuellen Fehlermeldungen. |
| **Undo** | Verfügbar bei abgeschlossenen oder fehlgeschlagenen Läufen mit gespeicherten Änderungen. Entfernt hinzugefügte Werte und stellt ersetzte oder gelöschte Werte Stapel für Stapel wieder her. Spätere manuelle Änderungen an denselben Artikeln bleiben unberührt. |

### 3.5. Updates

![Modul-Updates](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

Der Screenshot zeigt den englischen Tab **Updates**.

| Feld | Beim Start | Wirkung |
|---|---|---|
| **Manual Check** | Schaltfläche | Klicken Sie auf **Check Now**, um nach einer neueren Modulversion zu suchen. |
| **Automatic Notifications** | Enabled | Aktiviert oder deaktiviert automatische Update-Prüfungen im Back Office. Änderungen werden mit **Save** gespeichert. |
| **Product Page** | Link | Öffnet die Produktseite des Moduls. |

## 4. Front Office

Das Modul registriert keine Front-Office-Hooks und gibt weder einen eigenen Block noch ein eigenes Template im Shop aus. Aktualisierte Produktmerkmale stehen direkt in den regulären Merkmaltabellen von PrestaShop, sodass Produktseiten und Facettenfilter sie sofort nach Abschluss eines Durchlaufs anzeigen. Da kein eigener Front-Office-Bereich entsteht, enthält diese Anleitung keinen Screenshot des Front Office.

## 5. Probleme

- **"The actions are not complete. Finish the Operation step."** - Keine Aktionskarte ist ausgewählt oder einem Eintrag fehlen Werte beziehungsweise der Name/Wert eines neuen Merkmals. Öffnen Sie **Operation**, vervollständigen Sie den Eintrag und klicken Sie auf **Save and continue**.
- **"No products match the conditions."** - Der Filterbaum unter **Products** (oder **Only active products**) schließt alle Artikel aus. Passen Sie die Bedingungen an, prüfen Sie **Products match when** und klicken Sie auf **Save and continue**.
- **"Another run is in progress. Wait until it finishes."** - Es darf immer nur ein Durchlauf oder Undo gleichzeitig laufen. Warten Sie auf den Abschluss. Wurde ein Browser-Tab abgebrochen, gibt die Sperre nach 15 Minuten ohne Fortschritt automatisch frei und markiert den Lauf als fehlgeschlagen.
- **"Your session has expired. Reload the page and try again."** - Der Back-Office-Sicherheitstoken ist abgelaufen. Laden Sie die Konfigurationsseite neu und wiederholen Sie die Aktion.
- **"Could not save the undo information. Nothing was changed for this batch."** - Das Schreiben der Undo-Sicherung in die Datenbank schlug fehl; die Produktmerkmale blieben unverändert. Prüfen Sie Datenbankrechte und Speicherplatz und starten Sie erneut.
- **"There are no features yet."** - Im Katalog existieren noch keine Merkmale. Klicken Sie auf **Open Features**, um Merkmale im PrestaShop-Katalog anzulegen, oder nutzen Sie **Add new feature** unter **Add features**.
- **Aktualisierte Merkmale erscheinen nicht sofort im Shop** - Das Modul leert den Smarty-Cache am Ende jedes Durchlaufs; falls ein externer Seiten-Cache oder Facetten-Index aktiv ist, leeren beziehungsweise aktualisieren Sie diesen zusätzlich.

## 6. Für Entwickler

### 6.1. Überblick

- Hauptklasse: `Massfeaturespro` (`massfeaturespro.php`, 245 Zeilen)
- Technischer Name: `massfeaturespro`
- Version: `1.0.0`
- Tab: `administration`
- Autor: `MyPresta.eu`
- Kompatibilität: `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Datenfluss: `MassfeatureproAdminBo` speichert den aktiven Plan als JSON in `MASSFEATURESPRO_PLAN`; `MassfeatureproConditions` übersetzt den Bedingungsbaum in SQL-Produkt-IDs; `MassfeatureproEngine::evaluate()` berechnet Produktänderungen im Speicher (`remove` -> `add` -> `replace`); `MassfeatureproEngine::apply()` schreibt Undo-Daten zuerst in `massfeaturespro_history_item` und aktualisiert danach `feature_product`; `MassfeatureproHistory` steuert 100er-AJAX-Stapel für Ausführung und Undo.

### 6.2. Dateien

- `massfeaturespro.php` - Hauptklasse, Install/Uninstall, `ensureSchema()`, Routing in `getContent()`.
- `classes/MassfeatureproAdminBo.php` - Back-Office-Oberfläche, 5 Tabs, HelperForm, Templates und Hilfebereich.
- `classes/MassfeatureproAjax.php` - AJAX-Dispatcher mit Token-Prüfung und 12 `mfp_action`-Endpunkten.
- `classes/MassfeatureproConditions.php` - Baum-Sanitizer, 11 Felddefinitionen, SQL-Generator und Katalog-Nachschlagewerk.
- `classes/MassfeatureproEngine.php` - Zustandsauswertung (`evaluate()`), Stapelschreiber (`apply()`), `preview()` und `checkProduct()`.
- `classes/MassfeatureproHistory.php` - Laufverwaltung, Sperre (`STALE_SECONDS = 900`), `forwardBatch()` und `revertBatch()`.
- `classes/MassfeatureproI18n.php` - Übersetzungshilfe über die aktive Modulinstanz.
- `classes/MassfeatureproPlan.php` - Standardplan, POST-Auswertung (`operationsFromPost()`), Validierung und Textzusammenfassung.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - Speicherung und HelperList für Bedingungsvorlagen.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - Speicherung und HelperList für Aktionssets.
- `lib/searchTool/searchTool.php` - AJAX-Suche für Produkte, Kategorien, Hersteller, Lieferanten, Merkmale und Merkmalwerte.
- `lib/UpdatesChecker.php` - Update-Prüfung `massfeaturesproUpdate`.
- `views/templates/admin/*.tpl` - Smarty-Templates für Grundgerüst (`tabs.tpl`), 5 Tabs (`tab_*.tpl`), Aktionspanels (`op_*.tpl`) und Bedingungseditor (`conditionBuilder.tpl`).
- `views/js/*.js` und `views/css/*.css` - Back-Office-Interaktion, Bedingungseditor, Aktionssets, Einzelprodukt-Test und Styles.

### 6.3. Controller

Es werden keine separaten Admin- oder Front-Controller registriert. Alle Ansichten laufen über `AdminModules&configure=massfeaturespro`:

- Tab-Parameter: `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Zusatzparameter: `mfp_saved`, `mfp_report`.
- AJAX-Aufrufe: `ajax=1&mfp_action=<aktion>` mit `token` oder `_token` (HTTP `403` bei fehlendem Token, `400` bei unbekannter Aktion). Aktionen: `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Such-AJAX: `ajax=1&searchType=<typ>&q=<begriff>` über `searchToolmassfeaturespro`.

### 6.4. Hooks

Während `install()` werden keine Hooks registriert. Das Modul stellt keine eigenen Hooks bereit und überschreibt weder `enable()` noch `disable()`.

### 6.5. Overrides

Das Modul enthält keine Overrides von Klassen oder Controllern.

### 6.6. Datenbank

| Tabelle | Inhalt |
|---|---|
| `massfeaturespro_history` | Laufdaten: `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Undo-Einträge pro Produkt und Merkmal: `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Gespeicherte Bedingungsbäume: `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Gespeicherte Aktionssets aus Operation: `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

`ensureSchema()` läuft bei der Installation sowie beim ersten `getContent()`-Aufruf, wenn `MASSFEATURESPRO_SCHEMA` von `Massfeaturespro::SCHEMA_VERSION` (`2`) abweicht, und ergänzt fehlende Spalten (`changed`, `skipped`, `new_values`). `uninstall()` löscht alle vier Tabellen.

### 6.7. Schlüssel und Übersetzungen

- `MASSFEATURESPRO_PLAN` - JSON des aktuellen Plans (Standard aus `MassfeatureproPlan::defaults()`, bei Deinstallation gelöscht).
- `MASSFEATURESPRO_SCHEMA` - gespeicherte Schemaversion (`2`, bei Deinstallation gelöscht).
- `update_massfeaturespro`, `updatev_massfeaturespro` - Zeitstempel und Version der Update-Prüfung (bei Deinstallation gelöscht).
- `mypresta_updates` - globaler Schalter für automatische Update-Hinweise (Standard `1`, bleibt bei Deinstallation erhalten).
- Übersetzungen liegen in `translations/{iso}.php` (im Paket `en.php` und `pl.php`). Texte laufen über `$this->l(...)` und `{l s='...' mod='massfeaturespro'}`; JavaScript-Texte stammen aus JSON-Attributen `data-i18n` in `MassfeatureproAdminBo`.

### 6.8. Erweiterung

Da im Front Office keine Templates gerendert werden, gibt es keine Theme-Dateien zu überschreiben. Back-Office-Templates liegen in `views/templates/admin/` und werden in `Massfeaturespro::renderTemplate()` direkt per Pfad mit Fallback auf `module:massfeaturespro/...` geladen.

## 7. Hilfe

Produktseite: [https://mypresta.eu/de/it-dienstleistungen/administration-von-shop-und-hosting/masseneditor-fur-produktmerkmale.html](https://mypresta.eu/de/it-dienstleistungen/administration-von-shop-und-hosting/masseneditor-fur-produktmerkmale.html)

Für technische Unterstützung melden Sie sich in Ihrem Kundenkonto auf [mypresta.eu](https://mypresta.eu) an, öffnen das Kontaktformular und wählen das Thema **Support for paid modules**. Für kostenpflichtige Module verlangt das Formular eine Anmeldung; anschließend wählen Sie dieses Modul direkt aus Ihrer Bestellhistorie aus.
