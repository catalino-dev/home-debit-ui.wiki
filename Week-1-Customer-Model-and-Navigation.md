# Week 1: Customer Model and Navigation (US-02)

## Customer model

`Customer` is an immutable Dart class with three required `String` fields
(`fullName`, `email`, `mobileNumber`) plus an optional `id`, populated once
the backend has persisted the record. The registration flow creates one
instance, sends it to the backend, and passes the backend's response —
including the generated `id` — to the profile screen rather than hardcoding
display values there.

## Navigate and pass data

After registration completes, the registration screen creates a route with
`Navigator.push` and supplies `ProfileScreen(customer: registered)` in the
route builder, where `registered` is the `Customer` returned by the backend.
`ProfileScreen` receives the required object in its constructor and renders
its fields. The Back button calls `Navigator.pop` to remove that route and
return to registration.

This is standard screen-to-screen data passing via constructor arguments;
the underlying customer record itself is persisted server-side in
PostgreSQL, and its ID is what's threaded back into the model (see
[Backend: Data and Persistence](Backend-Data-and-Persistence)).

## What `BuildContext` does here

`BuildContext` represents a widget's position in the widget tree. APIs such
as `Navigator.of(context)` and `ScaffoldMessenger.of(context)` use it to find
the nearest matching ancestor. The context passed to `Navigator.push`
locates the navigation system for the current screen; the profile screen's
context locates the Navigator used by `Navigator.pop`.

## Acceptance checks

* Successful registration opens the profile.
* The profile displays the exact submitted name, email, and mobile number.
* The route receives one `Customer` object through its required constructor
  argument.
* The profile's Back action returns to registration.

See [Exercise Results](Exercise-Results) for screenshots proving these
checks against the live backend, including a direct database lookup
confirming the displayed data matches what was persisted.

## Source code

* [`customer.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/models/customer.dart)
* [`registration_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/screens/registration_screen.dart)
* [`profile_screen.dart`](https://github.com/catalino-dev/home-debit-ui/blob/c78ef52/lib/screens/profile_screen.dart)

## See also

* [Week 1: Customer Registration (US-01)](Week-1-Customer-Registration)
* [Backend: Data and Persistence](Backend-Data-and-Persistence)
