# IDEAL QUIZ

English grammar learning and multiplayer quiz platform. Hosted as a Cloudflare Worker with a D1 relational database and R2 file bucket.

## Development
- `npm run build` creates the Worker deployment artifact and ordered SQL migration.
- `npm test` runs an isolated SQLite-backed end-to-end API test suite.
- `npm run dev` opens an isolated local QA server with an in-memory database and a test-only owner PIN (573816). Development data is never uploaded to production.

## Hosted configuration
The Sites hosting manifest provisions DB and BUCKET. Set the secret OWNER_INITIAL_PIN to a random six-digit numeric PIN before the first owner login. It is hashed with PBKDF2 on first login; further PIN changes are stored only as salted hashes. Never commit a real PIN or credentials.

The application uses server-only database access, hashed opaque session cookies, server-side question snapshots and answer validation, idempotent point transactions, server timestamps and a database-backed login rate limit. Live room updates use short polling every two seconds; no answer keys in student question payloads until the applicable reveal/completion. No Supabase credentials or external service required. Allow only the intended audience using Site sharing controls.

The built-in learning content is a starter library of 19 topics and 59 questions. Add more material via the owner console. XLSX/CSV import expects the first worksheet/row to contain the documented headings; use the CSV template. Analytics exports are CSV or Excel-compatible SpreadsheetML. Certificates are downloadable printable HTML. The optional recovery code transfers anonymous student progress to another device and invalidates the previous device session. Live quiz room codes can still be used to reconnect.

The app is not independently security-audited or load-tested at the configured participant maximum; use a staging classroom and validate sharing, privacy requirements, backup/export procedures, and load before broad deployment.
