# PopcornPlay Extension Pack (rebased from CNCVerse)

Yeh original CNCVerse extensions ka rebased version hai jo aapke
**PopcornPlay** app (namespace `com.popcornplay.app`) ke saath kaam karne ke
liye prepare kiya gaya hai.

## Kya kya badla gaya hai

1. **Imports rebased** — saari `*.kt` files me
   `com.lagradost.popcornplay3` → `com.popcornplay.app` replace kar diya
   gaya hai (75 files). Ab extensions PopcornPlay ke API classes ko
   target karte hain.
2. **Extension namespace** — `build.gradle.kts` me
   `namespace = "com.cncverse"` → `"com.popcornplay.ext"` aur
   `LIBRARY_PACKAGE_NAME` bhi update ho gaya hai.
3. Provider source code (Bilibili, MovieBox, MovieBoxIN, Pikashow,
   StreamFlix, Watch32, HDrezka, HDO, CineTV, CastleTv, Cricify,
   DesiSerials, DoFlix, Einthusan, GoldenAudiobook, LibriVox,
   Moviezwap, RadioIndia, Rtally, SKTech, TamilDhool, TamilUltra,
   Tamilian, XonProvider, CNC Verse) sab include hain.

## CRITICAL — pehle ye karo, warna build fail hoga

Extension `build.gradle.kts` me abhi bhi ye dependency hai:

```
popcornplay("com.lagradost:popcornplay3:pre-release")
classpath("com.github.repopcornplay:gradle:-SNAPSHOT")
```

Ye dono artifacts **lagradost ke server** se aate hain aur unke andar
classes `com.lagradost.popcornplay3.*` package me hain. Aapne app ka
namespace `com.popcornplay.app` kar diya hai, isliye:

- Agar aap in extensions ko **as-is build** karenge to compile error
  aayega kyunki rebased imports (`com.popcornplay.app.*`) wo JAR me
  exist nahi karte.
- **2 raaste hain:**

### Option A (Recommended — easy)
Apne PopcornPlay app source me **typealias / package-alias** add kar
do — yaani `com.popcornplay.app` ke saath-saath
`com.lagradost.popcornplay3` package bhi rakho (sirf re-export).
Phir extensions ke imports wapas
`com.lagradost.popcornplay3` me revert kar do (ya dono accept karo).
Iska matlab v25 ka full rebrand thoda back karna padega — sirf
runtime API package ko original namespace pe rakhna padega.

### Option B (Hard — full republish)
PopcornPlay library aur gradle plugin ka source clone karke,
unmein bhi `com.lagradost.popcornplay3` → `com.popcornplay.app`
rename karke JitPack pe republish karo. Phir extension
`build.gradle.kts` me dependency ko apne republished coords pe
point karo. Ye proper solution hai but maintenance overhead high
hai.

## Build steps (jab dependency fix ho jaaye)

```
./gradlew :MovieBoxProvider:make
./gradlew :PikashowProvider:make
# … har provider ke liye
```

`.cs3` files `build/` directory me mil jaayengi. Inhe apne repo
JSON me list karke PopcornPlay app me load kar lo.

## Secrets

`build.gradle.kts` me kaafi `buildConfigField`s hain
(MOVIEBOX_SECRET_KEY_DEFAULT, PIKASHOW_API_KEY, etc.). Inhe
`local.properties` me daalo ya GitHub Actions secrets me, warna
provider apis fail karenge.
