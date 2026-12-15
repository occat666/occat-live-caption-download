# 猫猫本地实时字幕 / Maomao Local Live Captions

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

本機即時字幕工具，可將系統聲音或麥克風語音顯示為懸浮字幕或即時記錄，並提供離線翻譯。

## 下載

Windows x64 可下載 [0.1.35 公開測試版](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.35)，安裝版與免安裝版擇一即可。macOS 暫停更新，Apple 晶片與 Intel 機型皆可下載 [0.1.33](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.33)。

| 版本 | 下載檔案 |
| --- | --- |
| Windows 安裝版 | [Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe) |
| Windows 免安裝版 | [Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip) |
| Mac · Apple 晶片 | [OCCATLiveCaption-0.1.33-macOS-arm64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-arm64.dmg) |
| Mac · Intel | [OCCATLiveCaption-0.1.33-macOS-x86_64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-x86_64.dmg) |

[Windows SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/SHA256SUMS.txt) · [macOS SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/SHA256SUMS-macOS.txt) · [Releases](https://github.com/occat666/occat-live-caption-download/releases)

## 介面範例

![0.1.31 辨識與翻譯介面（自訂背景）](assets/screenshots/recognition-translation-custom-0.1.31.png)

0.1.31 · 自訂背景範例。

## 主要功能

- 懸浮字幕與即時記錄兩種模式，可回看及複製字幕歷史。
- Windows 版可選擇 30 種辨識語言，實際支援範圍依模型而定。字幕字形可獨立設定，所選字型缺字時會自動改用其他可用字型顯示。
- 字幕可翻譯成中文（簡體或繁體）、英文、日文、韓文或西班牙文。Windows 介面也可選擇西班牙文。
- Windows 0.1.35 預設使用精簡配置。按 Ctrl+5 開啟「頁面外觀」，在「介面配置」中關閉「精簡配置」即可還原。
- 在「字幕履歷」中可依場次搜尋，並匯出 TXT、Markdown、SRT 或 WebVTT。
- 本版減少了 Whisper 在靜音或語音微弱時短暫顯示的無關字幕。已移除句末校對及原音複聽，仍可選用 Qwen3-ASR-0.6B 作為主要辨識模型。
- 原文與譯文的字型、顏色、描邊、陰影和背景可分別調整。
- 辨識與翻譯在本機執行；模型下載與檢查更新需要連線，完整快取模型後可離線使用。

## 開始使用

1. Windows 執行安裝程式，或完整解壓免安裝包後執行 `MaomaoLocalLiveCaptions.exe`。Windows 免安裝版建議解壓縮到路徑較短的資料夾，例如 `C:\Apps`。Mac 將 DMG 中的應用程式拖入「應用程式」。
2. 選擇實際播放聲音的裝置或麥克風，下載辨識模型。預設 Whisper large-v3-turbo 約 1.6 GB，亦可按需選擇其他模型。
3. 需要翻譯時，下載或匯入 M2M100 翻譯模型，開啟即時翻譯後選擇目標語言。

### 依用途選擇 Windows 辨識模型

- 中文課程、口音及專有名詞可試用 Fun-ASR-Nano（CPU）。
- 中文直播需要字幕快速跟上語音時，可試用 Paraformer（CPU）。
- 多語內容或西班牙語可先選用預設的 Whisper large-v3-turbo。

**Windows:** 支援 Windows 10/11 x64，需要 Visual C++ x64 執行階段 14.44.35211 或更新版本；安裝程式會檢查並引導安裝。

**macOS:** 需要 macOS 14 或更新版本。預覽版使用 CPU 推論，尚未通過 Apple 公證；擷取系統聲音須自行設定 BlackHole 等虛擬輸入。詳見 [Mac 音訊設定](docs/macos-audio.md)。

## 說明與回報

[使用說明](docs/USER_GUIDE.zh-CN.md) · [更新記錄與舊版下載](https://github.com/occat666/occat-live-caption-download/releases) · [問題回報](https://github.com/occat666/occat-live-caption-download/issues)

預設在本機儲存字幕文字，可在字幕設定中關閉。辨識與翻譯可能有誤，重要內容請人工核對。

作者：OCCAT。本儲存庫提供安裝包與分發材料，應用程式開發原始碼維持私有。自有內容採用 [MIT](LICENSE)；第三方元件與字型各自遵循原始授權，詳見[第三方授權](THIRD_PARTY_NOTICE_PUBLIC.md)及[共用函式庫替換說明](LIBRARY_REPLACEMENT.zh-CN.md)。
