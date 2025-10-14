# Data-Cloud-training
Regole Generali
Ogni branch è una parte nuvoa da implementare in Data Cloud, per capire qual è il branch successivo dovrai guardare il numero all'inizio del nome del branch.
Il nome dei branch ovviamente richiama una famosa Saga Cinematografica, spero non siate amanti di Star Trek xD

Parte 1) Il Data Stream Fantasma

In questa prima parte ti occuperai dell'ingestion dei dati. Dovrai configurare dei Data Stream per la corretta ingestion dei dati ed importare il file di esempio che viene fornito in questo branch, utilizzando diversi metodi di ingestion api.
Nel caso in cui trovassi problemi con le informazioni presenti nei file excel presenti in questo branch, sentiti libero di sistemarle al meglio per completare i passaggi successivi.

Di seguito i passaggi che dovrai completare per passare allo step successivo:
  1) Creazione del file Open Api Yaml per configurare correttamente i Data Stream, basandosi sul file excel che trovi nella cartella "1-file-il-datastream-fantasma" denominato "Ecommerce_DataModel_POC.xlsx".
  2) Creazione dell'ingestion API nel setup di Data Cloud e creazione dei relativi Data Stream
  3) Utilizzando il file "Ecommerce_Data.xlsx" caricare i record in data cloud utilizzando questa logica:
  
     1a) Utilizzare le Streaming API per tutte le entità che hanno meno di 200 record da inserire.
     
     2a) Utilizzare le Bulk API per tutte le entità che hanno più di 200 record da inserire.

Parte 2) L'Attacco dei DMO

In questa seconda parte ti occuperai di creare e mappare i DLO creati con i Data Stream in DMO. Essendo un progetto di E-Commerce ed essendo un unico sistema la fonte dei tuoi dati, potrebbe andare bene progettare un mapping 1 ad 1 con tra DLO e DMO; utilizzando i DMO standard dove possibile (esempio Indirizzo --> address) e creandone di nuovi quando non vi è corrispondenza.

Di seguito gli step da eseguire in questa parte:
  1) Creazione DMO Custom dove necessari
  2) Mapping DLO in DMO
