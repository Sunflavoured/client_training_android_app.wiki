# 1. ✍️ `AddExerciseFragment` - Sběr dat

Tento fragment slouží jako hlavní formulář pro vytvoření nového cviku.

### Klíčové komponenty

* **`fragment_add_exercise.xml` (Layout):**
    * `TextInputEditText` pro název (`etExerciseName`) a popis (`etExerciseDescription`).
    * `AutoCompleteTextView` pro kategorii (`actvCategory`), který funguje jako klasický "dropdown" (spinner).
    * `AutoCompleteTextView` pro svalové skupiny (`actvMuscleGroups`), který je speciální. Je nastaven tak, aby nebyl editovatelný a pouze **vypadal** jako dropdown.

* **`AddExerciseFragment.kt` (Logika):**
    * `setupCategoryDropdown()`: Naplní `actvCategory` hodnotami z `ExerciseCategory` enum. Také obsahuje logiku pro zobrazení/skrytí pole `tilMuscleGroups` v závislosti na tom, zda je vybrána kategorie "Síla".
    * `setupMuscleGroupsDropdown()`: Toto je klíčová část. Místo otevření dropdownu je na `actvMuscleGroups` a jeho `setEndIconOnClickListener` nastaven `View.OnClickListener`. Tento listener spouští navigaci na `SelectMuscleGroupsFragment`.

### Příklad: Navigace na výběr svalů

Kód v `setupMuscleGroupsDropdown` nespouští dialog, ale navigaci.

```kotlin
private fun setupMuscleGroupsDropdown() {
    // Zakážeme psaní a zaměření, aby to fungovalo jen jako tlačítko
    binding.actvMuscleGroups.keyListener = null
    binding.actvMuscleGroups.isFocusable = false

    // Při kliknutí otevřeme NOVÝ FRAGMENT
    val clickListener = View.OnClickListener {
        // Převedeme náš seznam na pole pro poslání jako argument
        val currentSelection = selectedMuscleGroups.toTypedArray()

        // Použijeme Safe Args pro navigaci a předání aktuálního výběru
        val action = AddExerciseFragmentDirections
            .actionAddExerciseFragmentToSelectMuscleGroupsFragment(currentSelection)

        findNavController().navigate(action)
    }

    binding.actvMuscleGroups.setOnClickListener(clickListener)
    binding.tilMuscleGroups.setEndIconOnClickListener(clickListener)
}
```

Tím zajistíme, že uživatel je přesměrován na specializovanou obrazovku pro výběr.

Další krok -> [2. SelectMuscleGroupsFragment - Výběr partií](./2-SelectMuscleGroupsFragment-Výběr-partií.md)