# Instruction: run with Docker Compose

One command starts MySQL and the app, with the right network, healthcheck and start order. Settings are in `docker-compose.yml`.

**Needs:** Docker Engine, the Compose plugin (`docker compose version`), `.env` (see [INSTRUCTION.md](../INSTRUCTION.md#create-env)).

## 1. Prepare

Make the scripts executable:

```bash
chmod +x db/scripts-backup/*.sh db/init/*.sh
```

A MySQL service on the host may use port 3306. Stop it (`sudo systemctl stop mysql`), or remove the `127.0.0.1:3306:3306` line in `docker-compose.yml`.

If you ran `set -a; . ./.env` in this terminal (for example in [docker.md](docker.md)), the old values stay there. Compose reads values in this order:

1. variables in the terminal (always win);
2. the `.env` file;
3. the default in `${VAR:-default}`.

While an exported `DB_PASSWORD` stays, Compose ignores changes in `.env`, and `docker compose config` shows the old value. Remove all of them:

```bash
unset DB_USER DB_PASSWORD DB_NAME DB_ROOT_PASSWORD APP_BIND_IP APP_TIMEZONE APP_VERSION DB_HOST
```

Check what Compose will use (the output shows passwords, so use a private terminal):

```bash
docker compose config | grep -E "DB_|MYSQL_"
```

## 2. Does the data volume exist?

```bash
docker volume ls
```

**No `mysql97_data` (default).** Do not change `docker-compose.yml`. On the first start Compose makes the volume, MySQL makes the main database and the user from `.env`, and `db/init/01-test-db.sh` makes the test database.

**`mysql97_data` exists.** In `docker-compose.yml`, in the `volumes:` block, comment out variant A and uncomment variant B. Then:

- `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` and `db/init` are ignored. The credentials in the volume are used.
- `DB_ROOT_PASSWORD` in `.env` must be the root password stored in the volume.
- The volume must hold MySQL 9.7 data. For data from another server, make a dump there and restore it into a new volume:

```bash
CONTAINER=OLD_CONTAINER_NAME ./db/scripts-backup/backup.sh
```

On the new server, after step 4:

```bash
./db/scripts-backup/restore.sh
```

## 3. Stop other ways to run

The containers have fixed names (`mind_card_db`, `mind_card_app`) and the app uses host port 80. Stop any other stack that uses them. Never run two MySQL servers on one volume.

```bash
docker stop OLD_CONTAINER_NAME
docker rm OLD_CONTAINER_NAME
```

Removing a container does not delete its volume. If you used [docker.md](docker.md):

```bash
docker stop mind-notes-app mind-notes-db
```

## 4. Run

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

`--build` makes Compose build the image again from your code. If the code and `requirements.txt` did not change, Docker uses its cache, so it is fast and the containers are not recreated.

Do not use `--build` on a server when CI builds the image and puts it on Docker Hub. There, use (**CD starts here**):

```bash
docker compose pull
docker compose up -d
```

The first start on a new volume takes longer. Then see [Verify](../INSTRUCTION.md#verify-any-way-to-run).

## 5. Check the databases

```bash
docker exec -it mind_card_db mysql -uroot -p --default-character-set=utf8mb4 -e "SHOW DATABASES;"
```

The list must have the main database and `mind_card_notes_test`. If the test database is missing (the volume was made without the init script):

```bash
docker exec -it mind_card_db mysql -uroot -p -e "CREATE DATABASE IF NOT EXISTS mind_card_notes_test CHARACTER SET utf8mb4; GRANT ALL ON mind_card_notes_test.* TO 'YOUR_DB_USER'@'%';"
```

## 6. Update

```bash
git pull
docker compose up -d --build
```

For a new release, set `APP_VERSION` (for example `1.6`) in `.env` first. Do not change the code under an old version number: see [ci.md](ci.md#release).

## The `./db` folder

Everything about the database that is not application code:

```text
db/
├── init/              # one-time scripts, run only when the MySQL volume is empty
│   └── 01-test-db.sh  # creates the test database and grants rights
├── scripts-backup/    # maintenance scripts, run by hand
│   ├── backup.sh      # database -> db/backups/*.sql.gz
│   └── restore.sh     # dump -> database
└── backups/           # dumps; keep them out of git and out of the image
```

One time: add `db/backups/*` (and `!db/backups/.gitkeep`) to `.gitignore`, and `db/` to `.dockerignore`.

## Names

Names are fixed in `docker-compose.yml` (`name:`, `container_name:`, `image:`, and the volume `name:`). If they are absent, Compose makes names from the project folder (here `mind-card_notes_docker_compose`) and the service name:

| What | Generated name |
|------|----------------|
| Application container | mind-card_notes_docker_compose-app-1 |
| Database container | mind-card_notes_docker_compose-mind_card_db-1 |
| Application image | mind-card_notes_docker_compose-app:latest |
| Volume | mind-card_notes_docker_compose_db_data |
| Network | mind-card_notes_docker_compose_default |

These names depend on the folder name. Rename the folder and you get new names, including a new empty volume.

## Everyday commands

```bash
docker compose ps                  # status
docker compose logs -f app         # application logs
docker compose restart app         # restart the application
docker compose up -d --build       # rebuild and start after code changes
docker compose down                # stop; the data stays in the volume
```

**Danger:** never add `-v` to `down`. It deletes the volume with all notes.

## Backup and restore

```bash
./db/scripts-backup/backup.sh              # dump to db/backups/
./db/scripts-backup/restore.sh             # restore the newest dump (asks first)
./db/scripts-backup/restore.sh db/backups/FILE.sql.gz   # restore a chosen dump
```

Another container: `CONTAINER=other_name ./db/scripts-backup/backup.sh`.

The "Backup" and "Restore" buttons in the web page use a separate JSON file, `data/mind_card_backup.json`. It is appended to on every backup.

## Working with Cyrillic in the database

```bash
docker exec -it mind_card_db mysql -uroot -p --default-character-set=utf8mb4 mind_card_notes
```

Without the flag the client prints `???` (the data itself is fine). In an open session:

```sql
SET NAMES utf8mb4;
SELECT id, title FROM notes;
SELECT id, HEX(title) FROM notes LIMIT 3;   -- D0../D1.. = valid UTF-8
```

Never INSERT or UPDATE Cyrillic in a session without the flag: real `?` would be saved.

## Tests

Port 3306 is open on `127.0.0.1` only. Run the tests in a `.venv`: see [venv.md](venv.md#5-tests).

```bash
DB_HOST=127.0.0.1 pytest
```

## Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| `Access denied` after you changed the password in `.env` | `MYSQL_*` variables work only on the first start, when the volume is empty | change the password in the database (below) |
| Container is `healthy` but the app cannot log in | the healthcheck (`mysqladmin ping`) succeeds even when the password is wrong | check the user and password (below) |

To change a password on an existing volume, log in as root and run:

```bash
docker exec -it mind_card_db mysql -uroot -p
```

```sql
SELECT user, host FROM mysql.user;
ALTER USER 'mysqluser'@'%' IDENTIFIED BY 'password_from_env';
```

Then:

```bash
docker compose up -d
```

If you also lost the root password, the data is still in the volume. Restore from a backup into a new volume, or reset the root password.

More: [INSTRUCTION.md](../INSTRUCTION.md#common-errors).