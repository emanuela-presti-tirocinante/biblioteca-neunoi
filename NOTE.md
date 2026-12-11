# Note di lavoro — stato al 11/12/2026

## Fatto
- Prima versione online da aprile 2026 (ultimo commit 15/04/2026, tutto su `production`, senza branch né PR).
- Analisi del codice e piano di lavoro (24/11/2026).
- Analisi del nuovo sito neunoi.it per il restyling (24/11/2026).

## In corso
- Branch `docs/project-docs-setup`: CLAUDE.md, NOTE.md, documento tecnico. Da fare: commit, PR.
- Domande per il collega:
  1. Oltre alle regole dei prestiti già nel codice (vedi "Decisioni prese"), ce ne sono altre decise a voce? (es. numero massimo di prestiti per utente)
  2. Servono davvero i documenti d'identità degli utenti? Oggi si caricano ma l'admin non può vederli.
  3. Può condividere colori e font del nuovo sito neunoi.it?

## Decisioni prese
- Regole dei prestiti (col collega, già nel codice): durata massima 31 giorni; 30 giorni se l'utente non sceglie la fine;
  una sola richiesta o prestito attivo per lo stesso libro; l'utente può annullare solo le richieste in attesa;
  promemoria 3 giorni prima; email di ritardo all'utente dopo 1 giorno e poi ogni 5; email agli admin al quinto giorno di ritardo.
- Catalogo e recensioni pubblici; login solo per i prestiti.
- Un solo branch principale (24/11): `main` riallineato a `production`, cPanel su `main`, poi `production` eliminato. Fino ad allora i branch partono da `production`.
- Parte tecnica allineata a ZERO (04/12): MariaDB 10.11 in Docker (porta 3310), Mailtrap, Vitest, ESLint, helmet, limiti sui tentativi, documenti in `private/`.
- Sequelize resta, con le migrazioni ufficiali; niente Knex (04/12): stesso risultato, molto meno lavoro su un'app già online.
- Restyling (24/11): il sito neunoi.it è un riferimento, non un modello; la Biblioteca ha una sua identità.
- Account GitHub: resta quello dello stage (24/11).

## Da fare
Prima i branch e la sicurezza, in ordine:
1. Controlli sul server, senza codice (elenco in CLAUDE.local.md).
2. Annotare il branch collegato in cPanel e la versione di MySQL/MariaDB.
3. Riallineare `main` a `production` (anticipato l'11/12, così le PR vanno già su `main`): guardare i commit presenti solo su `main`,
   riallineare, spostare cPanel su `main` e verificare il sito; solo dopo, eliminare `production`.
4. Quattro branch di sicurezza nel codice (elenco in CLAUDE.local.md).
5. Rilascio e verifica sul sito.

Poi, in ordine:
6. MariaDB in Docker e Mailtrap.
7. Migrazioni Sequelize.
8. Pulizia: build vecchie, librerie doppie, `.gitignore`.
9. Test automatici (Vitest) ed ESLint.
10. README.
11. Bug (vedi "Problemi noti"), ognuno con il suo test.
12. Restyling grafico (posizione da confermare).
13. Pannello admin: gestione utenti, prestito creato dall'admin, storico ed export dei prestiti, statistiche, citazioni (ordine da confermare).

Facoltativi: biblioteca diffusa (grande, da pianificare a parte), aforismi mensili, ricerca full-text, compilazione da ISBN, modalità accessibilità.

## Problemi noti
- Dopo la registrazione l'utente non resta collegato.
- Email all'admin per una nuova richiesta: "undefined undefined (undefined)".
- Stati dei prestiti modificabili senza controlli; copie disponibili non aggiornate se cambiano le copie totali; nessuna protezione se due richieste arrivano insieme.
- La Home usa un elenco fisso di categorie invece di quelle del DB.
- Ricerca nella categoria rotta con alcuni caratteri; conteggio delle recensioni lento (una chiamata per libro).
- Lo stato "scaduto" non viene mai assegnato; i promemoria saltano se quel giorno il controllo non gira, e su Passenger può non partire.
- Documenti d'identità caricati ma non consultabili.
- In sviluppo le email possono partire davvero, finché non arriva Mailtrap.
- Il `.gitignore` esclude `client/` ma la cartella è tracciata; build vecchie in `assets/` e `server/public/`.
