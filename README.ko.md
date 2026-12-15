# 猫猫本地实时字幕 / Maomao Local Live Captions

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

시스템 소리나 마이크 음성을 로컬에서 인식해 화면 자막 또는 실시간 기록으로 표시하는 도구입니다. 오프라인 번역도 지원합니다.

## 다운로드

Windows x64용 [0.1.35 공개 테스트 버전](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.35)은 설치 파일과 포터블 ZIP으로 제공됩니다. macOS 업데이트는 일시 중단되었으며 Apple Silicon과 Intel용 [0.1.33](https://github.com/occat666/occat-live-caption-download/releases/tag/v0.1.33)을 다운로드할 수 있습니다.

| 종류 | 파일 |
| --- | --- |
| Windows 설치형 | [Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-setup.exe) |
| Windows 무설치형 | [Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/Maomao-Local-Live-Captions-0.1.35-windows-x64-portable.zip) |
| Mac · Apple Silicon | [OCCATLiveCaption-0.1.33-macOS-arm64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-arm64.dmg) |
| Mac · Intel | [OCCATLiveCaption-0.1.33-macOS-x86_64.dmg](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/OCCATLiveCaption-0.1.33-macOS-x86_64.dmg) |

[Windows SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.35/SHA256SUMS.txt) · [macOS SHA-256](https://github.com/occat666/occat-live-caption-download/releases/download/v0.1.33/SHA256SUMS-macOS.txt) · [Releases](https://github.com/occat666/occat-live-caption-download/releases)

## 화면 예시

![0.1.31 사용자 지정 배경의 인식 및 번역 화면](assets/screenshots/recognition-translation-custom-0.1.31.png)

0.1.31 · 사용자 지정 배경 예시.

## 주요 기능

- 화면 자막과 실시간 기록을 전환하고 이전 자막을 확인하거나 복사할 수 있습니다.
- Windows에서는 모델에 따라 최대 30개 언어를 인식할 수 있습니다. 원문 자막의 글자 모양은 언어별로 지정할 수 있으며 선택한 글꼴에 없는 글자는 다른 글꼴로 표시합니다.
- 자막은 중국어(간체 또는 번체), 영어, 일본어, 한국어, 스페인어로 번역할 수 있습니다. Windows에서는 화면 언어로도 스페인어를 선택할 수 있습니다.
- Windows 0.1.35는 간결한 화면을 기본으로 사용합니다. Ctrl+5로 ‘화면 모양’을 열고 ‘화면 배치’에서 ‘간결한 화면’을 끄면 기존 레이아웃으로 돌아갑니다.
- ‘자막 기록’에서 녹음 세션별로 검색하고 TXT, Markdown, SRT 또는 WebVTT로 내보낼 수 있습니다.
- 소리가 없거나 목소리가 작을 때 Whisper가 무관한 자막을 잠깐 표시하는 현상을 줄였습니다. 문장 끝 교정과 원음 재인식은 제거했으며 Qwen3-ASR-0.6B는 주 인식 모델로 직접 선택할 수 있습니다.
- 원문과 번역문의 글꼴, 색상, 외곽선, 그림자, 배경을 각각 조절할 수 있습니다.
- 인식과 번역은 기기 내에서 실행됩니다. 모델 다운로드와 업데이트 확인에는 인터넷이 필요하며, 모델이 완전히 저장되면 오프라인으로 사용할 수 있습니다.

## 시작하기

1. Windows는 설치 프로그램을 실행하거나 ZIP을 완전히 풀고 `MaomaoLocalLiveCaptions.exe`를 실행합니다. Windows 포터블 ZIP은 `C:\Apps`처럼 경로가 짧은 폴더에 풀어 주세요. Mac은 DMG의 앱을 응용 프로그램 폴더로 옮깁니다.
2. 소리가 재생되는 장치 또는 마이크를 선택하고 인식 모델을 다운로드합니다. 기본 Whisper large-v3-turbo는 약 1.6 GB이며 다른 모델도 선택할 수 있습니다.
3. 번역이 필요하면 M2M100 모델을 다운로드하거나 가져온 다음 번역을 켜고 대상 언어를 선택합니다.

### Windows용 음성 인식 모델 선택

- 중국어 강의나 다양한 억양, 전문 용어가 나오는 음성에는 Fun-ASR-Nano(CPU)를 사용해 보세요.
- 중국어 방송에서 자막이 음성을 빠르게 따라가야 할 때는 Paraformer(CPU)를 사용해 보세요.
- 여러 언어가 섞인 콘텐츠나 스페인어에는 기본 모델인 Whisper large-v3-turbo부터 시작하세요.

**Windows:** Windows 10/11 x64와 Visual C++ x64 런타임 14.44.35211 이상이 필요합니다. 설치 프로그램이 확인하고 설치를 안내합니다.

**macOS:** macOS 14 이상이 필요합니다. 미리 보기 버전은 CPU 추론을 사용하며 Apple 공증을 받지 않았습니다. 시스템 소리를 캡처하려면 BlackHole 등의 가상 입력을 설정해야 합니다. [Mac 오디오 설정](docs/macos-audio.md)을 참고하세요.

## 설명 및 의견

[사용 설명서 (중국어)](docs/USER_GUIDE.zh-CN.md) · [변경 기록 및 이전 버전](https://github.com/occat666/occat-live-caption-download/releases) · [문제 보고](https://github.com/occat666/occat-live-caption-download/issues)

자막 텍스트는 기본적으로 로컬에 저장되며 자막 설정에서 끌 수 있습니다. 인식과 번역에는 오류가 있을 수 있으므로 중요한 내용은 직접 확인하세요.

제작자: OCCAT. 이 저장소는 설치 파일과 배포 자료를 제공하며 앱 개발 소스는 비공개입니다. 자체 콘텐츠에는 [MIT](LICENSE)가 적용되며, 포함된 구성 요소와 글꼴은 각각의 라이선스를 따릅니다. [제3자 라이선스](THIRD_PARTY_NOTICE_PUBLIC.md)와 [공유 라이브러리 교체 안내](LIBRARY_REPLACEMENT.en.md)를 참고하세요.
