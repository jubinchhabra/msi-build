# msi-build

GitHub Actions tooling that builds a Windows MSI installer for the
[`briefing-flutter-app`](https://bitbucket.org/msgitwing-admin/briefing-flutter-app)
Bitbucket repo, on GitHub-hosted Windows runners.

This repo holds no application source code — just the workflow and WiX
packaging files. The actual Flutter app is cloned from Bitbucket at build
time using a repo secret.

See **[docs/windows_build.md](docs/windows_build.md)** for setup and usage.

## Required repo secrets

Settings → Secrets and variables → Actions → New repository secret:

| Secret | Value |
|---|---|
| `BITBUCKET_USERNAME` | A Bitbucket account username with read access to `msgitwing-admin/briefing-flutter-app` |
| `BITBUCKET_APP_PASSWORD` | An [App Password](https://bitbucket.org/account/settings/app-passwords/) for that account, scoped to **Repositories: Read** |

## Layout

- `.github/workflows/windows-release.yml` — the build workflow (`workflow_dispatch`, takes a Bitbucket `ref`)
- `wix/Product.wxs` — WiX installer definition (product metadata, shortcuts, upgrade behavior)
- `wix/AppFiles.wxs` — generated at build time by `heat.exe`; not committed
- `docs/windows_build.md` — usage + troubleshooting
