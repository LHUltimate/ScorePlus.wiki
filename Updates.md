# Updates

![Preferences, including the update and workflow settings.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/settings.png)


Installed copies check this project’s GitHub releases at launch and can replace themselves after verifying the installer hash.

An installed copy checks for a new version at launch, and it already knows where to look: the app carries this project's GitHub releases feed, so **publishing a release is the whole update**.

The flow:

1. The app reads the newest release's tag and compares it with its own build number.
2. If the tag is newer, it offers the update.
3. On your confirmation it downloads `ScorePlusSetup.exe`, verifies the SHA-256 that GitHub computed for the asset, and runs it. The installer replaces the app in place, and your preferences, rosters, sport profiles, layouts and keybinds are untouched.

Things worth knowing:

- **Only installed copies update.** A build run out of a folder has no install marker, so it never checks and never replaces itself. That is deliberate: your test copy can't be swapped out from under you.
- **The check runs at startup**, plus a manual **Check now** in Preferences → Updates. If a release goes live while the app is open, it won't notice until the next launch.
- **Release numbers must increase.** The digits in the label become the version, and the highest published number wins — not the most recent upload. A one-digit alpha/beta minor counts as two, so `b1.6` is 2.60.0 and sorts after `b1.51` (2.51.0); `b1.7` becomes 2.70.0, and `b1.61` (2.61.0) sorts after both. Stable `c`/`v` tags keep their own digits and sit above beta, so a b1.1 install can update to `v1.0` (3.0.0). Watch out for `b1.03`: it parses to the same 2.03 → 2.3.0 as `b1.3`, so it isn't "newer" to a b1.3 install.
- **Prefer a custom host?** Preferences → Updates can point at a JSON manifest elsewhere. See [docs/updates.md](https://github.com/lhultimate/ScorePlus/blob/main/docs/updates.md).

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
