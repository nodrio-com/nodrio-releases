# nodrio 0.2.61 테스트판 설치 안내

정식 서명을 받기 전의 테스트판입니다. 그래서 설치할 때 운영체제가 한 번 막습니다. 아래 순서대로 풀면 됩니다. 자동 업데이트와 Google 로그인은 이 판에 없습니다.

## 받을 파일

https://github.com/nodrio-com/nodrio-releases/releases/tag/v0.2.61 에서 받습니다.

| 컴퓨터 | 파일 |
| --- | --- |
| Mac (M1 이후, Apple Silicon) | `nodrio-0.2.61-NoGoogle-macOS-arm64.zip` |
| Windows (일반 Intel·AMD) | `nodrio-0.2.61-NoGoogle-Windows-x64.zip` |
| Windows (ARM, Snapdragon 등) | `nodrio-0.2.61-NoGoogle-Windows-arm64.zip` |

Intel Mac용은 없습니다.

## Mac

1. zip을 풀고 `nodrio.app`을 응용 프로그램 폴더로 옮깁니다.
2. 더블클릭하면 "확인할 수 없는 개발자" 경고가 뜹니다. **완료**를 누릅니다.
3. **시스템 설정 → 개인정보 보호 및 보안**을 열고 아래쪽 "nodrio 차단됨" 옆의 **그래도 열기**를 누릅니다.
4. 처음 실행하면 손쉬운 사용, 캘린더 등 권한을 묻습니다. 쓰려는 기능만 허용하면 됩니다.

## Windows

1. `nodrio-0.2.61-NoGoogle-Windows-x64-Setup.exe`(ARM PC는 `Windows-arm64-Setup.exe`)를 실행합니다.
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다.
3. **설치**를 누르면 관리자 권한 없이 설치되고 바로 켜집니다. "파일 변환 도구도 함께 설치"를 체크해 두면 처음 켤 때 FFmpeg·LibreOffice 공식 배포본을 설치합니다(LibreOffice는 Windows 확인 창이 한 번 뜹니다). 나중에 파일 변환 창의 **설치하기**로도 설치할 수 있습니다.

설치 없이 쓰려면 zip을 원하는 폴더에 **전부** 풀고 `nodrio.exe`를 실행합니다.

## 알아 둘 것

- **단축키는 처음엔 모두 비어 있습니다.** 설정 창에서 필요한 것만 직접 지정합니다.
- **PC 정리**는 실행 중인 앱을 종료하는 기능입니다. 단축키를 지정해 누르면 종료할 앱 목록과 확인 창이 먼저 뜹니다.
- 운세 풀이는 한국어로만 나옵니다.
- 데이터는 이 컴퓨터에만 저장됩니다. 지울 때는 앱을 지우고 `nodrio` 프로필 폴더(Mac `~/Library/Application Support/nodrio`, Windows `%APPDATA%\nodrio`)를 지웁니다.

## 문제가 생기면

설정 창 오른쪽 아래 **nodrio 정보 → 오류 진단 파일 저장**으로 파일을 만들어 보내 주세요. 어떤 동작을 하다 생겼는지도 함께 알려 주면 됩니다.
## 저작권

Copyright © 2026 nodrio. All rights reserved.

nodrio는 오픈 소스가 아닙니다. 내려받아 설치하고 무료로 쓰는 것은 자유지만, 복제·재배포, 수정, 역설계와 패키지 해체, 기능 제한이나 저작권 표시의 제거·우회는 저작권자의 서면 허락 없이는 할 수 없습니다. 이런 작업을 다른 사람이나 자동화 도구, AI 도우미에게 맡기는 것도 같습니다. 전문은 [LICENSE](LICENSE)에 있습니다.
