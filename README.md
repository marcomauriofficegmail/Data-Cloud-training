# Data-Cloud-training
Regole Generali
Ogni branch è una parte nuvoa da implementare in Data Cloud, per capire qual è il branch successivo dovrai guardare il numero all'inizio del nome del branch.
Il nome dei branch ovviamente richiama una famosa Saga Cinematografica, spero non siate amanti di Star Trek xD

**Parte 1) Il Data Stream Fantasma**

In questa prima parte ti occuperai dell'ingestion dei dati. Dovrai configurare dei Data Stream per la corretta ingestion dei dati ed importare il file di esempio che viene fornito in questo branch, utilizzando diversi metodi di ingestion api.
Nel caso in cui trovassi problemi con le informazioni presenti nei file excel presenti in questo branch, sentiti libero di sistemarle al meglio per completare i passaggi successivi.

Di seguito i passaggi che dovrai completare per passare allo step successivo:
  1) Creazione del file Open Api Yaml per configurare correttamente i Data Stream, basandosi sul file excel che trovi nella cartella "1-file-il-datastream-fantasma" denominato "Ecommerce_DataModel_POC.xlsx".
  2) Creazione dell'ingestion API nel setup di Data Cloud e creazione dei relativi Data Stream
  3) Utilizzando il file "Ecommerce_Data.xlsx" caricare i record in data cloud utilizzando questa logica:
     1a) Utilizzare le Streaming API per tutte le entità che hanno meno di 200 record da inserire
     2a) Utilizzare le Bulk API per tutte le entità che hanno più di 200 record da inserire

**Parte 2) L'Attacco dei DMO**

In questa seconda parte ti occuperai di creare e mappare i DLO creati con i Data Stream in DMO. Essendo un progetto di E-Commerce ed essendo un unico sistema la fonte dei tuoi dati, potrebbe andare bene progettare un mapping 1 ad 1 con tra DLO e DMO; utilizzando i DMO standard dove possibile (esempio Indirizzo --> address) e creandone di nuovi quando non vi è corrispondenza.

Di seguito gli step da eseguire in questa parte:
  1) Creazione DMO Custom dove necessari
  2) Mapping DLO in DMO

**Parte 3) la vendetta degli insight**

In questa terza parte, ti occuperai di creare delle metriche per evidenziare alcune informazioni sui dati inseriti in ingestion.

In questa terza parte creerai sia dei custom insight che dei segmenti, di seguito il dettaglio dei custom insight da creare:
  1) Numero medio di acquisti per cliente --> da salvare poi come campo su Individual
  2) Valore medio dell’ordine (AOV – Average Order Value) --> da salvare poi come campo su Individual
  3) Tasso di clienti attivi negli ultimi 30 giorni
  4) Top 10 categorie per ricavi
  5) Customer Value Tier: (Definire "Bronze", "Silver", "Gold") basato su numero di acquisti e spesa (Bronze: numero di acquisti < 5 & spesa almeno 200 Euro, Silver: numero di acquisti compreso tra 5 e 10 & spesa almeno 400 Euro, Gold numero di acquisti > 10 & spesa > 600Euro). Gli utenti che non rientrano in queste categorie sono "Wood". --> da salvare poi come campo su Individual

Qui invece i Segmenti che dovrai creare:
  1) Clienti con più di 3 ordini
  2) Clienti che non acquistano da oltre 90 giorni
  3) Tutti i clienti che hanno almeno 2 ordini nella categoria "Education"
  4) Nuovi clienti che hanno ordinato negli ultimi 30 giorni
  5) Tutti i clienti che hanno almeno 1 ordine in stato cancellato

**Parte 4) Un nuovo DataStream**

In questa quarta parte, un sistema di Service viene aggiunto in ingestion per Data Cloud. Dovrai configurare dei Data Stream per la corretta ingestion dei dati ed importare il file di esempio che viene fornito in questo branch, utilizzando il metodo che preferisci per effettuare l'ingestion dei dati. Nel caso in cui trovassi problemi con le informazioni presenti nei file excel presenti in questo branch, sentiti libero di sistemarle al meglio per completare i passaggi successivi (ATTENZIONE: CI SONO VOLUTAMENTE DEGLI ERRORI DI TYPO NELLO SHEET DEI CUSTOMER, NON MODIFICARLI).

Di seguito i passaggi che dovrai completare per passare allo step successivo:
  1) Creazione del file Open Api Yaml per configurare correttamente i Data Stream, basandosi sul file excel che trovi nella cartella "4-file-un-nuovo-datastream" denominato "CustomerService_DataModel.xlsx".
  2) Creazione dell'ingestion API nel setup di Data Cloud e creazione dei relativi Data Stream
  3) Utilizzando il file "CustomerService_Data.xlsx" caricare i record in data cloud utilizzando il metodo preferito.

**Parte 5) Le matching rules colpiscono ancora**

In questa quinta parte, dovrai mappare i DLO creati nella parte precedente sui DMO in Data Cloud. Presta attenzione in quanto i customer che hai importato sono un subset dei customer importati nella parte 1, tuttavia presentano alcuni errori di TYPO nei campi email, firstname, lastname. Valuta se gli agenti (utenti di backoffice che rispondono ai case) conviene mantenerli come un DMO a parte oppure se conviene unificarli ad Individual, creando un campo apposito per differenziarli dai customer che effettuano ordini. Infine, valuta, come fatto per la parte 1, quali DMO standard utilizzare e quali DMO conviene creare nuovi.

Di seguito i passaggi he dovrai completare per passare allo step successivo:
  1) Creazione Mapping da DLO a DMO, utilizzando dove possibile DMO standard e dove invece necessario creare nuovi DMO con nuovi campi.
  2) Creazione Matching/reconciliation Rules per individual, andando a verificare gli errori di typo presenti nei campi email, firstname e lastname e riconciliando i dati in Individual.
  3) [se lo ritieni necessario] Creazione di campi ad hoc su Individual per andare ad unificare Agenti e Customer, pur consentendo di filtrarli facilmente.
