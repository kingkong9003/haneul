# Haneul 하늘

Haneul은 광고와 추적기를 차단하고 오래 사용하지 않은 탭의 메모리를 절약하는 Windows용 Chromium 기반 브라우저입니다.

Haneul is a Chromium-based browser for Windows with built-in ad and tracker blocking.

## 주요 기능

- **광고 및 추적기 차단** — 필터 목록을 설치할 때 내려받습니다. 이후 Haneul 바로 가기로 실행하면 필터 도구가 갱신 시점을 확인합니다.
- **탭 절전** — 백그라운드에 10분 동안 머문 탭 중 절전이 가능한 탭의 메모리를 해제합니다. 그 탭으로 돌아오면 페이지를 다시 불러옵니다. 미디어 재생 등으로 사용 중인 탭은 계속 동작할 수 있습니다.
- **간결한 화면** — 도구 모음과 메뉴에 AI, 지갑, VPN 진입점을 표시하지 않습니다.

## 시스템 요구 사항

Windows 10 또는 Windows 11 **x64**에서 사용할 수 있습니다. 광고 차단 필터를 처음 받거나 갱신할 때 인터넷 연결이 필요합니다. 필요한 VC++ 런타임 DLL은 ZIP에 포함되어 있습니다.

## 설치

1. [Releases](https://github.com/kingkong9003/haneul/releases)에서 원하는 버전의 Windows x64 ZIP을 다운로드합니다.
2. 다운로드 폴더에서 PowerShell을 엽니다. 아래 예시의 파일명을 내려받은 ZIP 이름으로 바꿔 실행하세요. 결과가 릴리스에 적힌 SHA-256과 다르면 설치하지 마세요.

   ```powershell
   certutil.exe -hashfile .\Haneul-159.1.101.0-20261223h-win64.zip SHA256
   ```

3. 실행 중인 Haneul을 닫습니다. 파일 탐색기에서 ZIP을 마우스 오른쪽 버튼으로 클릭하고 **모두 압축 풀기**를 선택합니다.
4. 압축을 푼 폴더에서 **`install.cmd`** 를 두 번 클릭합니다. 이 버전은 코드 서명이 없습니다. SmartScreen 경고가 뜨면 출처와 해시를 확인한 경우에만 **추가 정보(More info)** 를 누른 뒤 **실행(Run anyway)** 을 선택합니다.
5. 필터 다운로드가 끝나면 바탕 화면이나 시작 메뉴의 **Haneul** 바로 가기로 실행합니다. 처음에는 몇 분 걸릴 수 있습니다. 필터를 받지 못했다면 인터넷 연결을 확인하고 바로 가기로 다시 실행하세요.

관리자 권한 없이 현재 사용자 계정에 설치됩니다. `haneul.exe`를 직접 열면 필터 갱신을 건너뜁니다. 

**h 버전에서 확인된 제한 사항** — 광고 차단 필터와 별도로 동작하는 Safe Browsing 위협 목록은 갱신 시험 중 HTTP 403 응답이 발생했습니다. 이번 배포본에서 위협 목록이 최신 상태로 유지되는지는 확인되지 않았습니다.

## 업데이트

20261224i 버전부터 설정 → **Haneul 정보** 화면을 열거나 **다시 확인**을 누를 때만 새 버전을 확인합니다. 자동으로 내려받거나 설치하지 않습니다. 새 버전이 있으면 **업데이트**를 눌러 설치하고 **다시 시작**을 누르세요. 그 이전 버전을 쓰고 있다면 새 ZIP으로 위 설치 절차를 한 번 진행하면 됩니다.

## 제거

Haneul을 닫고 압축을 푼 폴더에서 PowerShell을 열어 다음 명령을 실행합니다.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

설치 도구로 설치한 모든 버전과 바로 가기가 제거됩니다. 북마크, 방문 기록, 저장한 비밀번호와 필터는 기본적으로 남습니다. **사용자 데이터도 영구 삭제하려는 경우에만** 명령 끝에 `-RemoveProfile`을 추가하세요.

## Source code

Haneul은 **Mozilla Public License 2.0(MPL-2.0)** 으로 배포합니다. 소스 코드는 [kingkong9003/haneul-core](https://github.com/kingkong9003/haneul-core)에 공개되어 있습니다. 특정 배포 버전의 소스가 필요하면 [이슈를 열어](https://github.com/kingkong9003/haneul/issues/new) 버전이나 ZIP 파일명을 알려 주세요. 공개 이슈에는 개인 정보나 브라우저 프로필을 올리지 마세요.

## License

[MPL-2.0 전문](https://www.mozilla.org/en-US/MPL/2.0/)과 [라이선스 안내](LICENSE-NOTICE.md)를 참고하세요. 구성 요소별 저작권 및 라이선스 고지는 주소창에 `chrome://credits`를 입력하면 확인할 수 있습니다.
