# Deploy CineFlow to Render and Supabase

CineFlow ships as **one Docker image**: Spring Boot serves the compiled React page and the REST interface from a single origin. PostgreSQL lives in Supabase, not on Render's ephemeral filesystem.

The public demo is not deployed yet. Its address will be `https://<your-render-service>.onrender.com`. For how the parts fit together, see [architecture](architecture.md).

Pair **Render Singapore** with **Supabase `ap-southeast-1` (Singapore)** so Cinema Time (`Asia/Kuala_Lumpur`) stays close to both the app and the database.

## Secrets stay out of git

Do not commit database passwords, JDBC URLs with credentials, or `.env` files. Render Blueprint variables marked `sync: false` are entered in the dashboard and never written back to the repo.

| Variable | Production value |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `prod` (set by `render.yaml`) |
| `CINEFLOW_DATASOURCE_URL` | Session-pooler JDBC URL, port **5432**, `sslmode=require` |
| `CINEFLOW_DATASOURCE_USERNAME` | `postgres.<project-ref>` |
| `CINEFLOW_DATASOURCE_PASSWORD` | Database password from Supabase |
| `CINEFLOW_DB_POOL_SIZE` | `3` (must stay between 1 and 5) |
| `CINEFLOW_JWT_SECRET` | Unique HS256 secret, at least 32 bytes |
| `CINEFLOW_BOOTSTRAP_ADMIN_USERNAME` | Initial Administrator username |
| `CINEFLOW_BOOTSTRAP_ADMIN_PASSWORD` | Initial Administrator password, at least 12 characters |
| `CINEFLOW_AUTH_COOKIE_SECURE` | `true` (set by `render.yaml`) |
| `CINEFLOW_TMDB_ACCESS_TOKEN` | TMDB API Read Access Token. Stays in Spring Boot; never shipped to React |
| `CINEFLOW_OMDB_API_KEY` | OMDb API key. Stays in Spring Boot; never shipped to React |
| `PORT` | Set by Render; Spring Boot binds `server.port` to it |

The `prod` profile refuses to start if the JDBC URL uses the transaction pooler (`:6543`), omits TLS, or points at the IPv6-only direct host `db.<ref>.supabase.co`. Render's Free web services are IPv4-only, so the persistent-backend endpoint is Supavisor's **session** pooler.

Staff login, refresh, Seat Hold, Payment simulation, and Booking retrieval rate limits key on the client address derived from `X-Forwarded-For` at the configured trusted-proxy depth (`cineflow.http.trusted-proxy-depth`, default `1` for Render). Render appends the connecting client, so depth `1` selects the rightmost hop and ignores caller-controlled values to its left. Administrator Movie search is rate-limited per signed-in staff account.

Example URL shape (password is a separate env var, not embedded):

```text
jdbc:postgresql://aws-0-ap-southeast-1.pooler.supabase.com:5432/postgres?sslmode=require
```

Take the real hostname from the Supabase **Connect** dialog's JDBC **Session pooler** tab. Do not use port `6543`.

## Create the Supabase project

