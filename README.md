# Wrong Angle

A 3D photography puzzle for phones. Match the perspective, take the picture and reveal the trick. Original game, artwork and sound.

The source archive contains the Android Gradle project in `game/AdMobAndroid` and an iPhone XcodeGen project in `ios`. Extract it at the repository root. Codemagic checks the iOS release build using the included workflow. Configure a signing identity and App Store Connect integration before distributing a signed IPA.

To regenerate the game for both platforms, run `node insert.cjs` from `game/AdMobAndroid`, then copy `src/main/assets/index.html` into the iOS project.

Android debug builds use Google AdMob test inventory. Production configuration uses the publisher's units. iOS currently ships without ad SDK integration.

