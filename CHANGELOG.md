# Changelog

All important changes of this project are in this file. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

One version = one git tag `vX.Y.Z` = one Docker image tag `nickptrnko/mind-card_notes:X.Y.Z`. A published version is never changed. New code gets a new version.

## [1.5.1] - 2026-12-05

### Added

- `.env.example`: all settings, with no real passwords.

### Changed

- Docs are split: `README.md` (the app and the DevOps practice), `INSTRUCTION.md` (start page) and `docs/` (`venv.md`, `docker.md`, `compose.md`, `ci.md`).

### Fixed

- Every page gave HTTP 500 after a new image build. The build took the newest `opentelemetry-api` (1.46.0), and FastAPI does not work with it. Now `opentelemetry-api==1.45.3` is fixed in `requirements.txt`.

## [1.5] - 2026-11-30

Main commits: `5aed777`, `7fd304f`, `e5aba28`.

### Added

**DevOps**

- Docker Compose. MySQL 9.7 and the app start together. The database has a healthcheck, and the app waits for it. Notes are in the named volume `mysql97_data`. Settings come from `.env`.
- Ports. The app listens on `APP_BIND_IP` (the WireGuard address). MySQL listens on `127.0.0.1` only.
- Database scripts in `db/`:
  - `init/` makes the test database on the first start;
  - `scripts-backup/backup.sh` and `restore.sh` make and restore a `mysqldump` file.
- CI in GitHub Actions, three jobs:
  - lint: `flake8` (rules in `.flake8`);
  - tests: on a MySQL 9.7 service container, with a `coverage` report;
  - docker: builds the image and pushes it to Docker Hub. It runs only if lint and tests pass, and only on `master` or a tag `v*`.
- Image tags. `latest` comes from `master`. The git tag `v1.5` gives the image tag `1.5`. In Compose, `APP_VERSION` chooses the tag.
- CI saves the `src/` folder as an artifact of the run.
- `INSTRUCTION.md`: how to run the app.
- Package `tzdata` (needed for time zones in a slim image).

**App**

- Question window before "Backup" and "Restore".
- Green and red message on the home page. Backup and restore results (and errors) are shown to the user.
- `UNIQUE` rule for note titles. Old databases are updated on the first start.
- A note with a used title gives an error on the form (HTTP 409), and the text you typed stays.
- The backup file is checked before anything is written to the database (structure and dates).
- More tests: backup, restore, unique titles, order of notes, update.

### Changed

- **Backup now adds to the file and does not replace it.** Old entries stay (also notes that you deleted later). An entry with the same id gets the new data. For a fresh backup, delete the file by hand.
- Backup is written safely (temporary file, then rename). A broken backup file is never replaced.
- Restore tells how many notes it restored and which titles it renamed.
- Restore of a note with a used title: the note gets the ending "(відновлено #ID)" and does not fail.
- Restore without a date: an old date is kept. A new note gets the current time.
- Notes are always in the order of `id`.
- Create and edit forms trim the title and show an error message for wrong input.

### Fixed

- **Tests could erase the real database.** The tests used the database name from `.env`. Now the test name is set first, a guard stops all tests if the database is not the test one, and the test database is made automatically (if the user may create databases).
- New notes showed a time 2 hours late. MySQL in Docker uses UTC. Now the app sets the time itself, in `APP_TIMEZONE` (default `Europe/Kyiv`). Old rows: see Migration notes.
- Restored notes all appeared under one day on the home page.
- The home page crashed when a note had no date.
- Saving a note without changes returned an empty result.
- Edit of a note that does not exist now gives 404.
- A backup file with right JSON but wrong content now gives a clear error.

### Migration notes

1. **Unique titles.** On the first start the app adds the rule. If two notes have the same title, the start stops with a message. Find them, rename them, and start again:

```sql
SELECT title, COUNT(*) FROM notes GROUP BY title HAVING COUNT(*) > 1;
```

MySQL does not see the difference between big and small letters: "Note" and "note" are the same title.

2. **Test database.** If the database user cannot create databases, make it once by hand:

```sql
CREATE DATABASE mind_card_notes_test CHARACTER SET utf8mb4;
GRANT ALL ON mind_card_notes_test.* TO 'your_user'@'%';
```

3. **Time of old notes.** Rows made by older versions are in UTC. Make a backup first. Look at the rows, then change them **one time only**:

```sql
SELECT id, title, created_at FROM notes ORDER BY id DESC LIMIT 5;
UPDATE notes SET created_at = CONVERT_TZ(created_at, 'UTC', 'Europe/Kyiv');
```

If `created_at` becomes `NULL`, the time zone names are not loaded in MySQL. Notes restored from a JSON backup may already have the right time, so check them first.

## History before 1.5

Versions 1.0–1.4 have no git tags. This part is grouped by stage, not by version. The numbers are commit ids.

### Stage 2: DevOps

- `1da8b6e` First small CI workflow (Python).
- `4d6f6ad`, `9548671` App code moved to the `src/` folder, and the path to it fixed.
- `0541254` `DB_HOST=127.0.0.1` in the instruction for local runs.
- `a82134c` New MySQL credentials in `.env`.
- `188f379` Smaller `requirements.txt`. `requirements-dev.txt` added for tests.
- `9b05811` `CHANGELOG.md` added.
- `8ef2006` `INSTRUCTION.md` and the official `README.md`.
- `bbee985` First simple Dockerfile. The container storage is temporary, so the data is kept outside. The app connects to MySQL on the host.

### Stage 1: the app (Python practice)

- `14cff37` `requirements.txt`.
- `1ddfbae` Web app on FastAPI.
- `71ec93e` CLI: backup to a JSON file. README changed.
- `bcbf575` CLI: tests. README added.
- `b503260` CLI: MySQL added.
- `2c9e43f` CLI app without a database.

[Unreleased]: https://github.com/Nick-Ptrnko/mind-card_notes/compare/v1.5.1...HEAD
[1.5.1]: https://github.com/Nick-Ptrnko/mind-card_notes/compare/v1.5...v1.5.1
[1.5]: https://github.com/Nick-Ptrnko/mind-card_notes/releases/tag/v1.5