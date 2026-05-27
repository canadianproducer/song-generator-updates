# Song Generator Release Channel

This repository is intended to host public update metadata for Song Generator.

It should contain only public files:

- update manifests;
- release notes;
- public help links;
- developer contact links;
- download URLs for released installers/portable builds.

Do not store API keys, private configs, user databases, build certificates, or unreleased binaries here.

## Files

- `stable/manifest.json` - the stable-channel manifest the app can fetch at startup.
- `stable/release-notes/` - human-readable release notes by version.
- `stable/help.md` - short public help page opened from the app.
- `stable/download.md` - temporary stable update/download page until GitHub Releases are populated.

## How the app will use it

The desktop app will fetch `stable/manifest.json`, compare `latestVersion` with its local `package.json` version, then show an update/help/announcement card when useful.

Portable builds should use this as a notification/download channel. Installed NSIS builds can later use a real `electron-updater` feed.

## Repository strategy

Keep this repository public and small. It is not the desktop app source repo.

Recommended structure:

- `song-generator-updates` - public release channel and remote config.
- `song-generator-desktop` or `song-generator-app` - private desktop app source code.
- GitHub Releases can be attached here or to the app repo later, depending on the distribution model.

Branches should represent release channels such as `main`, `beta`, or `dev`. Do not use branches to mix unrelated source code and public update metadata.
