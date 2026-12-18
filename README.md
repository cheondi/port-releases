# PORT for Windows

Windows x64용 PORT 설치 파일과 업데이트를 배포하는 저장소입니다.

**[최신 PORT 설치 파일 다운로드](https://github.com/cheondi/port-releases/releases/latest/download/PORT-Setup.exe)** · [변경 내역과 파일 목록](https://github.com/cheondi/port-releases/releases/latest)

## 처음 설치할 때

1. 이전 개발 버전이 트레이에 남아 있다면 **PORT 종료**로 닫습니다.
2. `PORT-Setup.exe`를 실행한 뒤 바탕화면이나 시작 메뉴에서 PORT를 엽니다. 웹 화면에는 Microsoft Edge WebView2 런타임이 필요합니다.
3. 기존 개발 폴더를 직접 가리키는 바로가기는 이전 버전을 계속 실행할 수 있습니다.

## 업데이트할 때

2.1.30 이상에서는 PORT를 다시 실행하거나 환경설정에서 **업데이트 확인**을 누르면 GitHub의 새 버전을 확인합니다. **업데이트**를 선택하면 파일을 내려받아 PORT를 다시 시작하므로 재생이 멈춥니다. **나중에**를 선택하면 현재 버전을 계속 사용할 수 있습니다.

`.nupkg`와 `releases.win.json`은 앱에서 자동으로 사용하는 파일입니다. 설치할 때는 `PORT-Setup.exe` 하나만 받으면 됩니다. 파일의 SHA-256 값은 같은 릴리스의 `SHA256SUMS.txt`에서 확인할 수 있습니다.

## 확인 사항

- 2.1.30과 2.1.31 설치본은 코드 서명이 되어 있지 않습니다. Windows 보안 경고가 나타날 수 있습니다.
- 버전 조회와 다운로드 시 GitHub에 IP 주소 등 연결 정보가 전달됩니다. PORT는 업데이트를 위해 시청 기록이나 서비스 로그인 정보를 전송하지 않습니다.
