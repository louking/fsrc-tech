# Hosting & infrastructure

All apps and the website run as [docker-compose](https://docs.docker.com/compose/) apps, to facilitate development and migration to a new server if necessary.

- Current server: [DigitalOcean](https://www.digitalocean.com/), running [Rocky Linux](https://rockylinux.org/) 9
- Previous server: CentOS 7 (reached end of life, which precipitated the migration to Docker)
- Last server upgrade completed: Feb 20, 2025
- [Caddy](caddy.md) runs as its own container and acts as the edge reverse proxy in front of all the app containers, handling TLS/domain routing for the whole server

## FSRC Community forum

The [FSRC Community](../GLOSSARY.md) forum is the one exception to docker-compose. It's a standard self-hosted Discourse install on the same server, run with Discourse's own launcher and configured in its `app.yml`. [Caddy](caddy.md) proxies to it like the other apps. Plugins are added in `app.yml` too.

The forum uses the [FKB Pro](https://github.com/VaperinaDEV/fkb-pro-theme) theme, which shows topic lists as cards with a preview of each topic's first post. Members don't use passwords: they accept an invitation and log in with a one-time code emailed to them. Discourse is updated about monthly, and its screen labels can change between releases, so member help describes actions rather than quoting labels.

Forum uploads (images, video and other attachments) are stored in [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces), DigitalOcean's S3-compatible object storage, and served through the Spaces CDN. The forum's JS and CSS assets are uploaded there at build time and served from the same CDN, and forum backups are written to Spaces too. Discourse's S3 settings are environment variables in `app.yml`, so they don't appear in the forum's admin settings.

Direct uploads to Spaces are on, so the browser sends each file straight to the bucket and only small signed-URL requests pass through Cloudflare, Caddy and nginx. The site's attachment size limit is the only upload size limit.

- **The bucket's CORS rule is set by hand.** `app.yml` turns off Discourse's own CORS setup, so the rule lives only in Spaces. Direct uploads need it to expose the `ETag` header, which the DigitalOcean control panel can't set, so it's applied with `s3cmd setcors`. That call replaces every rule on the bucket, so the XML has to keep the existing ones. Without `ETag`, uploads fail in the browser.
- **Video is stored as uploaded.** Discourse compresses images in the browser before upload, but it doesn't compress video. The forum's upload size limit is what keeps video storage and bandwidth down, and members are asked to share Vimeo or YouTube links for longer videos.
- **Don't replace upload files in Spaces directly.** Discourse records each upload's SHA1 checksum and size, so a file changed in Spaces (for example, recompressed) no longer matches the database, and integrity checks and rebakes can flag or break the posts that use it.

The forum sends email through Amazon SES. SES publishes bounces to an SNS topic, and SNS posts them to the forum's `/webhooks/aws` endpoint, which accepts only topics listed in the `aws_sns_topic_arn_allowlist` site setting. Discourse uses bounces to raise a member's bounce score and stop emailing addresses that keep bouncing. It ignores complaints sent through SNS. Complaints reach the forum because SES email feedback forwarding is on, which emails them to the message's return address.

## Development

- Development is done using [Cursor](https://cursor.com/blog/cursor-3), which is based on [Visual Studio Code](https://code.visualstudio.com/)
- All software is maintained on [GitHub](https://github.com/)
- Local dev runs in a WSL2 (Ubuntu) environment, with Docker Desktop's WSL integration bridging Windows and WSL — a container started from either side is reachable from both, since it's one shared engine. Two things stay Windows-native by design: tmtility's hardware-reader client processes (see [tmtility](../applications/tmtility.md)), which need direct Windows access to USB/Bluetooth devices, and this wiki's own repo (low migration value)
- [Caddy](caddy.md) is also used locally, proxying `*.localhost` domains to each app's port, so local dev URLs mirror the production domain structure
- Lou's own development process notes (server/account setup, database migration handling, Python package release procedure, Docker, HTTPS, virtual host setup) are maintained separately as a readthedocs doc set at [process.loutilities.com](https://process.loutilities.com/) — it also covers development-environment setup and `loutilities`-specific coding patterns (see [loutilities.md](../framework/loutilities.md)), not just hosting. Caution: some of it predates the Docker/Rocky Linux migration above and may be out of date
