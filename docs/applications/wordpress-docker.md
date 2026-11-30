# wordpress-docker

Provides a docker container for WordPress, used for steeplechasers.org.

- Repo: https://github.com/louking/wordpress-docker
- Repo's own `CLAUDE.md` (authoritative, deeper detail than this page): https://github.com/louking/wordpress-docker/blob/main/CLAUDE.md

Unlike the other xtility apps, this isn't a custom Flask app — it's a `docker-compose` stack wrapping the stock WordPress image, used to run [steeplechasers.org](../GLOSSARY.md) itself (the club's public website, as distinct from the FSRC Community forum).

## Stack

- **`wordpress`** — custom image (`louking/${APP_NAME}-wordpress`) built from the official WordPress image (`WORDPRESS_VER`/`PHP_VER` build args), adding vim/bash and PHP config overrides (`/usr/local/etc/php/conf.d/`); serves the site on `${APP_PORT}`. A read-only bind mount brings in externally-updated `leaderboards/` content.
- **`db`** — MySQL (`MYSQL_VER`), using `--default-authentication-plugin=mysql_native_password` for compatibility with the WordPress client libraries; binlogs capped at 3 days to prevent unbounded growth.
- **`crond`** — a separate Alpine-based container running scheduled DB backups (`mariadb-dump`, gzipped) as root, with `PROD`/`SANDBOX`/`DEV` environment flags controlling behavior per deployment target.
- **`syncthing`** — stock `syncthing/syncthing` image (`SYNCTHING_VER`) that receives RaceDay Scoring leaderboard files from the race laptop into `leaderboards/`, as a Receive Only folder ([wordpress-docker#4](https://github.com/louking/wordpress-docker/issues/4), replacing tmtility's rsync upload per [tm-csv-connector#174](https://github.com/louking/tm-csv-connector/issues/174)). It runs on prod only, through the `syncthing` Compose profile. Only the sync port (22000) is published; the GUI is on the host's loopback, reached by SSH tunnel. It runs as a dedicated non-root user that owns `leaderboards/`, on its own network with no database access. Setup steps are in the repo's [docs/leaderboards-syncthing.md](https://github.com/louking/wordpress-docker/blob/main/docs/leaderboards-syncthing.md).
- Volumes: `wordpress` (site files), `db` (MySQL data), `syncthing` (Syncthing config and device keys), plus the `leaderboards` bind mount and shared host log volumes.
- Secrets: `root-password` and `appdb-password`, mounted from `config/db/*.txt` as Docker secrets (not environment variables).

## Deployment

Deployed via Fabric (`fabfile.py`), same pattern as the other xtility apps: `fab -H <target-host> deploy [prod|sandbox]`, optionally with `--branchname=<branch>`. The task pulls `docker-compose.yml` fresh from GitHub onto the target host, then runs `docker compose pull && docker compose up -d` — the deployed compose file always comes from the repo, not a locally-edited copy, so an image change (Dockerfile, ini file) needs its own image build/push under the version tags the target branch's `.env` references. Fabric's own `APP_NAME` (`'steeplechasers.org'`, the remote deploy directory name) is unrelated to `.env`'s `APP_NAME=wordpress-docker` (which feeds Docker image tags) — don't assume the two identifiers should match.

## Gotchas worth knowing

- **MySQL 8.4 auth plugin**: the compose file explicitly pins `--default-authentication-plugin=mysql_native_password`, since MySQL 8.4 changed the default auth plugin in a way that breaks older WordPress DB clients — don't remove that flag when bumping `MYSQL_VER`.
- **Backups**: `crond` mounts `${BACKUP_FOLDER_HOST}/${APP_DATABASE}:/backup` — check that host path exists on a new server before first deploy.
- **Silent PHP-ini glob miss**: the Dockerfile's `COPY` for PHP overrides matches `*php.ini`, not `*.ini` — it only picks up filenames literally *ending* in `php.ini` (e.g. `zz-all-in-one-wp-migration-php.ini`). A new override like `zz-upload-max-filesize.ini` is silently excluded from the image with no build error; the setting just never takes effect unless the file is renamed to end in `php.ini` or the glob is widened.
- **Environment-gated cron jobs, not environment-specific images**: the same `crond` image runs in every environment — which jobs actually fire is controlled by `PROD`/`SANDBOX`/`DEV` env vars, checked inline per crontab line (`test "$PROD" && ...`). Follow that pattern when adding a job rather than branching at the image/compose level.
- **Leaderboards come from an outside device**: Syncthing syncs symlinks, and the folder's `.stignore` (`*.html/**`, `!*.html`, `*`) can't tell a symlink from a file, so a synced link could expose files outside the folder. The WordPress image's Apache config (`wordpress/zz-leaderboards-apache.conf`) therefore turns off PHP, `.htaccess` and symlink following in `wp-content/leaderboards`. Turning off `FollowSymLinks` also needs `RewriteEngine Off` there, or mod_rewrite answers every request in the folder with 403. In the `.stignore`, `*.html/**` has to come first, because Syncthing's `!*.html` also admits everything under a directory named `*.html`.
- **Profiles don't skip interpolation**: Compose interpolates the whole file before applying profiles, so a required `${VAR:?}` in the prod-only `syncthing` service would break `docker compose` on sandbox. Its variables use defaults instead, and an unset PUID/PGID falls back to `nobody`, which can't write `leaderboards/`.
- **`.stignore` lives in `docker-compose.yml`**: deploy copies only the compose file to the server, so the ignore patterns are an inline `configs:` entry. Compose copies them into the folder on each container creation, so ignore patterns edited in the Syncthing GUI don't survive a recreate. A change to the patterns alone doesn't make a deploy recreate the container; run `docker compose up -d --force-recreate syncthing` afterwards.
