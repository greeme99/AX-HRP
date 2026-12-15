# AX-HRP

AX-HRP는 인사·조직·근태·급여 마스터(SSOT)를 총괄하는 포털(Human Resource Portal)이다. AX-EP Mother 모듈(IMP·AMP·HRP) 중 하나로 HR 관리자·부서장·경영진이 사용한다(`EDP-SPEC-028`).

## 구성

| 영역 | 위치 | 비고 |
|---|---|---|
| Backend | `services/ax-hrp` | Rust 2021 · Axum 0.7 · sqlx 0.8, 포트 `4130`(`127.0.0.1`) |
| Frontend | `portal/hrp.html`, `portal/hrp/*.js`, `portal/mother-portal.css` | 단독 `:3013` 또는 통합 포털 `:3010/hrp.html` |
| DB | PostgreSQL `:15432`, 스키마 `hrp` | `employees`, `departments`, `attendances`, `leave_requests`, `payrolls`, `evaluations` |
| API 계약 | `services/ax-hrp/openapi.yaml` | 라우트별 필요 역할 `x-required-roles` 표기 |
| 문서 | `docs/` | 개발계획, 외부 요청서 |

## 실행

환경변수는 `services/ax-hrp/.env.example`을 참고한다. `.env*`는 커밋하지 않는다.

| 변수 | 필수 | 기본값 |
|---|---|---|
| `DATABASE_URL` | 예 | — |
| `PORT` | 아니오 | `4130` |
| `KEYCLOAK_ISSUER` | 아니오 | `http://localhost:8081/realms/ax-enterprise` |
| `ARCHIVE_URL` | 아니오 | `http://127.0.0.1:4050/api/v1/internal/events/archive` |
| CORS_ORIGINS | 아니오 | http://localhost:3010,http://localhost:3013 |

빌드와 테스트는 WSL 안에서 실행한다(Windows `\\wsl.localhost` 경로에서 직접 빌드하지 않는다).

```bash
wsl -d Ubuntu -- bash -lc 'cd ~/workspace/AX-EP/AX-HRP/services/ax-hrp && cargo test'
```

- `cargo clippy -- -D warnings`는 기존 코드 8건으로 실패한다(`context-notes.md` 참조). 신규 변경은 오류를 늘리지 않아야 한다.
- 소스가 압축 스타일이라 `cargo fmt --check`는 실패한다. 승인 없이 전체 포맷하지 않는다.

## 인증·권한

`/api/v1/health/ready`를 제외한 모든 API는 Keycloak(`ax-enterprise`) Bearer JWT를 검증하고, `roles` 클레임으로 라우트별 역할을 확인한다. 역할이 없으면 RFC 7807 형식 403을 반환한다.

| API (`/api/v1/hrp`) | 허용 역할 |
|---|---|
| `GET /employees`, `GET /departments/tree` | `hrp:admin`, `hrp:supervisor` |
| `POST /employees`, `POST /payroll/settle`, `POST /events/publish-sync` | `hrp:admin` |
| `POST /attendance/punch` | 인증 사용자 전체 |

`hrp:*` 역할은 아직 realm export에 없다. 플랫폼 팀 요청(X1)이 반영되기 전까지 로컬 Keycloak에 수동 등록해 개발한다.

## 화면 구조

4대 탭과 왼쪽 메뉴(LNB)로 구성하며, 주소 해시(`#hrm/hrm-att` 등)로 화면을 직접 열 수 있다. 공통 상단바·사용자 메뉴·알림·최근 메뉴는 `http://localhost:3010/ax-common.js`가 붙인다(`AX-EP-STD-001`).

| 탭 | 하위 메뉴 | 상태 |
|---|---|---|
| HR 홈 | 할 일, 요약 | 골격 |
| HRM 인사행정 | 인사·조직, 근태·휴가, 급여·계약 | 기존 화면 이관 |
| HRD 인재육성 | 목표·평가, 교육·자격, 역량·경력 | P3 예정 |
| HR 애널리틱스 | 대시보드 | P4 예정 |

화면 원본은 이 저장소의 `portal/`이다. 통합 포털 반영 시 `AX-Platform/platform/apps/all-in-one-portal/`의 `hrp.html`과 `hrp/`로 복사하고 AX-Platform 저장소에 별도로 커밋한다.

## 진행 현황

| 단계 | 범위 | 상태 |
|---|---|---|
| P0 | 셸 정비, API 역할 검사 | 완료 |
| P1 | 인사·조직(4계층 조직도, 발령·주재원 이력) | 보류 — X3(HRP ADR) 승인 대기 |
| P2 | 근태·급여(근무정책, 교대, 출입기록, 부서장 승인, Rule 기반 급여) | 대기 |
| P3 | HRD(평가·KPI·교육·역량) | 대기 |
| P4 | 애널리틱스, AX-EP 홈 위젯 API | 대기 |

## 문서

- [기능분류·UI/UX 개발계획 v0.2](docs/HRP-기능분류-UIUX-개발계획.md)
- [P0 체크리스트](checklist.md), [작업 노트](context-notes.md)
- 외부 요청서: [X1 Keycloak 역할](docs/requests/X1_Keycloak_HRP역할_프로비저닝_요청_v1.md), [X2 AMP 위임 조회 API](docs/requests/X2_AMP_위임조회API_요청_v1.md), [X3 HRP 경계 ADR](docs/requests/X3_ADR-HRP_경계조정_제안_v1.md)
- [벤치마킹 원문](인사관리종합포털-벤치마킹.md)

## 기여 규칙

- 스키마 변경은 새 마이그레이션 파일로만 한다. 기존 마이그레이션은 수정하지 않는다.
- API 변경 시 `openapi.yaml`을 함께 갱신한다.
- SQL은 `bind()` 파라미터만 쓰고, 오류 응답에 DB 상세를 노출하지 않는다.
- 상세 규칙은 [CLAUDE.md](CLAUDE.md)와 상위 `AX-EP/AGENTS.md`를 따른다.
