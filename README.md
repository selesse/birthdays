# Birthdays

The kids in your life keep getting older. You keep forgetting how old they are. This helps.

A birthday tracker that shows upcoming birthdays sorted by how soon they are, with ages and countdowns.

**Two ways to use it:**

- **GitHub Pages** — runs entirely in your browser with no server needed. Data lives in localStorage. [Try it here.](https://selesse.github.io/birthdays/)
- **Self-hosted** — Bun server + SQLite, good for a shared dashboard running on a home server or VPS.

---

## Self-hosted setup

**Requirements:** [Bun](https://bun.sh)

```bash
bun install
bun run dev        # http://localhost:3000
```

### Deploying

Every push to `main` runs `.github/workflows/deploy.yml`:

- **`check`** checks formatting and runs the tests. The two deploy jobs only
  run if it passes.
- **`pages`** publishes the static build to GitHub Pages.
- **`image`** builds the server as an arm64 Docker image and pushes it to
  `ghcr.io/selesse/birthdays:latest`.

On `raspberrypi2`, the container is defined in the `home-logs` repo's
`docker-compose.raspberrypi2.yml`, and Watchtower there pulls new images every
5 minutes. The DB and `.env` (`PORT`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`)
stay on the Pi in `~/git/birthday-tracker`, mounted into the container.

Daily push notifications come from `birthday-tracker-notify.timer`, a systemd
user timer on the Pi that runs `src/notify.ts` inside the container at 08:00.

To deploy immediately instead of waiting for Watchtower (after the `image`
job finishes), or to install changes to the notify timer:

```bash
script/deploy
```

It reads `DEPLOY_HOST` and `DEPLOY_PATH` from a local `.env` (see
`.env.example`), backs up the server's DB, installs the notify timer, and
pulls and restarts the container.
