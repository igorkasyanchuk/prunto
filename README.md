# prunto

[![ci](https://github.com/igorkasyanchuk/prunto/actions/workflows/ci.yml/badge.svg)](https://github.com/igorkasyanchuk/prunto/actions/workflows/ci.yml)
[![licence](https://img.shields.io/badge/licence-MIT-green.svg)](LICENSE)
[![image](https://img.shields.io/badge/ghcr.io-igorkasyanchuk%2Fprunto-blue)](https://ghcr.io/igorkasyanchuk/prunto)

Self-hosted image host for pull request screenshots, built for AI coding agents. The agent
uploads the screenshot with one HTTP request and pastes the returned markdown into the PR
body. Files stay until you delete them, or expire on a schedule you set.

GitHub CLI now supports attaching images to PR descriptions
([`gh pr create --attach`](https://github.blog/changelog/2026-09-01-github-cli-media-in-issues-pull-requests-and-comments),
needs push access to the repo), and that covers the simple case. prunto still helps when you
want your own instance: a public URL per upload, token-gated, metadata stripped, expiry on
your terms, and a skill file that tells the agent how to use it.

Works with Claude Code, Codex, Cursor and any agent that can run curl.

![An agent session: asked for a PR with a screenshot, it captures the page, uploads it to prunto, shows the PR body, and posts it](docs/agent.png)

## Supercharge your PR review process

| Without prunto | With prunto |
| --- | --- |
| Agent says "screenshot attached". It is not. | Agent uploads with one `curl`, pastes the markdown. |
| You run the branch and drag the screenshot in yourself. | Screenshot is in the PR before you open it. |
| Reviewer asks "what does this look like?" | Reviewer sees the change in five seconds. |

Free, MIT, one container. No bucket, no CDN, no account.

## TL;DR

- Install the skill once and the agent attaches screenshots to PRs on its own.
- Humans can use it too: `curl -F file=@shot.png` returns the URL and the markdown.
- One container with SQLite inside. No Postgres, Redis, S3 or CDN.
- Files are kept until deleted. Set `RETENTION=30d` and they expire on their own; any upload
  can ask for a shorter life.
- Every upload needs a token. File type is read from the bytes, metadata is stripped without
  decoding, and files are served with `nosniff` and a `sandbox` CSP.
- Tokens can be revoked, files removed and blocked by hash, and anyone can report content
  from a public form. All of it is in `/admin`.
- MIT, `FROM scratch` image. The server makes no outbound requests.

## Quick start

```bash
docker run -d -p 3000:3000 -v prunto:/data \
  -e PRUNTO_BASE_URL=http://localhost:3000 \
  -e ADMIN_USER=admin -e ADMIN_PASSWORD=change-me \
  --name prunto ghcr.io/igorkasyanchuk/prunto
docker exec prunto /prunto token "my laptop"
```

Then from a shell:

```bash
curl -H "Authorization: Bearer $PRUNTO_API_TOKEN" -F "file=@shot.png" \
  http://localhost:3000/api/v1/uploads
```

The response contains `url`, `markdown`, `delete_url` and `expires_at`. GitHub renders the
markdown for images and GIFs inline; a video comes back as a link, because GitHub strips a
`<video>` tag that points anywhere but its own upload host.

Hosted, with a disk and TLS: `docker-compose.yml` works as-is on Coolify, Dokploy, Easypanel,
Portainer and any VPS, `captain-definition` covers CapRover, Fly, Railway, Koyeb and
Northflank take the image with a volume, and Render takes the blueprint in `render.yaml`:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/igorkasyanchuk/prunto)

Uploads and the database live on one volume, so a platform without a persistent disk (App
Platform, Heroku, Vercel, Cloud Run, App Runner) loses everything on each deploy.
[Deploying it](docs/DEPLOY.md) has the per-platform detail, Kubernetes included.

## Agent setup

```bash
mkdir -p ~/.claude/skills/prunto-screenshot
curl -sfo ~/.claude/skills/prunto-screenshot/SKILL.md http://localhost:3000/prunto-screenshot/SKILL.md
export PRUNTO_API_TOKEN=prunto_...
```

The skill is served by your instance with its own URLs in it. It tells the agent to check the
image for secrets before uploading, to show you the PR body before posting, and to commit
anything that must outlive the file to the repo instead.

## Screenshots

![The admin page: tokens, uploads, abuse reports, blocklist, audit trail](docs/admin.png)

## Documentation

- [How it works](docs/HOW-IT-WORKS.md): the upload path, what is in the container, why
  uploads are never decoded, binary size and test coverage.
- [API and configuration](docs/API.md): endpoints, limits, errors, environment variables.
- [Using it from an agent](docs/AGENTS.md): install paths and what the skill enforces.
- [Distributing the skill](docs/DISTRIBUTING.md): handing it to a team, one-command and
  one-click installs, plugin marketplaces.
- [Deploying it](docs/DEPLOY.md): one-click and one-command installs per platform, and the
  platforms that cannot host it at all.
- [Deploying on Coolify](COOLIFY.md): deployment behind a hostname and Cloudflare, and the
  production checklist.
- [Security](SECURITY.md): threat model, known limitations, how to report a vulnerability.
- [Changelog](CHANGELOG.md): what changed in each version.

Images are published as `:latest` from `master` and as `:1.2.3` / `:1.2` from every `vX.Y.Z` tag.

## More from the author

- [specdrop](https://github.com/igorkasyanchuk/specdrop): task specs for AI agents: write a Notion-like spec, share a link, get results back.
- [artifacto](https://github.com/igorkasyanchuk/artifacto): drop an HTML file, get a link with comments your agent can read.
- All projects: [igorkasyanchuk.com](https://www.igorkasyanchuk.com/)

## Licence

MIT.
