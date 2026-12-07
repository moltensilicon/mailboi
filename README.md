# MailBoi

MailBoi is an Android email app: sign in to an existing mailbox over IMAP/SMTP and read it as chats. It is a fork of [Delta Chat Android](https://github.com/deltachat/deltachat-android), published under the GNU GPLv3 (see [LICENSE](./LICENSE)). Upstream copyright notices stay in place.

The native library is still [deltachat-core-rust](https://github.com/chatmail/core). CI builds the debug APK for `arm64-v8a` only, by compiling that core with `scripts/ndk-make.sh`. This repo has no prebuilt `.so` download. The first CI run compiles Rust and is slow; later runs reuse the core cache. The artifact does not run on 32-bit or x86_64-only devices.

## Delta Chat Android Client

This is the Android client for [Delta Chat](https://delta.chat/).

[<img src="https://delta.chat/assets/badges/get-it-on-gplay.png" alt="Get it on Google Play" height="48">](https://play.google.com/store/apps/details?id=chat.delta)
[<img src="https://delta.chat/assets/badges/get-it-on-fdroid.png" alt="Get it on F-Droid" height="48">](https://f-droid.org/app/com.b44t.messenger)

Other download options and downloads for other platforms can be
found at [get.delta.chat](https://get.delta.chat).

For the core library and other common info, please refer to the
[Chatmail Core Library](https://github.com/chatmail/core).

For general contribution hints, please refer to [CONTRIBUTING.md](./CONTRIBUTING.md).
For building the app, refer to  [BUILDING.md](./BUILDING.md).

<img alt="Screenshot Chat List" src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="298" /> <img alt="Screenshot Chat View" src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="298" />


# Translations

Android metadata and changelogs are translated using [Weblate](https://hosted.weblate.org/projects/deltachat/android-metadata/).

<a href="https://hosted.weblate.org/engage/deltachat/">
<img src="https://hosted.weblate.org/widget/deltachat/android-metadata/svg-badge.svg" alt="Translation status" />
</a>

App strings and website are translated using [Transifex](https://app.transifex.com/delta-chat/).

# Credits

Many of the user interface classes were based on the Android Signal messenger when we ported it from the former Telegram-UI base in 2019. 
Meanwhile, development has diverged in many areas. 


# License

Licensed GPLv3+, see the LICENSE file for details.

Copyright © Delta Chat contributors.
