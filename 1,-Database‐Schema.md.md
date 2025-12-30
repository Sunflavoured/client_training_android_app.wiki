# Databázové Schéma

Aplikace využívá relační databázi Room. Níže je popis entit a jejich vztahů.

## Entity (Tabulky)

### 1. ClientEntity (`clients`)
Reprezentuje klienta.
* **PK:** `id` (String/UUID)
* **Vazby:** Rodičovská entita pro `measurements`, `training_sessions`, a klientské `training_units`.

### 2. MeasurementEntity (`measurements`)
Tělesné měření klienta v čase.
* **FK:** `clientId` -> `ClientEntity.id` (ON DELETE CASCADE)

### 3. ExerciseEntity (`exercises`)
Knihovna cviků (zásobník).
* **PK:** `id` (String)
* **Atributy:** name, category (Enum), muscleGroups (List<String>), mediaUrl.

### 4. TrainingUnitEntity (`training_units`)
Představuje šablonu tréninku (např. "Záda a Biceps A").
* **PK:** `id` (String)
* **Logika:**
    * Pokud `clientId` IS NULL -> Globální šablona (viditelná všude).
    * Pokud `clientId` IS NOT NULL -> Šablona specifická pro klienta.
* **FK:** `clientId` -> `ClientEntity.id`

### 5. TrainingUnitExerciseEntity (`training_unit_exercises`)
Vazební tabulka M:N (resp. 1:N z pohledu Unit), která přiřazuje cvik do tréninkové jednotky a definuje parametry.
* **FK:** `trainingUnitId` -> `TrainingUnitEntity.id` (CASCADE)
* **FK:** `exerciseId` -> `ExerciseEntity.id` (CASCADE)
* **Atributy:** sets, reps, weight, restSeconds.

### 6. TrainingSessionEntity (`training_sessions`)
Konkrétní naplánovaný trénink v kalendáři.
* **FK:** `clientId` -> `ClientEntity.id`
* **Atributy:** dateInMillis, isCompleted.

## ER Diagram
<img width="1231" height="811" alt="ER diagram" src="https://github.com/user-attachments/assets/5d5b9aa5-103d-40b5-a90d-14424893772a" />
