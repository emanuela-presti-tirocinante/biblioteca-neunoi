# Documento tecnico — Biblioteca neu [nòi]

Versione breve (11/12/2026), da completare dopo il riordino del progetto. Sostituisce il vecchio resoconto tecnico.
A che punto è il lavoro e i problemi noti: `NOTE.md`.

## Architettura
- **Client**: applicazione React a pagina singola (SPA) che parla con il server tramite API REST sotto `/api`.
- **Server**: Express. Gestisce API, database, email e controlli automatici giornalieri; in più serve la build del client.
- **Database**: MySQL se nel `.env` ci sono `DB_HOST`, `DB_USER`, `DB_PASS` e `DB_NAME`; altrimenti SQLite (`server/database.sqlite`).
  All'avvio `sequelize.sync()` crea le tabelle mancanti, ma non modifica quelle esistenti.
- **Accesso**: JWT, valido 24 ore dopo il login. Ruoli: `user` e `admin`.

## Struttura delle cartelle
```text
app.js                    punto di avvio per cPanel, carica server/index.js
index.html, assets/, *.jpg, *.png, *.svg   build del client, servita in produzione
uploads/                  copertine dei libri (uploads/books), non in git
client/
  src/
    main.jsx, App.jsx     avvio e indirizzi delle pagine
    index.css             Tailwind e colori
    components/
      Layout, Navbar      struttura comune delle pagine
      PrivateRoute        blocca le pagine riservate a utenti o admin
      LoanRequestModal, LoanFormContent   richiesta di prestito
      ReviewModal         recensioni
      PasswordInput       campo password
    context/AuthContext   utente collegato
    data/catalog.js       categorie fisse usate dalla Home (da eliminare)
    pages/
      Home, CategoryDetail, SearchResults                catalogo (pubblico)
      Login, Registration, ForgotPassword, ResetPassword accesso
      Dashboard, Profile, EditProfile                    area utente
      AdminRequests       richieste, prestiti e recensioni da moderare
      AdminCatalog, AdminBookForm, AdminCategoryForm     gestione del catalogo
    styles/daypicker.css  stile del calendario
    utils/api.js          chiamate al server
server/
  index.js                avvio di Express e rotte
  config/database.js      scelta tra MySQL e SQLite
  middleware/auth.js      controllo del token e del ruolo admin
  models/                 User, Book, Category, Loan, Review, Quote; index.js con le relazioni
  routes/                 auth, books, categories, loans, quotes, reviews, users
  services/email.js       invio delle email
  services/cronJobs.js    controlli automatici sui prestiti
  migrations/             un solo script isolato (non è un sistema di migrazioni)
  seeders/                dati di prova
  seed.js                 ATTENZIONE: cancella tutte le tabelle
  public/                 copia vecchia della build (da eliminare)
```

## Database
| Tabella | Contenuto |
|---|---|
| User | dati e ruolo dell'utente, documento d'identità |
| Book | titolo, autore, ISBN, copertina, codice d'archivio, copie totali e disponibili |
| Category | categorie; un libro può averne più di una (tabella `BookCategory`) |
| Loan | prestito: stato, inizio, fine prevista, restituzione effettiva |
| Review | recensione, visibile solo dopo l'approvazione; anche di chi non è registrato |
| Quote | citazioni mostrate a caso |

Stati di un prestito: `richiesto` → `approvato` → `restituito`, oppure `richiesto` → `rifiutato`.
Le copie disponibili calano all'approvazione e risalgono alla restituzione. `scaduto` è previsto ma mai assegnato.

## API
| Indirizzo | Operazioni | Accesso |
|---|---|---|
| `/api/auth` | registrazione, login, recupero password | pubblico |
| `/api/auth/me` | dati dell'utente collegato | utente |
| `/api/books`, `/api/categories` | lettura | pubblico (modifiche: admin) |
| `/api/loans` | richiesta, elenco, annullamento | utente (cambio di stato: admin) |
| `/api/reviews` | lettura e invio | pubblico (moderazione: admin) |
| `/api/quotes/random` | citazione a caso | pubblico |
| `/api/utenti/profilo` | lettura e modifica del proprio profilo | utente |

## Email e controlli automatici
Le email partono da Gmail (Google Workspace): benvenuto, recupero password, nuova richiesta (agli admin), esito della richiesta, restituzione.

- Ogni giorno alle 8:00: promemoria per i prestiti che scadono tra 3 giorni.
- Ogni giorno alle 9:00: avviso all'utente in ritardo (dopo 1 giorno, poi ogni 5) e agli admin al quinto giorno.

## Scelte tecniche
- **React + Tailwind**: sviluppo veloce e interfaccia adatta allo smartphone.
- **Sequelize**: lo stesso codice funziona con SQLite e con MySQL.
- **JWT**: nessuna sessione da conservare sul server.

## Colori e leggibilità
Colori attuali (`client/src/index.css`):

| Uso | Nome Tailwind | Colore |
|---|---|---|
| Principale | `primary` | `#1a5e6a` petrolio scuro |
| Secondario | `secondary` | `#e21f1d` rosso |
| Accento | `accent` | `#ffcc00` giallo |
| Sfondo chiaro | `bg-light` | `#d1e9ff` celeste |

Nessun font personalizzato. Alcuni componenti e le email hanno ancora colori scritti a mano.
`client/tailwind.config.js` non è usato: Tailwind 4 legge i colori dal CSS.

Riferimento per il restyling, il nuovo sito neunoi.it (letto dal CSS il 24/11/2026). È un riferimento, non un modello da copiare:
- **Colori**: petrolio `#60B6BF` (scuro `#4ea3ac`, chiari `#8ecdd3` e `#c8eaed`), rosso `#D92534` (scuro `#b81f2b`, chiaro `#fce8ea`),
  giallo `#F2CB05` (scuro `#d4b104`), testo `#3a3a3a`, quasi bianco `#F2F0F0`.
- **Font**: Work Sans (testi e pulsanti), Libre Baskerville (titoli), Anton (titoli grandi), Barlow Condensed, Caveat; OpenDyslexic per l'accessibilità.
- **Forme**: angoli 2/4/8 px, ombre leggere, interlinea 1.7. Logo: `https://neunoi.it/logo.svg`.

## Deploy
Hosting Keliweb, cPanel. Procedura **da verificare** al prossimo rilascio:
1. Compilare il client in locale (`cd client && npm run build`) e copiare il contenuto di `client/dist` nella radice.
2. Dopo il merge: cPanel → Git Version Control → aggiornare dal branch collegato.
3. Se sono cambiate le librerie: `npm install` da "Setup Node.js App".
4. Riavviare l'app e controllare il sito.

La configurazione di produzione (`.env` o variabili in cPanel) non è in git: le voci sono in `server/.env.example`, più `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`.
