Architektura a Design Pattern
Aplikace je postavena na moderní architektuře – MVVM (Model-View-ViewModel) s využitím Repository patternu. 

Schéma toku dat:
Database (Room) ↔ DAO ↔ Repository ↔ ViewModel ↔ UI (Fragment/XML)

UI Layer (View): Tvořena Fragmenty a XML layouty. Fragmenty pouze zobrazují data a předávají uživatelské akce do ViewModelu. Používáme ViewBinding pro bezpečný přístup k prvkům UI.

Presentation Layer (ViewModel): ViewModely (AndroidViewModel) drží stav UI a přežijí změny konfigurace (např. otočení displeje). Komunikují s UI pomocí LiveData a asynchronních proudů Flow.

Domain/Data Layer (Repository): Repository slouží jako "Single Source of Truth". ViewModel neví, odkud data pochází (zda z cache nebo DB), pouze si o ně řekne Repozitáři.

Database Layer (Room): Lokální SQLite databáze obalená knihovnou Room.

🛠 Tech Stack & Knihovny
Jazyk: Kotlin (100 %)

Databáze: [Room Persistence Library](https://developer.android.com/training/data-storage/room) – Abstrakce nad SQLite.

Asynchronní programování: [Kotlin Coroutines](https://developer.android.com/kotlin/coroutines) & Flow – Pro neblokující operace na pozadí (I/O).

Architektura UI: Single Activity Architecture.

Navigace: [Jetpack Navigation Component](https://developer.android.com/guide/navigation) + Safe Args pro bezpečné předávání dat mezi fragmenty.

Reaktivní UI: LiveData & StateFlow.

📂 Struktura projektu
Projekt je modulárně rozdělen podle features (funkcionalit), což usnadňuje orientaci v kódu:

1. Data (com.example...data)
Tato vrstva definuje, jak data vypadají a jak se ukládají.

entity: Definice databázových tabulek.

Klíčové entity: ClientEntity, ExerciseEntity, TrainingUnitEntity (šablona), ScheduledWorkoutEntity (plán), WorkoutSessionEntity (historie).

dao (Data Access Objects): Rozhraní definující SQL dotazy.

Např.: ScheduledWorkoutDao řeší vkládání plánů a jejich čtení pro konkrétní dny.

repository: Třídy, které spojují DAO a poskytují čisté API pro ViewModely.

2. UI & Features (com.example...ui)
Logika aplikace rozdělená do logických celků:

client: Správa profilů klientů, evidence měření (AddMeasurementFragment) a detailní náhledy.

exercise: Knihovna cviků. Umožňuje vytvářet cviky a filtrovat je (např. podle svalových partií).

training_unit (Training Editor): Komplexní editor pro tvorbu tréninkových šablon.

Umožňuje skládat cviky za sebe, nastavovat série, opakování, RIR a pauzy.

Podporuje přiřazování tréninků konkrétním klientům nebo tvorbu globálních šablon.

training_calendar: Kalendářové zobrazení.

Vizualizace naplánovaných tréninků (tečky v kalendáři).

Logika plánování (TrainingPickerBottomSheet).

active_workout (Execution): Režim "Právě cvičím".

Dynamické generování formulářů pro série.

Logika kopírování hodnot z předchozích sérií.

Ukládání výsledků do historie (WorkoutSession).

🔑 Klíčové funkcionality (Use Cases)
Správa Klientů: Trenér může evidovat neomezený počet klientů a sledovat jejich tělesné míry v čase.

Tréninkové Jednotky: Flexibilní tvorba tréninkových plánů. Každý cvik v plánu lze detailně konfigurovat (zda sledovat váhu, čas, vzdálenost atd.).

Plánovací Kalendář: Intuitivní přiřazování vytvořených jednotek do kalendáře klienta.

Active Workout (Odcvičení): Interaktivní průvodce tréninkem. Uživatel vidí, co má cvičit, a zapisuje reálné výkony. Data se automaticky ukládají a propisují do historie.