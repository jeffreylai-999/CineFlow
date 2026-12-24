# CineFlow

CineFlow is a booking and operations platform for a single cinema. Online Customers pick a Showtime, hold Seats, complete a simulated Payment, and receive a QR Ticket. Booking Staff sell at the counter and admit Bookings. Administrators manage Movies, Halls, Showtimes, and Booking Staff accounts.

It is a portfolio project: a ground-up rebuild of a 2017 Java Swing desktop application as a Spring Boot, React, and PostgreSQL web application. The original is preserved in [`legacy/`](legacy/README.md).

**Public demo:** <https://cineflow-h0wh.onrender.com> — a live Render Free + Supabase Free deployment. It sleeps after inactivity and takes about a minute to wake; you can also [run it locally](#quick-start-clone-to-verified-journey).

| Read this | For |
| --- | --- |
| [Architecture](docs/architecture.md) | Modules, data flow, REST/STOMP, testing seams, ADRs |
| [Deployment](docs/deployment.md) | Render, Supabase, secrets, Cron, cold starts, backup and restore |
| [Release verification](docs/release-verification.md) | Test evidence, accessibility passes, browser support |
| [Domain language](CONTEXT.md) | What Seat Hold, Booking Cutoff, Admission, and other terms mean |
| [Product specification](docs/specs/cineflow-modernization.md) | User stories, decisions, and scope |

## Learning goals

- **Concurrency:** prevent double-booking with PostgreSQL constraints, ordered row locks, and expiring Seat Holds.
- **Reliable writes:** make Payment confirmation idempotent and commit it atomically with the Booking.
- **Security:** short-lived JWTs, rotating refresh tokens with reuse detection, role enforcement, and rate limits.
- **Live updates:** use STOMP only to signal change, and REST as the source of truth.
- **Testing:** exercise real PostgreSQL through Testcontainers and real Chromium through Vitest browser mode.
- **Delivery:** ship one container within 512 MB, with versioned migrations and a proven restore.

## Features

| Audience | What works |
| --- | --- |
| Online Customer | Browse Movies and Showtimes in Cinema Time; select Seats on a live Seat Map; hold them for ten minutes; choose Adult or Child tickets; pay with a simulated card; print a Ticket; retrieve a Booking by email and Booking Reference |
| Booking Staff | Sell to Walk-in Customers for Cash or Card without recording personal details; see held, booked, and disabled Seats separately; admit a Booking once by QR scan or Booking Reference |
| Administrator | Import and refresh Movies from TMDB or OMDb; create Halls and disable Seats; schedule Showtimes and set prices; create, deactivate, and reset Booking Staff accounts |

## Screenshots

Captured from the local Compose stack with the sanitized fixtures. The fixture poster URL is deliberately fictional, so the catalog shows its alternative text.

| Customer | |
| --- | --- |
| ![Movie catalog with one Showtime and the TMDB credit](docs/images/customer-catalog.png) Catalog and TMDB credit | ![Seat Map with two held Seats and the Booking summary](docs/images/customer-seat-selection.png) Seat selection and Seat Hold |
| ![Checkout form with email and simulated card number](docs/images/customer-checkout.png) Simulated Payment | ![Confirmed Ticket with Booking Reference and QR code](docs/images/customer-ticket.png) Ticket |

| Staff | |
| --- | --- |
| ![Counter sale showing booked, disabled, and selected Seats](docs/images/staff-counter-sale.png) Counter sale | ![Admission result for a two-Seat Booking](docs/images/staff-admission.png) Admission |
| ![Administrator Showtime scheduling form](docs/images/admin-showtimes.png) Showtime scheduling | ![Administrator Hall editor with its Seat Map](docs/images/admin-hall-seat-map.png) Hall and Seat Map |

## Quick start: clone to verified journey

You need only Git and Docker with the Compose plugin. Ports 8080 and 5432 must be free.

```bash
git clone https://github.com/jeffreylai-999/CineFlow.git
cd CineFlow
cp .env.example .env
docker compose up --build
```

In PowerShell, use `Copy-Item .env.example .env` for the third command. The app is ready when <http://localhost:8080/actuator/health/readiness> returns `{"status":"UP"}`.

Then follow one Booking from sale to entry:

