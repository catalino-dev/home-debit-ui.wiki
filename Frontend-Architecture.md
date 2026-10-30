# Frontend Architecture

Maps the Flutter app's entry point, screens, reusable widgets, model,
utilities, theme, and service responsibilities, including Week 2 profile
editing. For the rules to follow when **adding** new
components, see [Frontend Component Standards](Frontend-Component-Standards).

## Component map

| Area | Files | Responsibility |
|---|---|---|
| App bootstrap | `lib/main.dart` | Calls `runApp`; `MyApp` is the composition root that creates `CustomerService` and the profile service once, sets the theme/title, and selects the registration screen. |
| Screens | `lib/screens/` | Registration form, the customer dashboard (`profile_screen.dart` — provides the blocs and renders their states), and profile editing (`edit_profile_screen.dart`). |
| State (BLoC) | `lib/blocs/` | `CustomerProfileBloc` (load / Retry / edit updates) and `AccountStatusBloc` (account-status stream), each with sealed events and states. |
| Reusable UI | `lib/widgets/` | `AppCard`/`AppLabelValue`, `AppTextField`, `AppPrimaryButton`, `AppSecondaryButton`, `AppErrorMessage`, `AppLoadingView`, `AppErrorView` (message + Retry), `AppSwitchTile`, `AppStatusRow`. |
| Domain data | `lib/models/customer.dart`, `account_status.dart` | Immutable customer values (`int? id`, three required strings, `String? nickname`) with JSON mapping and value equality. |
| Utilities | `lib/utils/` | `CustomerValidators` (shared by Registration and Edit), the `nullIfBlank` string extension, and the `syncTimestamp` date extension (`intl`). |
| API configuration | `lib/config/api_config.dart` | Selects a platform-aware local API URL with an optional `API_BASE_URL` override; `USE_BACKEND_PROFILE` switches the profile source to the backend. |
| Service boundary | `lib/services/customer_service.dart` | `register` (`POST`), `update` (`PUT`), and `loadProfile` (`GET`), mapping responses and errors from the Spring API; `savedCustomers` broadcasts every confirmed save. |
| Profile read side | `lib/services/customer_profile_service.dart`, `fake_customer_profile_service.dart` | `CustomerProfileService.loadProfile` returns `Future<Customer>`; the default fake keeps an in-memory copy fed by `savedCustomers`, waits 2 s, and can fail the next load on demand. |
| Account status | `lib/services/account_status_service.dart`, `fake_account_status_service.dart` | `watchStatus` returns `Stream<AccountStatus>`; the fake is an `async*` generator alternating *Synchronizing...* / *Synchronized* every 3 s. |
| Theme | `lib/theme/` | Shared colors, spacing, text styles, and Material theme. |
| Tests | `test/` | Mocked HTTP service, model/utility, Week 1 widget, Week 2 profile/edit widget, Week 3 fake-service and profile-loading, and Week 4 bloc/stream/formatter/dashboard tests. |

## Runtime flow

