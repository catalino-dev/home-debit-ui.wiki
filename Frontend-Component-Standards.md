# Frontend Component Standards

How to build **new** widgets, screens, services, models, and utilities in
`home-debit-ui` so they follow the same design patterns and coding standards
as **self-care-mobile** (the production GMA PH Flutter app), scaled down to a
single-package training project. Read this before adding any new UI or
service code.

## How this maps to self-care-mobile

self-care-mobile is a 60+ package monorepo: feature packages use DDD layers
(`application/`, `domain/`, `infrastructure/`, `presentation/`), a central
design system (`capp_ui_core` with `Koyal*` widgets), bloc + get_it for
state, and repositories returning `Either<Failure, T>`. home-debit keeps the
*rules* but drops the machinery it doesn't need yet:

| self-care-mobile convention | home-debit equivalent |
|---|---|
| `Koyal*` design-system widgets (`capp_ui_core/lib/widgets/`) | `App*` widgets in `lib/widgets/` — `AppTextField`, `AppPrimaryButton`, `AppCard` |
| Semantic theme tokens (`ColorTheme`, `TextStyleTheme`) | `lib/theme/` — `AppColors`, `AppSpacing`, `AppTextStyles`, `AppTheme` |
| Custom lints: `no-native-buttons`, `no-direct-colors`, `no-direct-padding`, `koyal-text` | Same rules, enforced in code review |
| Repository interface + impl returning `Either<Failure, T>` | Service class throwing a typed exception (`CustomerServiceException`) |
| DTO ↔ domain mappers | `fromJson`/`toJson` on the model in `lib/models/` |
| bloc + get_it dependency injection | Constructor-injected services with production defaults |
| `gma_lints` strict shared analysis options | `flutter_lints`; `flutter analyze` must stay clean |

**Graduation rule:** if a feature grows real state orchestration (multiple
async sources, cross-screen state), adopt bloc with sealed states and
constructor-injected service interfaces — don't grow `setState` spaghetti.

## Widget rules

1. **One widget per file** in `lib/widgets/`, snake_case file named after the
   class: `AppDatePicker` → `app_date_picker.dart`.
2. **Name it `App<Thing>`** — the local `Koyal*` analog. Screens never use
   raw Material inputs/buttons when an `App*` equivalent exists.
3. **No raw styles.** Colors only from `AppColors`, spacing only from
   `AppSpacing`, text styles only from `AppTextStyles`. Never `Colors.red`,
   `EdgeInsets.all(16)`, or inline `TextStyle(...)`. Missing token? Add it to
   `lib/theme/` first.
4. **Variants are named constructors**, not boolean soup — like
   `KoyalText.header4(...)`.
5. `const` constructor with `super.key`; prefer `StatelessWidget` unless the
   widget owns animation/controller state.
6. **Widget test** for anything with behavior (validation display, tap
   handling, loading state).

## Screen rules

* File in `lib/screens/`, class `<Thing>Screen`.
* `StatefulWidget` only when the screen owns mutable state (the
  `_isSubmitting` / `_errorMessage` pattern in `registration_screen.dart`);
  pure render of constructor input stays stateless (`profile_screen.dart`).
* **Constructor-inject services with a production default** so tests can pass
  mocks — the `RegistrationScreen(customerService: …)` pattern. Never
  construct `http.Client()` inside a screen.
* Navigation passes typed models (`Customer`), never raw maps.
* Dispose every controller the screen creates.

## Service / model / utility rules

* **Service** (`lib/services/`): one class per backend resource. All HTTP,
  status-code mapping, and error translation live here; throw a typed
  `<Thing>ServiceException` with a user-actionable message per failure mode
  (409 duplicate, 400 validation, network). UI never inspects a raw
  `http.Response`.
* **Model** (`lib/models/`): immutable, `final` fields, `const` constructor,
  `fromJson`/`toJson`. API field names appear in the JSON mapping only.
* **Utility** (`lib/utils/`, create on first use): one concern per file;
  extensions named `<thing>_extension.dart`.
* **Config** (`lib/config/`): anything environment/platform-dependent,
  overridable via `--dart-define` — extend `ApiConfig`, don't scatter
  `kIsWeb` checks.

## Import discipline (review-enforced)

* `package:http` / `dart:convert` are allowed only under `lib/services/`
  (and models for JSON mapping).
* Screens import widgets/theme/services; **widgets never import screens or
  services**.

## End-to-end checklist for a new field or feature

1. **Backend**: Flyway migration → entity → record DTOs with Jakarta
   validation (custom messages) → service → thin controller → test.
2. **Contract**: update [Backend: Customer API](Backend-Customer-API).
3. **Frontend**: model JSON mapping → service (incl. new error modes) →
   theme tokens if new visuals → `App*` widget → screen wiring → validators.
4. **Tests**: mocked service test + widget test; `flutter analyze`,
   `flutter test`, `.\gradlew.bat test`.
5. **Live smoke test** per [Testing and Verification](Testing-and-Verification)
   if the registration flow changed end-to-end.
6. **Docs**: update the docs bundle and this wiki.

## See also

* [Frontend Architecture](Frontend-Architecture)
* [Week 1: Flutter Project and Widget Basics](Week-1-Flutter-Project-and-Widget-Basics)
* [Testing and Verification](Testing-and-Verification)
