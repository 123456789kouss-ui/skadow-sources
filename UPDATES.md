# Publishing a Skadow update

The app looks for the newest **release** of this repository. When its tag is higher than the installed version, the app
shows an "update available" screen with the release notes and a download button.

1. In the app project raise `versionName` (and `versionCode`) in `app/build.gradle.kts`, then build the signed release APK.
2. GitHub → this repository → **Releases** → **Draft a new release**.
3. Tag: `v` + the version name, for example `v0.21.4` (it must be higher than the previous tag).
4. Description: what changed (shown to the user inside the app).
5. Attach the APK file (one APK, any name that does not contain `-x86`, `-arm64-v8a`, `-armeabi-v7a` or `-foss`).
6. **Publish release** (not a draft or pre-release; the app only sees published releases).

An update only installs over the old app when it is signed with the same key and has the same package name.
