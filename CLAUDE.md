# CLAUDE.md — VictorGUI

Victorious Framework fork of Termux:GUI (`com.termux.gui`, 1.0.0, minSdk 24, target 34): a Termux plugin that lets command-line programs build native Android GUIs (Activities, Views, notifications, widgets, overlays) over a Unix socket.

## Read first

- [README.md](README.md) — features, quick start, build.
- [Protocol.md](Protocol.md) — the wire protocols (JSON and protobuf `GUIProt0.proto`). This is the contract with client libraries; change it only on purpose.
- [Developing.md](Developing.md) — Android GUI crash course for client authors.
- [TODO](TODO) — upstream's roadmap toward 1.0.0 (logging, persistent notifications, HardwareBuffer features).

## Build

```bash
./gradlew assembleDebugMinify     # what .github/workflows/build.yml runs (JDK 17, NDK 23.1.7779620)
```

There are no JVM unit tests; `app/src/androidTest` holds instrumented tests that CI does not run.

## Rules for working here

- The manifest sets `android:sharedUserId="com.termux"`, so this APK must be signed with the same key as the Termux app it serves. In the fleet that is VictorSuite (`com.termux`); keep the two signing setups in step or the plugin won't install alongside it.
- Keep the protocol backward compatible with existing client bindings; add, don't change.
- WebView stays locked down by default, as upstream ships it.
- Keep docs true to the code; label claims [Certain], [Likely] or [Guessing].
- Open draft PRs. No releases unless the owner asks.

Next build item: run the instrumented tests in CI (an emulator job), so changes are checked by more than a build.

---
Victorious Framework · written 2026-12-12 from the code at 02d74e7

## Standing documentation rule

Whenever you add a feature, add new code, or merge a PR that changes behavior in this repo, you MUST:

1. Update this repo's README to mirror the change, so a reader knows what the project does now.
2. Record the change for the Fleet Guide handbook (the offline fleet to-do manual maintained by the Fleet Guide bot), so the handbook stays current.

Shared fleet standard: [victorious-fleet CLAUDE.md](https://github.com/Victorious93/victorious-fleet/blob/main/CLAUDE.md) and [fleet-manifest ROADMAP.md](https://github.com/Victorious93/fleet-manifest/blob/main/ROADMAP.md).
