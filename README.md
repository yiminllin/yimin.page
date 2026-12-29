# yimin.page

A static Astro portfolio. To preview it locally:

```sh
fnm use
npm ci
npm run dev
```

## Publish from Fedora

```text
                        ┌────────────── Fedora (user yiminlin) ──────────────┐
                        │                                                    │
 GitHub main            │  systemd timer            every minute             │
     │  push            │      │                                             │
     └──── fetch ──────▶│      ▼  runs                                       │
                        │  scripts/deploy                                    │
                        │      │  new commit? no → stop (current stays)      │
                        │      │  yes → git archive + npm build              │
                        │      ▼                                             │
                        │  releases/<sha> ────▶ current                      │
                        └──────────────┬─────────────────────────────────────┘
                                       │  serve
            visitors ──▶ Cloudflare ──▶ Nginx
```

The build and the serve sides meet at **`current`**, a symlink to
`releases/<sha>`.

- **Timer → deploy.** Every minute the timer runs `scripts/deploy`. If `main`
  has no new commit, it stops. On a new commit it builds that exact commit into
  a fresh `releases/<sha>` folder and points `current` at it.
- **Nginx → visitors.** Nginx serves `current`, so it needs no restart when a
  deploy happens. Visitors reach it through the Cloudflare Tunnel.
- **Rollback.** A failed build leaves `current` alone. Old releases are kept, so
  you can point `current` back at any earlier one.

**1. Build the first release.** Push `main`, then run `./scripts/deploy`.

**2. Switch the site.** Point Nginx `root` at `~/.local/share/yimin-page/current`,
reload, and check `https://yimin.page`.

**3. Turn on automatic updates.** From `~/yimin.page`:

```sh
mkdir -p ~/.config/systemd/user
install -m 644 systemd/yimin-page-deploy.* ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now yimin-page-deploy.timer
```

Use the `yiminlin` account, install Node with `fnm install`, and make sure Git
can read `origin` without prompting. See logs with
`journalctl --user -u yimin-page-deploy.service`.
