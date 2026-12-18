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
| `BITBUCKET_API_TOKEN` | An Atlassian API token with the `read:repository:bitbucket` scope, from an account with read access to `msgitwing-admin/briefing-flutter-app`. Create via Bitbucket profile icon → Account settings → Security → Create and manage API tokens → Create API token with scopes → app: Bitbucket. (Bitbucket App Passwords were fully retired July 2026 — this replaced them.) |

## Layout

- `.github/workflows/windows-release.yml` — the build workflow (`workflow_dispatch`, takes a Bitbucket `ref`)
- `wix/Product.wxs` — WiX installer definition (product metadata, shortcuts, upgrade behavior)
- `wix/AppFiles.wxs` — generated at build time by `heat.exe`; not committed
- `docs/windows_build.md` — usage + troubleshooting
