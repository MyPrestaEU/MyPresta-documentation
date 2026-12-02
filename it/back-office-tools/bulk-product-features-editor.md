---
title: Editor massivo delle caratteristiche prodotto - documentazione e manuale utente
sidebar:
  label: Editor massivo delle caratteristiche prodotto - documentazione e manuale utente
description: Manuale di configurazione e risoluzione dei problemi per negozi che hanno già installato Editor massivo delle caratteristiche prodotto.
---

> ⚠️ **Notice:** This is the documentazione ufficiale per il modulo PrestaShop.
> - 🛒 **Puoi trovare le specifiche commerciali complete, il changelog e le opzioni di acquisto sulla pagina ufficiale del prodotto su MyPresta.eu:** [Acquista il modulo Bulk Product Features Editor su MyPresta.eu](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Hub ufficiale della documentazione online:** [Leggi la documentazione interattiva su MyPresta.eu](https://mypresta.eu/docs/it/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Requisiti

Questo modulo funziona all'interno di PrestaShop e le permette di eseguire la modifica massiva delle caratteristiche prodotti senza strumenti esterni.

- PrestaShop 1.7.6.0 fino a PrestaShop 9. PrestaShop 1.7, PrestaShop 8 e PrestaShop 9 usano lo stesso pacchetto e le stesse schermate del back office.
- Versione PHP richiesta dalla versione di PrestaShop installata, con supporto JSON standard e l'estensione database usata da PrestaShop.
- cURL (oppure l'accesso remoto agli URL abilitato sul server) viene utilizzato solo nella scheda **Updates** per verificare la disponibilità di una nuova versione del modulo.
- Non è richiesto alcun altro modulo.
- Non sono richiesti account esterni né chiavi API.

I cataloghi estesi vengono elaborati in lotti AJAX sequenziali di 100 prodotti per richiesta, così un aggiornamento massivo su migliaia di schede tecniche termina senza superare i limiti di tempo di esecuzione PHP. Lasci aperta la pagina **Run** finché la barra di avanzamento non raggiunge il 100%.

## 2. Installazione

1. Nel back office apra **Moduli** e poi **Gestione moduli**.
2. Carichi il file ZIP del modulo e faccia clic su **Installa**.
3. Trovi il modulo in **Gestione moduli** e faccia clic su **Configura**. La pagina si apre sulla scheda **Operation**. La barra superiore mostra anche **Products**, **Run**, **History** e **Updates**.
4. Il modulo non aggiunge una voce dedicata nel menu sinistro di PrestaShop. Può sempre aprirlo da **Moduli**, **Gestione moduli**, **Configura**.
5. L'installazione non svuota la cache del negozio. Al termine di ogni esecuzione massiva o annullamento, il modulo svuota automaticamente la cache Smarty.

Per disabilitare temporaneamente il modulo, utilizzi l'opzione di disabilitazione in **Gestione moduli**. I set di opzioni salvati, i modelli di condizioni prodotto e la cronologia delle esecuzioni restano nel database e tornano operativi quando riabilita il modulo.

Per rimuovere il modulo, faccia clic su **Disinstalla** e confermi. La disinstallazione elimina la cronologia delle esecuzioni del modulo, i set di opzioni salvati, i modelli di condizioni e le impostazioni di configurazione. Le caratteristiche prodotto già salvate nel catalogo restano intatte su ogni prodotto. Una nuova installazione parte con cronologia ed elenchi di modelli vuoti.

## 3. Configurazione e lavoro quotidiano

Nota sulla lingua dell'interfaccia: gli screenshot riportati qui sotto provengono dal back office in inglese. Nel suo negozio le etichette di schede e pulsanti seguono la lingua attiva del back office di PrestaShop.

Il flusso di lavoro segue tre passaggi nel menu superiore, seguiti dalla cronologia:

1. In **Operation**, scelga le modifiche da applicare: aggiungere caratteristiche a più prodotti (oppure creare una nuova caratteristica multilingua), sostituire valori delle caratteristiche in massa o rimuovere caratteristiche complete, valori specifici o tutte le caratteristiche. Può combinare tutte e tre le azioni in un'unica esecuzione.
2. In **Products**, costruisca un albero di condizioni filtro prodotti per stabilire quali articoli modificare, oppure lasci l'albero vuoto per agire sull'intero catalogo del negozio.
3. In **Run**, controlli il riepilogo, esegua un'anteprima delle modifiche o verifichi un singolo prodotto senza scrivere nulla nel database, quindi avvii l'esecuzione a lotti.
4. In **History**, esamini le ultime 50 esecuzioni e faccia clic su **Undo** su qualsiasi esecuzione completata per annullare la modifica massiva e ripristinare i valori precedenti prodotto per prodotto.

Apra **Moduli**, **Gestione moduli**, trovi il modulo e faccia clic su **Configura**. La barra di testo sotto la navigazione del modulo descrive il passaggio attivo.

### 3.1. Operation

![Set di opzioni salvati](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

La scheda **Operation** consente di salvare modelli riutilizzabili di azioni e di scegliere una o più operazioni per l'esecuzione corrente. Quando vengono combinate più azioni nella stessa esecuzione, il modulo applica prima la rimozione, poi l'aggiunta e infine la sostituzione, così i valori appena aggiunti o sostituiti non vengono mai rimossi nello stesso passaggio.

![Riquadri delle azioni](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Faccia clic su un riquadro di azione (**Add features**, **Replace features**, **Remove features**) per selezionarlo. Il relativo pannello di impostazioni si apre subito sotto.

![Impostazioni di Add features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Crea nuova caratteristica](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Impostazioni di Replace features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Impostazioni di Remove features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Saved option sets** | Elenco vuoto | Elenca i set di azioni salvati con data di creazione e modifica. Usi **Load** per caricare il modulo, **Rename** per cambiare il nome interno, **Update** per salvare le impostazioni correnti in quel set oppure **Delete** per eliminarlo. |
| **Internal name** | Vuoto | Etichetta usata per salvare le azioni correnti come modello tramite **Save as template**. Visibile solo nel back office. |
| **Add features** | Non selezionato | Aggiunge i valori di caratteristiche scelti, oppure una nuova caratteristica multilingua con i relativi valori, ai prodotti corrispondenti. Usi **Add another entry** per combinare più blocchi con regole di conflitto indipendenti. |
| **Feature values** | Vuoto | Cerchi per nome della caratteristica o per valore per assegnare valori esistenti ai prodotti. I valori scelti compaiono sotto come etichette rimovibili. |
| **If the product already has this feature with another value** | Replace it with the new values | **Replace it with the new values** sovrascrive il valore esistente della caratteristica sul prodotto. **Keep its current value** lascia invariati i prodotti che possiedono già un valore. |
| **Add new feature** | Nascosto | Apre un blocco in cui inserire il nome della nuova caratteristica e uno o più valori in ogni lingua attiva del negozio. Ogni lingua lasciata vuota utilizza la lingua predefinita del negozio. Usi **Add new feature value** per aggiungere altri valori e **Remove new feature** per rimuovere il blocco. |
| **Replace features** | Non selezionato | Rimuove i valori scelti in **Values to take off** e assegna **New values to put on** in un unico passaggio. Supporta più voci tramite **Add another entry** e la creazione di una nuova caratteristica come destinazione della sostituzione. |
| **If the product does not have the values to take off** | Add the new values | **Add the new values** assegna i nuovi valori ai prodotti privi del valore precedente. **Do nothing** salta i prodotti che non hanno il valore precedente. |
| **Remove features** | Non selezionato | Rimuove caratteristiche intere, valori selezionati oppure tutte le caratteristiche dai prodotti corrispondenti. |
| **Remove all features from the products** | Non selezionato | Quando è selezionato, rimuove ogni caratteristica dai prodotti corrispondenti e i selettori **Whole features** e **Only these feature values** non vengono più applicati. |
| **Whole features** | Vuoto | Rimuove tutti i valori appartenenti alle caratteristiche selezionate dai prodotti corrispondenti. |
| **Only these feature values** | Vuoto | Rimuove soltanto i valori selezionati, lasciando intatti gli altri valori presenti sul prodotto. |
| **Save and continue** | Pulsante | Salva il passaggio Operation e passa direttamente a **Products** quando le impostazioni delle azioni sono complete. |

### 3.2. Products

![Condizioni filtro prodotti](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

La scheda **Products** determina quali prodotti ricevono le modifiche alle caratteristiche. Può combinare condizioni in gruppi annidati AND/OR fino a 6 livelli di profondità (fino a 200 condizioni in totale), trascinare gli elementi per riordinarli, controllare il riepilogo leggibile in **Products match when**, modificare la struttura grezza tramite **Edit as JSON** e salvare modelli riutilizzabili illimitati in **Condition templates**. Lasciando il costruttore vuoto viene selezionato ogni prodotto del negozio.

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Add condition** | Pulsante | Aggiunge una nuova riga di condizione al gruppo. Scelga un campo, un operatore e un valore. |
| **Add group** | Pulsante | Crea un gruppo annidato di condizioni combinabili con connettori **AND** oppure **OR**. |
| **Campi di condizione** | Price (tax excl.) | Supporta 11 campi: **Price (tax excl.)** (lt, lte, eq, gte, gt, neq, between), **Virtual product**, **Active product**, **Product feature** (has, not_has), **Feature value** (in, not_in), **Product tag** (has, not_has), **Product attribute** (in, not_in), **Categories** (in, not_in), **Manufacturers** (in, not_in), **Suppliers** (in, not_in) e **Selected products** (in, not_in). |
| **Products match when** | Nessuna condizione | Riepilogo in linguaggio naturale dell'intero albero delle condizioni per confermare la logica del filtro prima di modificare i prodotti. |
| **Edit as JSON** | Compresso | Apre un'area di testo con l'albero delle condizioni in formato JSON per copiare, incollare o ritoccare le regole mantenendo sincronizzata l'anteprima. |
| **Condition templates** | Elenco vuoto | Salvi un numero illimitato di set di condizioni usando **Template name** e **Save as template**. Ogni riga offre **Load**, **Rename**, **Update** e **Delete**. |
| **Only active products** | Attivo | Quando è attivo, i prodotti disabilitati sono sempre esclusi indipendentemente dall'albero delle condizioni. Lo disattivi per includere anche i prodotti inattivi. |
| **Save and continue** | Pulsante | Salva le condizioni prodotto e passa alla scheda **Run**. |

### 3.3. Run

![Anteprima in Run](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

La scheda **Run** riassume il piano salvato, controlla i requisiti di esecuzione, consente un'anteprima senza scrittura nel database, permette di verificare un singolo prodotto e avvia l'esecuzione a lotti.

![Verifica di un singolo prodotto](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Elemento | All'inizio | Cosa fa |
|---|---|---|
| **Summary** | Piano salvato | Elenca in ordine ogni azione salvata, il riepilogo delle condizioni prodotto e l'impostazione **Only active products**. |
| **Before you run** | 4 controlli | Conferma che le azioni siano complete, i prodotti configurati, almeno un prodotto corrispondente e nessuna altra esecuzione attiva. **Run** resta disabilitato finché tutti e quattro i controlli non sono verdi. |
| **Preview (dry run)** | Pulsante | Valuta tutti i prodotti corrispondenti senza scrivere nulla. Mostra i contatori **Matching products**, **Will be changed** e **Already right**, più una tabella con le differenze dei primi 10 prodotti. |
| **Check the result for a specific product** | Elenco vuoto | Cerchi un prodotto per nome o riferimento per vedere esattamente quali modifiche alle caratteristiche verrebbero applicate dalle azioni salvate. Qui le condizioni prodotto non vengono controllate e non viene salvato nulla. |
| **Run** | Pulsante | Apre una finestra di conferma con il riepilogo delle modifiche previste. Facendo clic su **Run now** inizia l'esecuzione a lotti (100 prodotti per richiesta) con barra di avanzamento in tempo reale, tempo trascorso e contatori di prodotti modificati e saltati. |

### 3.4. History

![Cronologia e annullamento](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

La scheda **History** elenca le ultime 50 esecuzioni dalla più recente alla più vecchia. Prima di modificare qualsiasi caratteristica nel negozio, il modulo salva nella cronologia i valori precedenti di ciascun prodotto. Se il salvataggio del registro di ripristino fallisce, non viene applicata alcuna modifica a quel lotto.

| Colonna / Azione | Cosa mostra o fa |
|---|---|
| **# / Date / Operation / Feature and value** | Identificativo dell'esecuzione, data e ora di avvio, tipo di operazione e riepilogo leggibile delle modifiche alle caratteristiche applicate. |
| **Products / Changed** | Totale dei prodotti corrispondenti e numero di prodotti realmente aggiornati (i prodotti che corrispondono già allo stato finale vengono saltati). |
| **Status** | Stato corrente dell'esecuzione: running, finished, failed, reverting o undone. |
| **Report** | Apre la scheda del rapporto in **Run** mostrando i contatori finali **Changed** e **Skipped** ed eventuali messaggi di errore. |
| **Undo** | Disponibile per esecuzioni completate o fallite che hanno registrato elementi modificati. Dopo la conferma, rimuove i valori aggiunti da quell'esecuzione e ripristina quelli sostituiti o rimossi lotto per lotto. Le modifiche manuali effettuate sui prodotti dopo l'esecuzione non vengono sovrascritte. |

### 3.5. Updates

![Aggiornamenti del modulo](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Manual Check** | Pulsante | Faccia clic su **Check Now** per verificare se è disponibile una versione più recente del modulo. |
| **Automatic Notifications** | Attivo | Attiva o disattiva i controlli periodici degli aggiornamenti nel back office. Faccia clic su **Save** per salvare le modifiche. |
| **Product Page** | Link | Apre la pagina del modulo. |

## 4. Negozio (front office)

Il modulo non registra alcun hook front office e non mostra blocchi o template personalizzati nel negozio. Le caratteristiche prodotto aggiornate vengono salvate direttamente nelle tabelle standard delle caratteristiche di PrestaShop, quindi le schede prodotto e i filtri di navigazione a faccette le mostrano subito dopo la fine di un'esecuzione. Non è incluso alcuno screenshot del front office perché il modulo non aggiunge una propria interfaccia lato negozio.

## 5. Risoluzione dei problemi

- **"The actions are not complete. Finish the Operation step."** - Nessun riquadro di azione è selezionato, oppure una voce attiva non ha valori scelti né un nome e valore validi per una nuova caratteristica. Apra **Operation**, completi la voce e faccia clic su **Save and continue**.
- **"No products match the conditions."** - L'albero dei filtri in **Products** (o l'interruttore **Only active products**) esclude ogni prodotto del negozio. Apra **Products**, semplifichi o modifichi le condizioni, verifichi **Products match when** e faccia clic su **Save and continue**.
- **"Another run is in progress. Wait until it finishes."** - Può essere eseguita una sola operazione massiva o un solo annullamento alla volta per proteggere l'integrità del catalogo. Attenda il completamento del lavoro attivo. Se una scheda del browser è stata chiusa a metà dell'esecuzione, il blocco si sblocca automaticamente dopo 15 minuti senza progressi e contrassegna l'esecuzione bloccata come fallita.
- **"Your session has expired. Reload the page and try again."** - Il token di sicurezza del back office è scaduto mentre la scheda restava aperta. Ricarichi la pagina di configurazione e ripeta l'azione.
- **"Could not save the undo information. Nothing was changed for this batch."** - La scrittura nella tabella degli elementi della cronologia non è riuscita, quindi il modulo si è fermato prima di modificare le caratteristiche prodotto. Verifichi i permessi del database e lo spazio libero su disco, poi riprovi.
- **"There are no features yet."** - Il catalogo del negozio non ha ancora caratteristiche definite. Faccia clic su **Open Features** per crearle nel catalogo PrestaShop oppure usi **Add new feature** dentro **Add features** per creare una caratteristica durante l'esecuzione.
- **Le caratteristiche aggiornate non compaiono subito nel negozio** - Il modulo svuota la cache Smarty al termine di ogni esecuzione, ma se il negozio usa una cache full-page esterna o un indice di ricerca a faccette, svuoti quella cache o ricostruisca l'indice di navigazione a faccette.

## 6. Per sviluppatori

### 6.1. Panoramica

- Classe principale: `Massfeaturespro` (`massfeaturespro.php`, 245 righe)
- Nome tecnico: `massfeaturespro`
- Versione: `1.0.0`
- Scheda: `administration`
- Autore: `MyPresta.eu`
- Compatibilità: `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Flusso dati: `MassfeatureproAdminBo` salva il JSON del piano attivo in `MASSFEATURESPRO_PLAN`; `MassfeatureproConditions` traduce l'albero delle condizioni in ID prodotto tramite SQL; `MassfeatureproEngine::evaluate()` calcola in memoria le differenze per prodotto (`remove` -> `add` -> `replace`); `MassfeatureproEngine::apply()` scrive prima gli snapshot di annullamento in `massfeaturespro_history_item` e poi aggiorna `feature_product`; `MassfeatureproHistory` gestisce i lotti AJAX di 100 prodotti in avanti e in annullamento.

### 6.2. File

- `massfeaturespro.php` - classe principale del modulo, installazione/disinstallazione, `ensureSchema()`, instradamento in `getContent()`.
- `classes/MassfeatureproAdminBo.php` - struttura del back office, 5 schede, generatore HelperForm, rendering dei template e cassetto di aiuto.
- `classes/MassfeatureproAjax.php` - dispatcher AJAX con verifica del token amministratore e 12 gestori `mfp_action`.
- `classes/MassfeatureproConditions.php` - sanitizzazione dell'albero delle condizioni, 11 definizioni di campi, generatore SQL e ricerca catalogo.
- `classes/MassfeatureproEngine.php` - valutatore di stato puro (`evaluate()`), scrittore a lotti (`apply()`), `preview()` e `checkProduct()`.
- `classes/MassfeatureproHistory.php` - ciclo di vita delle esecuzioni, blocco a esecuzione singola (`STALE_SECONDS = 900`), `forwardBatch()` e `revertBatch()`.
- `classes/MassfeatureproI18n.php` - helper di traduzione collegato all'istanza attiva del modulo.
- `classes/MassfeatureproPlan.php` - valori predefiniti del piano, parser POST (`operationsFromPost()`), validazione e riepiloghi leggibili.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - CRUD e HelperList per i modelli di condizioni salvati.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - CRUD e HelperList per i set salvati di opzioni di Operation.
- `lib/searchTool/searchTool.php` - provider di ricerca AJAX per prodotti, categorie, produttori, fornitori, caratteristiche e valori delle caratteristiche.
- `lib/UpdatesChecker.php` - helper `massfeaturesproUpdate` per il controllo degli aggiornamenti.
- `views/templates/admin/*.tpl` - template Smarty per il contenitore (`tabs.tpl`), 5 schede (`tab_*.tpl`), riquadri/pannelli azione (`op_*.tpl`) e costruttore condizioni (`conditionBuilder.tpl`).
- `views/js/*.js` e `views/css/*.css` - interazioni del back office, costruttore di condizioni, modelli di opzioni, verifica di un prodotto e stili.

### 6.3. Controller

Non è registrato alcun controller autonomo di amministrazione o front office. Tutte le schermate vengono eseguite tramite `AdminModules&configure=massfeaturespro`:

- Parametro scheda: `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Parametri post-salvataggio: `mfp_saved`, `mfp_report`.
- Endpoint AJAX: `ajax=1&mfp_action=<azione>` con `token` o `_token` obbligatorio (restituisce HTTP `403` se mancante, `400` per azione sconosciuta). Azioni supportate: `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Endpoint AJAX di ricerca: `ajax=1&searchType=<tipo>&q=<termine>` servito da `searchToolmassfeaturespro`.

### 6.4. Hook

Nessun hook viene registrato in `install()`. Il modulo non espone hook personalizzati e non sovrascrive `enable()` o `disable()`.

### 6.5. Override

Il modulo non contiene alcun override di classi o controller.

### 6.6. Database

| Tabella | Contenuto |
|---|---|
| `massfeaturespro_history` | Metadati di esecuzione: `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Registro di annullamento per prodotto e caratteristica: `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Alberi salvati delle condizioni prodotto: `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Set salvati di opzioni Operation: `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

`ensureSchema()` viene eseguito all'installazione e alla prima chiamata di `getContent()` ogni volta che `MASSFEATURESPRO_SCHEMA` differisce da `Massfeaturespro::SCHEMA_VERSION` (`2`), aggiungendo automaticamente le colonne mancanti (`changed`, `skipped`, `new_values`). `uninstall()` elimina tutte e quattro le tabelle.

### 6.7. Chiavi di configurazione e traduzioni

- `MASSFEATURESPRO_PLAN` - JSON del piano corrente di Operation e Products (valore iniziale da `MassfeatureproPlan::defaults()`, eliminata alla disinstallazione).
- `MASSFEATURESPRO_SCHEMA` - versione memorizzata dello schema (`2`, eliminata alla disinstallazione).
- `update_massfeaturespro`, `updatev_massfeaturespro` - timestamp e versione del controllo aggiornamenti (eliminate alla disinstallazione).
- `mypresta_updates` - flag globale delle notifiche automatiche di aggiornamento (predefinito `1`, mantenuto alla disinstallazione).
- Le traduzioni si trovano in `translations/{iso}.php` (fornito con `en.php` e `pl.php`). Le stringhe UI passano attraverso `$this->l(...)` e Smarty `{l s='...' mod='massfeaturespro'}`; le stringhe JavaScript vengono passate via attributi JSON `data-i18n` da `MassfeatureproAdminBo`.

### 6.8. Estensibilità

Poiché il modulo non genera template lato negozio, i temi non hanno file front office da sovrascrivere. I template del back office si trovano in `views/templates/admin/` e vengono caricati tramite percorso file in `Massfeaturespro::renderTemplate()` con fallback su `module:massfeaturespro/...`.

## 7. Aiuto

Pagina del prodotto: [https://mypresta.eu/it/servizi/amministrazione/editor-massivo-delle-caratteristiche-prodotto.html](https://mypresta.eu/it/servizi/amministrazione/editor-massivo-delle-caratteristiche-prodotto.html)

Se ha bisogno di assistenza tecnica, acceda al suo account cliente su [mypresta.eu](https://mypresta.eu), vada alla pagina dei contatti e scelga **Support for paid modules**. Il modulo di contatto richiede l'accesso per i moduli a pagamento, dopodiché potrà selezionare questo modulo direttamente dalla sua cronologia ordini.
