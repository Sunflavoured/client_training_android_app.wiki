# Logika a Funkcionalita

## 1. Editor Tréninkových Jednotek (`TrainingUnitEditorFragment`)
Toto je nejkomplexnější obrazovka. Umožňuje skládat trénink z cviků.

* **Workflow:**
    1.  Uživatel zadá název a poznámku.
    2.  Klikne na "Přidat cvik" -> Navigace do `ExercisePickerFragment`.
    3.  Vybere cvik -> Návrat do Editoru s objektem `Exercise`.
    4.  Cvik se přidá do dočasného seznamu ve `ViewModelu`.
    5.  Uživatel upraví parametry (série, opakování) v `RecyclerView`.
    6.  Tlačítko "Uložit" zapíše hlavičku (`TrainingUnit`) i položky (`TrainingUnitExercise`) do DB v jedné transakci.

* **Technické řešení přenosu dat:**
    * Používáme `SavedStateHandle` z Navigation Component.
    * Objekt `Exercise` implementuje `Parcelable` (pomocí anotace `@Parcelize`), aby mohl být předán mezi fragmenty.

## 2. Tréninkový Kalendář (`TrainingCalendarFragment`)
Zobrazuje naplánované tréninky pro konkrétního klienta.
* Přijímá `clientId` jako argument.
* Používá vlastní kalendářovou logiku (nebo knihovnu), která zobrazuje dny měsíce.
* Data jsou filtrována z DB dle `dateInMillis`.

## 3. Custom Adapters
* **`UnitExerciseEditorAdapter`:** Speciální adaptér obsahující `EditText` prvky. Musí řešit problém s recyklací Views (pomocí `TextWatcher` a ukládání stavu do modelu při každém úhozu klávesy).