1. Create a Free project named `CineFlow` in `ap-southeast-1`.
2. Save the database password in a password manager. Reset it from Database Settings if it is lost.
3. Leave application tables in the private `cineflow` schema. Flyway creates that schema on first boot; it is not exposed by Supabase's Data API (which defaults to `public`).
4. Do **not** schedule a demo-data reset. Public demonstration rows persist until someone changes them.
5. Schedule your own backups. See [Back up and restore](#back-up-and-restore).

## Apply the Render Blueprint

1. In the Render Dashboard, create a Blueprint from this repository. `render.yaml` defines a Free Docker web service named `cineflow` in Singapore, with readiness checks at `/actuator/health/readiness`.
2. When prompted, paste the three `CINEFLOW_DATASOURCE_*` values plus `CINEFLOW_JWT_SECRET`, the bootstrap Administrator username and password, `CINEFLOW_TMDB_ACCESS_TOKEN`, and `CINEFLOW_OMDB_API_KEY`. Leave them out of git. The Blueprint sets `CINEFLOW_AUTH_COOKIE_SECURE=true`.
3. Wait for the first deploy. Flyway applies all packaged migrations once (`V1__movie_catalog.sql` through `V12__movie_and_expired_record_lifecycle.sql`, including hall seat maps, catalog provider settings, Showtimes, the cinema-wide Booking Limit, Seat Holds, online checkout, email anonymization, counter sales, Admissions, and Movie lifecycle Cron jobs); later deploys reuse the same schema. Production does not seed Booking Staff; the first Administrator comes from the bootstrap secrets.
4. Confirm one HTTPS origin:
   - `https://<service>.onrender.com/` serves the Movie catalog page
   - `https://<service>.onrender.com/api/movies` returns Movies that have current or future Showtimes
   - `https://<service>.onrender.com/actuator/health/readiness` returns `{"status":"UP"}`

Auto-deploy runs when CI checks on the linked branch pass (`autoDeployTrigger: checksPass`).

Do not attach Render Free Postgres. That database expires after 30 days.

## Memory

Render Free provides **512 MB**. The image sets a container-aware heap (`-XX:MaxRAMPercentage=60.0`) and Serial GC. CI and `scripts/smoke-production-image.sh` boot the production image with a 512 MB cap, bind `PORT=18080`, and fail if the process is OOM-killed.

```bash
bash scripts/smoke-production-image.sh
```

## Cold start

A Free web service **spins down after 15 minutes** without inbound HTTP or WebSocket messages. The next request wakes it in about **one minute**. Render shows a loading page during that wake-up. Local files written inside the container are discarded on spin-down, restart, or deploy — only Supabase is durable.

These timings come from [Render's Free instance docs](https://render.com/docs/free). After the Blueprint is live, confirm a first request after idle shows that wake-up, then a ready Movie catalog page.

Open STOMP connections drop when the service sleeps. The Seat Map client reconnects and fetches current availability through REST. In-memory rate-limit counters also reset. Any HTTP request is enough to wake the service.

Cron jobs run inside Supabase, so they continue while Render sleeps.

## Restore a paused Supabase Free project

Supabase pauses a Free project that does not see enough database activity over **seven days**. The owner receives a warning email about a week before pause, then a confirmation email.

To restore (available for **one year** after pause):

1. Open the [Supabase Dashboard](https://supabase.com/dashboard).
2. Select the organization, then the paused **CineFlow** project.
3. Click **Resume project** and confirm.

The project returns with its data and configuration. Render will fail readiness until Postgres accepts connections again; the next inbound request after resume should reach a healthy app once Flyway validates the existing schema (it will not re-insert fixtures).

Cron does not run while the project is paused. After resuming, check the [job history](#cron-jobs) or run the functions manually.

If the one-year window has passed, create a new project and follow [Back up and restore](#back-up-and-restore).

## Back up and restore

Supabase Free does not include automatic backups, so keep your own `pg_dump` of the `cineflow` schema. Take one before each risky change and on whatever schedule you can afford to lose data between. Store dumps outside git: they contain Customer emails and Staff password hashes.

### Back up

Use `pg_dump` and `psql` from a PostgreSQL release at least as new as the Supabase server.

```bash
# Store the password in ~/.pgpass (chmod 0600), never in the command or shell history:
# hostname:port:database:username:password
# aws-0-ap-southeast-1.pooler.supabase.com:5432:postgres:postgres.<project-ref>:<password>

pg_dump "postgresql://postgres.<project-ref>@aws-0-ap-southeast-1.pooler.supabase.com:5432/postgres?sslmode=require" \
  --schema=cineflow --file=cineflow.dump
```

### Restore into a new project

Restore **before** the first Render deploy against the new project, so that Flyway finds the restored history instead of creating a fresh schema.

The dump already contains `CREATE SCHEMA cineflow;`, so do not create the schema first. It omits the `btree_gist` extension, which the Showtime overlap constraint needs, so the command below adds it at the right point:

```bash
awk '
  /^CREATE SCHEMA cineflow;/ {
    print
    print "CREATE EXTENSION IF NOT EXISTS btree_gist WITH SCHEMA cineflow;"
    next
  }
  { print }
' cineflow.dump | psql "postgresql://postgres.<new-project-ref>@aws-0-ap-southeast-1.pooler.supabase.com:5432/postgres?sslmode=require" \
  -v ON_ERROR_STOP=1
```

Then finish the move:

1. **Recreate the Cron jobs.** They live in the `cron` schema, which the dump does not include. Flyway will not recreate them either, because the restored history marks those migrations as applied. Run this in the Supabase SQL editor:

   ```sql
   create extension if not exists pg_cron;
   select cron.schedule('anonymize-expired-booking-emails', '17 * * * *', 'SELECT cineflow.anonymize_expired_booking_emails()');
   select cron.schedule('archive-eligible-movies', '23 * * * *', 'SELECT cineflow.archive_eligible_movies()');
   select cron.schedule('cleanup-expired-seat-holds', '29 * * * *', 'SELECT cineflow.cleanup_expired_seat_holds()');
   select cron.schedule('cleanup-expired-refresh-tokens', '37 * * * *', 'SELECT cineflow.cleanup_expired_refresh_tokens()');
   select cron.schedule('cleanup-cron-job-history', '47 3 * * *', 'SELECT cineflow.cleanup_cron_job_history()');
   ```

2. Update the three `CINEFLOW_DATASOURCE_*` values in Render and redeploy.
3. Confirm that readiness is `UP`, the catalog lists Movies, and `cron.job` contains five jobs.

To replace a damaged schema in the same project, stop the Render service, take a final dump, run `drop schema cineflow cascade;`, and restore as above. The existing Cron jobs remain, so skip step 1.

`bash scripts/prove-backup-restore.sh` proves the dump and restore locally with sanitized fixtures. It does not cover Cron, because the local database has no `pg_cron`.

## Cron jobs

Database-only automation runs as idempotent PostgreSQL functions scheduled by [Supabase Cron](https://supabase.com/docs/guides/cron) (pg_cron). Each migration schedules its own job when the `pg_cron` extension is available, so local PostgreSQL and CI containers migrate cleanly without it.

| Job | Schedule | Function | Purpose |
| --- | --- | --- | --- |
| `anonymize-expired-booking-emails` | `17 * * * *` (hourly) | `cineflow.anonymize_expired_booking_emails()` | Replace the Online Customer email with `anonymized@cineflow.invalid` seven days after the Showtime. Booking, Payment, booked Seats, Ticket, and Admission history are preserved |
| `archive-eligible-movies` | `23 * * * *` (hourly) | `cineflow.archive_eligible_movies()` | Archive Movies that have at least one ended Showtime and no current or future Showtime. Writes a SYSTEM `MOVIE_ARCHIVED` Audit Event |
| `cleanup-expired-seat-holds` | `29 * * * *` (hourly) | `cineflow.cleanup_expired_seat_holds()` | Delete expired Seat Holds and HOLD claims. Availability already treats expired holds as free; cleanup only reduces storage |
| `cleanup-expired-refresh-tokens` | `37 * * * *` (hourly) | `cineflow.cleanup_expired_refresh_tokens()` | Delete expired refresh tokens once no live token remains in their family, so reuse of a rotated token can still be detected |
| `cleanup-cron-job-history` | `47 3 * * *` (daily) | `cineflow.cleanup_cron_job_history()` | Remove `cron.job_run_details` rows older than seven days |

No job resets public demonstration data. After the first deploy, confirm that all five jobs exist. If any are missing, enable `pg_cron` under **Integrations** and run the statements in [Restore into a new project](#restore-into-a-new-project).

Inspect job definitions and run history in the `cron` schema:

```sql
select jobid, jobname, schedule, command from cron.job;
select jobid, status, return_message, start_time, end_time
from cron.job_run_details
order by start_time desc
limit 20;
```

Run a function manually (for example after restoring a paused project) with:

```sql
select cineflow.anonymize_expired_booking_emails();
select cineflow.archive_eligible_movies();
select cineflow.cleanup_expired_seat_holds();
select cineflow.cleanup_expired_refresh_tokens();
select cineflow.cleanup_cron_job_history();
```

Each function takes an optional `as_of TIMESTAMPTZ` argument (defaulting to `now()`) so retention boundaries can be exercised in tests. They return the number of rows affected and are idempotent: repeated runs change nothing further.

TMDB descriptive metadata must be refreshed within six months. The Administrator Movies page warns during the final thirty days so Staff can refresh from the original source or archive the Movie.

Refreshing is manual. No scheduled job calls TMDB or OMDb.

## Edge Functions and Vault

**CineFlow deploys no Edge Functions and stores nothing in Supabase Vault.** There is nothing to configure here for the current release. All scheduled work stays inside PostgreSQL, and Spring Boot makes the only outbound calls, to TMDB and OMDb.

Edge Functions are reserved for future scheduled work that needs outbound HTTP, such as refreshing TMDB metadata automatically ([ADR 0003](adr/0003-use-supabase-postgres-and-cron.md)). If one is added:

- Schedule it from Supabase Cron with `pg_net`, following Supabase's [scheduling guide](https://supabase.com/docs/guides/functions/schedule-functions).
- Keep the project URL and the key used to call it in [Vault](https://supabase.com/docs/guides/database/vault). Never put them in a migration or in the job's SQL text.
- Keep provider keys in the function's own secrets, separate from the Render values.
- Make it safe to repeat, and add the job to the table above and to the restore steps.

## Local stand-in

```bash
docker compose up --build
```

Local Compose uses PostgreSQL 16 without TLS and without the `prod` profile. That is intentional: the production guard would reject a non-pooler URL.
