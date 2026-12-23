# CineFlow architecture

CineFlow is a modular monolith. One Spring Boot process serves the React application, the REST interface, and the STOMP endpoint from one origin. PostgreSQL holds all durable state.

Capitalised terms such as Seat Hold and Booking Cutoff are defined in [`CONTEXT.md`](../CONTEXT.md).

## System overview

```mermaid
flowchart LR
  customer["Online Customer<br/>browser"]
  staff["Staff<br/>browser"]
  subgraph render["Render: one Docker container"]
    app["Spring Boot<br/>React files, REST /api, STOMP /ws"]
  end
  subgraph supabase["Supabase"]
    db[("PostgreSQL<br/>private cineflow schema")]
    cron["Supabase Cron"]
  end
  providers["TMDB / OMDb"]

  customer -->|"HTTPS, WSS"| app
  staff -->|"HTTPS, WSS"| app
  app -->|"JDBC over TLS"| db
  app -->|"HTTPS, Administrator requests only"| providers
  cron -->|"calls SQL functions"| db
```

- React never connects to Supabase. Spring Boot is the only application path to the data.
- Cron runs in the database, so maintenance continues while Render sleeps.
- No Supabase Edge Functions are deployed. See [deployment](deployment.md#edge-functions-and-vault).
- Locally, Docker Compose replaces Render and Supabase with an app container and PostgreSQL 16. That database has no `pg_cron`, so the functions exist but are not scheduled.

## Backend modules

Code under [`backend/src/main/java/com/cineflow`](../backend/src/main/java/com/cineflow) is packaged by business capability, not technical layer.

| Package | Owns | Interface |
| --- | --- | --- |
| `catalog` | Movies, metadata providers, import, refresh, and archival | `Catalog`, `CatalogAdministration`, `MovieMetadataProvider` |
| `scheduling` | Halls, Seat Maps, Showtimes, prices, and Cinema Time rules | `Scheduling`, `CinemaTime` |
| `booking` | Public catalog view, availability, Seat Holds, checkout, simulated Payment, counter sales, and Ticket retrieval | `Booking` |
| `admission` | One-time check-in of a Booking | `Admission` |
| `identity` | Staff accounts, tokens, HTTP security, and STOMP authentication | `Identity` |
| `audit` | Record of Staff and security actions | `Audit` |
| `platform` | Correlation IDs, OpenAPI metadata, client addresses, clock, and the production database guard | Shared utilities |
| `web` | Forwarding browser routes to the React application | None |

The arrows below are the actual Java imports between packages. `platform` is omitted because most modules use it, and `web` because it depends on no other module.

```mermaid
flowchart TD
  admission --> booking
  admission --> scheduling
  admission --> audit
  booking --> scheduling
  booking --> audit
  scheduling --> catalog
  scheduling --> audit
  catalog --> audit
  identity --> audit
```

Java boundaries are stricter than SQL boundaries. `booking` and `admission` use `JdbcTemplate` and join tables owned by other modules, because Seat allocation needs precise control over locks. These boundaries are a convention; no build rule enforces them.

## Frontend structure

Code under [`frontend/src`](../frontend/src) mirrors the backend modules.

| Path | Contents |
| --- | --- |
| `booking/`, `catalog/`, `scheduling/`, `admission/`, `identity/` | Pages for each feature |
| `<feature>/api/` | Typed REST clients, the two STOMP adapters, and the QR scanner adapter |
| `shells/` | Customer and Staff layouts |
| `components/ui/` | Vendored shadcn components on Base UI |
| `styles/` | Theme and Seat-state colour tokens |

| Route | Audience |
| --- | --- |
| `/`, `/showtimes/:showtimeId`, `/showtimes/:showtimeId/checkout`, `/ticket` | Public |
| `/staff/login` | Public |
| `/staff` | Any signed-in Staff |
| `/staff/counter-sales`, `/staff/counter-sales/:showtimeId`, `/staff/admission` | Booking Staff |
| `/staff/movies`, `/staff/showtimes`, `/staff/halls`, `/staff/accounts` | Administrator |

Route checks only shape the interface. Spring Security enforces every role on the server.

`SeatGrid` draws Seats and reports clicks; it knows nothing about policy. Customer, counter-sale, and Hall pages each map their own data to its visual states.

Styling uses Tailwind CSS v4 and vendored components ([ADR 0004](adr/0004-vendor-shadcn-components-on-tailwind-v4-and-base-ui.md)). `components.json` fixes the `new-york` style, `zinc` base colour, and CSS variables, checked against shadcn CLI 4.21.0. Component source comes from the `base-nova` registry. See [`AGENTS.md`](../AGENTS.md#vendored-ui-components) for the vendoring commit convention.

## Booking data flow

```mermaid
sequenceDiagram
  actor C as Online Customer
  participant R as React
  participant S as Spring Boot
  participant P as PostgreSQL
  participant O as Other browsers

  R->>S: GET /api/showtimes/{id}/seats
  S-->>R: Seats, each available or unavailable
  C->>R: Choose Seats and hold
  R->>S: POST /api/showtimes/{id}/holds
  S->>P: Lock Seats in order, insert claims, commit
  S-->>R: Hold ID and expiry
  S-)O: STOMP: availability changed
  O->>S: GET /api/showtimes/{id}/seats
  C->>R: Enter email and card, then pay
  R->>S: POST /api/showtimes/{id}/checkout
  S->>P: Create Booking, convert claims, record Payment, commit
  S-->>R: Booking Reference and Admission token
  S-)O: STOMP: availability changed
```

What keeps this correct:

- **One claim per Seat.** `seat_claims` has a unique constraint on Showtime and Seat. A claim starts as a `HOLD` and becomes a `BOOKING`.
- **Ordered locks.** Seats are locked in row and number order, which reduces deadlock risk when requests overlap.
- **Expiry is a query rule.** An expired hold counts as free immediately. Cron only removes old rows.
- **One commit.** The Booking, its Seats, and the Payment succeed or fail together.
- **Safe retries.** The client sends an idempotency key. The same request returns the original Booking; a different request with that key is rejected.
- **Limited disclosure.** The public API reports a Seat only as available or unavailable. The reason (held, booked, or disabled) appears only in Staff responses.
- **Opaque Tickets.** The QR code carries a random token. The database stores only its SHA-256 hash, so the code cannot be shown again on retrieval.

Counter sales use the same hold and confirmation logic through `/api/staff/showtimes`, until the Counter Sales Cutoff and with no customer email. Admission inserts one row per Booking, so a second attempt reports that it was already admitted.

Hall schedules have a similar database guard: an exclusion constraint rejects overlapping Showtimes, including the 15-minute Cleaning Buffer.

## REST and STOMP

REST carries all commands and data. STOMP only tells clients that something changed.

### REST conventions

- Errors are Problem Details documents with a stable `code`. Clients map the code to a message.
- Each response carries an `X-Correlation-Id` header, which also appears in logs and Audit Events.
- Times are stored as instants and presented in Cinema Time (`Asia/Kuala_Lumpur`). The server does the conversion.
- The generated contract is at `/v3/api-docs`, with Swagger UI at `/swagger-ui.html`.

### Live Seat availability

| Item | Value |
| --- | --- |
| Endpoint | `/ws` (native WebSocket, no SockJS) |
| Topic | `/topic/showtimes/{showtimeId}/availability` |
| Message | `{"showtimeId": 1}` |
| Authentication | None for this topic |

The server publishes after the transaction commits. The client then fetches the Seat Map again through REST. It also fetches after every connection, so a missed or reordered message cannot leave stale state behind.

Other subscriptions and messages need a Staff access token in the STOMP `CONNECT` header. The server checks token expiry and account status on each message. When a Staff connection closes, the client refreshes its session and reconnects, with a limited number of retries.

The broker is in memory. Running more than one instance would need a shared broker and shared rate limits.

## Staff authentication

- Access tokens are JWTs that last 15 minutes and stay in browser memory.
- Refresh tokens are opaque, last eight hours, and use an HttpOnly cookie scoped to `/api/auth`. Only hashes are stored.
- Each refresh rotates the token. Reusing an old one revokes the whole token family and records an Audit Event.

See [ADR 0002](adr/0002-use-rotating-refresh-tokens.md).

## Scheduled automation

Movie archival, email anonymization, and record cleanup are PostgreSQL functions called by Supabase Cron. Each accepts an `as_of` time so tests can control the clock, and each is safe to repeat. The [Cron table](deployment.md#cron-jobs) lists schedules and effects.

## Testing seams

Tests enter through the boundaries a real caller uses.

```mermaid
flowchart LR
  bt["Backend integration tests"] -->|"HTTP and STOMP"| app["Spring Boot"]
  app --> pg[("PostgreSQL in Testcontainers")]
  ct["Provider contract tests"] --> adapters["TMDB and OMDb adapters"]
  adapters --> stub["Controlled HTTP responses"]
  ft["Vitest in Chromium"] --> pages["React routes"]
  pages --> fakes["Fake REST and STOMP adapters"]
  sh["Shell scripts and CI"] --> image["Production image and migrations"]
```

| Seam | Covers |
| --- | --- |
| HTTP/STOMP with real PostgreSQL | Constraints, concurrent holds, cutoffs, roles, token reuse, and automation functions |
| Controlled clock | Hold expiry, token expiry, cutoffs, and retention |
| Metadata provider contract | The same expectations for both adapters |
| React routes in real Chromium | Flows, focus, error messages, and axe-core checks |
| Production image | Memory limit, port binding, and restart |

The frontend and backend suites meet at the REST contract, but no automated test drives both together. That gap is tracked in [future enhancements](future-enhancements.md). Results are in [release verification](release-verification.md).

## Architecture decisions

| ADR | Decision |
| --- | --- |
| [0001](adr/0001-manually-selected-movie-metadata-providers.md) | An Administrator chooses TMDB or OMDb; there is no automatic failover |
| [0002](adr/0002-use-rotating-refresh-tokens.md) | Short-lived JWTs with rotating refresh tokens |
| [0003](adr/0003-use-supabase-postgres-and-cron.md) | Supabase for PostgreSQL and Cron, with Spring Boot as the only data gateway |
| [0004](adr/0004-vendor-shadcn-components-on-tailwind-v4-and-base-ui.md) | Vendored shadcn components on Tailwind CSS v4 and Base UI |
| [0005](adr/0005-test-frontend-components-in-a-real-browser.md) | Frontend tests run in a real browser, not jsdom |
