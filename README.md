# 우리집 자산

부부가 함께 쓰는 자산현황 · 가계부 포털입니다. Google Apps Script 웹앱이 화면과 서버를 맡고, 데이터는 Google 시트 "우리집 자산 DB"에 저장됩니다. 이 저장소에는 앱 설치 입구와 문서만 있고 금융 데이터는 없습니다.

## 구성

| 위치 | 내용 |
|---|---|
| Apps Script 프로젝트 "우리집 자산" | `Code.gs`(서버: 계정 확인, 메뉴 · 탭 권한, 시트 읽기/쓰기, 고정 거래 자동 등록) · `Index.html`(화면 전체). 품질팀 포털처럼 코드는 Apps Script 편집기에서 관리 |
| `gas/appsscript.json` | Apps Script 설정 참고본 (서울 시간, V8, 접속한 사용자 권한으로 실행) |
| `index.html`, `manifest.webmanifest`, `sw.js`, `icons/` | GitHub Pages 앱 설치 입구 (홈 화면 아이콘 → 웹앱으로 이동) |
| `docs/SCHEMA.md` | DB 시트 탭 · 열 설명 |
| `task_log.md` | 작업 기록 |

## 배포

1. 편집기: https://script.google.com/home/projects/1GqGranE4F7m6BcGiRJ0ej_MHiW1V63UOT0je3vV5TjF2ikLm-E4-RoYx/edit
   웹앱: https://script.google.com/macros/s/AKfycbwJ5ANAu7gqp6ofCRyQWg4jlodSfS6nVuz8OSg9b92xvoTaiI4g0C_acyveT58FHapv4Q/exec
2. 배포 › 새 배포 › 웹 앱: **실행 = 웹 앱에 액세스하는 사용자**, **액세스 = Google 계정이 있는 모든 사용자**.
3. 처음 한 번 편집기에서 `installTriggers`를 실행합니다 (매일 06시 고정 거래 자동 등록).
4. 접속은 DB 시트 `사용자` 탭에 있는 계정만 가능합니다. 관리자 › 사용자 · 권한에서 추가하면 DB 시트도 자동으로 공유됩니다.
5. 새 버전 배포: 배포 관리 › ✏️ › 버전 "새 버전" › 배포 (/exec 주소는 그대로).

DB 시트를 바꾸려면 스크립트 속성 `DB_ID`에 새 시트 ID를 넣습니다.
