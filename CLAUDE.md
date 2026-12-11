# Biblioteca neu [nòi]

## Progetto
App web della biblioteca condivisa dell'associazione neu [nòi] (Palermo): catalogo per categorie, ricerca,
recensioni moderate, prestiti con calendario, pannello admin, email automatiche.
Catalogo e recensioni sono pubblici; il login serve solo per i prestiti.
Online da aprile 2026: la prima versione è stata fatta senza branch né PR; da dicembre 2026 vale il flusso descritto sotto.
Le regole di funzionamento le decide il collega (non è un programmatore) con Emanuela; le scelte tecniche le prendiamo noi.
Hosting: Keliweb cPanel (Node.js con Passenger, MySQL), sottodominio di neunoi.it.

## Stack
- `client/`: React + Vite + Tailwind 4
- `server/`: Node + Express (CommonJS), Sequelize; SQLite in sviluppo, MySQL in produzione; nodemailer, node-cron
- Documentazione: `file-informativi/documento-tecnico.md`

## Comandi
- Server e client insieme (dalla radice): `npm run dev`
- Solo server: `npm run server` (porta dal `.env`, altrimenti 5000) · Solo client: `npm run client` (porta 5173)
- Build: `cd client && npm run build`
- Test, lint, migrazioni, database in Docker e Mailtrap: da introdurre (vedi NOTE.md).
- Server e client li avvia Emanuela: avvisarla quando servono.

## Convenzioni
- Campi del DB e testi in italiano; per funzioni e variabili il codice è misto: seguire il file in cui si lavora.
- Branch principale: `production` finché non si riallinea `main` (vedi NOTE.md), poi `main`.
- Un branch per attività, nome in inglese; commit in inglese Conventional Commits, separati server / client / docs.
- Grafica: colori come variabili in `client/src/index.css`, niente codici colore scritti a mano.
  Il sito neunoi.it è un riferimento, non un modello: la Biblioteca ha una sua identità.
- Si dice "utenti", mai "soci".

## Cose da non fare
- Mai lanciare `server/seed.js`: CANCELLA tutte le tabelle.
- Mai script che cancellano o riscrivono dati sul DB senza backup e senza ok.
- Mai `npm audit fix --force`.
- Attenzione alle email: finché non c'è Mailtrap, in sviluppo possono partire davvero (Gmail scritto nel codice).
- Mai modificare file con PowerShell (rovina gli accenti): solo con gli strumenti di modifica.
- Mai dump del DB, documenti d'identità o `.env` nel repository o in cartelle pubbliche.
- `git rm --cached` fa sparire il file dal disco a chi fa pull: copiarlo da parte prima.
- Mai commit o push senza ok di Emanuela; mai aprire PR, mai merge, mai deploy (li fa lei).
- Nessuna attribuzione a Claude nei commit e nelle PR.

## Come lavorare con Emanuela
- Rispondere in italiano, dare del tu con forme chiare ("prova", "fammi sapere").
- Messaggi brevi e semplici, poche domande alla volta, spiegare il contesto prima di chiedere.
- Si decide insieme, poi si agisce. Una domanda non è un via libera. Annunciare ogni comando prima di lanciarlo, anche di sola lettura.
- Non inventare: verificare nel codice, oppure dire che è un dubbio.
- Verifiche: se cambia solo il server le fa Claude (test, curl, script); se cambia ciò che vede l'utente, prova Emanuela nel browser.
- Scelte grafiche: prima un'anteprima, poi si applica.
- Divisione dei compiti su git: Claude fa commit e push, sotto il controllo di Emanuela (li propone, lei dà l'ok);
  Emanuela apre la PR, fa il merge e cancella il branch su GitHub; poi Claude fa la pulizia locale: checkout del branch principale, pull, cancellare il branch locale.
- PR: proporre titolo Conventional Commits e descrizione in inglese (`## What` / `## Why`).
- A fine attività aggiornare NOTE.md nel branch dell'attività, nel commit docs.
- A inizio sessione: leggere NOTE.md prima di qualsiasi lavoro; `gh auth status` deve indicare `emanuela-presti-tirocinante`,
  se no proporre `gh auth switch --user emanuela-presti-tirocinante` + `gh auth setup-git`.
