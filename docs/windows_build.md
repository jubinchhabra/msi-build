# Windows MSI builds

Windows MSI builds are made by GitHub Actions from our Bitbucket code — you no
longer need to build them manually on a Windows machine. A build can be
started from Mac or Windows, from any pushed branch of the
`briefing-flutter-app` Bitbucket repo.

## One-time setup

1. Install the GitHub CLI:
   - Mac (Terminal): `brew install gh`
   - Windows (PowerShell): `winget install --id GitHub.cli`, then reopen PowerShell
2. Log in: `gh auth login` → GitHub.com → HTTPS → Yes → Login with a web browser.
3. Ask a repo admin to add you as a collaborator on this repo
   (`jubinchhabra/msi-build`) if you haven't been added yet.
4. (Repo admin, once) Create a Bitbucket API token and add it as the
   `BITBUCKET_API_TOKEN` secret on this repo — see the auth-failure entry
   under **Troubleshooting** below for the exact steps. Not needed again
   unless the token expires or is revoked.

## To make a build

Run these from the `briefing-flutter-app` project folder (the Bitbucket repo),
not this tooling repo. Same commands on Mac and Windows except the download
step's path syntax.

1. Push your branch to Bitbucket:
   ```
   git push
   ```
2. Start the build:
   ```
   gh workflow run windows-release.yml -R jubinchhabra/msi-build -f ref=$(git branch --show-current)
   ```
3. Watch progress (takes roughly 10–15 minutes; you can close the terminal
   meanwhile and check back later):
   ```
   gh run watch -R jubinchhabra/msi-build
   ```
4. Download the MSI once it's done:
   - Mac: `gh run download -R jubinchhabra/msi-build -D ~/Downloads/windows-build`
   - Windows: `gh run download -R jubinchhabra/msi-build -D "$HOME\Downloads\windows-build"`

If you use Claude Code in the `briefing-flutter-app` project, you can skip
steps 2–4 and just ask it to make a Windows build — these instructions live in
this repo so it can read them.

## Please note

- All builds are **release** builds and connect to the production servers
  (`AppConstant.apiBaseURL` in `lib/utils/constants.dart`).
- For an MSI going to real users, **bump the version in `pubspec.yaml` first**
  — Windows Installer only replaces an existing install when the new
  `ProductVersion` is actually higher. The MSI's version is read directly from
  `pubspec.yaml`, not entered by hand.
- The installer always upgrades in place (same `UpgradeCode`, see
  `wix/Product.wxs`) — installing a newer MSI automatically removes the old
  version first. Do not change `UpgradeCode` — ever — or every existing
  install becomes unrecognized as an upgrade target.

## Troubleshooting

- **"WiX Toolset bin directory not found"** — the `choco install wixtoolset`
  step failed or installed to an unexpected path; check that step's log.
- **Build succeeds but the app crashes/won't launch after install** — check
  that `heat.exe`'s harvest step actually picked up every file under
  `source\build\windows\x64\runner\Release` (the step's log lists what it
  found); a missing DLL (e.g. a plugin's native library) means the harvest
  directory changed shape and the harvest flags may need adjusting.
- **Bitbucket clone step fails (auth)** — the `BITBUCKET_API_TOKEN` repo
  secret is missing or the token expired/was revoked. Generate a new one:
  profile icon (top right of Bitbucket) → **Account settings** → **Security**
  → **Create and manage API tokens** → **Create API token with scopes** → app:
  **Bitbucket** → scope **`read:repository:bitbucket`**. Copy it immediately
  (shown once) and update the secret at
  https://github.com/jubinchhabra/msi-build/settings/secrets/actions.
  (Bitbucket App Passwords no longer exist — fully retired July 2026.)
- **Need the full build log** — `gh run view -R jubinchhabra/msi-build --log`
  (add `--log-failed` to only see failed steps).
