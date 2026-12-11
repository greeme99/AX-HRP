# AX-HRP Context Notes

작업 중 확인한 사실·결정·미해결 사항을 누적한다. 최신 항목을 위에 둔다.

## 2026-12-11 — P0 구현

### 결정
- HRP 화면 원본은 `AX-HRP/portal`이다. `all-in-one-portal/hrp.html`·`hrp/`로 동기화하고 AX-Platform에 별도 커밋한다.
- 프론트 JS 폴더는 계획의 `js/` 대신 `hrp/`를 쓴다(:3010 공유 디렉터리 충돌 방지).

### 확인한 사실
- 실제 서비스 화면은 `all-in-one-portal/hrp.html`(:3010, `index.html`이 `./hrp.html` 링크)이다. :3013 서버는 기동 스크립트에 없다.
- 공통 셸 9규칙은 `ax-common.js`가 자동 장착한다(AX-EP 버튼, 알림, 사용자 메뉴, 최근 메뉴 확인). 원본 수정은 IMP 담당만 한다(규칙집 §4.3).
- `mother-portal.css`는 1024px 이하에서 사이드바를 숨긴다(기존 동작).
- `ax-claims` 스코프에 `plant_codes` 클레임이 있다. R2는 DB 판정을 유지한다.
- `cargo clippy -- -D warnings`는 변경 전부터 실패한다(8건: `Err` 변형 과대 6, `else if` 누락 1, Claims 필드 미사용 1). 앞선 "통과" 보고는 출력 잘림에 따른 오판이었다.

### 보안 검토 (security-reviewer)
- 경로 변형·CORS preflight·403 본문으로 우회하거나 정보가 새는 경로는 없다.
- 반영: HEAD를 GET 정책으로 처리, 403 거부 시 `tracing::warn!`(sub, method, path) 기록.
- P2 이관: `hrp:supervisor`가 `GET /employees`로 전 직원 연락처·`keycloakUserId`를 조회한다. `company_code`·부서 범위 필터와 응답 필드 축소가 필요하다.
- 향후 `.nest()`나 경로 파라미터 라우트를 추가하면 역할 표 조회를 `MatchedPath` 기준으로 바꾼다.

## 2026-12-11 — P0 착수 준비

### 확정 결정
- 기능분류·UI/UX 계획은 `docs/HRP-기능분류-UIUX-개발계획.md` v0.2를 기준으로 한다(D1~D5, R1~R9).
- MVP는 P0 셸 정비·보안, P1 인사·조직, P2 근태·급여다.
- X3(C1~C4 HRP ADR) 승인 전에는 P1에 착수하지 않는다. P0은 병행한다.

### 확인한 사실 (코드·설정 실측)
- `src/auth.rs` `Claims`는 `sub`, `company_code`, `roles`, `exp`, `iss`를 가진다. `plant_code` 클레임은 없다.
- `src/auth.rs`에 `validate_aud=false`가 있다. HRP 전용 Keycloak 클라이언트가 없어 즉시 활성화할 수 없다(R9, X1).
- `src/main.rs` `guard`는 토큰 검증만 하고 `roles`를 검사하지 않는다. P0 백엔드 작업 대상이다.
- `src/main.rs`는 `CorsLayer::permissive()`를 쓴다. P0 범위 밖이지만 `security-reviewer` 검토 시 함께 확인한다.
- Keycloak realm export(`AX-Platform/platform/infra/keycloak/realm-export/ax-enterprise-realm.json`) 역할 규칙은 `모듈:등급`이다. `hrp:*` 역할과 HRP·IMP·AMP 클라이언트는 없다. `platform:executive`는 존재한다.
- `portal/hrp.html`은 `./ax-common.js`를 상대 경로로 로드한다. 표준은 `http://localhost:3010/ax-common.js`다. `data-ax-current-menu`, `aria-current`는 없다.
- `leave_requests.approval_status` 기본값은 `'APPROVED'`다. P2에서 새 마이그레이션으로 `PENDING` 전환한다.
- AMP 위임 API는 `POST /api/v1/amp/workflows/delegations`만 있다. 조회 API는 X2로 요청한다.
- 공통 포털 원본은 `AX-Platform/platform/apps/all-in-one-portal/`(`ax-common.js`, `dev-standards.md`)에 있다. 플랫폼 팀 소유이므로 수정하지 않는다.

### 외부 요청 상태
| # | 대상 | 내용 | 상태 |
|---|---|---|---|
| X1 | 플랫폼 팀 | `hrp:admin`, `hrp:supervisor` 역할, HRP API audience | 초안 작성(`docs/requests/X1_*`), 미발송 |
| X2 | AX-AMP | `GET /api/v1/amp/workflows/delegations?empNo&date` | 초안 작성(`docs/requests/X2_*`), 미발송 |
| X3 | CoWork | C1~C4 HRP ADR | 초안 작성(`docs/requests/X3_*`), 미발송. 승인 전 P1 보류 |

- HRP 웹은 레지스트리상 공유 클라이언트 `ax-platform-web`을 쓴다. X1은 전용 클라이언트 대신 audience `ax-hrp-api` mapper를 권장안으로 요청했다.

### 미해결
- P0 라우트별 허용 역할 표(`checklist.md` §1)는 초안이다. 구현 전 확정이 필요하다.
- `cargo fmt --check`는 압축 스타일 소스 때문에 실패한다. 전체 포맷은 승인 없이 하지 않는다.
