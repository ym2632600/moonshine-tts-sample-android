# Moonshine TextToSpeech sample, prebuilt

An unofficial prebuilt APK of the Android sample app from the [Moonshine Voice](https://github.com/moonshine-ai/moonshine) project, release v0.1.6.

The upstream sample is published as source only (`android-TextToSpeech.tar.gz`, 68.6 KB), which needs Android Studio to produce an installable app. This repository exists only so the sample can be installed and listened to on a phone without that.

- Upstream: `examples/android/TextToSpeech` at v0.1.6, library `ai.moonshine:moonshine-voice:0.1.6` from Maven Central.
- The only change to the sample: a release signing config was added so the APK installs. No code, layout, model or behaviour was modified.
- Package name `ai.moonshine.examples.texttospeech`. This is not Tafrig and has nothing to do with it.

## Install

Download `moonshine-texttospeech-sample-0.1.6.apk` from the release and open it on the phone.

## What to expect

- Nothing is bundled. The Arabic voice (`ar_msa`) and its diacritiser download on first use: 155.0 MB. The download needs internet once.
- Arabic here is `ar_msa` (Modern Standard Arabic), voices `piper_ar_JO-kareem-low` and `piper_ar_JO-kareem-medium`. It is Fusha, not Egyptian.
- Voice cloning is offered in the UI but the library refuses it for Arabic: the ZipVoice cloning engine has no Arabic entry, so there is nothing to clone into for `ar_msa`.
- Requires Android 8.0 (API 26) or newer. This build carries arm64-v8a, armeabi-v7a and x86_64 libraries, which is why it is 54.8 MB.

## Licence

The upstream project is MIT. This build contains its sample app and its library unchanged.