1. **Catalog.** Open <http://localhost:8080>. *Nebula Express* lists one Showtime in Fixture Hall on 2099-06-20. Select it.
2. **Seat Hold.** Choose B4 and B5, set B5 to Child, and select **Hold selected Seats**. The total is RM 46.00 and a ten-minute countdown starts. In a second browser window on the same page, both Seats become unavailable without a reload.
3. **Checkout.** Select **Continue to Payment** and enter `reviewer@example.com`. Card `4000 0000 0000 0002` is declined and keeps the hold; `4242 4242 4242 4242` succeeds.
4. **Ticket.** Note the ten-character Booking Reference beside the QR code.
5. **Retrieval.** Open <http://localhost:8080/ticket> and enter the same email and Booking Reference. The Ticket returns without its QR code, which is shown only once.
6. **Admission.** Open <http://localhost:8080/staff/login> and sign in as `booking.staff` / `StaffPassw0rd!`. Under **Admission**, enter the Booking Reference. The result is **Booking admitted** for two people.
7. **Reuse check.** Admit the same Booking Reference again. The result is **Already admitted**.

To see the Administrator screens, sign out and sign in as `administrator` / `AdminPassw0rd!`.

`docker compose down` stops the stack. `docker compose down -v` also deletes the local database, so the next start recreates the fixtures.

> **Docker inside WSL2:** keep a WSL terminal open while you use the app. Running `docker compose up` in the foreground is enough. WSL can shut down an idle distribution, which also stops its containers.

## Local development

### Prerequisites

