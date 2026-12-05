# Instruction: run in `.venv` (Linux)

The app runs on the host in a Python virtual environment. It connects to MySQL on `127.0.0.1`.

**Needs:** Python 3.11+ (CI uses 3.11), a MySQL 9.x server, `.env` (see [INSTRUCTION.md](../INSTRUCTION.md#create-env)).

## 1. Prepare MySQL

Check that MySQL runs:

```bash
systemctl status mysql
```

**Option A: MySQL on the host.** Open a root session:

```bash
sudo mysql
```

Create the databases and the user (same values as in `.env`):

```sql
CREATE DATABASE mind_card_notes CHARACTER SET utf8mb4;
CREATE DATABASE mind_card_notes_test CHARACTER SET utf8mb4;
CREATE USER 'mysqluser'@'localhost' IDENTIFIED BY 'change_me';
GRANT ALL ON mind_card_notes.* TO 'mysqluser'@'localhost';
GRANT ALL ON mind_card_notes_test.* TO 'mysqluser'@'localhost';
```

**Option B: only the database from Compose.** It uses port 3306 on `127.0.0.1` only. It makes both databases and the user from `.env`. Read [compose.md](compose.md#2-does-the-data-volume-exist) about the volume first.

```bash
docker compose up -d mind_card_db
```

Wait until `docker compose ps` shows `healthy`.

## 2. Make the virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Install packages

To run the app only:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

To also run tests and the dev server (`fastapi dev`):

```bash
pip install -r requirements-dev.txt
```

## 4. Start the app

`DB_HOST` is given in the command (it is not in `.env`).

For development (auto-reload, `127.0.0.1:8000`):

```bash
DB_HOST=127.0.0.1 fastapi dev ./src/main.py
```

For a real run on your WireGuard address:

```bash
DB_HOST=127.0.0.1 uvicorn main:app --app-dir src --host "${APP_BIND_IP:-127.0.0.1}" --port 8000
```

`APP_BIND_IP` must be loaded in this terminal (`set -a; . ./.env; set +a`). If not, the app listens on `127.0.0.1` only. The address must exist on this computer, so start WireGuard first.

Open `http://10.0.0.1:8000`, then see [Verify](../INSTRUCTION.md#verify-any-way-to-run).

The app stops when you close the terminal or reboot. For a permanent run use [Docker](docker.md) or [Compose](compose.md).

## 5. Tests

```bash
pip install -r requirements-dev.txt
DB_HOST=127.0.0.1 pytest
```

- MySQL must be open on `127.0.0.1:3306` (port 3306 is open on `127.0.0.1` only).
- The tests clean only `mind_card_notes_test`.
- If the user cannot create databases, make the test database by hand (step 1).

## 6. Stop

Press `Ctrl+C`, then:

```bash
deactivate
```

If you used Option B:

```bash
docker compose stop mind_card_db
```

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `Cannot assign requested address` | start WireGuard, or use `--host 127.0.0.1` |
| `Access denied for user` | user or password differs from `.env`; check step 1 |
| Tests cannot connect | check MySQL on `127.0.0.1:3306` and that `DB_HOST=127.0.0.1` is in the command |

More: [INSTRUCTION.md](../INSTRUCTION.md#common-errors).