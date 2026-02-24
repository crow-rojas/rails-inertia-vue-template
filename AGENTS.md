# Flaco

Nutritionist SaaS. Minimalist Apple-style UI. "Avena-killer."

## Stack

| Layer | Tech |
|-------|------|
| Backend | Rails 8, Ruby 4.0 |
| Frontend | Vue 3 + TypeScript (Inertia.js) |
| UI | shadcn-vue + Tailwind CSS 4 |
| Bridge | Inertia.js — no API mode, no vue-router |
| Build | Vite (`vite_rails` gem) + Bun |
| DB | PostgreSQL 17 (ActiveRecord) |
| Auth | Session-based (`has_secure_password` + Authentication Zero) |
| Mobile | Capacitor 8 (future) |
| i18n | vue-i18n (`es` default, `en`) |

## Docs

| Topic | URL |
|-------|-----|
| Inertia Rails | https://inertia-rails.dev/ |
| Inertia Rails Cookbook | https://inertia-rails.dev/cookbook/integrating-shadcn-ui |
| Inertia.js | https://inertiajs.com/ |
| Vue 3 | https://vuejs.org/guide/introduction.html |
| shadcn-vue | https://www.shadcn-vue.com/docs |
| Tailwind CSS 4 | https://tailwindcss.com/docs |
| Vite Ruby | https://vite-ruby.netlify.app/ |
| Pinia | https://pinia.vuejs.org/ |

## How Inertia Works

Rails controllers render Vue components directly — no JSON API, no vue-router.

```ruby
render inertia: 'Patients/Show', props: {
  patient: patient.as_json(include: :latest_measurement)
}
```

```vue
<script setup lang="ts">
defineProps<{ patient: Patient }>()
</script>
```

- Rails owns routing, sessions, CSRF, auth.
- `<Link>` component for navigation. `useForm()` for submissions. Errors flow back automatically.
- Layouts assigned per-page or globally via `createInertiaApp` resolve function.
- Auth pages override: `defineOptions({ layout: AuthLayout })`.

## Project Structure

```
app/
├── controllers/              # Render Inertia responses (not ERB)
├── models/                   # ActiveRecord models
├── services/                 # Service objects for complex ops
├── policies/                 # Authorization
├── views/layouts/            # Root HTML shell (Vite + Inertia)
├── frontend/                 # All Vue/TS code
│   ├── entrypoints/          # inertia.ts, application.css
│   ├── pages/                # Vue pages (match controller actions)
│   ├── components/           # Reusable + ui/ (shadcn-vue)
│   ├── composables/          # use* hooks
│   ├── layouts/              # DashboardLayout, AuthLayout
│   ├── stores/               # Pinia (global client state only)
│   ├── lib/                  # Shared helpers
│   ├── types/                # TypeScript types
│   └── i18n/locales/{es,en}/ # One JSON per domain
config/routes.rb              # All routing (Rails standard)
config/initializers/inertia_rails.rb
db/migrate/
spec/                         # RSpec + Vitest
```

## Data Models

### User
`users`: id, email (unique), password_digest, name, role (enum: nutritionist|patient), nutritionist_id (FK→users nullable). `has_secure_password`. String-backed enums.

### Patient
`patients`: patient_id (PK, FK→users), phone, date_of_birth, sex (enum: male|female|other), occupation, allergies, dietary_restrictions, medical_notes.

### PatientMeasurement
`patient_measurements`: patient_id, date, weight_kg, height_cm, body_fat_pct, waist/hip/arm/chest/thigh/calf_cm, 6 skinfold sites, wrist/elbow diameters, bioimpedance_file_url, bioimpedance_kcal, notes.

### PatientGoal
`patient_goals`: patient_id, goal_type (enum: weight_loss|muscle_gain|maintenance|clinical), target_weight_kg, target_calories, activity_level (enum: sedentary|light|moderate|active|very_active), notes.

### ClinicalHistory
`clinical_histories` (1:1 patient): consultation_motive, medical_conditions, gi_problems (jsonb), family_history (jsonb array), medications, substances (jsonb: tobacco/alcohol/other), stress (1-10), sleep, exercise, bristol_scale (1-7), gynecological fields (conditional on sex=female).

### DietaryProfile
`dietary_profiles` (1:1 patient): dietary_regime (enum), allergies, intolerances, food_preparer (enum), meal_schedule (jsonb), liquid_intake (jsonb), recall_24h, weekend_differences.

## Routes

```ruby
# Auth
get/post 'login' → auth/sessions#new/create
delete 'logout' → auth/sessions#destroy
get/post 'register' → auth/registrations#new/create

root 'dashboard#index'
get/patch 'settings'

resources :patients do
  resource :clinical_history, only: [:show, :create, :update]
  resource :dietary_profile, only: [:show, :create, :update]
  resources :measurements, only: [:index, :create]
  resources :goals, only: [:index, :create]
end

post 'upload/bioimpedance' → uploads#bioimpedance
```

## Design Patterns

### Rails
- **Inertia-first.** `render inertia:` not JSON. Only add API endpoints when genuinely needed.
- **Service objects** for complex operations (patient creation, dietocalculation).
- **Scoping:** Always through `current_user`. Nutritionists see only their patients.
- **String-backed enums.** Never integer-backed.
- **JSONB** for structured data (GI problems, family history, substances, meal schedule, liquid intake).
- **RESTful resources.** Skinny controllers, fat models/services.

### Vue
- **SFCs only:** `<script setup lang="ts">`. No Options API.
- **shadcn-vue first.** Use primitives before custom. Customize via Tailwind classes.
- **Composables:** `use*` convention, project-specific: `useFlaco*`.
- **State:** Inertia props for page data. Pinia only for global client state (sidebar, locale). Composables for shared logic. Refs for local state.
- **Navigation:** `<Link>` or `router.visit()`. Never `<a href>` for internal links.
- **Forms:** `useForm()` — validation errors from Rails flow back automatically.

### i18n
- `vue-i18n`. Default: `es`. Cookie: `flaco_lang`.
- One file per domain: `common`, `auth`, `nav`, `dashboard`, `patients`, `nutrition`, `settings`, `clinical-history`, `dietary-profile`.
- Templates: `$t('key')`. Script: `const { t } = useI18n()`.
- Reactive options must be `computed()`. Always add both locales.

## Testing

### Backend (RSpec)
- Model: RSpec + Shoulda Matchers (`spec/models/`)
- Request: RSpec + FactoryBot (`spec/requests/`)
- Service: RSpec (`spec/services/`)
- Inertia: `have_rendered_component`, `have_passed_prop`

### Frontend (Vitest)
- Unit: pure functions (`spec/frontend/unit/`)
- Component: Vue Test Utils (`spec/frontend/components/`)
- Locale-agnostic assertions. `vi.useFakeTimers()` for dates.

### Coverage
80% minimum (backend: simplecov, frontend: @vitest/coverage-v8).

## Git Hooks (Lefthook)
- `pre-commit`: Lint staged (Rubocop for .rb, ESLint for .ts/.vue)
- `pre-push`: Full test suite, blocks if tests fail or coverage < 80%

## Coding Principles

- Single deployable app. Frontend (`app/frontend/`) is part of Rails, not a separate package.
- Responsive + touch-friendly (44px min tap targets, `env(safe-area-inset-*)`).
- TypeScript strict on frontend. Rubocop defaults on backend.
- Capacitor wraps Vite production build. No SSR.
