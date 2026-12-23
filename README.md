# UZGRAM for Android

UZGRAM is an unofficial Android messaging client based on the official Telegram Android source code. It is an independent project and is not endorsed by Telegram.

## Project status

This repository is the Android application source. The current baseline follows upstream Telegram Android **13.4.6 (7421)**. Branding and further UZGRAM-specific changes are maintained on this fork.

## Build requirements

Follow the upstream build requirements and instructions:
- Android Studio 2025.1.4
- Android SDK 36
- Android NDK 27.2.12479018
- JDK 17

Clone with submodules:

```bash
git clone --recursive --shallow-submodules https://github.com/zafarbekz843-sudo/Uzgram.git
cd Uzgram
```

If submodules were not downloaded:

```bash
git submodule update --init --recursive --depth=1
```

Open the repository in Android Studio. Before publishing a production build, configure your own Telegram API credentials in `TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java`, your Firebase configuration, and a private release signing key. Do not publish with upstream sample credentials or debug signing.

## Roadmap

- UZGRAM app branding and Uzbekistan-inspired launcher icon
- Uzbek language as the preferred interface language
- Preserve Telegram messaging, groups, channels, calls, media, and security features
- Optimize and test on Android 11 and lower-memory devices
- Automated APK builds and release checks

## Upstream and license

This project is derived from [TelegramMessenger/Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android). The upstream project is licensed under **GPL-2.0**. This fork retains the upstream license and notices. If you distribute modified binaries, provide the corresponding source code and comply with GPL-2.0.

See [LICENSE](LICENSE) and the upstream repository for original notices and build guidance.
