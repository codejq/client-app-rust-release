# ERP desktop app — releases

This folder holds the published builds of the ERP desktop app (`client-app-rust`). It is meant to be
pushed as the **public** GitHub repository `codejq/client-app-rust-release`. Installed apps check
that repository's latest GitHub Release for updates.

## Layout

```text
latest.json            version, SHA-256 and download URL of every brand's installer (newest release)
v<version>/            local copy of each release: <brand>-setup-<version>.exe + latest.json
```

The installers are attached to the GitHub Release (`v<version>`), not committed to git, so the
repository stays small.

## Publish a new version

From `client-app-rust`:

```powershell
.\tools\publish-release.ps1 -Version 2.0.1          # build, package, copy here, publish on GitHub
.\tools\publish-release.ps1 -Version 2.0.1 -NoPublish   # only build + copy here
```

Publishing needs the GitHub CLI logged in (`gh auth login`) with write access to this repository.
Every installed app finds the new version within 6 hours (or at its next start), downloads it in
the background, checks its SHA-256 and installs it when the app is closed (or right away via the
**Update** button).