```mermaid
flowchart LR
    subgraph Flutter["home-debit-ui (Flutter web)"]
        M[main.dart<br/>MyApp] --> R[RegistrationScreen<br/>StatefulWidget]
        R -->|valid submit| S[CustomerService]
        R -->|"success (customer id)"| P[ProfileScreen dashboard<br/>StatelessWidget<br/>provides blocs]
        P --> PB[CustomerProfileBloc<br/>Loading / Loaded / LoadFailure]
        P --> AB[AccountStatusBloc<br/>status Stream]
        PB --> PS[CustomerProfileService<br/>fake or GET]
        AB --> AS[AccountStatusService<br/>fake Stream]
        S -.->|savedCustomers| PS
        P -->|"Edit Profile (push)"| E[EditProfileScreen<br/>StatefulWidget<br/>owns draft]
        E -->|"pop(saved) / pop() on Cancel"| P
        E -->|valid save| S
        W[["App* widgets<br/>AppTextField · AppPrimaryButton · AppSecondaryButton · AppErrorMessage · AppCard · AppLoadingView · AppErrorView · AppStatusRow"]] -.-> R
        W -.-> P
        W -.-> E
        T[["lib/theme tokens<br/>AppColors · AppSpacing · AppTextStyles"]] -.-> W
    end
    subgraph Backend["home-debit (Spring Boot, :8080)"]
        C[CustomerController] --> V[CustomerService] --> DB[(PostgreSQL<br/>customer)]
    end
    S -->|"POST /api/customers · PUT /api/customers/{id} · GET (opt-in)"| C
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
   passing the returned customer **id**, the profile and account-status
   services, and the same `CustomerService`. API and network failures are
   shown on the form without navigating away.
6. The dashboard (`ProfileScreen`) creates `CustomerProfileBloc` and
   `AccountStatusBloc` for the route (Week 4). The profile bloc calls
   `CustomerProfileService.loadProfile(id)` (Week 3): `Loading` → `Loaded`
   (greeting, model fields, nickname or `Not provided`) or `LoadFailure`
   (message + **Retry**). The status bloc listens to `watchStatus(id)` and the
   Account Status card updates on every value. Back pops to registration and
   closes both blocs, cancelling the stream.
7. **Edit Profile** pushes `EditProfileScreen` with the current customer.
   Save calls `CustomerService.update` (`PUT /api/customers/{id}`) and pops
   with the saved customer; the dashboard adds `CustomerProfileUpdated` and
   the bloc emits it as the new `Loaded` state. Cancel
   pops with no result and the profile is unchanged. Back navigation is
   blocked while a save is in flight.

## Design decisions

* Screen-specific mutable state (`_isSubmitting`, `_isSaving`,
  `_errorMessage`) stays in each screen's `State`; `setState` rebuilds as it
  changes.
* (Weeks 2–3; superseded by the Week 4 bloc below.) `ProfileScreen` became a
  `StatefulWidget` in Week 2 because it owns the **saved** customer and must replace it after an edit. The **unsaved** draft
  lives only in `EditProfileScreen`'s controllers, so Cancel discards it. See
  [Week 2: Edit Customer Profile (US-04)](Week-2-Edit-Customer-Profile).
* Week 3: the profile is loaded, not passed in. `_loadProfile` uses
  `try`/`catch`/`finally` so loading always resets, and a generation check
  ignores loads that finish after the screen closed or a newer load started.
  See [Load customer profile (US-05)](Week-3-Load-Customer-Profile) and
  [Handle profile loading errors (US-06)](Week-3-Handle-Profile-Loading-Errors).
* Week 4: dashboard state lives in two blocs; widgets only add events and
  map sealed states with `switch`. The Week 3 `_loadProfile`
  `try`/`catch` and the saved-customer ownership moved from the screen into
  `CustomerProfileBloc`, so `ProfileScreen` is stateless again. Registration
  and Edit keep form-local `setState` state. See
  [Final customer dashboard (US-10)](Week-4-Customer-Dashboard-BLoC).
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
`PUT /api/customers/{id}`. Registration and profile editing are integrated.
Since Week 3 the profile is loaded through `CustomerProfileService`: by
default the in-memory fake (which mirrors every customer the backend
confirmed on register/update), or `GET /api/customers/{id}` when built with
`--dart-define=USE_BACKEND_PROFILE=true`. The backend allows local Flutter web
origins through configurable CORS patterns. See
[Backend: Overview](Backend-Overview) and
[Backend: Customer API](Backend-Customer-API).

## Source code

* [`main.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/main.dart)
* [`registration_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/registration_screen.dart)
* [`profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/profile_screen.dart)
* [`edit_profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/screens/edit_profile_screen.dart)
* [`customer_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/43fae31/lib/services/customer_service.dart)
* Week 3: [`customer_profile_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/9989837/lib/services/customer_profile_service.dart) · [`fake_customer_profile_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/9989837/lib/services/fake_customer_profile_service.dart)
* Week 4: [`profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/773183e/lib/screens/profile_screen.dart) · [`blocs/`](https://github.com/catalino-dev/home-debit-ui/tree/773183e/lib/blocs) · [`fake_account_status_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/773183e/lib/services/fake_account_status_service.dart)

## See also

* [Week 1: Overview](Week-1-Overview)
* [Week 2: Overview](Week-2-Overview)
* [Week 3: Overview](Week-3-Overview)
* [Week 4: Overview](Week-4-Overview)
* [Backend: Overview](Backend-Overview)
