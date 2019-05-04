# Documentation

Doc: https://flutter.dev/docs/get-started/install/macos

# TL;DR

### Android install

1) Download Android Studio (3.4): https://developer.android.com/studio

2) Install Android Studio (Open and follow instructions)

3) Install last SDK platforms (Android 9.0) :

    On tab: **Android Studio > Configure > SDK Manager > Appearance & Behavior > System Settings > Android SDK > SDK Platforms**<br />
    Choose: Android 9.0 (Pie)<br />
    On tab: **Android Studio > Configure > SDK Manager > Appearance & Behavior > System Settings > Android SDK > SDK Tools**<br />
    Choose: NDK<br />
    Apply

4) Check your install : `flutter doctor`

# Troubleshooting

Error:

> [!] Android Studio (version 3.4)<br />
    ✗ Flutter plugin not installed; this adds Flutter specific functionality.<br />
    ✗ Dart plugin not installed; this adds Dart specific functionality.

Fix:

    Go on: **Android Studio > Configure > Plugins**<br />
    enter: Flutter<br />
    Install

https://medium.com/flutterpub/installing-flutter-in-android-studio-ec135911ceea

Error:

> [!] Android toolchain - develop for Android devices (Android SDK version 28.0.3)<br />
    ✗ Android license status unknown.

Fix:

```bash
flutter doctor --android-licenses
```

Error:

> A newer version of the Android SDK is required. To update, run:<br />
    ~/Library/Android/sdk/tools/bin/sdkmanager --update

Fix:

```bash
cd ~/Library/Android/sdk/;
rm -rf tools;
curl https://dl.google.com/android/repository/sdk-tools-darwin-4333796.zip -o sdk-tools-darwin-4333796.zip;
unzip sdk-tools-darwin-4333796.zip;
rm -rf sdk-tools-darwin-4333796.zip;
cd -;
~/Library/Android/sdk/tools/bin/sdkmanager --update;
flutter doctor --android-licenses;
```
