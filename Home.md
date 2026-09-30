# Home Debit Wiki

**Home Debit** is a two-part project: a Flutter customer-registration app
(`home-debit-ui`) backed by a Spring Boot + PostgreSQL API (`home-debit`). A
customer registers through the Flutter form (with an optional nickname), the
backend validates and persists the record, the Flutter profile screen
displays exactly what the backend returned, and the customer can edit their
profile (Week 2).

This wiki is generated from the project's OKF documentation bundle and is
organized so a new contributor can go from "what is this" to "how do I run
and change it" without reading the source first.

> **Source status:** the application code and this documentation currently
> live on two open pull requests — [PR #1](https://github.com/catalino-dev/home-debit-ui/pull/1)
> (app code) and [PR #2](https://github.com/catalino-dev/home-debit-ui/pull/2)
> (docs). Week 2 code is on branch
> [`feature/week-2-nickname-and-edit-profile`](https://github.com/catalino-dev/home-debit-ui/tree/feature/week-2-nickname-and-edit-profile)
> (commit [`43fae31`](https://github.com/catalino-dev/home-debit-ui/commit/43fae31)),
> which Week 2 pages link to. Week 1 source links point to commit
> [`c78ef52`](https://github.com/catalino-dev/home-debit-ui/commit/c78ef52)
> on the `feature/customer-registration-backend-integration` branch; once
> PR #1 merges, re-point them at `main`.

## Start here

| If you want to... | Go to |
|---|---|
| Run the app and backend locally | [Local Development](Local-Development) |
| See what's already verified, and how | [Testing and Verification](Testing-and-Verification) |
| See screenshots of the app actually working | [Week 1 Exercise](Week-1-Exercise) · [Week 2 Exercise](Week-2-Exercise) |
| Learn the Flutter concepts this app teaches | [Week 1: Overview](Week-1-Overview) · [Week 2: Overview](Week-2-Overview) |
| Understand the Flutter app's structure | [Frontend Architecture](Frontend-Architecture) |
| Build a new widget/screen/service the standard way | [Frontend Component Standards](Frontend-Component-Standards) |
| Understand the backend API and database | [Backend: Overview](Backend-Overview) |
| Something is broken and you're not sure why | [Troubleshooting](Troubleshooting) |

## Project map

```
home-debit-ui/   Flutter app (Dart) — registration, profile & edit-profile screens
home-debit/      Spring Boot API (Java 25) + PostgreSQL — customer persistence
```

They are sibling folders, normally opened together, and talk to each other
over HTTP: the Flutter app calls `POST /api/customers` to register and
`PUT /api/customers/{id}` to save profile edits; `GET /api/customers/{id}`
fetches a profile.

## Current status

* ✅ Registration is fully wired end-to-end: Flutter → Spring Boot →
  PostgreSQL, with the persisted record (including its generated ID) flowing
  back to the profile screen.
* ✅ Duplicate email, backend validation, and network failures are all shown
  to the user on the registration form rather than failing silently.
* ✅ Week 2: optional nickname (`Not provided` fallback) and Edit Profile
  with Save (persisted via `PUT`) and Cancel (draft discarded).
* ✅ Flutter Web is the verified running target.
* ⚠️ Android APK builds currently fail during Gradle configuration — see
  [Local Development § Known limitation](Local-Development#known-android-build-limitation).

## Wiki structure

* **[Local Development](Local-Development)** — prerequisites, run/stop
  commands, ports, and how to verify a change
* **[Testing and Verification](Testing-and-Verification)** — automated test
  results, test scenarios, and the live smoke-test procedure
* **[Week 1 Exercise](Week-1-Exercise)** /
  **[Week 2 Exercise](Week-2-Exercise)** — screenshots of every acceptance
  scenario running against the live app
* **[Troubleshooting](Troubleshooting)** — already-diagnosed issues and
  their fixes/workarounds
* **Week 1 exercises** — the Flutter training content this app was built to
  teach
  * [Week 1: Overview](Week-1-Overview)
  * [Flutter Project and Widget Basics](Week-1-Flutter-Project-and-Widget-Basics)
  * [Customer Registration (US-01)](Week-1-Customer-Registration)
  * [Customer Model and Navigation (US-02)](Week-1-Customer-Model-and-Navigation)
* **Week 2 exercises** — null safety and state ownership
  * [Week 2: Overview](Week-2-Overview)
  * [Optional Customer Information (US-03)](Week-2-Optional-Customer-Information)
  * [Edit Customer Profile (US-04)](Week-2-Edit-Customer-Profile)
* **Frontend**
  * [Frontend Architecture](Frontend-Architecture)
  * [Frontend Component Standards](Frontend-Component-Standards) — design
    patterns and coding standards aligned with self-care-mobile
* **Backend**
  * [Backend: Overview](Backend-Overview)
  * [Backend: Customer API](Backend-Customer-API)
  * [Backend: Data and Persistence](Backend-Data-and-Persistence)
  * [Backend: Configuration](Backend-Configuration)
