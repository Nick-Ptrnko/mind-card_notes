# Instructions

How to run and release **Mind Card Notes**. Start here, then open the instruction you need.

| Instruction | What | Status |
|-------------|------|--------|
| [docs/venv.md](docs/venv.md) | Run in `.venv`, run tests | Ready |
| [docs/docker.md](docs/docker.md) | Run in Docker without Compose | Ready |
| [docs/compose.md](docs/compose.md) | Run with Docker Compose, database folder, backups | Ready |
| [docs/ci.md](docs/ci.md) | CI and releases | Ready |
| CD, Kubernetes, Azure, Terraform | | Planned |

---

## Rules for all instructions

- Run commands from the project root (the folder with `Dockerfile`).
- Use **one way to run at a time**. They share host ports (80, 3306) and some container names.
- The app has no login. Access control is the VPN only. Never open the port to the internet.
- Steps that can delete data are marked **Danger**.

---

## Create `.env`

```bash
cp .env.example .env
```

Edit the values. `.env` is in `.gitignore`. Never commit it.

| Variable | Meaning | Used by |
|----------|---------|---------|
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | app database and its user | all |
| `DB_ROOT_PASSWORD` | MySQL root password | Docker, backup scripts |
| `APP_BIND_IP` | address the app listens on | all |
| `APP_TIMEZONE` | timezone of the note time | all |
| `APP_VERSION` | image tag | Compose |
| `DB_HOST` | where MySQL is | **not in `.env`** (see below) |

**`APP_BIND_IP`.** Use the WireGuard IP of the server (for example `10.0.0.1`). If it is not set, the app listens on `127.0.0.1` only (this computer).

**Why `DB_HOST` is not in `.env`.** Its value depends on how you run: `127.0.0.1` for `.venv` and `pytest`, a container name for Docker. Compose reads `.env`, so `DB_HOST=127.0.0.1` there would make the container look for MySQL inside itself. Pass `DB_HOST` in the command (`DB_HOST=127.0.0.1 pytest`) or in the steps of the instruction.

**Shell variables win over `.env`.** Order of values in Compose: 1) variables in your terminal, 2) `.env`, 3) the default in `${VAR:-default}`. If you ran `set -a; . ./.env` in a terminal, the old values stay there, and Compose ignores changes in `.env`. Fix: open a new terminal, or run:

```bash
unset DB_USER DB_PASSWORD DB_NAME DB_ROOT_PASSWORD APP_BIND_IP APP_TIMEZONE APP_VERSION DB_HOST
```

---

## Verify (any way to run)

Print the HTTP status of the home page (expect `200`):

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://10.0.0.1
```

For `.venv` use the port: `http://10.0.0.1:8000`. Then open the address in a browser: create a note, restart the app, and check that the note is still there.

Check on which address the container listens (Docker and Compose):

```bash
docker port mind-notes-app
docker port mind_card_app
```

`127.0.0.1:80` means `APP_BIND_IP` was not loaded.

---

## Common errors

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Page shows 500; logs have `TypeError: get_logger()` | `opentelemetry-api` 1.46 does not work with FastAPI telemetry | add `opentelemetry-api==1.45.3` to `requirements.txt`, rebuild |
| `Cannot assign requested address` | `APP_BIND_IP` is not an address of this computer (WireGuard is off) | start WireGuard or use `127.0.0.1` |
| `port is already allocated` / `address already in use` | another run or service uses port 80 or 3306 | stop it, check with `docker ps` |
| App in Docker cannot connect to MySQL | `DB_HOST=127.0.0.1` is in `.env` or in the terminal | remove it |
| Changes in `.env` do nothing | old values are exported in the terminal | `unset` (see above) or new terminal |
| Page opens on the server but not through VPN | `APP_BIND_IP` is not set | set it, run again, check `docker port` |
| `Access denied for user` | password in `.env` is not the password in the database | see [compose.md](docs/compose.md#troubleshooting) |
| `Container name ... is already in use` | old container with this name | `docker rm` it |
| Start stops with a message about duplicate titles | `UNIQUE` migration found duplicates | use the SQL in CHANGELOG, "Migration notes" |

---

*New instruction: Needs → Steps → Verify → Update → Stop and clean up → Troubleshooting.*