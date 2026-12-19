# NEXUS LAUNCHER

This app is a rebranded fork of **PojavLauncher** (https://github.com/PojavLauncherTeam/PojavLauncher),
which is licensed under the **GNU General Public License v3.0**. See `LICENSE`.

What was changed for this fork:

- App name: "NEXUS LAUNCHER" (was "PojavLauncher")
- Application ID: `com.nexus.launcher` (was `net.kdt.pojavlaunch`). The Java namespace is
  unchanged, because the native JNI entry points are bound to those class paths.
- Launcher icon and adaptive icon: original "nexus" mark (three nodes joined into a triangle).
- Project name in `settings.gradle`.

Everything else — the JVM engine, LWJGL3 Android ports, GL translation layer, input bridge,
download/install pipeline — is PojavLauncher's work and remains under GPLv3.

Because this is GPLv3 software, the complete corresponding source must stay available to anyone
who receives the APK. Keep this repository public if you distribute builds.
