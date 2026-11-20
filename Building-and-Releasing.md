# Building and Releasing

![The ScorePlus operator console a release build ships.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/console.png)

Build a self-contained Windows release, then publish it with the release script.

Building needs the **.NET 10 SDK** with the Windows desktop targeting pack.

```sh
./scripts/build-release.sh b1.2
```

This publishes a self-contained single-file build into its own folder:

```
dist/ScorePlus-win-x64-b1.2/
├── ScorePlusPortable.exe   run it straight from the folder
├── ScorePlusSetup.exe      install it
├── README.md               this document, copied in for reference
└── UPDATES.md              how the update feed works
```

Exactly two **executables** ship — there is no bare `ScorePlus.exe` left in the folder to confuse the upload, and the docs beside them are just notes. Each version gets its own folder, so a new build never replaces the one you are still testing; only a rebuild of the same version refreshes its own folder.

To ship an update, use the publish script. It builds, hashes the setup exe, writes the update manifest beside it, and — with `--release` — creates the GitHub release with both assets through the GitHub CLI:

```sh
./scripts/publish-release.sh b1.2 --release --notes "Adds X, fixes Y"
```

Asset names matter: the release must carry **`ScorePlusSetup.exe`** and **`ScorePlusPortable.exe`**. Only `ScorePlusSetup` is used for updating; the portable exe is never self-replacing.

The script also writes **`win.json`** beside them. It is optional for a GitHub release: installed copies read this project's releases API and take the installer's SHA-256 from GitHub, so uploading only the two EXEs is enough. `win.json` is for hosting the installer somewhere else, or for the stable `releases/latest/download/win.json` address.

`--prerelease` marks it as a prerelease, which is how the beta channel ships. Drafts are ignored by the updater, because their assets aren't served.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
