# PopcornPlay Extensions

Official community-extension repository tuned for the **PopcornPlay** app.

These provider plugins are built against the PopcornPlay plugin API
(`com.popcornplay.app.plugins.*`) and can be installed directly from inside
PopcornPlay via **Settings → Extensions → Add repository**.

## Repository URL
Point PopcornPlay at the `repo.json` produced by this project's CI build.

## Providers Included
26 active providers covering Indian, international, anime, audiobook, live TV
and sports sources. All providers are auto-aggregated by the app — when you
search a title, PopcornPlay queries every installed provider in parallel and
ranks the working servers (big platforms like Netflix, Prime Video, Hotstar,
MX Player, JioCinema, SonyLIV first).

## Building
```
./gradlew make           # build all provider AARs
./gradlew makePluginsJson # generate repo.json
```
Output lands in `builds/`.

## Adding a new provider
1. Copy any existing `*Provider/` directory.
2. Update `build.gradle.kts` (name, description, status).
3. Implement your provider class extending `MainAPI` from
   `com.popcornplay.app.*`.
4. Register it in `<YourProvider>Plugin.kt` with
   `@PopcornPlugin` (alias of the legacy `@PopcornPlayPlugin` annotation).

## Legal
This repository ships provider source code only. It does NOT host or stream
any media. All content is sourced live from public third-party websites by
the user's own device at runtime. Use responsibly.
