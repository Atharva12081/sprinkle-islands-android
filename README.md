# Sprinkle Islands on Android 16

I used to play Sprinkle Islands when I was little. I wanted to play it again, so I put together a version that runs on my Android 16 phone. I hope the game keeps getting updates for newer Android versions. It brings back a lot of memories for me and for many people who grew up playing it.

## Install

Download the APK from the [Android 16 release](https://github.com/Atharva12081/sprinkle-islands-android/releases/tag/v1.0.1-android16). Install it and open **Sprinkle Islands Free** from your app drawer. I tested the level menu and the water cannon in Level 1 on a 64-bit-only Android 16 phone.

## Screenshots

![Sprinkle Islands Free level selection screen](screenshots/level-menu.png)

![Water spraying from the fire truck in Level 1](screenshots/level-one.png)

## How it works

The launcher bundles the original Sprinkle Islands Free 1.0.1 APK and runs its 32-bit engine through a modified Armbat runtime. The changes add a dedicated launcher, use app-private storage, and pass the game's audio playback-rate controls through to Android.

The [compatibility patch](patches/armbat-android16.patch) applies to [Armbat at commit 33ca7a9](https://github.com/dima-xd/armbat/tree/33ca7a9ab90ab69ef113efcb800e4c15dac96eb5). It contains the source changes used for the release. The APK also packages the original game, its icon, and the compiled Armbat runtime and guest platform files.

Mediocre AB made the original game. Armbat and its modifications are covered by the [Apache 2.0 license](licenses/armbat/LICENSE) and accompanying [notices](licenses/armbat/NOTICE). [Official Sprinkle Islands listing](https://play.google.com/store/apps/details?id=com.mediocre.sprinkle2)
