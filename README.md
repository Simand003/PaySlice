# PaySlice

*[English version](README.en.md)*

App Android per gestire conti, transazioni e categorie di spesa, con conversione di valuta (tassi BCE) e sincronizzazione su Firebase.

Progetto universitario del gruppo **Bug Buster**:

- 894505 - Renna Simone (Referente)
- 899684 - Saad Christian
- 886152 - Zaffarano Matteo
- 851694 - Barroga Joemar

Gli screenshot sono nella cartella `screenshots/`, la documentazione in `documentazione/`.

## Configurare il proprio Firebase

Il repository **non** contiene le credenziali Firebase del progetto originale: per compilare ed eseguire l'app serve un progetto Firebase tuo. Richiede circa 10 minuti.

### 1. Crea il progetto
1. Vai su [console.firebase.google.com](https://console.firebase.google.com) e crea un nuovo progetto.
2. Aggiungi un'app **Android** con package name `com.example.payslice`.
3. Inserisci l'impronta **SHA-1** della tua chiave di debug (serve per l'accesso con Google). La ottieni da Android Studio con il task Gradle `signingReport`, oppure da terminale:
   ```bash
   ./gradlew signingReport
   ```
4. Scarica il file `google-services.json` e copialo in `app/google-services.json`. Il file è nel `.gitignore`: non va mai committato.

### 2. Attiva l'autenticazione
In **Authentication → Sign-in method** attiva:
- **Email/Password**
- **Google**

Dopo aver attivato Google, scarica di nuovo `google-services.json`: così include il client OAuth usato per l'accesso con Google.

### 3. Crea il Realtime Database
1. In **Realtime Database → Crea database** scegli una regione e avvia in **modalità bloccata**.
2. Nella scheda **Regole** incolla il contenuto di [`database.rules.json`](database.rules.json) e pubblica. Con queste regole ogni utente può leggere e scrivere solo i propri dati (`users/<uid>`), e nessuno può accedere senza login.
3. Copia l'URL del database (in alto nella pagina dati, ad esempio `https://<progetto>-default-rtdb.europe-west1.firebasedatabase.app/`).

### 4. Configura `local.properties`
Nel file `local.properties` alla radice del progetto (creato da Android Studio, anche questo escluso da git) aggiungi:
```properties
firebase.database.url=https\://<progetto>-default-rtdb.<regione>.firebasedatabase.app/
```
Il `:` va scritto `\:`, come nel resto del file.

### 5. Avvia
Sincronizza Gradle e avvia l'app da Android Studio.

## Struttura dei dati

```
users/
  <uid>/            dati del profilo
    conti/          conti dell'utente
    transazioni/    transazioni dell'utente
```
