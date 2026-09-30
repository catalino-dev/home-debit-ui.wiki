# Frontend Architecture

Maps the Flutter app's entry point, screens, reusable widgets, model,
utilities, theme, and service responsibilities, including Week 2 profile
editing. For the rules to follow when **adding** new
components, see [Frontend Component Standards](Frontend-Component-Standards).

## Component map

| Area | Files | Responsibility |
|---|---|---|
| App bootstrap | `lib/main.dart` | Calls `runApp`, sets the app theme/title, and selects the registration screen. |
| Screens | `lib/screens/` | Registration form, profile display, and profile editing (`edit_profile_screen.dart`). |
| Reusable UI | `lib/widgets/` | `AppCard`/`AppLabelValue`, `AppTextField`, `AppPrimaryButton`, `AppSecondaryButton`, `AppErrorMessage`. |
| Domain data | `lib/models/customer.dart` | Immutable customer values (`int? id`, three required strings, `String? nickname`) with JSON mapping and value equality. |
| Utilities | `lib/utils/` | `CustomerValidators` (shared by Registration and Edit) and the `nullIfBlank` string extension. |
| API configuration | `lib/config/api_config.dart` | Selects a platform-aware local API URL with an optional `API_BASE_URL` override. |
| Service boundary | `lib/services/customer_service.dart` | `register` (`POST`) and `update` (`PUT`), mapping responses and errors from the Spring API. |
| Theme | `lib/theme/` | Shared colors, spacing, text styles, and Material theme. |
| Tests | `test/` | Mocked HTTP service, model/utility, Week 1 widget, and Week 2 profile/edit widget tests. |

## Runtime flow

```mermaid
flowchart LR
    subgraph Flutter["home-debit-ui (Flutter web)"]
        M[main.dart<br/>MyApp] --> R[RegistrationScreen<br/>StatefulWidget]
        R -->|valid submit| S[CustomerService]
        R -->|"success (Customer with id)"| P[ProfileScreen<br/>StatefulWidget<br/>owns saved customer]
        P -->|"Edit Profile (push)"| E[EditProfileScreen<br/>StatefulWidget<br/>owns draft]
        E -->|"pop(saved) / pop() on Cancel"| P
        E -->|valid save| S
        W[["App* widgets<br/>AppTextField · AppPrimaryButton · AppSecondaryButton · AppErrorMessage · AppCard"]] -.-> R
        W -.-> P
        W -.-> E
        T[["lib/theme tokens<br/>AppColors · AppSpacing · AppTextStyles"]] -.-> W
    end
    subgraph Backend["home-debit (Spring Boot, :8080)"]
        C[CustomerController] --> V[CustomerService] --> DB[(PostgreSQL<br/>customer)]
    end
    S -->|"POST /api/customers · PUT /api/customers/{id}"| C
    C -->|"201/200 + persisted JSON / 409 / 400 / 404"| S
```

1. `main()` mounts `MyApp`.
2. `MaterialApp.home` displays `RegistrationScreen`.
3. The stateful registration screen validates inputs and creates a
   `Customer` (a blank optional nickname becomes `null`).
4. `CustomerService.register` sends the registration fields to
   `POST /api/customers` and maps the persisted JSON response to a
   `Customer` including its generated ID.
5. The screen displays a success `SnackBar` and pushes `ProfileScreen`,
   passing the returned backend customer and the same `CustomerService`.
   API and network failures are shown on the form without navigating away.
6. The profile displays the model fields — nickname or `Not provided` — and
   can pop back to registration.
7. **Edit Profile** pushes `EditProfileScreen` with the current customer.
   Save calls `CustomerService.update` (`PUT /api/customers/{id}`) and pops
   with the saved customer; the profile replaces its state with it. Cancel
   pops with no result and the profile is unchanged. Back navigation is
   blocked while a save is in flight.

## Design decisions

* Screen-specific mutable state (`_isSubmitting`, `_isSaving`,
  `_errorMessage`) stays in each screen's `State`; `setState` rebuilds as it
  changes.
* `ProfileScreen` became a `StatefulWidget` in Week 2 because it owns the
  **saved** customer and must replace it after an edit. The **unsaved** draft
  lives only in `EditProfileScreen`'s controllers, so Cancel discards it. See
  [Week 2: Edit Customer Profile (US-04)](Week-2-Edit-Customer-Profile).
* Only genuinely optional data is nullable (`id`, `nickname`); see
  [Week 2: Optional Customer Information (US-03)](Week-2-Optional-Customer-Information).
* The reusable widgets centralize input/button/error presentation.
* The service class isolates HTTP, backend response mapping, and transport
  errors from the UI; `register` and `update` share one transport/error
  path.
* `API_BASE_URL` supports environment-specific API hosts; defaults account
  for web and Android emulator networking.
* Controllers are created in `initState` (or as fields) and disposed by the
  owning screen.

## Backend integration boundary

The backend exposes `POST /api/customers`, `GET /api/customers/{id}`, and
`PUT /api/customers/{id}`. Registration and profile editing are integrated;
the profile displays the response from the latest register/update call
rather than re-fetching with `GET`. The backend allows local Flutter web
origins through configurable CORS patterns. See
[Backend: Overview](Backend-Overview) and
[Backend: Customer API](Backend-Customer-API).

## Source code

* [`main.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/main.dart)
* [`registration_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/registration_screen.dart)
* [`profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/profile_screen.dart)
* [`edit_profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/edit_profile_screen.dart)
* [`customer_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/services/customer_service.dart)

## See also

* [Week 1: Overview](Week-1-Overview)
* [Week 2: Overview](Week-2-Overview)
* [Backend: Overview](Backend-Overview)