- OpenJDK 25
- Node.js 24+ and [pnpm](https://pnpm.io/) 11+
- Docker Engine with the Compose plugin, for PostgreSQL, Testcontainers, and image builds

On Windows, Docker CE inside WSL2 with the repository on the WSL filesystem (`~/GitHub/CineFlow`) uses less idle memory and has faster file I/O than Docker Desktop. Both work.

### 1. PostgreSQL

```bash
docker compose up db -d
```

This starts PostgreSQL 16 at `localhost:5432` with database, user, and password all set to `cineflow`. If the full stack is running, stop its app container first (`docker compose stop app`) to free port 8080.

### 2. Backend (Gradle)

Spring Boot does not read `.env` itself, so load it into the shell first. From the repository root:

```bash
set -a; source .env; set +a
cd backend
./gradlew bootRun
```

```powershell
Get-Content .env | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item "Env:$name" $value
}
cd backend
.\gradlew.bat bootRun
```

If Git checked the repository out on Windows, use the PowerShell version. Bash would read the Windows line endings in `.env` as part of each value.

Key local variables in `.env.example` are `CINEFLOW_DATASOURCE_URL`, `CINEFLOW_DATASOURCE_USERNAME`, `CINEFLOW_DATASOURCE_PASSWORD`, `CINEFLOW_BOOTSTRAP_ADMIN_USERNAME`, `CINEFLOW_BOOTSTRAP_ADMIN_PASSWORD`, `CINEFLOW_JWT_SECRET`, and `CINEFLOW_AUTH_COOKIE_SECURE` (`false` is for local HTTP only). `CINEFLOW_JWT_SECRET` and the bootstrap Administrator values are required.

### 3. Frontend (Vite)

```bash
cd frontend
pnpm install
pnpm dev
```

Open the URL Vite prints, normally <http://localhost:5173>. Vite proxies `/api`, `/ws`, `/actuator`, and the OpenAPI paths to port 8080. To have Spring Boot serve the interface itself, run `pnpm build` before `bootRun`.

### Flyway migrations and fixtures

Flyway runs at startup and creates the private `cineflow` schema. Hibernate only validates the result (`ddl-auto: validate`).

| Location | Runs in | Contents |
| --- | --- | --- |
| [`db/migration`](backend/src/main/resources/db/migration) | Every environment | Schema, constraints, automation functions, and the *Nebula Express* / Fixture Hall demo data |
| [`db/dev`](backend/src/main/resources/db/dev) | Local and test only | The `booking.staff` account; the `prod` profile excludes it |

All fixture data is fictional. Fixture Hall has four rows of eight Seats, with A8 disabled. Add a new `V<n>__description.sql` file for schema changes; do not edit an applied migration.

### Movie metadata (optional)

The demo journey needs no API keys. To import Movies, set `CINEFLOW_TMDB_ACCESS_TOKEN` or `CINEFLOW_OMDB_API_KEY` in `.env`, restart, and choose the provider under **Movies**. Keys stay in Spring Boot. CineFlow never switches provider automatically ([ADR 0001](docs/adr/0001-manually-selected-movie-metadata-providers.md)).

## Demo credentials

| Role | Username | Password | Source |
| --- | --- | --- | --- |
| Administrator | `administrator` | `AdminPassw0rd!` | `.env.example`, created on first start |
| Booking Staff | `booking.staff` | `StaffPassw0rd!` | Local fixture |

These are for local use only. A hosted deployment has no default accounts: its first Administrator comes from Render secrets, and that Administrator creates Booking Staff. Customers never sign in.

## API documentation

With the app running:

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>

Staff endpoints need the `accessToken` returned by `POST /api/auth/login`, sent as `Authorization: Bearer <token>`. The generated document does not declare that scheme, so Swagger UI has no **Authorize** button; use an HTTP client for those calls. STOMP is described in the [architecture guide](docs/architecture.md#live-seat-availability).

## Tests and checks

```bash
cd backend && ./gradlew test        # needs Docker for Testcontainers
```

```bash
cd frontend
pnpm exec playwright install chromium   # once
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

| Script | Proves |
| --- | --- |
| `bash scripts/smoke-production-image.sh` | The production image runs within 512 MB and data survives a restart |
| `bash scripts/check-supabase-advisor-surface.sh` | Migrations run from empty and leave no unprotected tables in `public` |
| `bash scripts/prove-backup-restore.sh` | A dump of the schema restores correctly |
| `powershell -NoProfile -File scripts/verify-legacy-sanitization.ps1` | Known secrets and personal data have not returned to the tree |

GitHub Actions runs the tests, builds, and the three Bash scripts on pull requests and `main`. CodeQL runs separately; see [code scanning](docs/code-scanning.md).

## Browsers and accessibility

CineFlow targets the current and previous major versions of Chrome, Edge, Firefox, and Safari. Automated tests run in Chromium only; the other browsers have not been tested separately for this release.

The accessibility target is WCAG 2.2 AA. Seat states combine a border style, a glyph, and an accessible name, so colour is never the only cue. Every route is checked with axe-core, and keyboard and reading-order reviews are recorded in [release verification](docs/release-verification.md). This is not a formal conformance claim, and no screen-reader test is recorded.

## Known limitations

**Hosting**

- **Cold starts:** Render Free sleeps after 15 minutes without traffic. The next visit takes about a minute.
- **Pausing:** Supabase Free can pause after about seven days of low activity, and the owner must resume it manually.
- **Shared data:** every demo visitor uses the same database, and nothing resets it. Expect other people's changes, and never enter real personal data.
- **No uptime or durability guarantee:** backups are manual. See [deployment](docs/deployment.md#back-up-and-restore).

**Application**

- Payments are simulated. Bookings are final, with no cancellation, refund, or email delivery.
- Customer emails are anonymized seven days after the Showtime. The fixture Showtime is in 2099, so emails used on it are effectively kept.
- The Booking Limit defaults to ten and has no settings screen; changing it requires SQL.
- Booking Staff have no Booking search. They can view a Showtime's Seat Map or admit by Booking Reference.
- Admission does not check the Showtime date, which is why the 2099 fixture can be admitted today.
- Rate limits and STOMP subscriptions live in memory, so the application is designed for one instance.
- Playwright end-to-end suites are a [future enhancement](docs/future-enhancements.md).

**Security**

- **Shared demo risk:** shared sandbox Staff credentials and visitor-retained data create a vandalism and data-growth risk. CineFlow mitigates this with Audit Events, rate limits, restrictive deletion, and manual restore rather than production tenant isolation.
- **Volatile rate limits:** rate limits are held in memory and reset whenever Render spins the container down.

## TMDB attribution and non-commercial use

<a href="https://www.themoviedb.org"><img src="frontend/public/tmdb-logo.svg" alt="The Movie Database" height="20"></a>

This product uses the TMDB API but is not endorsed or certified by TMDB.

CineFlow is a non-commercial learning project. Using TMDB data commercially requires a separate agreement with TMDB, and OMDb's terms also restrict commercial use. The same TMDB logo and notice appear under **Credits** on the public catalog. TMDB metadata may be cached for at most six months; the Movies page warns Administrators during the last 30 days of a 180-day window. Sources are recorded in the [provider research](docs/research/movie-metadata-api.md).

## Authors and project history

| Work | Where | Credit |
| --- | --- | --- |
| Original 2017 desktop application (Java 8, Swing, Derby) | [`legacy/`](legacy/README.md) | Jeffrey Lai (Lai Chii Xian) and Cheong Pui Yee (KSY Cheong) |
| Modernization (Java 25, Spring Boot, React, PostgreSQL) | `backend/`, `frontend/`, `docs/`, `scripts/`, and deployment files | Jeffrey Lai ([@jeffreylai-999](https://github.com/jeffreylai-999)) |

The modern application shares no code with the original, which was sanitized and kept as a behavioural reference. Work is tracked from [issue #1](https://github.com/jeffreylai-999/CineFlow/issues/1).
