# TeslaXView 공식 배포 저장소

TeslaXView(테슬라 브라우저용 폰 화면 전송 앱, `com.teslaxview.app`)의 **공개 APK 배포** 저장소입니다.
소스 코드는 비공개 저장소(`abcdman6/TeslaXView`)에 있습니다.

## 설치

1. 아래 **Releases**에서 가장 최근 버전의 `TeslaXView-latest.apk`(또는 `TeslaXView_v버전.apk`)를 내려받습니다.
2. 폰에서 열어 설치합니다. 처음 한 번은 ‘출처를 알 수 없는 앱 설치’ 허용이 필요합니다.
3. 이미 설치된 TeslaXView 위에 덮어 설치하면 설정과 기록이 그대로 유지됩니다(모든 APK는 같은 서명 키).

## 자동 업데이트

TeslaXView 0.8.6부터는 앱이 켜질 때 이 저장소의 **최신 릴리즈**(`releases/latest`)를 확인합니다.
새 버전이 있으면 앱 안에서 바로 내려받아 설치하며, 업데이트를 마칠 때까지 앱을 쓸 수 없습니다.
앱이 받는 파일은 언제나 최신 빌드를 가리키는 `TeslaXView-latest.apk`입니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `TeslaXView-latest.apk` | 항상 최신 버전 (자동 업데이트가 받는 파일) |
| `TeslaXView_v0.8.7.apk` | v0.8.7 고정 파일 (직접 설치용) |

## 서명

모든 APK는 `signing/teslaxview-debug.keystore`로 서명합니다(인증서 SHA-256 `72b8970a…6af12`).
같은 키로만 덮어 설치(업데이트)할 수 있습니다.
