# 猫猫本地实时字幕 / Maomao Local Live Captions

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

A local live caption tool for system audio or microphone speech, with floating captions, a transcript window, and offline translation.

## Download

Windows x64 users can download the [0.1.35 public preview](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.35) as an installer or a portable ZIP. macOS updates are paused. The [0.1.33 preview](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.33) is available for Apple silicon and Intel.

| Edition | Download |
| --- | --- |
| Windows installer | [Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe) |
| Windows portable | [Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip) |
| Mac · Apple silicon | [OCCATLiveCaption-0.1.33-macOS-arm64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-arm64.dmg) |
| Mac · Intel | [OCCATLiveCaption-0.1.33-macOS-x86_64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-x86_64.dmg) |

[Windows SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/SHA256SUMS.txt) · [macOS SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/SHA256SUMS-macOS.txt) · [Releases](https://github.com/occat666/occat-live-caption-download/releases)

## Interface example

![0.1.31 recognition and translation interface with a custom background](assets/screenshots/recognition-translation-custom-0.1.31.png)

0.1.31 · Custom background example.

## Features

- Floating captions or a live transcript with scrollback and copying.
- Windows offers 30 recognition languages, depending on the model. The **Caption glyphs** setting lets you choose a different language for character shapes without changing the recognition language. If a character is missing, the app looks for it in another available font.
- Translate captions into Chinese (Simplified or Traditional), English, Japanese, Korean, or Spanish. Windows also offers a Spanish interface.
- Windows 0.1.35 uses a compact layout by default. To switch back, press Ctrl+5 to open **Interface appearance**, then turn off **Compact layout** under **Layout**.
- In **Caption history**, search by session and export TXT, Markdown, SRT, or WebVTT.
- Whisper shows fewer stray captions during silence or faint speech. The Windows preview removes sentence-end review and second-pass audio recognition. Qwen3-ASR-0.6B remains available as the main recognition model.
- Separate fonts, colors, outlines, shadows, and backgrounds for original and translated text.
- Recognition and translation run locally. Model downloads and update checks use the network; fully cached models work offline.

## Getting started

1. On Windows, run the installer or fully extract the portable ZIP and open `MaomaoLocalLiveCaptions.exe`. For the Windows portable ZIP, choose a short extraction path such as `C:\Apps`. On Mac, drag the app from the DMG into Applications.
2. Select the active audio device or microphone and download a recognition model. The default Whisper large-v3-turbo is about 1.6 GB; other models are available.
3. For translation, download or import an M2M100 model, enable translation, and choose the target language.

### Choosing a Windows recognition model

- For Chinese lectures, accents, or specialist terms, try Fun-ASR-Nano (CPU).
- For Chinese live captions that keep up with speech, try Paraformer (CPU).
- For multilingual content or Spanish, start with the default Whisper large-v3-turbo.

**Windows:** Windows 10/11 x64 and Visual C++ x64 Runtime 14.44.35211 or newer are required. The installer checks the runtime and guides installation.

**macOS:** macOS 14 or newer is required. The preview uses CPU inference and is not Apple-notarized. System audio capture requires a virtual input such as BlackHole. See [Mac audio setup](docs/macos-audio.md).

## Documentation and feedback

[User guide (Chinese)](docs/USER_GUIDE.zh-CN.md) · [Release notes and older versions](https://github.com/occat666/occat-live-caption-download/releases) · [Report an issue](https://github.com/occat666/occat-live-caption-download/issues)

Caption text is saved locally by default; this can be disabled in caption settings. Recognition and translation can be inaccurate; verify important content.

Author: OCCAT. This repository distributes downloads and related materials; application development source remains private. Original repository content uses [MIT](LICENSE). Bundled components and fonts retain their own licenses; see [third-party notices](THIRD_PARTY_NOTICE_PUBLIC.md) and [library replacement instructions](LIBRARY_REPLACEMENT.en.md).
