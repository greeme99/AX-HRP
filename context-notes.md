# AX-HRP Context Notes

작업 중 확인한 사실·결정·미해결 사항을 누적한다. 최신 항목을 위에 둔다.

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
| X1 | 플랫폼 팀 | `hrp:admin`, `hrp:supervisor` 역할, HRP Keycloak 클라이언트 | 미발송 |
| X2 | AX-AMP | `GET /api/v1/amp/workflows/delegations?empNo&date` | 미발송 |
| X3 | CoWork | C1~C4 HRP ADR | 미발송 |

### 미해결
- P0 라우트별 허용 역할 표(`checklist.md` §1)는 초안이다. 구현 전 확정이 필요하다.
- `cargo fmt --check`는 압축 스타일 소스 때문에 실패한다. 전체 포맷은 승인 없이 하지 않는다.
