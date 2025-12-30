# Trainer App - Dokumentace

Aplikace pro osobní trenéry umožňující správu klientů, evidenci měření, knihovnu cviků a tvorbu tréninkových plánů.

## Tech Stack
* **Jazyk:** Kotlin
* **Architektura:** MVVM (Model-View-ViewModel)
* **UI:** XML Layouts + ViewBinding
* **Databáze:** Room Database (SQLite wrapper)
* **Asynchronní operace:** Kotlin Coroutines & Flow
* **Navigace:** Android Jetpack Navigation Component (Single Activity Architecture)

## Struktura projektu (Packages)
* `ui`: Fragmenty, Adaptery, ViewModely (rozděleno dle features: `client`, `exercise`, `training`).
* `data`:
    * `database`: Room Database konfigurace.
    * `dao`: Data Access Objects (SQL dotazy).
    * `entity`: Definice tabulek (@Entity).
    * `repository`: Abstrakce nad daty pro ViewModely.
* `model`: Doménové modely a pomocné třídy (data classes bez Room anotací).