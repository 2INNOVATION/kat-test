# kat-test

Repo **fittizia** per provare il plugin `kat` (Knowledge Architect): Sir KB, la KB di progettazione e Sir Data Analyst. Non è un prodotto vero e non contiene dati reali.

## Basi dati di prova
In `basi-dati/` ci sono le basi dati dell'analisi dati di KAT (export del Monitoraggio, elenco delle persone, turni del WFM, ore del Content Manager), **anonimizzate**: nomi e matricole sono finti ma coerenti tra i file, numeri e date sono veri. Servono a provare Sir Data Analyst; `registro.csv` dice da dove viene ogni file.

## Come si usa
1. Apri la cartella in Claude Code: app desktop → Code → cartella `kat-test`.
2. Metti qui i file del progetto di prova: codice, documenti, Excel.
3. Chiedi a Claude, per esempio:
   - «prepara la KB di questo progetto»: il plugin capisce che progetto è e crea il Bridge (`bridge/`);
   - «annota questa idea…», «apri un lavoro per…»: Sir KB scrive nella KB;
   - `/kat:analisi-dati`: Sir Data Analyst guida la configurazione di un'analisi;
   - `/kat:bacheca`: la bacheca dei lavori.

## Branch
- `dev`: si lavora qui;
- `main`: il «rilascio». Un merge da `dev` a `main` fa chiudere a Sir KB le voci rilasciate.

In un progetto vero i dati delle analisi non vanno nella repo: Sir Data Analyst li tiene in un magazzino fuori. Qui fanno eccezione le basi dati di prova.
