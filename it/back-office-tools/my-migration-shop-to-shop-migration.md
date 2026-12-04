---
title: My Migration - documentazione e manuale utente del modulo di migrazione PrestaShop
sidebar:
  label: My Migration - documentazione e manuale utente del modulo di migrazione PrestaShop
description: Manuale di configurazione e risoluzione dei problemi per i negozi che hanno già My Migration e trasferiscono dati da un negozio PrestaShop a un altro.
---

> ⚠️ **Notice:** This is the documentazione ufficiale per il modulo PrestaShop.
> - 🛒 **Puoi trovare le specifiche commerciali complete, il changelog e le opzioni di acquisto sulla pagina ufficiale del prodotto su MyPresta.eu:** [Acquista il modulo My Migration - shop to shop migration su MyPresta.eu](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Hub ufficiale della documentazione online:** [Leggi la documentazione interattiva su MyPresta.eu](https://mypresta.eu/docs/it/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Requisiti

My Migration si installa su due negozi: il vecchio negozio da cui prende i dati e il nuovo negozio in cui li trasferisce.

- Da PrestaShop 1.7.0.0 a PrestaShop 9. I due negozi possono avere versioni diverse, per esempio 1.7 nel vecchio e 9 nel nuovo.
- PHP 7.0 o superiore e almeno la versione di PHP richiesta dalla sua versione di PrestaShop.
- cURL sul server del nuovo negozio. Senza cURL il modulo legge il vecchio negozio con la lettura di indirizzi di PHP (`allow_url_fopen`). Se mancano entrambi, l'importazione è bloccata.
- L'estensione Zip serve per creare, caricare e scaricare i pacchetti, per installare i plugin e per scaricare un backup in un unico zip. La connessione diretta tra i negozi funziona senza Zip.
- Si consigliano un limite di memoria PHP di 256M o più e un tempo massimo di esecuzione di almeno 30 secondi.
- La stessa versione di My Migration su entrambi i negozi. Una versione diversa compare come avviso prima dell'importazione.
- Non serve nessun altro modulo.
- Se i server non riescono a raggiungersi, i dati passano tramite un file pacchetto che lei scarica nel vecchio negozio e carica nel nuovo.

L'importazione procede in piccoli lotti, quindi un catalogo grande non si scontra con il limite di tempo di PHP. Dura di più quando ci sono molti prodotti, immagini e ordini. Immagini e file vengono inviati in lotti più piccoli dei record. Il nuovo negozio ha bisogno di spazio libero su disco per le immagini e i file del vecchio. Il controllo preliminare confronta lo spazio libero con la dimensione dei dati da trasferire.

## 2. Installazione

1. Su entrambi i negozi apra **Moduli** e poi **Gestione moduli**.
2. Carichi lo zip del modulo e faccia clic su **Installa**.
3. Faccia clic su **Configura** accanto a **My Migration**. La prima pagina chiede il ruolo del negozio.

My Migration non aggiunge voci al menu di sinistra. Tutto il lavoro si svolge nella pagina di configurazione. L'installazione non svuota la cache del negozio.

![Scelta del ruolo](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

Per disattivare il modulo usi l'interruttore in **Gestione moduli**. Mentre è disattivato, i reindirizzamenti 301 creati da un'importazione non funzionano, e i clienti e i dipendenti che hanno ancora una password del vecchio negozio non possono accedere.

Per rimuoverlo faccia clic su **Disinstalla** e confermi. La disinstallazione cancella il ruolo, la connessione, le mappature, la cronologia delle importazioni, i dati di ripristino, i reindirizzamenti 301 e le impostazioni dei plugin. L'indirizzo di lettura del vecchio negozio smette di funzionare perché il suo token viene eliminato. I dati già importati restano nel negozio. Backup, pacchetti, pacchetti caricati e plugin installati restano sul server. Anche le regole di trasformazione e l'impostazione del controllo aggiornamenti vengono conservate. Dopo una nuova installazione il modulo parte senza ruolo e con la cronologia vuota. Le importazioni precedenti non si possono più ripristinare.

## 3. Configurazione e lavoro nel back office

Gli screenshot provengono da un back office in inglese. Nel testo trova le etichette che vede nel back office in italiano.

Una migrazione porta sempre i dati dal negozio A (origine) al negozio B (destinazione). Il processo completo è questo:

1. Su entrambi i negozi apra **Configura** e scelga il ruolo. Il vecchio negozio è **Questo negozio è l'origine**, il nuovo è **Questo negozio è la destinazione**.
2. Nel negozio di origine apra **Connessione**, attivi **API di lettura**, faccia clic su **Salva** e copi l'**Indirizzo di lettura**.
3. Nel negozio di destinazione apra **Connessione**, incolli l'indirizzo e faccia clic su **Connetti**. Se i negozi non si vedono, crei un pacchetto nel negozio di origine in **Esporta pacchetto**, lo scarichi e lo carichi nel negozio di destinazione in **Oppure usa un file pacchetto**.
4. Nel negozio di destinazione apra **Mappatura**. Decida solo su ciò che non è stato abbinato automaticamente: lingue, valute e negozi.
5. Facoltativo: apra **Regole** e aggiunga modifiche da applicare durante l'importazione, per esempio la moltiplicazione dei prezzi.
6. Apra **Ambito**. Scelga i dati, i filtri e le opzioni. Faccia clic prima su **Esegui simulazione**. Mostra cosa succederebbe e non cambia nulla.
7. Faccia clic su **Avvia importazione**. La scheda **Importa** mostra l'avanzamento. La tenga aperta fino alla fine del lavoro.
8. Controlli il report e gli errori. Riprovi i record non riusciti. Se qualcosa è andato storto, ripristini l'importazione da **Importa** o **Cronologia**.
9. Al termine disattivi l'**API di lettura** nel negozio di origine.

Il negozio di origine non viene mai modificato. Solo il negozio di destinazione scrive dati. Il processo si conclude con i dati nel negozio di destinazione, un report in **Cronologia** e, se lascia attivo **Crea reindirizzamenti 301**, reindirizzamenti dai vecchi indirizzi alle nuove pagine.

### 3.1 Ruolo del negozio

Apra **Moduli**, **Gestione moduli**, **My Migration**, **Configura**. Finché non c'è un ruolo, la barra in alto mostra **Ruolo** con **Selezionato: Non selezionato** e la pagina mostra due schede.

| Opzione | All'inizio | Cosa fa |
|---|---|---|
| **Questo negozio è l'origine** | non scelta | Il negozio DA CUI si trasferisce. Il modulo pubblica un indirizzo privato di sola lettura, protetto da un token segreto. Tramite questo indirizzo il negozio di destinazione legge catalogo, clienti, ordini, impostazioni e file (immagini dei prodotti, allegati, loghi). In questo negozio nulla viene eliminato, modificato o bloccato. La scelga nel negozio attuale (vecchio) quando deve continuare a funzionare senza modifiche durante la migrazione. |
| **Questo negozio è la destinazione** | non scelta | Il negozio IN CUI si trasferisce. Raccoglie dati e file e li salva qui. Lei incolla l'indirizzo del negozio di origine e il modulo verifica la connessione. Lingue, valute, negozi, corrieri e stati vengono abbinati a quelli già esistenti, quindi nulla viene duplicato. Lei sceglie cosa trasferire, fino ai singoli tipi di dati, e avvia l'importazione. Procede in piccoli lotti e si può mettere in pausa, riprendere e ripristinare. |

Faccia clic su **Salva ruolo**. La pagina mostra **Ruolo salvato.** e apre la scheda **Istruzioni**. Se fa clic su **Salva ruolo** senza scegliere una scheda, compare **Scegli se questo negozio è l'origine o la destinazione.**

Sotto le schede, il riquadro **Come funziona una migrazione** mostra i quattro passi: installare il modulo su entrambi i negozi, connettere, abbinare e scegliere l'ambito, importare.

Per cambiare ruolo in seguito, faccia clic sul riquadro **Ruolo** nella barra in alto. Il modulo chiede **Cambiare il ruolo cancella la connessione salvata. Continuare?** Il cambio di ruolo cancella la connessione e la mappatura salvate. I dati già importati restano.

### 3.2 Barra in alto e aiuto

La barra in alto mostra il nome del modulo, il riquadro **Ruolo** e le schede del ruolo scelto. **Aggiornamenti** è sempre a destra. Nel negozio di destinazione, un punto verde accanto a **Connessione**, **Mappatura** e **Importa** indica che il passo è completato.

Ogni scheda ha il pulsante **Aiuto** in basso a destra. Apre un pannello con le sezioni **Cosa fa questa pagina** e **Cosa configurare** per la scheda aperta. La riga sotto la barra descrive la scheda in una frase.

### 3.3 Negozio di origine: Istruzioni

![Istruzioni nel negozio di origine](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

La **Lista di controllo per il negozio di origine** mostra lo stato di ogni passo: **Ruolo selezionato: origine**, **Attiva l'API di lettura** (con **L'API è attiva** quando è fatto), **Copia l'indirizzo di lettura**, **Opzionale: condividi la chiave delle password** e **Passa al negozio di destinazione**. Il pulsante **Apri Connessione** porta al passo successivo.

Più sotto la pagina spiega cosa viene trasferito, cosa fare prima di iniziare, gli strumenti aggiuntivi, cosa non viene trasferito, come funziona il ripristino e cosa fare dopo l'importazione. Gli stessi argomenti sono descritti nei capitoli da 3.7 a 3.13 di questo manuale.

### 3.4 Negozio di origine: Connessione

![Connessione nel negozio di origine](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

Questo modulo decide se il negozio di destinazione può leggere i dati di questo negozio.

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **API di lettura** | No | Consente al negozio di destinazione di leggere i dati di questo negozio. La disattivi al termine della migrazione. Finché è disattivata, il negozio di destinazione non può connettersi né proseguire un'importazione. |
| **Condividi la chiave delle password** | No | Il negozio di destinazione verifica le vecchie password con questa chiave, così clienti e dipendenti mantengono le loro password. La attivi se gli account devono funzionare con la vecchia password. Se è disattivata, nel nuovo negozio clienti e dipendenti devono usare il recupero della password. |
| **Indirizzo di lettura** | compilato dopo l'installazione | L'indirizzo da incollare nel negozio di destinazione. **Copia** lo mette negli appunti. Contiene un token segreto. Lo condivida solo con il negozio di destinazione. |
| **Rinnova indirizzo** | un pulsante | Crea un nuovo token. Il vecchio indirizzo smette subito di funzionare. La pagina mostra **Indirizzo rinnovato. Copialo di nuovo.** Incolli il nuovo indirizzo nel negozio di destinazione. |

Faccia clic su **Salva**. La pagina mostra **Impostazioni salvate.** Se il negozio di origine è in modalità manutenzione, aggiunga l'IP del server di destinazione in **Parametri negozio**, **Generale**, **Manutenzione**.

### 3.5 Negozio di origine: Esporta pacchetto

![Esporta pacchetto](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Usi un pacchetto quando il server di destinazione non riesce a raggiungere il negozio di origine, per esempio un negozio su un computer locale o dietro un firewall. Un pacchetto è uno zip con i dati e i file di questo negozio. Viene scritto a piccoli passi, quindi funziona anche con negozi grandi.

**Dati da trasferire** funziona come nella scheda **Ambito** del negozio di destinazione (capitolo 3.11): **Intero negozio**, gruppi e **Dettagli** con i singoli tipi di dati. Anche i **Filtri di esportazione** sono gli stessi. Lingue e valute sono sempre incluse.

Faccia clic su **Crea pacchetto**. La pagina mostra **Il pacchetto è in fase di creazione.** e una barra di avanzamento. Tenga la pagina aperta finché non compare **Il pacchetto è pronto**.

![Pacchetto pronto](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Elemento | Cosa fa |
|---|---|
| **Scarica** | Scarica lo zip. Lo carichi nel negozio di destinazione in **Connessione**, **Oppure usa un file pacchetto**. |
| **Pacchetti** | Tutti i pacchetti creati, con **Data**, **Stato**, **Record** e **Dimensione**. |
| **Apri** | Mostra l'avanzamento o il risultato di quel pacchetto. |
| **Elimina** | Dopo la domanda **Eliminare il pacchetto?** cancella i file del pacchetto dal server. |

Se manca l'estensione Zip, il modulo lascia il pacchetto come cartella sul server e mostra **Il pacchetto è una cartella**. Copi quella cartella sul server di destinazione (per esempio via FTP) e indichi il suo percorso nel negozio di destinazione.

Se fa clic su **Crea pacchetto** senza dati scelti, compare **Seleziona almeno un tipo di dati da trasferire.**

### 3.6 Negozio di origine: Plugin

![Plugin](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

Un plugin aggiunge dati che PrestaShop non ha di serie, per esempio i dati di un modulo di terze parti. Lo stesso plugin deve essere installato e attivo su entrambi i negozi.

| Elemento | Cosa fa |
|---|---|
| **Carica un plugin (.zip)** | Installa un plugin da uno zip. Il modulo avvisa prima che un plugin è codice PHP eseguito con gli stessi permessi del negozio. Installi solo plugin di MyPresta.eu o di uno sviluppatore di fiducia e faccia prima un backup. |
| **Controlla il catalogo dei plugin** | Scarica l'elenco dei plugin di MyPresta.eu. I plugin installabili compaiono in **Disponibile per l'installazione** con il pulsante **Installa**. Una versione più recente mostra **Aggiorna**. Prima del primo controllo compare **Il catalogo non è ancora stato controllato.** |
| **Trasferimento attivo** / **Trasferimento disattivo** | Attiva o disattiva i dati del plugin. Nel negozio di origine significa esportarli, in quello di destinazione importarli. |
| **Impostazioni del plugin** | Apre le impostazioni del plugin, se ne ha. Altrimenti mostra **Questo plugin non ha impostazioni.** |
| **Disinstalla il plugin** | Cancella i file del plugin dal server. I dati salvati dalle importazioni precedenti restano nel negozio, ma questo plugin non può più essere usato per ripristinarli. |

Tutti i pulsanti funzionano senza ricaricare la pagina. Il riquadro **Hai bisogno di migrare un set di dati non standard?** porta a **Contattaci** quando le serve un plugin per i suoi dati.

### 3.7 Negozio di destinazione: Istruzioni

![Istruzioni nel negozio di destinazione](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

La **Lista di controllo per il negozio di destinazione** mostra **Ruolo selezionato: destinazione**, **Connettiti all'origine**, **Abbina lingue, valute e negozi**, **Scegli l'ambito e le opzioni** e **Avvia l'importazione**. Ogni passo ha un pulsante che apre la sua scheda. Verde significa completato.

La pagina spiega inoltre:

- **Cosa viene trasferito**: i file viaggiano con i loro record: immagini e miniature dei prodotti, allegati, file dei prodotti virtuali, immagini di categorie, marchi, fornitori e punti vendita, immagini CMS, file di personalizzazione e file del servizio clienti.
- **Prima di iniziare**: backup completo del negozio di destinazione, la stessa versione del modulo su entrambi i negozi, il server di destinazione deve raggiungere l'origine e serve spazio su disco.
- **Non trasferito**: temi, file dei moduli e dati di altri moduli (salvo che li gestisca un plugin), segreti della configurazione (password SMTP e di pagamento, chiavi API, domini del negozio). Le password di clienti e dipendenti vengono trasferite. Un cliente la cui e-mail esiste già nella destinazione viene saltato, non sostituito.
- **Dopo l'importazione**: controlli gli errori e riprovi i record non riusciti, svuoti la cache, ricostruisca l'indice di ricerca, rigeneri le miniature se ha cambiato le dimensioni delle immagini, scarichi il file dei reindirizzamenti e disattivi l'API dell'origine.

### 3.8 Negozio di destinazione: Connessione

![Connessione nel negozio di destinazione](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

La sezione **Negozio di origine** collega questo negozio all'origine.

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Indirizzo sorgente** | vuoto | Incolli l'indirizzo copiato nel negozio di origine (scheda **Connessione**). Deve iniziare con http:// o https://. |
| **Verifica il certificato SSL** | Sì | Lo lasci attivo. Lo disattivi solo se l'origine ha un certificato autofirmato o scaduto e lei si fida della connessione. |

Faccia clic su **Connetti**. Il modulo legge il riepilogo dell'origine: versione di PrestaShop, lingue, valute, negozi e numero di record. La pagina mostra **Connesso.** e un riquadro verde con il nome del negozio, la versione di PrestaShop e **I dati sono pronti per essere importati.** Prima della prima connessione il riquadro mostra **Non connesso**.

La sezione **Oppure usa un file pacchetto** è la seconda strada:

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **File pacchetto (zip)** | vuoto | Lo zip creato nel negozio di origine in **Esporta pacchetto**. I file grandi vengono inviati a pezzi, quindi il limite di caricamento di PHP non conta. A caricamento finito compare **Caricato. Premi Usa questo pacchetto.** |
| **Percorso sul server** | vuoto | Al posto del caricamento: il percorso completo di uno zip di pacchetto o di una cartella di pacchetto estratta che lei ha messo su questo server (per esempio via FTP). |

Faccia clic su **Usa questo pacchetto**. La pagina mostra **Connesso.** Da questo momento il pacchetto è l'origine dell'importazione.

### 3.9 Negozio di destinazione: Mappatura

![Mappatura](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

La mappatura abbina lingue, valute e negozi dell'origine a quelli già presenti qui, così l'importazione non crea duplicati. Gli elementi con lo stesso codice ISO vengono abbinati automaticamente e non compaiono nell'elenco. Quando tutto è abbinato, la pagina mostra **Tutto è abbinato**.

Ciò che non è stato possibile abbinare compare nel modulo **Elementi da abbinare**:

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Lingue** | **Crea** | Scelga una lingua esistente di questo negozio o **Crea** per aggiungerla durante l'importazione. |
| **Valute** | **Crea** | Scelga una valuta esistente o **Crea** per aggiungerla. |
| **Negozi**, **Metodo** | **Collega a un negozio esistente** | **Collega a un negozio esistente** scrive i dati del negozio di origine nel negozio scelto in **Negozio di destinazione**. **Crea un nuovo negozio** aggiunge un nuovo negozio durante l'importazione. |
| **Dominio**, **Dominio SSL**, **Percorso** | vuoto | Solo con **Crea un nuovo negozio**. Inserisca il dominio solo quando crea un nuovo negozio. |

Faccia clic su **Salva**. La pagina mostra **Mappatura salvata.** e apre **Ambito**.

**Tutte le mappature** mostra ogni coppia di lingue, valute, negozi, gruppi di clienti, stati degli ordini, corrieri, gruppi di regole fiscali e profili dei dipendenti. **Abbinati** significa che viene usato un elemento esistente di questo negozio. **Verrà creato** significa che l'elemento viene aggiunto durante l'importazione.

**Corrispondenze salvate** è la memoria del modulo. Ricorda quale record dell'origine corrisponde a quale record di questo negozio. Così evita duplicati e mantiene i collegamenti, per esempio un ordine resta legato al suo cliente.

| Pulsante | Cosa fa |
|---|---|
| **Cancella le corrispondenze con i record esistenti** | Dimentica le corrispondenze con i record che esistevano già qui. I record creati dalle importazioni precedenti e il loro ripristino non vengono toccati. L'importazione successiva li abbina di nuovo. Lo usi quando manca un record o un'importazione ne ha saltato uno per errore. |
| **Cancella tutte le corrispondenze salvate** | Dimentica tutte le corrispondenze di questa origine, anche con i record creati dalle importazioni precedenti. Quelle importazioni non si possono più ripristinare e la successiva aggiunge di nuovo i record, quindi possono nascere duplicati. Lo usi solo per ricominciare da zero. |

Dopo entrambi i pulsanti la pagina mostra **Abbinamenti salvati cancellati.**

La sezione **Profili senza permessi** compare quando alcuni profili dei dipendenti di questo negozio non hanno permessi, per esempio dopo un ripristino precedente. I loro dipendenti non possono entrare nel back office. **Copia i permessi dall'origine** copia i permessi dei profili corrispondenti dell'origine in questi profili vuoti. I profili che hanno già permessi e il profilo amministratore non cambiano. La pagina indica a quanti profili sono stati copiati i permessi.

### 3.10 Negozio di destinazione: Regole

![Regole](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Le regole cambiano i valori durante l'importazione. Si applicano a ogni record subito prima che venga salvato in questo negozio, nell'ordine dell'elenco.

Faccia clic su **Aggiungi una regola** e compili la voce:

| Campo | All'inizio | Cosa fa |
|---|---|---|
| casella | selezionata | La regola viene applicata. La deselezioni per tenere la regola senza applicarla. |
| **Tipo di dati** | - | Quali dati cambia la regola, per esempio prodotti o clienti. |
| **Si applica a** | **Colonna** | **Colonna** cambia un campo del record. **Testo tradotto** cambia un testo in tutte le lingue, per esempio il nome di un prodotto. |
| **Campo** | vuoto | Il nome del campo. L'elenco suggerisce i campi di questo negozio per il tipo di dati scelto. |
| **Operazione** | **Imposta su** | Cosa fare con il valore. |
| **Valore** | vuoto | Il valore dell'operazione. |

| Operazione | Valore | Effetto |
|---|---|---|
| **Imposta su** | **Nuovo valore** | Sostituisce il valore con quello che lei inserisce. |
| **Sostituisci testo** | **Trova**, **Sostituisci con** | Sostituisce una parte di testo. |
| **Aggiungi prima** | **Testo** | Aggiunge testo all'inizio, per esempio un prefisso del riferimento. |
| **Aggiungi dopo** | **Testo** | Aggiunge testo alla fine. |
| **Moltiplica per** | **Fattore, es. 1.23** | Moltiplica un numero, per esempio un prezzo. |
| **Arrotonda** | **Decimali, es. 2** | Arrotonda un numero. |
| **Cambia valore** | **vecchio=nuovo; vecchio2=nuovo2** | Sostituisce i valori indicati con altri. |
| **Salta il record se corrisponde** | **Espressione regolare** | Non importa un record il cui valore corrisponde. Queste regole guardano i valori originali. |

Faccia clic su **Salva regole**. La pagina mostra **Regole salvate.** L'icona del cestino elimina una regola. **Esporta regole** salva le regole in un file e **Importa regole** legge quel file in un altro negozio. Un file senza regole mostra **Questo file non contiene regole.** Una simulazione mostra esempi di cosa cambia ogni regola.

### 3.11 Negozio di destinazione: Ambito

La scheda **Ambito** decide cosa trasferire e avvia l'importazione. Senza connessione mostra **Connetti prima il negozio di origine.**

#### 3.11.1 Controlli prima dell'importazione

![Controlli e dati da trasferire](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Controlli prima dell'importazione** verifica questo server e l'origine: versione di PHP, limite di memoria, tempo massimo di esecuzione, cURL, Zip, permessi di scrittura delle cartelle (img, upload, download e cartella dati del modulo), spazio libero rispetto ai dati da trasferire, modalità strict del database, versioni di PrestaShop, versione del modulo nell'origine, plugin nell'origine e tempo di risposta dell'origine. Un segno verde va bene, uno giallo è un avviso, uno rosso blocca l'importazione. **Controlla di nuovo** ripete la verifica. Un controllo non superato blocca l'importazione. Può comunque eseguire una simulazione.

#### 3.11.2 Dati da trasferire

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Intero negozio** | No | Tutti i dati del negozio. Lo disattivi per scegliere i gruppi. |
| **Catalogo** | No | Prodotti, categorie, marchi, caratteristiche, attributi e immagini. |
| **Magazzini** | No | Giacenze, magazzini, ubicazioni e ordini ai fornitori. |
| **Spedizione** | No | Corrieri, zone, paesi e tasse. |
| **CMS** | No | Categorie di contenuto, pagine e loro immagini. |
| **Clienti** | No | Account, gruppi e indirizzi. |
| **Regole carrello e prezzi** | No | Buoni sconto, prezzi specifici e sconti di gruppo. |
| **Personalizzazione** | No | Campi di personalizzazione dei prodotti e dati inseriti dai clienti. |
| **Ordini** | No | Ordini, stati, note di credito e resi. |
| **Dipendenti** | No | Account del back office e profili dei permessi. |
| **Multinegozio** | No | Gruppi di negozi, negozi e loro URL. |
| **Impostazioni** | No | Configurazione, SEO, contatti, moduli e webservice. |
| **Moduli** | No | Dati di altri moduli installati su entrambi i negozi: iscritti alla newsletter, recensioni dei prodotti e liste dei desideri. |
| **Funzionalità non predefinite** | No | Dati aggiunti dai plugin. Lo stesso plugin deve essere nel negozio di origine. Il gruppo compare quando un plugin è attivo. |

**Dettagli** apre un gruppo per selezionare i singoli tipi di dati. **Tipi di dati selezionati:** conta quelli selezionati. Lingue e valute vengono sempre trasferite. I tipi richiesti da un altro tipo scelto vengono aggiunti automaticamente. I gruppi segnati **Incluso** sono richiesti da **Ordini**: un ordine rimanda al suo cliente, agli indirizzi, ai prodotti, ai corrieri e ai campi di personalizzazione, quindi questi gruppi restano bloccati finché **Ordini** è attivo. Disattivi **Ordini** per sceglierli liberamente. Se non è selezionato nulla, compare **Seleziona almeno un tipo di dati da trasferire.**

#### 3.11.3 Impostazioni di un gruppo

L'icona dell'ingranaggio accanto a un gruppo apre **Impostazioni di questo ambito**. Queste opzioni cambiano il modo in cui vengono importati determinati tipi di dati:

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Importa come inattivo** | No | Prodotti, categorie, pagine CMS, regole carrello, corrieri e account di clienti e dipendenti vengono creati disattivati, così può controllarli prima che siano visibili o utilizzabili. |
| **Password** | **Mantieni le vecchie password** | Clienti e dipendenti. **Mantieni le vecchie password** conserva gli hash, e le vecchie password funzionano se la chiave è condivisa. **Forza il ripristino della password** blocca le vecchie e ognuno deve recuperare la propria password. |
| **Quando l'e-mail esiste già qui** | **Segnala un errore e non sostituirlo** | Clienti e dipendenti. **Abbinalo all'account esistente** collega l'account dell'origine all'account di questo negozio. **Saltalo silenziosamente** lo salta senza errore. |
| **Consenso a newsletter e offerte** | **Mantieni il consenso** | **Azzera il consenso** lo elimina e i clienti devono acconsentire di nuovo (GDPR). |
| **Prefisso e-mail** | vuoto | Viene aggiunto davanti a ogni nuova e-mail cliente, per esempio "test-" in un negozio di prova, così nessuna persona reale riceve messaggi. Lo lasci vuoto per mantenere le e-mail. |
| **Salta gli indirizzi eliminati** | Sì | Gli indirizzi eliminati dal cliente o dal negozio (rimasti nel database solo per i vecchi ordini) non vengono importati. |
| **Salta i prodotti senza riferimento** | No | I prodotti con il riferimento vuoto non vengono importati. |
| **Solo l'immagine di copertina** | No | Viene importata solo la copertina di ogni prodotto. Più veloce e più leggero. |
| **Salta i prezzi scaduti** | Sì | I prezzi specifici la cui data di fine è passata non vengono importati. |
| **Quantità** | **Importa le quantità** | **Imposta tutte le quantità a zero** crea le giacenze a zero. |
| **Collega sotto l'ID categoria** | vuoto | Le categorie che nell'origine stanno direttamente sotto Home vengono messe sotto questa categoria. Lo lasci vuoto per metterle sotto Home. |
| **Salta le regole carrello scadute** | Sì | Le regole carrello la cui data di fine è passata non vengono importate. |
| **Quando il riferimento ordine è già occupato** | **Segnala un errore e salta l'ordine** | **Importalo con un riferimento modificato** importa l'ordine con un altro riferimento. |
| **Crea i record mancanti** | Sì | Zone, paesi, province e tasse. Se disattivato, vengono abbinati solo i record che esistono già qui. Non viene creato nulla di nuovo e la configurazione di questo negozio non cambia. |
| **Non importare i profili SuperAdmin** | Sì | Il profilo SuperAdmin dell'origine viene abbinato al SuperAdmin di questo negozio. Non viene mai creato, modificato o sovrascritto. |
| **Non importare i dipendenti SuperAdmin** | Sì | Gli account con profilo SuperAdmin nell'origine vengono saltati, così nessun amministratore viene sostituito o aggiunto per errore. Il dipendente che esegue l'importazione non cambia mai. |
| **Non sovrascrivere mai queste impostazioni** | elenco delle impostazioni protette | Un nome per riga, * significa qualsiasi testo. L'importazione non cambia mai queste impostazioni: server di posta, e-mail del negozio, lingua, valuta e paese predefiniti, chiavi di pagamento e API. |

Le opzioni segnate **Protezione** proteggono account e impostazioni di questo negozio. Quando ne disattiva una, il modulo chiede **Disattivare questa protezione?** Faccia clic su **Disattiva** solo se conosce l'effetto e ha un backup.

#### 3.11.4 Funzionalità non predefinite

![Plugin nella scheda Ambito](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

Questo riquadro elenca i plugin di questo negozio e il loro stato nel negozio di origine, per esempio **Negozio di origine: il plugin è installato**, **Negozio di origine: un'altra versione del plugin** oppure **Negozio di origine: il plugin NON è installato o non è attivo, quindi non c'è nulla da importare.** I pulsanti funzionano come nella scheda **Plugin** (capitolo 3.6). Quando attiva un plugin che l'origine non ha, il modulo chiede prima. Può scegliere **Attiva comunque**, ma non viene trasferito nulla finché il negozio di origine non ha il plugin.

#### 3.11.5 Filtri di esportazione

![Filtri di esportazione](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

I filtri si applicano nel negozio di origine, quindi vengono inviati solo i record corrispondenti e i loro file. Un campo vuoto non filtra.

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Ordini dal** | vuoto | Solo gli ordini effettuati in quel giorno o dopo. Vengono saltati anche note di credito, resi, conversazioni del servizio clienti e movimenti di magazzino di altri ordini. |
| **Ordini fino al** | vuoto | Solo gli ordini effettuati in quel giorno o prima. |
| **Solo prodotti attivi** | No | Salta i prodotti disattivati con le loro combinazioni, immagini, file e prezzi. |
| **Prodotti modificati dal** | vuoto | Solo i prodotti modificati in quel giorno o dopo. |
| **Solo categorie del negozio di origine** | nessuna | Vengono importati solo i prodotti assegnati alle categorie selezionate del negozio di origine, con immagini, combinazioni e prezzi. Le sottocategorie sono incluse automaticamente. Ordini e carrelli che rimandano a prodotti saltati vengono importati senza quel collegamento. Usi **Cerca categorie**, **Espandi tutto**, **Comprimi tutto** e **Cancella**. Lo lasci vuoto per tutte le categorie. |

#### 3.11.6 Opzioni dell'importazione

![Opzioni dell'importazione](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

Il riquadro **Come funziona il ripristino** ricorda cosa un ripristino può e non può annullare (capitolo 3.12).

| Campo | All'inizio | Cosa fa |
|---|---|---|
| **Importa solo elementi mancanti** | No | Aggiunge solo ciò che non esiste ancora in questo negozio. Ciò che c'è già (stesso riferimento, nome, e-mail o numero d'ordine) viene abbinato e lasciato com'è, così come le sue immagini, combinazioni e indirizzi. In questa modalità **Sovrascrivi i record esistenti** viene ignorato. |
| **Crea reindirizzamenti 301** | Sì | I vecchi indirizzi di prodotti, categorie, pagine CMS, marchi e fornitori del negozio di origine reindirizzano ai nuovi indirizzi di questo negozio, così motori di ricerca e vecchi link continuano a funzionare. Vengono creati alla fine dell'importazione e un ripristino li elimina. |
| **Esegui prima il backup** | Sì | Prima del primo record, le tabelle che l'importazione toccherà vengono salvate in un file e viene messa da parte una copia di ogni file sovrascritto. Un ripristino rimette i file al loro posto e il backup si scarica in **Cronologia**. Nei negozi grandi aggiunge tempo e spazio su disco. Un backup completo dell'intero negozio resta la scelta più sicura. |
| **Salta gli ID già esistenti** | No | Per ogni elemento l'importazione controlla se questo negozio ne ha già uno con lo stesso ID. Se sì, non viene importato e quello esistente lo sostituisce nei collegamenti. Utile se trasferisce i dati in più passaggi e vuole mantenere la numerazione. |
| **Mantieni gli ID originali** | No | Mantiene gli ID del negozio di origine (prodotti, clienti, ordini, categorie ecc.), per esempio quando sposta un negozio in cui la numerazione conta. Funziona meglio su un negozio vuoto. Se un ID è occupato, il record riceve un nuovo ID e l'importazione lo annota. Lingue, valute, negozi, le categorie radice e home e gli elementi abbinati mantengono gli ID di questo negozio. |
| **Sovrascrivi i record esistenti** | No | Disattivato: i record già esistenti vengono mantenuti e saltati. Attivato: vengono sostituiti con i dati dell'origine. Un ripristino riporta i valori precedenti, ma non i file sovrascritti. |
| **Dimensione del batch** | 20 record | Record per richiesta (1-100). La riduca su un server lento. Immagini e file usano sempre lotti più piccoli. |

**Esegui simulazione** mostra cosa verrebbe creato, abbinato, saltato o in conflitto, senza cambiare nulla. **Avvia importazione** avvia l'importazione reale e apre la scheda **Importa**. Se un controllo non è riuscito, compare **Alcuni controlli non sono riusciti. Correggili (vedi i controlli sopra le opzioni) o esegui prima una simulazione.**

### 3.12 Negozio di destinazione: Importa

![Importazione e report](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

La scheda **Importa** mostra il lavoro: **Simulazione** o **Importa**, lo stato, la barra di avanzamento e il **Piano di importazione** con tutti i tipi di dati nell'ordine di importazione. **richiesto da** indica perché un tipo è stato aggiunto. Un segnale di avviso con un numero indica problemi in quel tipo. Faccia clic per vederli.

| Pulsante | Cosa fa |
|---|---|
| **Pausa** / **Riprendi** | Ferma e riprende il lavoro. Se la pagina si chiude o la connessione si interrompe, compare **Connessione con il back office persa. Riprendi l'importazione.** Riapra la scheda e faccia clic su **Riprendi**. |
| **Ripristina** | Apre **Ripristinare questa importazione?** con gli elenchi **Verranno eliminati (creati da questa importazione)** e **Verranno ripristinati allo stato precedente all'importazione**. Confermi con **Ripristina**. Una barra di avanzamento mostra il lavoro e termina con **Ripristino completato**. |
| **Continua ripristino** | Compare quando un ripristino è stato interrotto e lo prosegue. |
| **Riprova record non riusciti** | Invia di nuovo solo i record terminati con un errore. Se non ce ne sono, compare **Non ci sono record non riusciti da riprovare.** |

**Errori** elenca i problemi con il tipo di dati e il motivo, per esempio un'e-mail che esiste già in questo negozio. **Avvisi ID** elenca i record che non hanno potuto mantenere l'ID originale perché era occupato. I collegamenti sono stati mantenuti.

Come funziona il ripristino:

- Elimina i record creati dall'importazione.
- I record che l'importazione ha cambiato o eliminato tra i dati esistenti (possibile con **Sovrascrivi i record esistenti**) tornano allo stato precedente.
- I record che esistevano prima e non sono stati toccati, e i dati aggiunti dopo, restano come sono.
- Un record da cui dipende qualcosa di esterno all'importazione (per esempio un prodotto di un ordine arrivato dopo) viene mantenuto e annotato.
- Il ripristino non riporta i file sovrascritti (per esempio le immagini). **Esegui prima il backup** li salva e **Ripristina backup** li rimette al loro posto.

Alla fine compare il report: **Report simulazione** o **Report importazione**, con **Durata** e i riquadri **Record elaborati**, **Creati** (**Verrebbe creato**), **Abbinati a esistenti** (**Verrebbe abbinato**), **Aggiornati**, **Saltati** (**Verrebbe saltato**), **Conflitti** ed **Errori**. Ogni gruppo ha una tabella per tipo di dati.

| Elemento | Cosa fa |
|---|---|
| **Avvia l'importazione reale con queste impostazioni** | Dopo una simulazione avvia l'importazione reale con gli stessi dati e le stesse opzioni. |
| **Reindirizzamenti (CSV)** | Scarica l'elenco dei vecchi e dei nuovi indirizzi. |
| **Reindirizzamenti 301** | Mostra quanti reindirizzamenti sono **Attivo** o **Disattivo**. **Disattiva** e **Attiva** lo cambiano. I link .htaccess e nginx scaricano i reindirizzamenti come regole del server. |
| **Esempi di valori modificati dalle tue regole** | Mostra alcuni valori prima e dopo ogni regola. |
| **Verifica** | **Esegui verifica** confronta il numero di record e i loro valori con l'origine, e cerca ordini senza cliente, immagini e file mancanti e prodotti senza categoria. Il risultato è **Tutti i controlli superati**, **Richiede attenzione** o **Problemi rilevati**. **Esegui di nuovo** la ripete. |
| **Nuova importazione** | Apre **Ambito** per l'importazione successiva. |

### 3.13 Negozio di destinazione: Cronologia

![Cronologia](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Cronologia importazioni** elenca ogni importazione, dalla più recente, con **Data**, **Origine**, **Stato**, **Record**, **Errori**, **Durata** e **Azioni**. Una simulazione è segnata come **Simulazione**. L'elenco mostra anche **ID originali preservati** e **Filtri di esportazione utilizzati** quando sono stati usati. Senza importazioni la pagina mostra **Nessuna importazione ancora**.

| Azione | Cosa fa |
|---|---|
| **Visualizza report** | Mostra il report di quell'importazione, come nella scheda **Importa**. |
| **Ripristina** | Ripristina l'importazione con lo stesso elenco e la stessa domanda della scheda **Importa**. |
| **Backup** | Scarica il backup di quell'importazione (creato con **Esegui prima il backup**). |
| **Ripristina backup** | Apre **Ripristinare il negozio dal backup?** con l'elenco delle tabelle. Quelle tabelle tornano allo stato precedente all'importazione. Tutto ciò che vi è stato aggiunto o cambiato dopo (per esempio nuovi ordini o clienti) va perso e i record di questa importazione vengono eliminati. I file sovrascritti vengono rimessi al loro posto. Non si può annullare. Faccia clic su **Ripristina**. Il lavoro termina con **Ripristino completato**. |
| **Elimina** | Chiede **Rimuovere dalla cronologia?** La voce sparisce e l'importazione non si può più ripristinare. I dati importati restano nel negozio. La pagina mostra **Rimosso dalla cronologia.** Un'importazione in corso non si può eliminare. |

Stati: **In esecuzione**, **In pausa**, **Completato**, **Non riuscito**, **Ripristino in corso**, **Ripristinato**.

### 3.14 Aggiornamenti

![Aggiornamenti](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

La scheda **Aggiornamenti** chiede a MyPresta.eu se esiste una versione più recente del modulo. **Notifiche automatiche** attiva o disattiva l'avviso di nuova versione nel back office. Faccia clic su **Salva** per mantenere la scelta. **Controlla ora** verifica subito e mostra **Il modulo è aggiornato!** oppure **Nuova versione disponibile!** Il controllo segnala solo la versione. Il nuovo pacchetto lo scarica e lo installa lei.

## 4. Front office

My Migration non mostra nulla ai clienti nella scheda prodotto, nel carrello o nell'account.

Dopo un'importazione con **Crea reindirizzamenti 301**, un cliente o un motore di ricerca che apre un vecchio indirizzo del negozio di origine (prodotto, categoria, pagina CMS, marchio o fornitore) arriva alla nuova pagina di questo negozio. Può disattivare e riattivare questi reindirizzamenti per ogni importazione nel report.

Se la chiave delle password è stata condivisa e **Password** è su **Mantieni le vecchie password**, clienti e dipendenti accedono con la vecchia password. Al primo accesso riuscito il negozio salva di nuovo la password nel proprio formato. Con **Forza il ripristino della password** devono recuperarla.

L'**Indirizzo di lettura** del negozio di origine è solo per il negozio di destinazione. Aperto in un browser mostra una breve risposta tecnica:

| Cosa vede | Cosa fare |
|---|---|
| **L'API di migrazione è disabilitata.** | Attivi l'**API di lettura** in **Connessione** nel negozio di origine e faccia clic su **Salva**. |
| **Token non valido.** | L'indirizzo è incompleto o è stato rinnovato. Lo copi di nuovo nel negozio di origine. |
| **La chiave delle password non è condivisa.** | Attivi **Condividi la chiave delle password** nel negozio di origine se gli account devono mantenere le loro password. |

## 5. Problemi

**Il negozio di destinazione mostra "Incolla l'indirizzo completo con il token, iniziando con http:// o https://."**
Il campo dell'indirizzo è vuoto o incompleto. Copi l'intero **Indirizzo di lettura** con **Copia** nel negozio di origine e lo incolli di nuovo.

**Dopo Connetti compare "Impossibile connettersi alla sorgente".**
Il server di destinazione non raggiunge l'origine. Controlli che l'**API di lettura** sia attiva, che l'indirizzo sia completo e che l'origine non sia bloccata dalla modalità manutenzione, da un firewall o da un'autenticazione HTTP. In modalità manutenzione aggiunga l'IP del server di destinazione nel negozio di origine. Se i server non si vedono affatto, usi **Esporta pacchetto** e **Oppure usa un file pacchetto**.

**L'origine ha un certificato autofirmato o scaduto.**
Disattivi **Verifica il certificato SSL** nel negozio di destinazione solo se si fida della connessione.

**"Alcuni controlli non sono riusciti. Correggili (vedi i controlli sopra le opzioni) o esegui prima una simulazione."**
Un controllo rosso nella scheda **Ambito** blocca l'importazione. Dia i permessi di scrittura alle cartelle indicate, liberi spazio o chieda cURL al suo provider di hosting. Poi faccia clic su **Controlla di nuovo**.

**"L'estensione zip manca su questo server. Estrai il pacchetto e inserisci la cartella."**
Estragga il pacchetto sul suo computer, carichi la cartella via FTP e indichi il suo percorso in **Percorso sul server**.

**"Questo non è un pacchetto My Migration (manca manifest.json)." oppure "Il file non è un pacchetto zip valido."**
Il file non proviene da **Esporta pacchetto** o si è danneggiato durante il trasferimento. Lo scarichi di nuovo nel negozio di origine.

**"Il pacchetto contiene percorsi non sicuri."**
Lo zip contiene percorsi che escono dalla cartella del pacchetto. Crei un nuovo pacchetto nel negozio di origine.

**L'importazione si ferma con "Connessione con il back office persa. Riprendi l'importazione."**
La scheda è stata chiusa, il computer è andato in sospensione o la sessione è scaduta. Apra **Importa** e faccia clic su **Riprendi**.

**Per i clienti compare "L'indirizzo ... esiste già in questo negozio. L'account non è stato sostituito."**
Nel negozio di destinazione c'è già un account con quell'e-mail. Nelle impostazioni del gruppo **Clienti** imposti **Quando l'e-mail esiste già qui** su **Abbinalo all'account esistente** o **Saltalo silenziosamente** e importi di nuovo, oppure lasci l'account esistente com'è.

**Un'importazione salta un record che dovrebbe importare, oppure manca un record.**
Il modulo ricorda ancora una vecchia corrispondenza. Apra **Mappatura**, faccia clic su **Cancella le corrispondenze con i record esistenti** e importi di nuovo.

**Dopo un ripristino i dipendenti non riescono a entrare nel back office.**
Il loro profilo ha perso i permessi. Apra **Mappatura** e usi **Copia i permessi dall'origine** in **Profili senza permessi**.

**Mancano immagini dopo l'importazione.**
Controlli l'elenco **Errori** e il risultato della **Verifica**, poi faccia clic su **Riprova record non riusciti**. Rigeneri le miniature in **Aspetto**, **Impostazioni immagini** se le dimensioni delle immagini sono diverse tra i negozi.

**I vecchi link mostrano una pagina 404 dopo l'importazione.**
Controlli nel report che i **Reindirizzamenti 301** siano **Attivo** e che il modulo sia attivo. I reindirizzamenti esistono solo per le importazioni con **Crea reindirizzamenti 301**.

**"Seleziona almeno un tipo di dati da trasferire."**
Attivi **Intero negozio** o un gruppo, oppure selezioni almeno un tipo di dati in **Dettagli**.

**"Questa importazione non può essere rimossa mentre è in corso."**
Metta in pausa l'importazione o attenda che finisca, poi faccia clic su **Elimina**.

**Un plugin mostra "Negozio di origine: il plugin NON è installato o non è attivo, quindi non c'è nulla da importare."**
Installi lo stesso plugin nel negozio di origine in **Plugin**, attivi **Trasferimento attivo** e si connetta di nuovo in **Connessione**.

## 6. Per sviluppatori

### 6.1 Panoramica

Classe principale `Mymigration` in `mymigration.php`, versione `1.4.0`, nome nell'elenco **My Migration**, autore `MyPresta`, scheda `administration`, `ps_versions_compliancy` da `1.7.0.0` a `9.99.99`, `need_instance` 0, `bootstrap` true.

La pagina di configurazione (`getContent`) è generata da `MymigrationAdminBo`. Il ruolo è salvato in `MYMIGRATION_ROLE` (`source` / `target`). L'origine espone il controller front `api`, protetto da un token. La destinazione lo legge con `MymigrationClient` (cURL, con stream come alternativa) tramite `MymigrationSourceFactory`, oppure legge una cartella di pacchetto con `MymigrationPackageSource`. I job (`MymigrationJob`) avanzano a passi che `admin.js` chiama via AJAX sul controller `AdminMymigration`. `MymigrationImporter` scrive i record, `MymigrationMap` salva la corrispondenza ID origine verso ID destinazione e `MymigrationSchema::write` tiene il registro di ripristino.

### 6.2 File

```
mymigration.php                      classe principale, install, uninstall, hook, renderTemplate()
config.xml                           metadati del modulo
classes/bootstrap.php                caricatore delle classi
classes/Admin/MymigrationAdminBo.php schede del back office, moduli, AJAX, testi di aiuto
classes/Job/MymigrationJob.php       job, passi, pausa, ripresa, ripristino, ripristino backup
classes/Transfer/MymigrationExporter.php   legge i dati nell'origine (API e pacchetto)
classes/Transfer/MymigrationImporter.php   scrive i dati nella destinazione
classes/Transfer/MymigrationPlanner.php     piano della simulazione
classes/Plan/MymigrationCatalog.php  definizione di ogni tipo di dati (tabella, pk, lang, shop, file)
classes/Plan/MymigrationGraph.php    risoluzione delle dipendenze
classes/Plan/MymigrationPreflight.php     controlli preliminari
classes/Plan/MymigrationScopeOptions.php  opzioni per tipo (password, inattivo, ...)
classes/Map/MymigrationMap.php       corrispondenza degli ID origine -> destinazione
classes/Rules/MymigrationRules.php   regole di trasformazione
classes/Security/MymigrationToken.php     token dell'API e indirizzo di lettura
classes/Security/MymigrationPasswordBridge.php  verifica dei vecchi hash
classes/Source/*.php                 origine API, origine pacchetto, factory
classes/Http/MymigrationClient.php   client HTTP
classes/Util/MymigrationBackup.php   backup e ripristino delle tabelle
classes/Util/MymigrationPackage.php  scrittura del pacchetto di esportazione
classes/Util/MymigrationRedirects.php     reindirizzamenti 301
classes/Util/MymigrationVerifier.php      verifica dopo l'importazione
classes/Util/MymigrationFiles.php    copia dei file, backup dei file sovrascritti, protezione delle cartelle
classes/Util/MymigrationImageSets.php     tipi di immagine e miniature
classes/Plugin/MymigrationPlugins.php     gestore dei plugin e catalogo
classes/Plugin/MymigrationPluginBase.php  classe base dei plugin
controllers/admin/AdminMymigrationController.php  AJAX: passi, caricamenti, download, plugin
controllers/front/api.php            API di lettura del negozio di origine
override/classes/Customer.php, Employee.php   accesso con i vecchi hash
sql/install.sql, sql/uninstall.sql   tabelle
upgrade/upgrade-1.1.0.php ... 1.4.0  aggiornamenti
views/templates/admin/*.tpl          schede e campi
views/js/admin.js, views/css/admin.css    script e stili del back office
lib/UpdatesChecker.php               controllo aggiornamenti MyPresta
translations/*.php                   traduzioni
```

### 6.3 Controller

- `AdminMymigration` (`AdminMymigrationController`): scheda nascosta (`id_parent` -1), nome **My Migration**, creata all'installazione ed eliminata alla disinstallazione. Gestisce le azioni AJAX dei job (passo, pausa, ripresa, verifica, anteprima, passi di ripristino e di ripristino backup, colonne, registro di un passo), il caricamento del pacchetto a pezzi (`packageChunk`), le azioni dei plugin (`plugin`, compresa `box`, che restituisce l'elenco dei plugin aggiornato) e i download (`downloadPackage`, backup, reindirizzamenti con `format` `csv`, `htaccess` o `nginx`).
- `api` (front, `index.php?fc=module&module=mymigration&controller=api&token=...`): parametro `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`); `filters` in JSON. Risponde in JSON con `X-Robots-Tag: noindex`. 403 se `MYMIGRATION_API_ENABLED` vale 0 o se si chiede `key` con `MYMIGRATION_EXPOSE_KEY` a 0, 401 con un token errato, 404 per un tipo, un file o un'azione sconosciuti, 500 con il messaggio in caso di eccezione.
- Le schede della configurazione si scelgono con `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` sceglie un job, `view` un report della cronologia e `recheck=1` ripete i controlli.

### 6.4 Hook

- `actionDispatcherBefore`: nel front, `MymigrationRedirects::handle()` invia i reindirizzamenti 301 salvati per il percorso corrente. Nel back office non fa nulla.

Il modulo non espone hook propri. Non ha metodi `enable()` né `disable()`. I plugin lo estendono con i metodi di `MymigrationPluginBase`: `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Override

- `Customer::getByEmail()` e `Employee::getByEmail()`: se la verifica normale fallisce, `MymigrationPasswordBridge` verifica la password con la vecchia chiave cookie dell'origine (`MYMIGRATION_SOURCE_COOKIE_KEY`). Se è corretta, l'hash viene salvato di nuovo nel formato di questo negozio. Agisce solo con il modulo attivo.

### 6.6 Database

| Tabella | Contenuto |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, campi di blocco, `message`, date. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = creato da un'importazione, 0 = abbinato a uno esistente), `id_job`, `note`. Univoco su `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Registro di ripristino: `id_job`, `kind`, `tbl`, `data` (riga precedente). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (univoco), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

La disinstallazione elimina tutte e cinque le tabelle. Le colonne mancanti delle versioni precedenti vengono aggiunte da `ensureSchema()` all'apertura della pagina di configurazione. I file si trovano in `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`) e i plugin in `var/mymigration/plugins/` nella radice del negozio. Ogni cartella dati riceve un `index.php` e, dove Apache lo legge, un `.htaccess` di divieto. La disinstallazione elimina solo `var/manifest.json`.

### 6.7 Chiavi e traduzioni

| Chiave | Predefinito | Significato |
|---|---|---|
| `MYMIGRATION_ROLE` | non impostato | `source` o `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | API di lettura nell'origine. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Condivisione della chiave delle password. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | generato all'installazione | Token dell'API e suo hash. |
| `MYMIGRATION_SOURCE_URL` | non impostato | Indirizzo di lettura o `package:` con il percorso della cartella. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | non impostato | Chiave delle password letta dall'origine. |
| `MYMIGRATION_SSL_VERIFY` | 1 se assente | Verifica del certificato SSL. |
| `MYMIGRATION_BATCH` | 20 | Dimensione del batch. |
| `MYMIGRATION_OVERWRITE` | 0 | Sovrascrittura dei record esistenti. |
| `MYMIGRATION_MAPS` | non impostato | Mappatura salvata (JSON). |
| `MYMIGRATION_RULES` | non impostato | Regole di trasformazione (JSON). Non eliminata alla disinstallazione. |
| `MYMIGRATION_PREFLIGHT` | non impostato | Cache dei controlli. Non eliminata alla disinstallazione. |
| `MYMIGRATION_REDIRECTS` | non impostato | Stato dei reindirizzamenti. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | non impostato | Impostazioni dei plugin e cache del catalogo (12 ore). |
| `MYMIGRATION_GUARD` | non impostato | Versione del modulo per cui sono state protette le cartelle. |
| `mypresta_updates` | 1 | Avvisi di aggiornamento. Non eliminata alla disinstallazione. |

Il cambio di ruolo cancella `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` e `var/manifest.json`.

Le traduzioni sono in `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). Per aggiungere una lingua crei `translations/{iso}.php` oppure traduca il modulo in **Internazionale**, **Traduzioni**. Le descrizioni dei campi si trovano in `MymigrationAdminBo` (`desc` dell'HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) e in `MymigrationScopeOptions::definitions()`. Nomi e descrizioni dei plugin provengono dal plugin stesso e dal catalogo.

### 6.8 Estensione

Il front non ha template, quindi il tema non ha nulla da sovrascrivere. I nuovi tipi di dati si aggiungono con i plugin: una cartella con `plugin.json` (ambiti con `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files` e impostazioni) e una classe `MymigrationPlugin_<slug>` che estende `MymigrationPluginBase`. Si installa su entrambi i negozi da uno zip o dal catalogo. I template del back office vengono generati per percorso di file con `renderTemplate()`, che funziona su tutte le versioni di PrestaShop dalla 1.7.0.

## 7. Aiuto

Pagina del modulo: [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

Per scrivere riguardo a questo modulo, acceda al suo account cliente su [mypresta.eu](https://mypresta.eu), apra il modulo di contatto e scelga l'argomento **Support for paid modules**. Con questo argomento il modulo indica che l'accesso è obbligatorio. Dopo l'accesso scelga questo modulo dalla cronologia degli acquisti.
