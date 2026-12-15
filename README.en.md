# PaySlice

*[Versione italiana](README.md)*

PaySlice is an Android app for tracking personal finances: accounts, transactions and spending categories, with a currency converter based on the European Central Bank's daily exchange rates. Data is stored locally and synced to Firebase, so it follows the user across devices.

It was built as a university project by the **Bug Buster** team (Renna Simone, Saad Christian, Zaffarano Matteo, Barroga Joemar).

Screenshots are in [`screenshots/`](screenshots/). The full project documentation (in Italian) is in [`documentazione/`](documentazione/).

## Features

- Sign up and log in with email/password or a Google account
- Create, edit and delete accounts (*conti*)
- Record income and expense transactions (*transazioni*) and assign them to categories (*categorie*)
- Browse transactions by account or by category
- Convert between currencies using the ECB's daily reference rates
- Offline-first storage with cloud sync per user

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 8 |
| Platform | Android, minSdk 24, targetSdk 34 |
| Build | Gradle (Kotlin DSL) with a version catalog, AGP 8.6 |
| UI | AndroidX, Material Components, Navigation component, View/Data Binding |
| Local storage | Room 2.6 |
| Cloud | Firebase Authentication, Firebase Realtime Database |
| Networking | Retrofit 2.9 with the SimpleXML converter |
| Images | Picasso |

## Architecture

The app follows the **MVVM** pattern with a repository layer:

```
UI (Activities / Fragments)
        │  observes LiveData
        ▼
ViewModel  ──  created by its ViewModelFactory
        │
        ▼
Repository  ──  single entry point for each entity
     │                     │
     ▼                     ▼
Local data source     Remote data source
(Room DAOs)           (Firebase Realtime Database)
```

Each repository writes to the local Room database and mirrors the change to Firebase, under the signed-in user's node. The currency converter calls the ECB API directly through Retrofit.

## Code tour

All sources are in `app/src/main/java/com/example/payslice/`.

| Package | What it contains |
|---|---|
| `model/` | Entities and data classes: `Conto` (account), `Transazione` (transaction), `Categoria` (category), `User`, and the classes that map the ECB XML response (`ExchangeRates`, `ExchangeRate`, `Rate`) |
| `database/` | `PaySliceDatabase` (Room database) and the DAOs for each entity |
| `source/local/` | Local data sources that wrap the DAOs |
| `source/remote/` | Firebase data sources for accounts and transactions |
| `source/user/` | Authentication with Firebase (email/password and Google) |
| `repository/` | Repositories that combine local and remote sources; `repository/user/` handles the user session |
| `api/` | `ECBApiService`, the Retrofit interface for the ECB exchange rates feed |
| `ui/welcome/` | `LoginActivity` with the login and registration fragments and `UserViewModel` |
| `ui/home/` | `HomeActivity`, the fragments for home, accounts and categories, the activities to manage accounts and transactions, the currency converter, confirmation dialogs and ViewModels |
| `adapter/` | RecyclerView adapters for lists of accounts, transactions, categories and exchange rates |
| `util/` | Constants, a Room type converter for dates and LiveData helpers |

Navigation is defined in two graphs in `app/src/main/res/navigation/`: `welcome_nav_graph.xml` (authentication) and `home_nav_graph.xml` (main app).

Class and variable names are in Italian. Quick glossary: *conto* = account, *transazione* = transaction, *categoria* = category, *gestisci* = manage, *converti valuta* = convert currency, *cancellazione* = deletion.

## Firebase data structure

```
users/
  <uid>/            user profile
    conti/          the user's accounts
    transazioni/    the user's transactions
```

The security rules in [`database.rules.json`](database.rules.json) let each user read and write only their own `users/<uid>` node.

## Running the project

This repository contains **no Firebase credentials**. To build and run the app you need your own Firebase project.

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com) and add an **Android** app with package name `com.example.payslice`.
2. Add your debug key's **SHA-1** fingerprint (needed for Google Sign-In). Get it with:
   ```bash
   ./gradlew signingReport
   ```
3. In **Authentication → Sign-in method**, enable **Email/Password** and **Google**.
4. Download `google-services.json` and place it in `app/`. Download it after enabling Google sign-in, so it includes the OAuth client. The file is git-ignored.
5. Create a **Realtime Database** in locked mode. Then paste the contents of `database.rules.json` into its **Rules** tab and publish.
6. Add the database URL to `local.properties` in the project root. This file is git-ignored too:
   ```properties
   firebase.database.url=https\://<project>-default-rtdb.<region>.firebasedatabase.app/
   ```
7. Open the project in Android Studio, sync Gradle and run.

The database URL is read at build time and exposed as `BuildConfig.FIREBASE_DATABASE_URL`, which the code uses through `Constants.DATABASE_URL`.
