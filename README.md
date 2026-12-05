# Mind Card Notes Web

A personal log of mental cards designed to recreate the original **Zettelkasten** philosophy, which often gets lost when managing complex knowledge bases in tools like Obsidian. Each mental card is meant to be compact and contain a single idea that can be recalled from memory at the moment of creation. When returning to a card later, its content should be easy to remember—or, if forgotten, easy to reconstruct.

Beyond its practical use for taking notes and accessing them from any device via WireGuard VPN, this application was built specifically as a hands-on project to practice DevOps engineering.

---

## 🛠 Tech Stack & Architecture

* **FastAPI:** Powers the web backend, routing, and form handling.
* **Jinja2:** Renders dynamic HTML templates on the server side.
* **MySQL & PyMySQL:** Used as the relational database layer. `PyMySQL` was intentionally chosen instead of an ORM to explore and practice how databases work directly through raw SQL queries (without an abstraction layer).
* **Environment Configuration (`.env`):** Sensitive credentials and database connection parameters are isolated in a `.env` file.
* **File System & `os` Module Practice:** The description text displayed on the main page is stored in `bio.txt`, and the JSON database backup/restore system is file-based—both implemented specifically to study and practice file operations and the Python `os` module.

---

## ✨ Features

* **Live Preview and Markdown:** The `marked.js` library is used for instant conversion of Markdown markup into HTML right while typing, as well as `highlight.js` for syntax highlighting of program code.
* **Custom Syntax Extensions:**
  * Autocomplete and internal linking between notes are implemented using double square bracket syntax (`[[Note Title]]`).
  * Added support for highlighting text with markers (`==text==`).
* **Responsiveness and UX:** The interface supports a dark theme, live search of notes by title "on the fly", grouping of notes by creation dates, and convenient editing of the profile description (`bio.txt`).

---

## 🚀 DevOps Practice

The project is also a place to learn DevOps. Each part below has its own instruction. Parts that are not done yet are marked **Planned**.

### 📦 Containers

* **Docker:** The app image is built from `python:3.11-slim`. Dependencies are in their own layer, so rebuilds are fast.
* **Docker Compose:** One command starts MySQL and the app. The database has a healthcheck, and the app starts only when the database is healthy.
* **Data:** Notes live in a named volume. They stay after a restart or a rebuild.
* **Three ways to run:** in a `.venv`, in Docker without Compose, in Docker Compose.
* **Instructions:** [.venv](docs/venv.md), [Docker](docs/docker.md), [Compose](docs/compose.md).

### 🔁 Continuous Integration

* **GitHub Actions:** Every push runs `flake8` (style and complexity) and the tests. The two jobs run at the same time.
* **Real database in tests:** Tests run on a MySQL 9.7 service container, in a separate test database. A guard stops the tests if they point to the real database.
* **Coverage:** `coverage` shows how much of `src/` the tests run.
* **Image publishing:** If lint and tests pass, the image goes to Docker Hub: `latest` from `master`, and `1.5` from the git tag `v1.5`.
* **Instruction:** [CI](docs/ci.md).

### 🔐 Configuration and Secrets

* **`.env`:** Passwords and settings are in `.env`. It is not in git and not in the image. `.env.example` shows the names.
* **GitHub Secrets:** The Docker Hub login is stored in GitHub Secrets. The CI job token can only read the code.
* **Least privilege:** The app gets only the variables it needs, not the MySQL root password.
* **Network:** The app has no login. Access is only through WireGuard, and the container listens on one IP.

### 💾 Data and Backups

* **Database dump:** Scripts make a `mysqldump` of the database. Restore asks before it replaces data.
* **JSON backup:** The web page can also save notes to a JSON file.
* **Instruction:** [Backup and restore](docs/compose.md#backup-and-restore).

### 🏷 Versions and Releases

* **Changelog:** Changes are written in [CHANGELOG.md](CHANGELOG.md) ([Keep a Changelog](https://keepachangelog.com/en/1.1.0/)).
* **Tags:** A git tag `vX.Y` makes the Docker tag `X.Y`. A published tag is never overwritten.
* **Pinned versions:** Python packages have fixed versions in `requirements.txt`.
* **Instruction:** [Release steps](docs/ci.md#release).

### 🗓 Planned

* **CD:** Automatic deploy of a new image to the server.
* **Kubernetes:** Run the app and MySQL in a cluster.
* **Azure:** Delivery of the image to Azure.
* **Terraform:** Infrastructure as code.

Each one will get its own instruction.

---

## 📚 Documentation

| File | What |
|------|------|
| [INSTRUCTION.md](INSTRUCTION.md) | Start here: `.env`, check, common errors |
| [docs/venv.md](docs/venv.md) | Run in `.venv`, run tests |
| [docs/docker.md](docs/docker.md) | Run in Docker without Compose |
| [docs/compose.md](docs/compose.md) | Run with Compose, database folder, backups |
| [docs/ci.md](docs/ci.md) | CI and releases |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |