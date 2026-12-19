# Building NEXUS LAUNCHER

This is a rebranded **PojavLauncher** fork (GPLv3). The engine, JVM, LWJGL3 Android ports and
GL translation layer are PojavLauncher's work; only the branding is changed here.

## Option A — GitHub Actions (recommended, no local setup)

The repo already contains `.github/workflows/android.yml`, which builds a debug APK.

1. Create an empty **public** repository on GitHub.
2. Push this folder to it:
   ```bash
   git init -b main
   git add -A
   git commit -m "Nexus Launcher: PojavLauncher fork"
   git remote add origin https://github.com/<you>/nexus-launcher.git
   git push -u origin main
   ```
3. Open **Actions → Android CI**. It downloads the JRE bundles, builds, and uploads
   `app-debug` as an artifact. Download it from the run page.
   Build time is roughly 20–30 minutes the first time.

The workflow needs no secrets. `CURSEFORGE_API_KEY` is optional; without it the CurseForge
browser inside the launcher is disabled.

## Option B — local Android Studio

Requirements: JDK 17 and 21, Android SDK 34, NDK (r21+), ~10 GB free RAM, Git.

```bash
git clone <your repo> nexus-launcher
cd nexus-launcher
./gradlew :jre_lwjgl3glfw:build      # builds the JRE shim jars
./gradlew :app_pojavlauncher:assembleDebug
```

APK: `app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk`

The JRE bundles are normally fetched by CI into
`app_pojavlauncher/src/main/assets/components/jre{,-new,-21}`. If you build locally without them,
use the `assembleDebug` of the "without runtime" path — the launcher will ask the user to install a
runtime on first run.

## Releasing

The debug APK is signed with the repo's `debug.keystore`. For a real release, generate your own
keystore and add a `signingConfigs` block, then build `assembleRelease`.
