# Architektura a Návrhové vzory

## MVVM (Model-View-ViewModel)
Používáme MVVM pro oddělení logiky od UI.
1.  **View (Fragment):** Stará se pouze o zobrazení dat a zachytávání kliknutí.
2.  **ViewModel:** Drží stav UI (StateHolder), přežívá rotaci displeje, komunikuje s Repository.
3.  **Repository:** Jediný zdroj pravdy pro data. Rozhoduje, zda se data berou z DB nebo (v budoucnu) ze sítě.

## Zpracování Dat: Coroutines & Flow

### Proč Flow? (`kotlinx.coroutines.flow.Flow`)
Pro **čtení dat (SELECT)** používáme `Flow`.
* **Důvod:** Room automaticky notifikuje `Flow` při jakékoliv změně v tabulce. UI je tak "reaktivní" - pokud přidáme klienta, seznam se sám aktualizuje bez nutnosti volat `refresh()`.
* **Použití:** `fun getAllClients(): Flow<List<ClientEntity>>`

### Proč Suspend Functions?
Pro **jednorázové operace (INSERT, UPDATE, DELETE)** používáme `suspend` funkce.
* **Důvod:** Tyto operace trvají určitý čas a nesmí blokovat hlavní vlákno (UI). Coroutines umožňují psát asynchronní kód sekvenčně.
* **Použití:** `suspend fun insertClient(client: ClientEntity)`

## Repozitáře (Repositories)
Každá hlavní doménová oblast má svůj repozitář:
* `ClientRepository`: Spravuje klienty a jejich data.
* `ExerciseRepository`: Spravuje knihovnu cviků.
* `TrainingUnitRepository`: Spravuje šablony tréninků a jejich skladbu.

Důvodem je **Separation of Concerns** (oddělení odpovědností) a čistší kód ve ViewModelech.