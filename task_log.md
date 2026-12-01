# task_log — 우리집 자산

## [2026-11-27 22:56] 자산 포털 기획 + 디자인 시안 v1
- **Instruction**: 깃허브 + Apps Script 자산현황 · 가계부 포털(배우자 공유, 개인 할 일 웹앱 연동) 계획과 시안.
- **Changes**: Design 캔버스 `우리집 자산 포털 시안` (https://claude.ai/artifact/E8p3tzauQDWtHTfCB5R9Nv), HTML 시안 (https://claude.ai/artifact/3HbvfVbsRonEU8eQKsLoDd).
- **Result & Status**: 접속 화면 C안 선택, 자산 구성 화면 · 가독성 개선 반영, Life Plan 시트 수정안 승인.

## [2026-11-27 23:45] P0~P3 — DB 시트 · 저장소 · 웹앱 코드
- **Instruction**: 새 DB 시트, 품질포털 방식 배포, 저장소 home-wallet으로 전부 진행.
- **Changes**:
  - DB 시트 `우리집 자산 DB` (1zNNVtS0oPtby0BSSQj8BOLzoXJ1GmkfMalsP4cTyKsc, owner ksb4165): 요약(수식) · 계좌 13 · 월별잔액 2026-11 13건 · 거래 · 고정거래 16(급여 + 지출 12 + 이체 3) · 예산 5 · 카테고리 72 · 자산분류 28 · 결제수단 8 · 목표 30년 · 체크리스트 6 · 사용자 1 · 메뉴 14 · 메뉴권한 3(`*` 기본값) · 설정 12 · 변경기록. Life Plan 수정안 적용: 원금 · 만기 열 분리, 자산용 고정지출 → 이체, 기준월, 소유자 열.
  - 저장소 SB4165/home-wallet (public): 앱 설치 입구(index.html, manifest, sw.js, icons/icon.svg), docs/SCHEMA.md.
  - 서버: api(route,args) 단일 입구, 사용자 탭 allowlist, 메뉴 · 탭 권한(edit/view/block, `*` 규칙, 상위 상속), 스크립트 잠금, 텍스트 셀 아포스트로피 저장, 거래 수정번호 충돌 검사, 비관리자 월말 잔액은 본인 · 공동 계좌만, 사용자 추가/삭제 시 DB 시트 공유/해제, 고정 거래 자동 등록(fixedAutoTick, installTriggers).
  - 화면: 접속 화면 C(기기 · 계정별 하루 첫 1회, 금액 가리기), 홈, 자산 구성(도넛 · 트리맵 · 유동성 · 목표 비중 · 원금 대비 · 안전 점검), 계좌별 잔액(최근 3개월 · 월말 잔액 입력), 월별 추이, 가계부(빠른 입력 · 수정 · 삭제), 고정 거래, 월 예산, 목표 수익률, 체크리스트(자동 판정), 관리자(사용자 · 권한 / 기준정보 / 메뉴 / 설정 / 변경 기록). 표 표준: 머리글 고정, 열별 필터 · 정렬, 엑셀 다운로드, 표 복사, 모바일 카드.
- **Result & Status**: Node 서버 테스트(권한 · 충돌 · 고정 거래 중복 방지 · 공유) 통과, Chromium UI 테스트(1440px · 390px, 가로 넘침 없음, JS 오류 0) 통과. 배포 대기.

## [2026-11-27 23:56] P4 — Apps Script 배포 · 앱 설치 입구
- **Instruction**: 전부 진행 (배포 포함).
- **Changes**: Apps Script 프로젝트 `우리집 자산` (1GqGranE4F7m6BcGiRJ0ej_MHiW1V63UOT0je3vV5TjF2ikLm-E4-RoYx) 생성, Code.gs · Index.html 반영(gzip 전송, SHA-1 3131fc90… 일치), 웹 앱 버전 1 배포(실행 = 액세스하는 사용자, 액세스 = Google 계정 모든 사용자): https://script.google.com/macros/s/AKfycbwJ5ANAu7gqp6ofCRyQWg4jlodSfS6nVuz8OSg9b92xvoTaiI4g0C_acyveT58FHapv4Q/exec. 앱 설치 입구 index.html에 /exec 주소 반영. git 프록시 · gh 쓰기 차단 → GitHub 커넥터로 텍스트 파일만 업로드(코드 원본은 Apps Script 편집기, 품질포털과 같은 방식).
- **Result & Status**: 첫 접속 OAuth 승인은 사용자 직접 클릭 대기. 대기: installTriggers 1회 실행(고정 거래 자동 등록), GitHub Pages 켜기(Settings › Pages › main / root), 배우자 계정 추가.

## [2026-12-01 21:30] v1.1.0 — 모바일 최적화 · 고정 거래 자동 등록 가동
- **Instruction**: 멈췄던 작업 이어서 진행 + 모바일에서 그래프 · 글자 깨짐 없이 최적화.
- **Changes**:
  - Index.html(SHA-1 5f8f0a5a…): 표 모바일 카드(열별 제목 · 우측 금액 · 보조 줄 지정, 합계 행 압축) — 계좌 · 추이 · 거래 · 고정 · 예산 · 목표 · 사용자 · 변경기록. 상단 소유자 · 단위 버튼 가로 스크롤, 거래 입력은 FAB(+). 하단 탭 4개 + 더보기 시트, 묶음 메뉴 하위 탭. KPI 2열(순자산 카드 전체 폭), 가계부 · 예산 · 목표 3칸 요약. 그래프: 추이 선 높이 축소, 유동성 막대 라벨 16% 이상만 · 점 범례, 손익 목록 변동순 · 무변동 접기, 트리맵 라벨 말줄임 + 모바일 '큰 계좌 순' 막대. 접속 화면 모바일 압축(제목 30px, 통계 한 줄). 계좌 표 0% 수익률 · 전월 대비 '-' 숨김.
  - Code.gs: APP_VERSION 1.1.0.
  - 웹 앱 버전 2 배포(같은 /exec 주소, 설명 'v1.1.0 모바일 최적화').
  - fixedAutoTick 편집기 실행 → 거래 탭에 2026-12 고정 거래 16건 등록(F00~F15, TV는 21일자). 이전에는 installTriggers만 실행되어 등록이 없었음. 매일 06:00 트리거 설치 완료.
- **Result & Status**: 360/375px 전 페이지 가로 넘침 없음 · JS 오류 0, 실제 웹앱 375px 확인(홈 · 가계부 카드). 남은 일: 빠른 입력 날짜 칸 좁은 화면에서 끝자리 잘림(경미), GitHub Pages 켜기, 잘못 생성된 Google 문서 '우리집 자산 (웹앱)' 삭제 여부 확인.
