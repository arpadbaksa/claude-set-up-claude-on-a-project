# Intro
A small Express JSON API for managing users, backed by an in-memory store.

## Commands

- `npm run dev` starts the API on http://localhost:3000 with `node --watch` (set `PORT` to change the port).
- `npm test` runs all tests (built-in `node:test` runner). `node --test tests/users.test.js` runs one file.
- `npm run lint` runs ESLint. Lint and tests must both pass before pushing (CI checks both).

## Conventions

- Use CommonJS (`require` / `module.exports`), not ES modules. ESLint is configured with `sourceType: "script"`.
- Routes never touch data directly. They call functions exported from `db/store.js`. Add new data operations there.
- Send errors as JSON, `{ error: "<message>" }`, with the right status: 400 for invalid input, 404 for a missing resource. Successful creates return 201.
- Route params are strings, so convert ids with `Number(req.params.id)` before calling the store, which compares ids with `===`.
- Write tests with `node:test` + `node:assert` + `supertest` against the exported `app`. Don't start a real server in tests.
- Store state is shared across tests in the same file, so tests must not rely on exact counts or ids.

## Architecture

- `server.js` builds the Express app, mounts one router per resource (`/users`, `/health`) and exports `app`. It only calls `listen()` when run directly (`require.main === module`), which is what lets tests import it.
- `routes/<resource>.js` holds one `express.Router()` per resource. A new resource means a new file here plus an `app.use(...)` line in `server.js`.
- `db/store.js` stands in for a database. Its state is module-level and in memory only, so it resets on restart.
