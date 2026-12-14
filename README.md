# python-stater-template

Authentication and user management on `python-backend-server`: sign-up,
sign-in with JWT access tokens, account self-service and admin user CRUD.
Users are stored in PostgreSQL (Neon). The framework is installed as a
package; its code is never copied into this repository.

## Layout

```text
src/
├── main.py                 # app = create_server()
├── app/
│   ├── create_server.py    # app, database, token signer, JWT validation
│   ├── config.py           # service settings (DB_SCHEMA, AUTH_*)
│   ├── security.py         # roles → permissions
│   ├── tokens.py           # signs access tokens, publishes the JWKS
│   ├── passwords.py        # Argon2id hashing
│   └── fields.py           # shared request field types (email, password)
├── endpoints/
│   ├── auth/               # register, login, /me, password, JWKS
│   ├── user/               # admin CRUD on users
│   └── note/               # sample feature (in memory), permission-guarded
├── models/                 # SQLAlchemy models (schema DB_SCHEMA)
├── migrations/             # Alembic migrations
├── repositories/           # data access
├── schemas/                # response schemas
└── services/               # business logic
scripts/
├── create_admin.py         # create the first admin
└── generate_signing_key.py # local token-signing key
```

## Set up

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env                      # then set DATABASE_URL
python scripts/generate_signing_key.py    # local signing key in .dev-keys/
python-backend-server db upgrade          # creates schema py_auth and its tables
python scripts/create_admin.py you@example.com
uvicorn main:app --app-dir src --reload
```

- API docs: <http://127.0.0.1:8000/docs>
- Health: `GET /health`, `/health/live`, `/health/ready` (includes the database)

`python-backend-server` is installed from TestPyPI for now. `requirements.txt`
sets TestPyPI as the index and PyPI as the extra index, so plain
`pip install -r` works. Remove those lines once the package is on PyPI.

### Database

The database is shared with other apps, so every table of this service lives
in its own PostgreSQL schema, `DB_SCHEMA` (default `py_auth`), including
Alembic's `alembic_version`. Migrations never look at other schemas, so
autogenerate will not propose dropping other apps' tables.

For Neon, use the `postgresql+psycopg_async://` scheme: psycopg understands
Neon's `sslmode` and `channel_binding` options; asyncpg does not.

```bash
python-backend-server db revision -m "add something"   # autogenerate from models
python-backend-server db upgrade
python-backend-server db check                         # fails if models and DB differ
```

`python-backend-server db current` currently reports `base` even when
migrated, because it reads `public.alembic_version`. Check the version with
`select version_num from py_auth.alembic_version`.

Neon's pooled endpoint ignores the framework's `statement_timeout`. Neon
computes sleep when idle, so the first connection can take seconds. The
server opens one at startup, and `HEALTH_CHECK_TIMEOUT_SECONDS` can be raised
when the database is far away.

## Endpoints

| Method and path | Who | Purpose |
|---|---|---|
| `POST /api/v1/auth/register` | anyone | Create an account (role `viewer`) |
| `POST /api/v1/auth/login` | anyone | Email + password → bearer access token |
| `GET /api/v1/auth/me` | signed in | The caller's account |
| `PATCH /api/v1/auth/me` | signed in | Change own email or name |
| `POST /api/v1/auth/me/password` | signed in | Change own password (needs the current one) |
| `DELETE /api/v1/auth/me` | signed in | Delete own account |
| `GET /api/v1/auth/jwks.json` | anyone | Public key that verifies tokens |
| `GET /api/v1/users`, `GET /api/v1/users/{id}` | `ReadUsers` | List / get users |
| `POST /api/v1/users` | `ManageUsers` | Create a user with roles |
| `PATCH /api/v1/users/{id}` | `ManageUsers` | Change email, name, roles, status or password |
| `DELETE /api/v1/users/{id}` | `ManageUsers` | Delete a user |
| `/api/v1/notes...` | `ReadNotes` / `ManageNotes` | Sample feature |

```bash
curl -X POST localhost:8000/api/v1/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"correct-horse-battery"}'
TOKEN=$(curl -s -X POST localhost:8000/api/v1/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"correct-horse-battery"}' | jq -r .data.access_token)
curl localhost:8000/api/v1/auth/me -H "Authorization: Bearer $TOKEN"
```

### Roles and permissions

| Role | Permissions |
|---|---|
| `viewer` (default) | `ReadNotes` |
| `editor` | `ReadNotes`, `ManageNotes` |
| `admin` | the above + `ReadUsers`, `ManageUsers` |

Defined in `src/app/security.py`. Routes check permissions, so roles can
change without touching route code. An admin cannot change their own roles
or status, or delete themselves, through `/users`, so the last admin cannot
lock everyone out.

### Security notes

- Passwords are hashed with Argon2id; the hash never leaves the service layer.
- Emails are stored lowercase, so they are unique regardless of case.
- A failed login returns the same 401 for an unknown email, a wrong password
  and a disabled account, and takes the same time.
- Access tokens are RS256 JWTs (`typ: at+jwt`) that last
  `AUTH_ACCESS_TOKEN_TTL_SECONDS` (default 15 minutes). Role changes apply
  to the next token. `/auth/me` refuses deleted or disabled accounts at once,
  but other routes trust the token until it expires.
- Production: inject the signing key as `AUTH_SIGNING_KEY` from a secret
  manager. Changing the key signs everyone out. Other services can accept
  these tokens by setting `JWT_JWKS_URL` to this service's
  `/api/v1/auth/jwks.json`.
- Not included yet: refresh tokens, logout/revocation, email verification,
  password reset by email, and login rate limiting.

## Test

```bash
pytest
```

Tests run against a fresh SQLite database per test, migrated with the real
migrations, with a throwaway signing key. They never read `.env`, so they
cannot touch Neon. `TEST_DATABASE_URL=postgresql+psycopg_async://...` runs
them on PostgreSQL instead; use a throwaway database, because every test
drops its tables.

## Add a feature

```bash
python-backend-server add-feature invoice
```

Then register the router in `src/endpoints/__init__.py`.

## CLI

The framework's CLI reads `[tool.python-backend-server]` in `pyproject.toml`:

```bash
python-backend-server config validate
python-backend-server openapi export -o openapi.json
python-backend-server health --url http://localhost:8000
```

## Docker

```bash
docker build -t python-stater-template .
docker run --rm -p 8000:8000 --env-file .env python-stater-template
```
# pg-identity-service
