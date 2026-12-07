# TripPlanner (여행 플래너)

> **카카오 지도 위에서 여행 동선을 짜면 구간마다 이동 거리 · 소요 시간 · 교통비가 자동 계산되는 여행 일정 웹 앱.** 조회가 안 되는 요금은 추정해서 합계를 부풀리지 않고 "요금 미정"으로 남기는 것을 원칙으로 만들었습니다.

| 항목 | 내용 |
| :--- | :--- |
| **진행 기간** | 2026.09.29 \~ 운영 중 *(최근 커밋 2026.11.30)* |
| **개발 형태** | 개인 프로젝트 (기획 · 설계 · 구현 · 배포 단독 수행) |
| **집중 영역** | 풀스택 (Node.js 서버 + 바닐라 JS 프론트엔드) · 서버 배포·운영 |
| **배포 링크** | [https://tplanner.duckdns.org](https://tplanner.duckdns.org) *(로그인 없이 게스트로 바로 사용 가능, 2026.12.07 `curl -sI` 확인 시 HTTP 200)* |
| **관련 문서** | [GitHub 저장소](https://github.com/Hashil3503/TripPlanner) |

---

## 1. 실행 화면 및 배포 링크

**PC** — 왼쪽 일정(구간별 이동수단·시간·요금), 가운데 지도(번호 마커·경로선), 오른쪽 일차/전체 요약과 비용 구성

<p align="center">
  <img src="./screenshots/pc.png" width="900" alt="PC 화면: 서울역에서 부산역까지 열차, 부산역에서 해운대까지 대중교통 구간과 여행 요약" />
</p>

**모바일** — 전체 화면 지도 위에 `일정`/`요약` 탭이 있는 하단 시트를 띄우고, 끌어서 높이를 조절합니다.

| 내 여행 | 지도 (시트 접힘) | 일정 탭 | 요약 탭 | 비용 구성 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-home.jpg" width="150" alt="모바일 내 여행 카드 목록" /> | <img src="./screenshots/mobile-map.jpg" width="150" alt="모바일 지도와 접힌 하단 시트" /> | <img src="./screenshots/mobile-schedule.jpg" width="150" alt="모바일 일정 탭" /> | <img src="./screenshots/mobile-summary.jpg" width="150" alt="모바일 요약 탭" /> | <img src="./screenshots/mobile-cost.jpg" width="150" alt="모바일 여행 전체 합계와 비용 구성" /> |

---

## 2. 프로젝트 요약 (문제 · 내가 한 일 · 결과)

- **문제**: 여행 일정은 지도 앱, 교통편 검색, 계산기를 오가며 짜야 해서 "이 동선이면 이동에 몇 시간, 교통비는 얼마"를 한눈에 보기 어렵습니다.
- **내가 한 일**: 지도 기반 동선 편집, 이동수단별 구간 계산, 계정 저장, 서버 배포까지 단독으로 설계·구현·운영했습니다. 서버는 npm 의존성 0개(Node.js 24 내장 `node:http` · `node:sqlite` · `node:crypto`)로 만들었고, 카카오 대중교통 · TAGO 열차 · OSRM 등 외부 API는 서버 프록시와 캐시, 실패 시 대체 규칙으로 감쌌습니다.
- **결과**: Oracle Cloud Always Free VM + Caddy(자동 HTTPS)로 [https://tplanner.duckdns.org](https://tplanner.duckdns.org)에서 운영 중이며, `node:test` 단위·API 테스트 139개(15개 파일)가 통과합니다(2026.12.07 `npm test` 기준). 실사용자 수 등 이용 지표는 측정하지 않았습니다.

---

## 3. 구현 범위 및 설계 구조

### 전체 구조

```mermaid
flowchart LR
  subgraph Browser["브라우저 (public/, 바닐라 JS)"]
    APP[app.js 렌더링·이벤트]
    PLN[planner.js 구간·시각·합계]
    RT[routing.js 경로 조회·큐·캐시]
    MAP[map.js 카카오 지도]
    AUTH[auth.js 서버 동기화]
  end
  subgraph Server["Node.js 서버 (127.0.0.1:8000)"]
    SRV[server.js 라우팅·CSRF·Host 검사]
    TR[server/transit.js]
    TG[server/tago.js]
    SDB[server/db.js]
  end
  DB[(SQLite)]
  KMAP[[카카오맵 JS SDK]]
  KREST[[카카오 대중교통 REST]]
  TAGO[[TAGO 열차정보]]
  OSRM[[OSRM]]
  CADDY[Caddy HTTPS]

  CADDY --> SRV
  APP --> PLN --> RT
  APP --> MAP --> KMAP
  RT --> OSRM
  RT -->|/api/transit| SRV --> TR --> KREST
  SRV --> TG --> TAGO
  TR --> SDB --> DB
  TG --> SDB
  AUTH -->|/api/*| SRV --> SDB
```

### 핵심 구현 기능
1. **구간 자동 계산** — 도보·자전거·대중교통·택시·자가용·열차·버스 7가지 이동수단별 거리/시간/비용을 계산하고 도착·출발 시각을 연쇄 계산합니다. 화면 코드와 분리한 순수 로직이라 Node 테스트로 그대로 검증합니다. ([planner.js](./public/js/planner.js), [fare.js](./public/js/fare.js))
2. **외부 API 서버 프록시 + 캐시** — 카카오 REST 키를 브라우저에 노출하지 않고 서버가 대중교통 길찾기와 TAGO 열차 시간표·운임을 대신 호출합니다. 응답은 SQLite에 캐시하고 호출 횟수를 제한합니다. ([transit.js](./server/transit.js), [tago.js](./server/tago.js))
3. **경로 조회 폴백 체인** — 요청 큐(동시 2개), 12초 타임아웃, 실패 1분 기록 후 직선거리 기반 추정으로 대체해 외부 API가 불안정해도 화면이 멈추지 않게 했습니다. ([routing.js](./public/js/routing.js))
4. **계정 · 게스트 이중 저장 + 동시 편집 충돌 감지** — 로그인하면 SQLite, 게스트는 `localStorage`에 저장하고, 여행별 `rev` 낙관적 잠금으로 다른 탭·기기의 변경을 덮어쓰지 않도록 409로 충돌을 알립니다. ([server.js](./server.js), [db.js](./server/db.js), [auth.js](./public/js/auth.js))
5. **인증·보안을 내장 모듈로 구현** — scrypt 비밀번호 해시, DB에는 SHA-256만 저장하는 세션 토큰(HttpOnly · SameSite=Lax 쿠키), 로그인 시도 제한, JSON Content-Type + Origin 검사(CSRF), Host 허용 목록(DNS 리바인딩), 정적 파일 경로 이탈 차단. ([auth.js](./server/auth.js), [static.js](./server/static.js))
6. **반응형 UI와 배포 후 옛 탭 차단** — 데스크톱 3열 · 태블릿 오버레이 · 모바일 하단 시트와 라이트/다크 테마. 서버가 `public/` 내용 해시로 앱 버전을 만들어, 배포 전 화면을 열어 둔 탭이 저장하려 하면 새로고침을 안내합니다. ([version.js](./server/version.js), [version.js(프론트)](./public/js/version.js))

---

## 4. 기술 스택과 선택한 이유

| 영역 | 기술 | 선택한 이유 |
| :--- | :--- | :--- |
| **Core** | Node.js 24 (`node:http`), 바닐라 JavaScript · HTML · CSS | 빌드 과정 없이 배포하고 외부 패키지 업데이트·보안 패치를 챙길 필요가 없게 의존성 0개를 의도적으로 선택했습니다. 대가로 화면 코드(`app.js` 약 2,400줄)가 커져 정리 과제(TP-028)로 남아 있습니다. |
| **Data / State** | SQLite (`node:sqlite`) | 별도 DB 서버 없이 파일 하나로 계정·여행·API 캐시를 저장합니다. 동기 API라 `rev` 읽기-비교-쓰기 충돌 검사를 한 번에 처리하고, 백업은 `VACUUM INTO` 스냅샷으로 끝납니다. |
| **외부 API** | 카카오맵 JS SDK, 카카오 대중교통 REST, TAGO 열차정보, OSRM | 국내 지도·검색 품질과 대중교통 실경로는 카카오, 도시 간 열차 시간표·운임은 TAGO(키 하나로 운임까지 제공), 도보·자전거·자동차 경로는 OSRM을 썼습니다. |
| **Deploy / Test** | Oracle Cloud Always Free (Ubuntu), Caddy, systemd, cron, DuckDNS, `node:test` | 비용 0원으로 상시 운영하고, Caddy가 Let's Encrypt HTTPS를 자동 발급하며 Node 서버는 `127.0.0.1`에만 열어 둡니다. 테스트도 내장 러너로 의존성 없이 돌립니다. |

---

## 5. 주요 설계 판단 및 문제 해결

### 1) 모르는 요금은 추정하지 않고 "요금 미정"으로 — 외부 API 한계를 설계 규칙으로 흡수
- **문제**: 카카오 대중교통 API는 도시 간(서울→부산 등)에서 `NO_RESULTS`를 주고, 일부 버스 경로는 요금을 min/max 범위로만, 심야 공항버스 조합은 `fare` 필드 없이 줍니다. 초기에는 거리 기반으로 요금을 추정했는데 실제와 크게 어긋나 합계가 틀렸습니다.
- **내가 한 일 (선택 이유)**: 경비 계산은 보수적이어야 한다고 보고, 시간과 거리는 대체 경로(자동차 경로 등)로 채우되 요금은 "요금 미정"으로 두고 합계에서 제외한 뒤 직접 입력할 수 있게 했습니다. 요금이 범위로 오면 `fareMin`/`fareMax`를 그대로 전달해 설정 기준(기본 최대)으로 반영합니다. 도시 간 열차는 TAGO로 자동 조회하도록 분리했습니다. ([planner.js](./public/js/planner.js), [transit.js](./server/transit.js))
- **결과**: 조회 불가·실패 구간이 합계에 근거 없는 금액을 섞지 않고, "경로 없음"과 "조회 실패"를 구분해 표시하며 실패 시 1분 뒤 재조회합니다. 서버 응답 형식을 바꿀 때는 캐시 키 접두(`v2|`)를 올려 옛 형식 캐시가 최대 7일 남는 문제를 막습니다.

### 2) 고속·시외버스 자동 조회를 구현하다 취소 — 데이터로 확인한 뒤 되돌린 결정
- **문제**: TAGO 버스 API로 편·요금을 자동 조회하려 서버까지 구현했지만, TAGO 터미널에는 좌표가 없어 지도에서 고른 장소와 이름으로 짝지어야 했습니다. 28개 구간 × 3일 실데이터 테스트에서 서울경부→정안휴게소에 동서울→정안 시간표 23편이 기본 편으로 채워지는 오연결이 나왔습니다.
- **내가 한 일 (선택 이유)**: 이름 규칙 강화(오연결은 줄지만 누락 증가), TAGO 도시코드(고속은 지역 정보 없음), 좌표 연결(고속 터미널 436곳 중 59%, 시외 2,172곳 중 8%만 연결), 카카오 대중교통 API(6개 구간 실호출에서 고속·시외버스 0건)를 차례로 검증했고 모두 막혔습니다. 틀린 정보를 기본값으로 보여주는 것보다 낫다고 판단해 자동 조회를 접고 예매 링크 + 직접 입력으로 바꿨으며, 서버의 버스 API는 제거했습니다. ([커밋 5effa36](https://github.com/Hashil3503/TripPlanner/commit/5effa36))
- **결과**: 열차는 자동 조회, 버스는 직접 입력으로 정리되어 엉뚱한 편이 기본값으로 노출되는 경우가 없어졌습니다. 이름 유사도만으로 서로 다른 데이터 소스의 ID를 잇지 않는다는 교훈을 위키 체크리스트에 남겼습니다.

### 3) 카카오 키 관리를 환경변수로 일원화 — 키 유출·쿼터 소모 방지
- **문제**: 처음에는 JS 키를 `public/js/config.local.js`, REST 키를 `config.local.json`에 두었는데, `public/` 아래 파일은 URL로 열람할 수 있었고, 저장소를 클론한 사람 PC도 같은 `localhost:8000`이라 키가 유출되면 내 쿼터를 쓰게 됩니다.
- **내가 한 일 (선택 이유)**: 두 키를 환경변수(`TP_KAKAO_JS_KEY`, `TP_KAKAO_REST_KEY`)로만 받도록 바꿨습니다. JS 키는 서버가 `GET /config.js`로 전달하고, REST 키는 서버에서만 읽어 브라우저로 보내지 않습니다. 서버 시작 로그에는 "설정됨/없음"만 출력합니다. 대가로 키를 바꾸면 서버 재시작이 필요합니다. ([커밋 4e27fbd](https://github.com/Hashil3503/TripPlanner/commit/4e27fbd), [server.js](./server.js))
- **결과**: 키 파일과 설정 창의 키 입력란을 제거했고, 배포 서버는 권한 600의 `/etc/tripplanner.env`로 관리합니다.

---

## 6. 직무별 상세 자료

<details>
<summary><b>[백엔드] API 요약 · 데이터 저장 · 테스트</b></summary>

- **데이터 저장**: SQLite `users` · `sessions` · `trips`(`rev` 포함) · `transit_cache`. 외부 API 캐시 TTL은 대중교통 성공 7일 / 경로 없음 1일, 열차 역 목록 30일 / 시간표 6시간·1시간(`tago-v5` 키 접두).
- **주요 API**: 회원가입·로그인·로그아웃, `PUT /api/password`, `DELETE /api/me`(비밀번호 재확인), 여행 CRUD(`baseRev` 불일치 시 409), `/api/transit`(카카오 프록시), `/api/train`(TAGO 프록시), `GET /config.js`.
- **충돌 응답 예시**: `{ "error": "다른 곳에서 이 여행이 먼저 수정됐어요", "conflict": true, "rev": <서버 rev>, "trip": {...} }` (HTTP 409)
- **백업**: cron이 매일 04:00 KST에 `VACUUM INTO` 스냅샷을 만들어 서버 디스크에 14일 보관합니다. ([backup.sh](./deploy/backup.sh))
- **테스트**: 15개 파일 139개(`node:test`). 요금·구간 계산, 저장소 정규화, 계정·세션, 보안 응답(403·413·415·경로 이탈), 대중교통 프록시 캐시·호출 제한, TAGO, 앱 버전 해시 등. ([test/](./test))

</details>

<details>
<summary><b>[프론트엔드] 지원 환경 · 구조</b></summary>

- **지원 화면**: 데스크톱 3열, 768\~1023px 요약 오버레이, 767px 이하 지도 위 하단 시트(`일정`/`요약` 탭, 드래그 높이 조절). 라이트/다크/시스템 테마.
- **구조 원칙**: 빌드 도구 없이 전역 `window.TP` 네임스페이스로 모듈을 나누고 `<script>` 로드 순서가 곧 의존성입니다. 계산 로직(`fare.js`, `planner.js`)은 DOM을 쓰지 않아 브라우저와 Node 양쪽에서 로드됩니다.
- **미검증**: 모바일 실기기 터치·드래그 정렬, iOS Safari 동작은 직접 확인하지 못했습니다.

</details>

---

## 7. 실행 방법

### 사전 요구사항
- Node.js 22.13 이상 (권장 24, 내장 `node:sqlite` 사용)
- 지도·검색용 카카오 JavaScript 키, 대중교통용 카카오 REST API 키 (카카오 개발자 콘솔 발급, 선택 입력: 열차 조회용 TAGO 서비스 키)

### 설치 및 환경 변수 설정
```bash
git clone https://github.com/Hashil3503/TripPlanner.git
cd TripPlanner
# npm install 불필요 (의존성 0개)
```

> **필요한 환경 변수** *(값은 비워 두고 이름과 용도만 기재)*
> - `TP_KAKAO_JS_KEY`: 카카오 JavaScript 키 (지도 표시·장소 검색, 없으면 지도 사용 불가)
> - `TP_KAKAO_REST_KEY`: 카카오 REST API 키 (대중교통 경로·요금, 없으면 `/api/transit` 503)
> - `TP_TAGO_KEY`: 공공데이터포털 TAGO 열차정보 서비스 키 (열차 조회, 없으면 열차 조회만 503)
> - `TP_PORT`(기본 8000), `TP_DB_PATH`(기본 `data/tripplanner.db`): 선택
> - `TP_PUBLIC_URL`, `TP_TRUST_PROXY`: 외부 배포 시 도메인 허용·프록시 IP 처리용
>
> 카카오 콘솔의 JavaScript SDK 도메인에 `http://localhost:8000`을 등록해야 하므로 포트는 바꾸지 않는 것을 권장합니다. `index.html`을 `file://`로 열면 로그인과 지도 도메인 검증이 동작하지 않습니다.

### 실행 및 테스트
```bash
# Windows: start.bat 더블클릭 (카카오 키가 없으면 입력받아 환경변수로 저장 후 서버 실행)
node server.js      # 또는 npm start → http://localhost:8000
npm test            # node --test
npm run reset-password -- <아이디>   # 비밀번호 재설정 CLI
```

---

## 8. 한계와 다음 계획

- **현재 한계**
  - 도보·자전거·자동차 경로가 OSM 공개 서버(OSRM)에 의존해 느리거나 실패할 수 있고, 이 경우 직선거리 기반 추정으로 대체됩니다. 자가용 통행료는 도로 이름 기반 자체 추정이라 민자고속도로는 과소 추정됩니다.
  - DB 백업이 서버 디스크 안에만 있습니다(서버 밖 보관 없음, TP-017). 로그인 시도 제한은 메모리 기반이라 서버 재시작 시 초기화됩니다.
  - 여행 공유 기능이 없고(TP-019), 해외 일정은 국내(카카오) 전용이라 미지원입니다(TP-016).
  - 화면 코드(`app.js`)가 커져 리팩토링과 테스트 정리가 필요합니다(TP-028). 카카오·TAGO의 401/429 실응답 시나리오와 모바일 실기기·iOS Safari 확인은 아직 하지 못했습니다.
- **다음 계획** (진행 순서: TP-030 → TP-028 → TP-029 → TP-019 → TP-017 → TP-016)
  - TP-030(진행 중): OSM 의존성 제거 및 카카오 단일화 — 장소 검색의 Nominatim은 제거했고, 도보·자전거·자동차 경로의 OSRM 교체 가능 여부를 검토합니다.
  - TP-028 코드 리팩토링·테스트 정리, TP-029 장소 수정을 검색으로 바꾸고 별칭 추가, TP-019 공유 링크·읽기/쓰기 권한, TP-017 서버 밖 백업 보관, TP-016 해외 일정(Google Maps).
