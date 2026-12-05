# Instruction: CI and releases

CI runs in GitHub Actions. The file is `.github/workflows/ci.yml`. It runs on every push (branches and tags).

## What CI does

| Job | What | When |
|-----|------|------|
| `python-ci_lint` | `flake8 .` (rules in `.flake8`) | every push |
| `python-ci_test` | tests with `coverage` on a MySQL 9.7 container | every push, at the same time as lint |
| `docker-ci` | builds the image and pushes it to Docker Hub | only if lint and tests pass, and only on `master` or a tag `v*` |

Image tags (image `nickptrnko/mind-card_notes`):

- push to `master` → `latest`;
- git tag `v1.6` → `1.6` (the letter `v` is removed).

## Set up Docker Hub (one time)

1. Make an account on [hub.docker.com](https://hub.docker.com).
2. Make a repository named `mind-card_notes`. The name must be the same as `images:` in `ci.yml`.
3. Make an access token: *Account settings → Personal access tokens → Generate new token*. Give it **Read & Write** access. Copy it now: Docker Hub shows it one time.
4. Give the token to GitHub: *repository → Settings → Secrets and variables → Actions → New repository secret*. Make two secrets:

| Secret | Value |
|--------|-------|
| `DOCKERHUB_USERNAME` | your Docker Hub user name |
| `DOCKERHUB_TOKEN` | the token from step 3 |

5. Check: push to `master`. The job `docker-ci` must be green, and the tag `latest` must appear on Docker Hub.

Never put the token in git, in `.env`, or in the image.

## Release

A new release is a new version number. **Make the tag in git first. CI pushes the image.** Do not use `docker push` by hand.

Why: CI builds the image from the tagged commit. So the git tag, the code and the Docker tag always match.

1. In `CHANGELOG.md`, rename `[Unreleased]` to the new version and date. (This is for people. CI does not read it.)
2. Commit and push to `master`. Wait for green CI. CI builds the image `latest` from this commit. It is not a release yet: the numbered tag (for example `1.6`) comes only in step 4, from the git tag.
3. Make the tag on this commit:

```bash
git tag -a v1.6 -m "Version 1.6"
```

4. Push the tag:

```bash
git push origin v1.6
```

5. Open the *Actions* tab. Wait for green. Then check the tag `1.6` on Docker Hub.
6. On the server (**CD starts here**), set `APP_VERSION=1.6` in `.env`, then (see [compose.md](compose.md#4-run)):

```bash
docker compose pull
docker compose up -d
```

Wrong tag, not pushed yet? Delete it and make it again:

```bash
git tag -d v1.6
```

**Danger:** if the tag is already pushed, do not push it again (`git tag -f`, `git push --force`). CI would replace the image of that version. Make a new version (for example `v1.6`).

## Run the same checks on your computer

Style:

```bash
pip install flake8==7.5.0
flake8 .
```

Tests and coverage (MySQL must run on `127.0.0.1`, see [venv.md](venv.md#5-tests)):

```bash
DB_HOST=127.0.0.1 coverage run --source=src -m pytest
coverage report
```

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `python-ci_lint` is red | run `flake8 .` on your computer and fix the lines |
| `python-ci_test` is red | read the step log; run the tests on your computer |
| Build is red, and the code did not change | a new package version came out; pin it in `requirements.txt` (example: `opentelemetry-api==1.45.3`) |
| `docker-ci` is skipped | the push is not on `master`, and the tag does not start with `v` |
| `unauthorized` or `denied` on login or push | check the secret names, that the token has Read & Write, and that the repository name is the same as in `ci.yml` |
| The tag on Docker Hub has old code | the tag was pushed again; make a new version |