# 2. ✅ `SelectMuscleGroupsFragment` - Výběr partií

Tento fragment má jediný úkol: zobrazit seznam všech svalových partií a umožnit uživateli vybrat více možností.

### Klíčové komponenty

* **`fragment_select_muscle_groups.xml` (Layout):**
    * `RecyclerView` (`muscleGroupsRecyclerView`) pro zobrazení seznamu.
    * Tři `MaterialButton` (`btnConfirm`, `btnCancel`, `btnClear`) pro ovládání.

* **`list_item_muscle_group.xml` (Layout řádku):**
    * Jednoduchý `CheckBox` (`cbMuscle`), který slouží jako šablona pro každou položku v `RecyclerView`.

* **`MuscleGroupAdapter.kt` (Adaptér):**
    * Hlavní mozek seznamu. V konstruktoru přebírá seznam *všech* partií a `MutableSet` *aktuálně vybraných* partií.
    * **`onBindViewHolder`**: Nastaví `CheckBox`u text (např. "Hrudník") a stav `isChecked` podle toho, zda je název partie obsažen v `MutableSet` vybraných.
    * **`setOnCheckedChangeListener`**: Uvnitř `onBindViewHolder` je na `CheckBox` nastaven listener. Pokud uživatel zaškrtne políčko, název partie se **přidá** do `MutableSet`. Pokud ho odškrtne, **odebere se**. Tím je zaručeno, že `Set` v adaptéru je vždy aktuální.

* **`SelectMuscleGroupsFragment.kt` (Logika):**
    * `onViewCreated()`: Zde se načtou argumenty (`currentSelection`) poslané z `AddExerciseFragment`. Tyto argumenty se použijí k inicializaci `MutableSet`u pro adaptér.
    * **Logika tlačítek:**
        * `btnCancel`: Pouze zavolá `findNavController().popBackStack()` (vrátí se zpět beze změny).
        * `btnConfirm`: Zavolá pomocnou funkci `sendResultAndClose(adapter.getSelectedGroups())`, která odešle data zpět.
        * `btnClear`: Zavolá `sendResultAndClose(emptyList())`, čímž efektivně vymaže výběr.

Další krok: [3. Komunikace mezi fragmenty - Posílání dat](./3-Komunikace-mezi-fragmenty-Posílání-dat.md)