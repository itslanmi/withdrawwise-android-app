# Development guide

How to build, run, test and release WithdrawWise.

## Requirements

| Tool | Version |
|---|---|
| Android Studio | Latest stable (it bundles a suitable JDK) |
| JDK (command line only) | 17 or newer |
| Android SDK | Platform 37 (compile), build-tools. Android Studio installs them on first sync |
| Device | Android 12 (API 31) or newer, or an emulator image **with Google Play** (needed for Maps and location) |

## First run

```bash
git clone https://github.com/itslanmi/withdrawwise-android-app.git
cd withdrawwise-android-app
```

1. Open the folder in Android Studio and wait for **Gradle sync** to finish (progress is in the bottom bar).
2. Optional: [add a Google Maps key](#google-maps-api-key). Without one, everything except the map tiles works.
3. Pick the `app` run configuration and a device, then press **Run ▶**.
4. Go through onboarding, then open **History → Load sample data** to fill every screen.

From the command line (with an emulator running or a phone connected over USB):

```bash
./gradlew installDebug
adb shell am start -n io.github.itslanmi.withdrawwise/.MainActivity
```

On Windows, use `gradlew.bat` or run the same commands in Git Bash.

## Google Maps API key

The map tiles come from the Google Maps SDK for Android, which needs an API key. It's free within Google's
monthly quota, which is plenty for development.

1. In [Google Cloud Console](https://console.cloud.google.com/), create or pick a project.
2. **APIs & Services → Library**: enable **Maps SDK for Android**.
3. **APIs & Services → Credentials → Create credentials → API key**.
4. Restrict the key. This matters because the key ends up inside the APK, where anyone can read it.
   - **Application restrictions → Android apps → Add**:
     - Package name: `io.github.itslanmi.withdrawwise`
     - SHA-1 certificate fingerprint: run `./gradlew :app:signingReport` and copy the `SHA1` under
       `Variant: debug`. Add your release keystore's SHA-1 as well if you build releases.
   - **API restrictions → Restrict key → Maps SDK for Android**.
5. Put the key in `local.properties` in the project root. That file is git-ignored, and
   [`local.properties.example`](../local.properties.example) shows the format.

   ```properties
   MAPS_API_KEY=AIza...
   ```

   Or export it as an environment variable (`MAPS_API_KEY`), which is what CI does.

6. Rebuild. Restriction changes can take a few minutes to apply on Google's side.

**How it's wired:** `app/build.gradle.kts` reads the key and injects it into `AndroidManifest.xml` through a
manifest placeholder. It also sets `BuildConfig.HAS_MAPS_KEY`, so a build without a key shows a notice instead
of a blank grey map. The key is never written into source files.

## Emulator tips

- Use a system image labelled **Google Play** or **Google APIs**. Plain AOSP images don't include Play
  services, which Maps and location need.
- **Put yourself in Ljubljana**, so distances and *Nearest free* work. In the emulator's **⋯ → Location**, or:

  ```bash
  adb emu geo fix 14.5058 46.0514   # longitude first, then latitude (Prešernov trg)
  ```

- **Switch the app's language** without going through Settings:

  ```bash
  adb shell cmd locale set-app-locales io.github.itslanmi.withdrawwise --locales sl-SI
  ```

- **Start again from onboarding**: *Profile → Reset app*, or `adb shell pm clear io.github.itslanmi.withdrawwise`.
- **Test summaries now**: *Profile → Send a preview*.

## Everyday commands

| Command | What it does |
|---|---|
| `./gradlew test` | All JVM unit tests (`:domain` and `:app`) |
| `./gradlew :domain:test` | Just the domain tests (the fastest feedback loop) |
| `./gradlew spotlessApply` | Formats Kotlin and Gradle files (ktlint + Compose rules) |
| `./gradlew spotlessCheck` | Fails if anything is unformatted (CI runs this) |
| `./gradlew lintDebug` | Android Lint. The report is in `app/build/reports/` |
| `./gradlew assembleDebug` | Debug APK in `app/build/outputs/apk/debug/` |
| `./gradlew assembleRelease` | Minified (R8) release APK |

Before pushing, run `./gradlew spotlessApply test lintDebug`, which is what CI checks.

## Project conventions

- **Formatting** is ktlint's `android_studio` style plus [Compose rules](https://mrmans0n.github.io/compose-rules/).
  Settings are in `.editorconfig` and the Spotless block of the root `build.gradle.kts`.
- **Dependencies** are declared in `gradle/libs.versions.toml` only, never with inline versions.
- **Business logic goes in `:domain`** with a unit test. If something can be tested without Android, it belongs
  there.
- **Strings** go in `values/strings.xml` *and* `values-sl/strings.xml`. Lint fails on missing translations.
- **New Room columns** need a schema version bump and a migration. The exported schema in `app/schemas/`
  is committed.

## Continuous integration

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every push and pull request:

1. `spotlessCheck`
2. `test`
3. `lintDebug`
4. `assembleDebug`, uploaded as a workflow artifact so reviewers can install the APK

The test and lint reports are uploaded too, which helps when a step fails.

## Releases

[`.github/workflows/release.yml`](../.github/workflows/release.yml) runs when you push a tag that starts with `v`:

```bash
git tag v1.0.0
git push origin v1.0.0
```

It builds a minified release APK and attaches it to a GitHub Release as `WithdrawWise-v1.0.0.apk`.

### Signing

The release build reads its signing config from environment variables, which keeps passwords and keystores out
of the repository:

| Repository secret | Becomes | Purpose |
|---|---|---|
| `RELEASE_KEYSTORE_BASE64` | `WW_KEYSTORE_PATH` (decoded to a temp file) | The keystore, base64-encoded |
| `RELEASE_KEYSTORE_PASSWORD` | `WW_KEYSTORE_PASSWORD` | Keystore password |
| `RELEASE_KEY_ALIAS` | `WW_KEY_ALIAS` | Key alias |
| `RELEASE_KEY_PASSWORD` | `WW_KEY_PASSWORD` | Key password |
| `MAPS_API_KEY` | `MAPS_API_KEY` | Maps key for the release APK |

Without these secrets, the release APK is **signed with the debug key**. That's fine for trying the app, but
not for publishing.

To create a keystore and encode it:

```bash
keytool -genkeypair -v -keystore release.jks -alias withdrawwise -keyalg RSA -keysize 4096 -validity 10000
base64 -w0 release.jks   # paste the output into the RELEASE_KEYSTORE_BASE64 secret
```

Keep `release.jks` and its passwords out of git (`*.jks` is ignored) and somewhere safe. If you lose them, you
can't update the app on any device that has it installed.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Map is blank or beige, and Logcat shows `Authorization failure` | The key is missing *Maps SDK for Android*, or its restriction doesn't match. Check the package name and the SHA-1 from `signingReport`, then wait a few minutes |
| "Map tiles unavailable" card | No `MAPS_API_KEY` was found at build time. Add it and rebuild |
| ATMs show no distances | No location permission, or the device isn't in Ljubljana (distances are hidden elsewhere). Use `adb emu geo fix` |
| `./gradlew: Permission denied` (macOS/Linux/CI) | `git update-index --chmod=+x gradlew` |
| Gradle sync fails on the JDK version | Use JDK 17+: in Android Studio, **Settings → Build → Gradle → Gradle JDK** |
| Spotless fails in CI | Run `./gradlew spotlessApply` and commit the result |
