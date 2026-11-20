# Project and Tests

![A detached control panel exercising the same console controls.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/control-panel.png)


Where the code lives and how to run the headless, UI smoke and HTML render suites.

```
src/Scoreboard.Core       Game state, engine, sport catalog, scorebug model, tokens, files, reports
src/Scoreboard.Desktop    WPF application: console, media, rosters, studio, output, remote
src/ScorePlus.Setup       The installer: payload, shortcuts, registry entry, uninstall
scripts/build-release.sh  Publishes the app and builds the setup exe into dist/
scripts/publish-release.sh  Builds, writes the manifest, publishes a GitHub release
docs/updates.md           How the built-in update feed works, and hosting your own
tests/Scoreboard.Core.Tests  Headless checks: scoring, clocks, stats, profiles, files, reports
tests/UiSmoke                Loads every window and exercises the operator flows
tests/HtmlRender             Proves an HTML element draws a real frame in a real event loop
```

Run them with:

```sh
dotnet run --project tests/Scoreboard.Core.Tests/Scoreboard.Core.Tests.csproj -c Release
dotnet run --project tests/UiSmoke/UiSmoke.csproj -c Release
dotnet run --project tests/HtmlRender/HtmlRender.csproj -c Release
```

`HtmlRender` is separate because the browser engine refuses to start unless the app's own event loop is running; the smoke harness drives the dispatcher itself.

Between them the suites cover scoring, undo, clock behaviour, period formats, sport profiles and overrides, custom stats and tokens, live-versus-staged publishing, multiple layouts and displays, linked and copied parts, element typography and transitions, icon artwork, media tags, volume and speaker routing, camera and replay staging, roster files, the advertisement log and the icon library, layout and display files, media folder files, report output, the remote page, the installer's update path, and the studio's keyboard and canvas behaviour.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
