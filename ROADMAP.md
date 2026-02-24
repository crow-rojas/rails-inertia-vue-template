# Flaco — Roadmap

## Migration Context

Previous codebase (Nuxt 4 + Drizzle ORM + Nuxt UI) completed through Phase 3. All domain logic, data models, and business rules carry over to Rails + Inertia.

**Current task:** Bootstrap from [vue-starter-kit](https://github.com/inertia-rails/vue-starter-kit), port Phases 1-3, then continue forward.

Phase 1 ✅ → Phase 2 ✅ → Phase 2.5 ✅ → Phase 3 ✅ → **Phase 4** → Phase 5 → Phase 6 → Phase 7 → Phase 8

---

## Completed Phases

### Phase 1 — App Shell, Database, Auth ✅

- Dashboard shell (sidebar: Inicio, Mis Pacientes, Configuración) + auth layout (centered card).
- Session-based auth (scrypt hashing). Login, register, logout. Global auth middleware.
- `users` table with `role` enum (`nutritionist` | `patient`). Patients linked via `nutritionist_id` FK.
- PostgreSQL 17 via Docker. Seed script with test nutritionist + patients.

### Phase 2 — Basic Patient Management ✅

- `patients` table (phone, DOB, sex, occupation, allergies, dietary restrictions, medical notes).
- `patient_measurements` — weight, height, body fat %, circumferences, skinfolds, bioimpedance.
- `patient_goals` — goal type, target weight, target calories, activity level.
- Patient list with search, guided intake wizard (multi-step), patient detail with tabs.
- `useFlacoNutritionCalc` composable: BMR (Mifflin-St Jeor, Harris-Benedict), TDEE, BMI, ideal weight, macro split.

### Phase 2.5 — i18n ✅

- Full `es` + `en` locale support. Default: `es`. Cookie-persisted (`flaco_lang`).
- One JSON file per domain. Language switcher in Settings.

### Phase 3 — Clinical History (Historia Clínica) ✅

- `clinical_histories` table (1:1 with patient): consultation motive, medical conditions, GI problems (JSONB), family history (JSONB), medications, substances, stress, sleep, exercise, bowel (Bristol scale), gynecological data.
- `dietary_profiles` table (1:1 with patient): dietary regime, allergies, intolerances, meal schedule (JSONB), liquid intake (JSONB), 24h recall.
- Components: BristolChart, FamilyHistoryBuilder, GIChecklistField, SubstanceField.
- 8-section intake stepper: General Data → Consultation Objective → Medical History → Gynecological → Lifestyle → Dietary Habits → Anthropometry → Goals + Notes.
- Full CRUD for clinical history + dietary profile per patient.

### Test Coverage ✅

- Unit: nutrition calculator formulas.
- Request: auth, patient CRUD, measurement CRUD, goal CRUD, clinical history CRUD, dietary profile CRUD.
- Component: NutritionSummary, PatientCard, layouts, auth pages, dashboard, patient pages.
- 80% coverage threshold enforced.

---

## Remaining Phases

### Phase 4: Enhanced Calculators

- Additional BMR formulas: FAO/OMS, Shils, Schofield (pediatric). Nutritionist chooses per patient.
- Custom activity factor: numeric input (any float) with range guide instead of fixed enum.
- Macro calculation modes: percentage (current) + g/kg/day.
- InBody comparison: side-by-side formula kcal vs bioimpedance kcal.

### Phase 5: Food Equivalents System & Meal Planning

Country-agnostic pluggable architecture. SMAE (Mexico) ships first; adding a new country = data rows only.

| Model | Purpose |
|-------|---------|
| `EquivalentsSystem` | System registry (code, country, version) |
| `FoodGroup` | Groups per system (cereals, legumes, vegetables, fruits, dairy, meat, fats, sugars) |
| `FoodGroupMacro` | Average kcal/protein/carbs/fat per equivalent in each group |
| `FoodItem` | Individual foods per group (`source: "system" | "custom"`) |
| `MealPlan` | Plan per patient (draft/active/archived), linked to equivalents system |
| `MealPlanDay` | Day 1-7 per plan |
| `MealPlanItem` | Food items assigned to meal times per day |

**Dietocalculation pipeline:** total kcal → distribute macros → convert to equivalents via `FoodGroupMacro` → distribute across 3-6 meals → triple view (equivalents | kcal | grams).

### Phase 6: Follow-up Consultations

- `Consultation` model (initial | follow_up) with measurement snapshot.
- `FollowUpResponse`: hunger, anxiety, inflammation, bowel changes, plan adherence (1-10), sleep, water, exercise, foods to add/remove.
- Automatic comparison: current vs previous measurements with delta highlights.
- Progress charts (weight over time, body composition trends).

### Phase 7: Dashboard, Patient Portal & Communication

- Enhanced nutritionist dashboard: active patient count, expired plans, recent activity, upcoming appointments.
- Patient portal: dedicated layout, read-only meal plan, measurement history, progress charts.
- WhatsApp click-to-chat links. Appointment scheduling with `Appointment` model.

### Phase 8: Polish & Post-MVP

- PDF export (branded meal plan PDFs).
- Recipe template library.
- Supplement tracking.
- Capacitor iOS/Android builds.
- Additional equivalents systems (Chile, Argentina — data-only inserts).
- E2E tests (Playwright).
