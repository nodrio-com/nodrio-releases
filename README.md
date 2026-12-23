# nodrio 테스트판 설치 안내

Mac은 [0.2.71](https://github.com/nodrio-com/nodrio-releases/releases/tag/v0.2.71), Windows는 [0.2.74](https://github.com/nodrio-com/nodrio-releases/releases/tag/v0.2.74)를 받으세요. 정식 서명 전이라 처음 열 때 운영체제가 실행을 차단할 수 있습니다. 자동 업데이트는 지원하지 않습니다.

## 받을 파일

| 컴퓨터 | 다운로드 |
| --- | --- |
| Mac (M1 이후, macOS 13 이상) | [ZIP](https://github.com/nodrio-com/nodrio-releases/releases/download/v0.2.71/nodrio-0.2.71-Test-macOS-arm64.zip) 또는 [PKG](https://github.com/nodrio-com/nodrio-releases/releases/download/v0.2.71/nodrio-0.2.71-Test-macOS-arm64.pkg) |
| Windows (Intel·AMD) | [설치 파일](https://github.com/nodrio-com/nodrio-releases/releases/download/v0.2.74/nodrio-0.2.74-Test-Windows-x64-Setup.exe) |
| Windows (ARM, Snapdragon 등) | [설치 파일](https://github.com/nodrio-com/nodrio-releases/releases/download/v0.2.74/nodrio-0.2.74-Test-Windows-arm64-Setup.exe) |

각 버전의 SHA256SUMS.txt에서 파일의 체크섬을 확인할 수 있습니다. Intel Mac용은 없습니다.

## Mac

1. 실행 중인 nodrio를 종료합니다. ZIP을 풀고 `nodrio.app`을 응용 프로그램 폴더로 옮기거나 PKG를 실행합니다. 두 파일 중 하나만 사용하세요.
2. macOS에서 실행을 차단하면 파일의 출처와 체크섬을 확인한 뒤 **시스템 설정 → 개인정보 보호 및 보안**에서 nodrio의 실행을 허용할 수 있습니다.
3. 필요한 기능의 권한만 허용하세요. Google과 Apple 캘린더는 설정에서 연결합니다. 공개 공유 기능은 macOS 15 이상에서 지원합니다.

Mac의 **nodrio 정보**에 ‘내부 검증용’으로 표시되는 0.2.71이 이번 공개 테스트판입니다. Mac과 Windows 모두 설정에서 Google 계정을 연결할 수 있습니다.

## Windows

0.2.74에서는 날짜를 한 번 클릭하거나 달을 넘겨도 달력이 포커스를 가져오지 않도록 변경했습니다. 일정 편집, 연월 선택, 내보내기 중에는 키보드 입력을 허용합니다. 이전 버전을 쓰고 있다면 nodrio를 종료한 뒤 새 설치 파일을 실행하세요.

1. `nodrio-0.2.74-Test-Windows-x64-Setup.exe`(ARM PC는 `Windows-arm64-Setup.exe`)를 실행합니다.
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다.
3. **설치**를 누르면 관리자 권한 없이 설치되고 바로 켜집니다. 파일 변환 도구(FFmpeg·LibreOffice 공식 배포본)가 없으면 설치 중 함께 내려받습니다. LibreOffice 설치에는 관리자 승인이 필요할 수 있습니다. 나중에 파일 변환 창의 **설치하기**로도 설치할 수 있습니다.

## Google 연결

앱 설정에서 Google 계정을 연결하고 브라우저에서 필요한 권한을 허용합니다. 캘린더 동기화와 Google Drive 파일 공유는 선택 사항입니다. [개인정보처리방침](https://nodrio.com/privacy/)에서 연결 해제 방법을 확인하세요.

## 알아 둘 것

- **단축키는 처음엔 모두 비어 있습니다.** 설정 창에서 필요한 것만 직접 지정합니다.
- **PC 정리**는 실행 중인 앱을 종료하는 기능입니다. 단축키를 지정해 누르면 종료할 앱 목록과 확인 창이 먼저 뜹니다.
- 운세 풀이는 한국어로만 나옵니다.
- 로컬 메모와 설정은 컴퓨터에 저장됩니다. 동기화한 일정과 공유한 파일은 연결한 서비스에도 남을 수 있습니다. 지울 때는 앱을 지우고 `nodrio` 프로필 폴더(Mac `~/Library/Application Support/nodrio`, Windows `%APPDATA%\nodrio`)를 지웁니다.

## 문제가 생기면

운영체제와 nodrio 버전, 문제가 발생한 동작을 알려 주세요. Windows에서는 설정 창 오른쪽 아래 **nodrio 정보 → 오류 진단 파일 저장**으로 진단 파일을 만들 수 있습니다.

## 저작권

Copyright © 2026 nodrio. All rights reserved.

nodrio는 오픈 소스가 아닙니다. 내려받아 설치하고 무료로 쓰는 것은 자유지만, 복제·재배포, 수정, 역설계와 패키지 해체, 기능 제한이나 저작권 표시의 제거·우회는 저작권자의 서면 허락 없이는 할 수 없습니다. 이런 작업을 다른 사람이나 자동화 도구, AI 도우미에게 맡기는 것도 같습니다. 전문은 [LICENSE](LICENSE)에 있습니다.
