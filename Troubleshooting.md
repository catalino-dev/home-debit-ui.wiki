# Troubleshooting

Already-diagnosed issues on this project — check here before re-diagnosing
from scratch.

## Android APK build fails during Gradle configuration

`flutter build apk --debug` fails at `android/settings.gradle.kts:20` with a
settings-repository / `mavenLocal()` conflict. **Not resolved** — Flutter Web
is the verified, working target. If you take this on: read the full Gradle
error output (not just the line number), confirm the Flutter SDK path in
`android/local.properties`, and check Flutter/Gradle/AGP/Kotlin version
compatibility (AGP `9.1.0`, Kotlin `2.4.0`) before assuming a project
misconfiguration.

## Backend fails to start or Gradle reports a toolchain error

The backend pins **JDK 25** via the Gradle toolchain, but the default `java`
on PATH is often older. Set `JAVA_HOME`/`PATH` explicitly for the `gradlew`
invocation (see [Local Development](Local-Development)) instead of changing
the machine default. Gradle will *not* auto-download a JDK here — if no JDK
25 is installed, it fails with a toolchain resolution error.

## Hibernate fails startup with a schema validation error

`spring.jpa.hibernate.ddl-auto` is `validate`: the entity mapping and the
Flyway-migrated schema must agree. If you changed an entity, add a new
`V<n>__*.sql` migration under `src/main/resources/db/migration/` — never
rely on Hibernate to create or alter tables.

## Registration fails from the browser but `curl` works (CORS)

The backend only allows configured origins
(`home-debit.cors.allowed-origin-patterns`, default: `localhost` /
`127.0.0.1` over HTTP on any port). If you serve the UI from a different
host, override that property — it's configuration, not a code change. A
failed browser preflight shows as a network error on the registration form.

## Duplicate email error on a "fresh" test

The PostgreSQL container keeps its named volume across `docker compose
down`/`up`, so records from earlier runs persist. Use a unique synthetic
email per run (e.g. date-suffixed), or remove the specific row / the volume.

## Automating the Flutter web UI (headless browsers, screenshots)

Flutter web renders to canvas, so a fresh page shows almost no DOM — only an
"Enable accessibility" placeholder (`flt-semantics-placeholder`). Click that
element first; Flutter then materializes a semantics tree with real
`role="textbox"` / `role="button"` nodes you can drive with
Playwright/Selenium role selectors. If a field still can't be located by
role, coordinate-based clicks on a screenshot are a reliable fallback.

## See also

* [Local Development](Local-Development)
* [Testing and Verification](Testing-and-Verification)
