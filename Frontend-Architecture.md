# Frontend Architecture

Maps the Flutter app's entry point, screens, reusable widgets, model, theme,
and service responsibilities. For the rules to follow when **adding** new
components, see [Frontend Component Standards](Frontend-Component-Standards).

## Component map

| Area | Files | Responsibility |
|---|---|---|
| App bootstrap | `lib/main.dart` | Calls `runApp`, sets the app theme/title, and selects the registration screen. |
| Screens | `lib/screens/` | Registration form and profile display. |
| Reusable UI | `lib/widgets/` | Shared card, text input, and primary button components. |
| Domain data | `lib/models/customer.dart` | Immutable customer values passed between screens. |
| API configuration | `lib/config/api_config.dart` | Selects a platform-aware local API URL with an optional `API_BASE_URL` override. |
| Service boundary | `lib/services/customer_service.dart` | Posts registrations and maps responses/errors from the Spring API. |
| Theme | `lib/theme/` | Shared colors, spacing, text styles, and Material theme. |
| Tests | `test/` | Mocked HTTP service and widget checks for validation, response mapping, errors, and profile navigation. |

## Runtime flow

```mermaid
flowchart LR
    subgraph Flutter["home-debit-ui (Flutter web)"]
        M[main.dart<br/>MyApp] --> R[RegistrationScreen<br/>StatefulWidget]
        R -->|valid submit| S[CustomerService]
        R -->|"success (Customer with id)"| P[ProfileScreen<br/>StatelessWidget]
        W[["App* widgets<br/>AppTextField · AppPrimaryButton · AppCard"]] -.-> R
        W -.-> P
        T[["lib/theme tokens<br/>AppColors · AppSpacing · AppTextStyles"]] -.-> W
    end
    subgraph Backend["home-debit (Spring Boot, :8080)"]
        C[CustomerController] --> V[CustomerService] --> DB[(PostgreSQL<br/>customer)]
    end
    S -->|"POST /api/customers"| C
    C -->|"201 + persisted JSON / 409 / 400"| S
```

1. `main()` mounts `MyApp`.
2. `MaterialApp.home` displays `RegistrationScreen`.
3. The stateful registration screen validates inputs and creates a
   `Customer`.
4. `CustomerService.register` sends the registration fields to
   `POST /api/customers` and maps the persisted JSON response to a
   `Customer` including its generated ID.
5. The screen displays a success `SnackBar` and pushes `ProfileScreen`,
   passing the returned backend customer. API and network failures are
   shown on the form without navigating away.
6. The profile displays the model fields and can pop back to registration.

## Design decisions

* Screen-specific mutable state (`_isSubmitting`) stays in
  `_RegistrationScreenState`; `setState` rebuilds the button as loading
  state changes.
* The profile screen is stateless because it only renders constructor
  input.
* The reusable widgets centralize repeated input/button presentation.
* The service class isolates HTTP, backend response mapping, and transport
  errors from the UI.
* `API_BASE_URL` supports environment-specific API hosts; defaults account
  for web and Android emulator networking.
* Controllers are disposed by the owning screen.

## Backend integration boundary

The backend exposes `POST /api/customers` and `GET /api/customers/{id}`. The
registration operation is integrated; profile display uses the response
passed from the registration screen. The backend allows local Flutter web
origins through configurable CORS patterns. See
[Backend: Overview](Backend-Overview) and
[Backend: Customer API](Backend-Customer-API).

## Source code

* [`main.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/main.dart)
* [`registration_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/screens/registration_screen.dart)
* [`customer_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/services/customer_service.dart)

## See also

* [Week 1: Overview](Week-1-Overview)
* [Backend: Overview](Backend-Overview)
