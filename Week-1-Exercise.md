# Week 1 Exercise

Screenshots of what [Week 1: Customer Registration (US-01)](Week-1-Customer-Registration)
and [Week 1: Customer Model and Navigation (US-02)](Week-1-Customer-Model-and-Navigation)
actually look like when run, with one screenshot per acceptance-criteria
scenario. Every screenshot below was taken against the **live** local
stack — Flutter web UI at `http://127.0.0.1:5100`, Spring Boot backend at
`http://localhost:8080`, and PostgreSQL at `localhost:5432` — not a mock.
Each registration was independently confirmed against the backend via
`GET /api/customers/{id}` (see the "Backend confirmation" note under the
relevant scenario). For the full test matrix, see
[Testing and Verification](Testing-and-Verification).

> **About the screenshots:** captured at a Pixel-class phone viewport
> (412×892 CSS px, 2× density) against the live stack on **2026-09-30**,
> then composed into an Android device frame (status bar, punch-hole camera,
> gesture navigation) for presentation. `MaterialApp` sets
> `debugShowCheckedModeBanner: false`, so debug-mode captures carry no
> DEBUG banner. The frame is cosmetic — everything inside the screen is the
> real app.

## 1. Registration screen on startup

Acceptance criterion: *"Registration screen appears on startup."* The app
launches directly into the registration screen with all three input fields
empty and the Register button enabled.

![Customer Registration screen on startup, showing empty Full Name, Email, and Mobile Number fields and a Register button](images/01-registration-startup.png)

## 2. Empty required fields (edge case)

Acceptance criterion: *"Required fields are validated."* Pressing **Register**
with every field blank shows a validation message under each field and does
not submit anything to the backend.

![Registration form showing 'Full name is required', 'Email is required', and 'Mobile number is required' under each empty field](images/02-registration-empty-field-errors.png)

| Field | Message shown |
|---|---|
| Full Name | `Full name is required` |
| Email | `Email is required` |
| Mobile Number | `Mobile number is required` |

## 3. Invalid email and mobile number format (edge case)

Acceptance criterion: *"Required fields are validated"* extended to format,
not just presence. `not-an-email` and `abc123` are both rejected client-side
before any request reaches the backend.

![Registration form with 'not-an-email' and 'abc123' entered, showing 'Enter a valid email address' and 'Enter a valid mobile number (digits only)' errors](images/03-registration-invalid-format-errors.png)

| Field | Input | Message shown |
|---|---|---|
| Email | `not-an-email` | `Enter a valid email address` |
| Mobile Number | `abc123` | `Enter a valid mobile number (digits only)` |

## 4. Successful registration → Customer Profile (normal flow)

Acceptance criteria: *"Successful registration shows the entered customer
name"*, *"Successful registration navigates to Profile"*, and *"The exact
submitted information is displayed."* Submitting valid details
(`Juan Dela Cruz` / `juan.delacruz.20260930@example.test` / `09201234567`)
sends `POST /api/customers`, which returned **HTTP 201**. The screen then
navigated to Customer Profile displaying exactly what was submitted.

![Customer Profile screen showing Full Name 'Juan Dela Cruz', Email 'juan.delacruz.20260930@example.test', and Mobile Number '09201234567', with a Back to Registration button](images/04-registration-success-profile.png)

**Backend confirmation** — a direct query for `id=7` (the ID the
backend generated for this registration) returned the identical record,
proving the customer was actually persisted in PostgreSQL and not just held
in the Flutter widget tree:

```json
{
  "id": 7,
  "fullName": "Juan Dela Cruz",
  "email": "juan.delacruz.20260930@example.test",
  "mobileNumber": "09201234567"
}
```

A second registration in the same verification pass (`Maria Santos`,
`maria.santos.20260930@example.test`, `09171234567`) was verified the same
way at `id=8`; earlier passes persisted `id=4`/`id=5` (2026-09-28 run),
confirming this isn't a one-off result.

## 5. Duplicate email (backend error, edge case)

Acceptance criteria beyond the Week 1 brief but exercised as part of the
integration: the backend rejects a second registration with an email that
already exists, and the Flutter UI must surface that failure instead of
silently failing or navigating away. Resubmitting the same
`juan.delacruz.20260930@example.test` a second time produced
**HTTP 409 Conflict** from the backend, which the UI displayed as a specific,
actionable message while remaining on the registration screen (not
navigating to Profile, and not losing the entered data).

![Registration form still showing the entered Juan Dela Cruz details, with the error 'An account with this email already exists. Use a different email.' above the Register button](images/05-registration-duplicate-email-error.png)

Network trace for this session, confirming the exact status codes:

```
POST http://localhost:8080/api/customers  → 201  (scenario 4, first submission)
POST http://localhost:8080/api/customers  → 409  (scenario 5, duplicate email)
```

## Widget tree exercised by these screenshots

```text
MyApp
└── MaterialApp
    └── RegistrationScreen (StatefulWidget)
        └── Scaffold
            ├── AppBar — "Customer Registration"
            └── Form
                └── Column
                    ├── Text — instructions
                    ├── AppTextField — Full Name
                    ├── AppTextField — Email
                    ├── AppTextField — Mobile Number
                    ├── [error Text — shown in scenarios 2, 3, 5]
                    └── AppPrimaryButton — Register
```

On success, `Navigator.push` replaces the visible screen with:

```text
ProfileScreen (StatelessWidget, receives Customer via constructor)
└── Scaffold
    ├── AppBar — "Customer Profile"
    └── Column
        ├── AppCard (Full Name / Email / Mobile Number)
        └── OutlinedButton — "Back to Registration" (Navigator.pop)
```

## How to reproduce

1. Start Postgres, the backend, and the Flutter web UI — see
   [Local Development](Local-Development).
2. Open `http://127.0.0.1:5100/` in a browser.
3. Follow scenarios 1–5 above in order, using a unique synthetic email (e.g.
   include a date or GUID) so a fresh run doesn't collide with a prior
   record — reusing the same email on a second run is exactly how scenario 5
   was produced deliberately.
4. Confirm persistence directly with
   `Invoke-RestMethod http://localhost:8080/api/customers/{id}` using the ID
   from the registration response.

## Source code

* [`registration_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/screens/registration_screen.dart)
* [`profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/screens/profile_screen.dart)
* [`customer_service.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/services/customer_service.dart)

## See also

* [Backend: Customer API](Backend-Customer-API)
* [Testing and Verification](Testing-and-Verification)
