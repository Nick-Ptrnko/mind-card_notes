# Instruction: run in Docker without Compose

You do by hand what Compose does. This is a good way to learn what Compose is for.

**Needs:** Docker Engine, `.env` (see [INSTRUCTION.md](../INSTRUCTION.md#create-env)).

> A MySQL service on the host may already use port 3306. Before 2A or Compose, stop it (`sudo systemctl stop mysql`), or remove the `-p 127.0.0.1:3306:3306` line.

## 1. Load `.env` into the terminal

```bash
set -a
. ./.env
set +a
```

These lines put the variables of `.env` into this terminal and pass them to programs you start. Without `set -a` and `set +a`, the variables stay only in the shell. `source ./.env` is the same as `. ./.env`. Use simple values (no spaces or `$` in passwords).

The variables stay until you close the terminal, and they win over `.env` in Compose. Before you use Compose, open a new terminal or run `unset` (see [INSTRUCTION.md](../INSTRUCTION.md#create-env)).

## 2A. MySQL in a container (recommended)

The app and the database use a private Docker network. MySQL is not open to the host network.

### 2A.1 Make a network

```bash
docker network create mind_card_net
```

### 2A.2 Start MySQL

```bash
docker run -d \
  --name mind-notes-db \
  --network mind_card_net \
  --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD="$DB_ROOT_PASSWORD" \
  -e MYSQL_DATABASE="$DB_NAME" \
  -e MYSQL_USER="$DB_USER" \
  -e MYSQL_PASSWORD="$DB_PASSWORD" \
  -v mind_card_db_data:/var/lib/mysql \
  -v "$(pwd)/db/init:/docker-entrypoint-initdb.d:ro" \
  -p 127.0.0.1:3306:3306 \
  mysql:9.7
```

- `mind_card_db_data` is a named volume. The data stays after you remove the container. It is not `mysql97_data` (Compose), so the two ways never share one volume.
- `-p 127.0.0.1:3306:3306` is only for `pytest` on the host. Remove it if you do not need it.
- The init script makes the test database. It runs only when the volume is empty.

### 2A.3 Wait for MySQL (the first start takes up to a minute)

```bash
until docker exec mind-notes-db sh -c 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" --silent'; do
  echo "Waiting for MySQL..."
  sleep 3
done
```

### 2A.4 Get the image

Build it:

```bash
docker build -t mind-card_notes:local .
```

Or pull a published one, and use its name in the next step:

```bash
docker pull nickptrnko/mind-card_notes:1.5
```

### 2A.5 Start the app

```bash
docker run -d \
  --name mind-notes-app \
  --network mind_card_net \
  --restart unless-stopped \
  -e DB_HOST=mind-notes-db \
  -e DB_NAME -e DB_USER -e DB_PASSWORD -e APP_TIMEZONE \
  -p "${APP_BIND_IP:-127.0.0.1}:80:8000" \
  -v "$(pwd)/data:/app/data" \
  mind-card_notes:local
```

- `-p "${APP_BIND_IP:-127.0.0.1}:80:8000"` opens the app on port 80 of the host, at the address from `APP_BIND_IP`. Port 8000 is inside the container. If `APP_BIND_IP` is not set, the app is open only on this computer (`127.0.0.1` is the default).
- The database has the name `mind-notes-db` inside the network.
- `-e NAME` without a value passes the variable from your terminal. The app gets only what it needs, not the root password.
- `./data` holds `bio.txt` and the JSON backup. It must stay after the container is removed.

### 2A.6 Verify

```bash
docker ps
docker logs -f mind-notes-app
```

Then see [Verify](../INSTRUCTION.md#verify-any-way-to-run).

### 2A.7 Update after code changes

```bash
docker build -t mind-card_notes:local .
docker rm -f mind-notes-app
```

Run the command from 2A.5 again. The notes stay in the volume.

### 2A.8 Stop and clean up

```bash
docker stop mind-notes-app mind-notes-db
```

Remove the containers (the data stays in the volume):

```bash
docker rm mind-notes-app mind-notes-db
docker network rm mind_card_net
```

**Danger:** this deletes all notes:

```bash
docker volume rm mind_card_db_data
```

## 2B. MySQL on the host (optional)

Use this only if the database is already on the host. The container reaches the host through the `docker0` bridge. Do **not** set `bind-address = 0.0.0.0`: it opens MySQL on every network interface.

### 2B.1 Find the bridge address (usually `172.17.0.1`)

```bash
ip -4 addr show docker0
```

### 2B.2 Let MySQL listen on loopback and the bridge only

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

```ini
[mysqld]
bind-address = 127.0.0.1,172.17.0.1
```

```bash
sudo systemctl restart mysql
```

`docker0` must exist before MySQL starts. If MySQL fails after a reboot, start it after Docker.

### 2B.3 Let the user connect from the Docker network

```sql
CREATE USER 'mysqluser'@'172.17.%' IDENTIFIED BY 'change_me';
GRANT ALL ON mind_card_notes.* TO 'mysqluser'@'172.17.%';
```

This makes a new user. MySQL allows many users with the same name and password, but each one needs its own privileges.

If `ufw` is on, open the port for the Docker subnet only:

```bash
sudo ufw allow from 172.17.0.0/16 to any port 3306 proto tcp
```

### 2B.4 Build and run (default bridge network, no `--network`)

```bash
docker build -t mind-card_notes:local .
```

```bash
docker run -d \
  --name mind-notes-app \
  --restart unless-stopped \
  -e DB_HOST=172.17.0.1 \
  -e DB_NAME -e DB_USER -e DB_PASSWORD -e APP_TIMEZONE \
  -p "${APP_BIND_IP:-127.0.0.1}:80:8000" \
  -v "$(pwd)/data:/app/data" \
  mind-card_notes:local
```

Update and stop are the same as 2A.7 and 2A.8 (app container only).

## Backup and Cyrillic

The scripts and commands in [compose.md](compose.md) work here too. Use the container name `mind-notes-db`:

```bash
CONTAINER=mind-notes-db ./db/scripts-backup/backup.sh
```

See [Backup and restore](compose.md#backup-and-restore) and [Working with Cyrillic](compose.md#working-with-cyrillic-in-the-database).

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `Container name ... is already in use` | `docker rm` the old container |
| App cannot connect to MySQL | check `-e DB_HOST=...` and that both containers use the same network (2A) |
| `Access denied for user` | the volume has an old password; see [compose.md](compose.md#troubleshooting) |

More: [INSTRUCTION.md](../INSTRUCTION.md#common-errors).