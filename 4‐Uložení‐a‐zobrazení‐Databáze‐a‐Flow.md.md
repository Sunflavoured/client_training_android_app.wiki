# 4. 💾 Uložení a zobrazení - Databáze a Flow

Poslední krok je uložení dat a jejich zobrazení v hlavním seznamu `ExerciseFragment`.

### Uložení cviku (`AddExerciseFragment.kt`)

Logika je v `setupSaveButton()`.

1.  **Validace:** Zkontroluje, zda jsou vyplněna povinná pole (název, kategorie atd.).
2.  **Vytvoření objektu:** Vytvoří novou instanci `Exercise`, kde `id` je `UUID.randomUUID().toString()`, `isDefault` je `false`, a seznam `muscleGroups` je převzat z `selectedMuscleGroups`.
3.  **Uložení:** Spustí `lifecycleScope.launch` a zavolá `suspend` funkci `repository.addExercise(newExercise)`.
4.  **Návrat:** Po uložení zobrazí `Toast` a zavolá `requireActivity().onBackPressedDispatcher.onBackPressed()`, čímž se vrátí na předchozí obrazovku (`ExerciseFragment`).

```kotlin
lifecycleScope.launch {
    repository.addExercise(newExercise)
    Toast.makeText(requireContext(), "Cvik uložen", Toast.LENGTH_SHORT).show()
    // Návrat na seznam cviků
    requireActivity().onBackPressedDispatcher.onBackPressed() 
}
```

### Automatické zobrazení (`ExerciseFragment.kt`)

Zde se ukazuje síla reaktivního programování. `ExerciseFragment` nemusí dělat **nic** speciálního, aby se seznam aktualizoval.

1.  **`ExerciseRepository.kt`**: Funkce `getAllExercisesFlow()` kombinuje defaultní cviky z JSON a "custom" cviky z `Room` (které vrací `Flow`).
    ```kotlin
    fun getAllExercisesFlow(): Flow<List<Exercise>> {
        // ...
        return exerciseDao.getAllExercises().map { customEntities ->
            val customExercises = customEntities.map { it.toExercise() }
            defaultExercises + customExercises
        }
    }
    ```
2.  **`ExerciseFragment.kt`**: Ve `onViewCreated` (nebo `observeExercises`) se napojí na tento `Flow`.
    ```kotlin
    private fun observeExercises() {
        viewLifecycleOwner.lifecycleScope.launch {
            repository.getAllExercisesFlow().collect { exercises ->
                // Pokaždé, když se data v databázi změní,
                // tento 'collect' blok se spustí znovu s novým seznamem
                allExercises = exercises
                filterExercises(binding.searchEditText.text.toString())
            }
        }
    }
    ```

**Jak to funguje:**
Když `AddExerciseFragment` zavolá `repository.addExercise()`, `Room` uloží data. Protože `exerciseDao.getAllExercises()` vrací `Flow`, `Room` automaticky detekuje změnu a "vypustí" (emit) nový, aktuální seznam cviků.

`Flow` v `ExerciseFragment` tuto změnu zachytí, `collect` se znovu spustí, `allExercises` se aktualizuje a zavolá se `filterExercises()`, které předá nová data do adaptéru. Uživatel tak okamžitě vidí svůj nový cvik v seznamu.