<!-- AX-HRP API 인가에 필요한 Keycloak realm 역할과 audience 설정을 플랫폼·IMP 팀에 요청하는 문서다. -->
# AX-HRP Keycloak 역할·Audience 프로비저닝 요청 (플랫폼·IMP 수신용)

| 항목 | 내용 |
|---|---|
| 문서 ID | REQ-HRP-IAM-001 (계획서 X1) |
| 버전 | v1 (2026-12-11) |
| 요청 주체 | AX-HRP |
| 수신 | 플랫폼팀 · AX-IMP(전산팀 MIS) |
| 근거 규칙 | `AX-EP-STD-001 v1.3` 3장 레지스트리 · STD-AUTH-01 / `EDP-SPEC-028` / REQ-HRP-ADR-001 H-4 |
| 선행 조건 | 본 요청 반영 전까지 HRP 관리 API는 실제 사용자 토큰으로 403(역할 없음) |

---

## 1. 배경

AX-HRP는 P0(커밋 `e6b8fa5`)에서 API 레벨 역할 검사를 도입했다. 인가는 Keycloak `ax-claims` 스코프의 `roles` 클레임(realm 역할)으로 판정한다. 현재 realm export(`AX-Platform/platform/infra/keycloak/realm-export/ax-enterprise-realm.json`)에는 `hrp:*` 역할이 없다. 또 HRP API는 audience를 검증하지 않는다(`validate_aud=false`). HRP 웹은 레지스트리상 공유 클라이언트 `ax-platform-web`을 쓰므로 HRP 전용 audience가 없기 때문이다.

Keycloak 시드·realm export는 플랫폼·IMP 소유 자산이므로 AX-HRP가 직접 변경하지 않고 본 요청으로 발행한다.

## 2. 요청 항목

### 2.1 Realm 역할 추가 (필수, P1 전)

realm `ax-enterprise`에 아래 역할을 추가한다. 이름은 기존 `모듈:등급` 규칙(`mes:supervisor` 등)을 따른다.

| 역할 | 대상 | HRP 허용 범위 |
|---|---|---|
| `hrp:admin` | HR팀 | HRP 전 기능, 급여·평가 원본 |
| `hrp:supervisor` | 부서장·현장 관리자 | 소속 부서·사업장 범위 조회·근태 승인 |

- 반영 위치는 realm export와 시드 스크립트(`seed-portal-rbac.sh` 또는 플랫폼팀 지정 스크립트)다.
- 경영진은 기존 `platform:executive`를 재사용하므로 추가하지 않는다.
- E2E 표준 사용자(`EDP-MDM-032` §표준 사용자) 중 `e2e-admin`에 `hrp:admin`, 부서장 역할 사용자 1명에 `hrp:supervisor` 부여를 요청한다.

### 2.2 HRP API audience (P2 전)

HRP API가 `validate_aud`를 켤 수 있도록 아래 중 하나를 확정해 통지해 달라.

- (권장) `ax-platform-web` 발급 토큰에 audience `ax-hrp-api`를 추가하는 Audience mapper 설정
- 또는 HRP 전용 웹 클라이언트 `ax-hrp-web`(PKCE S256 공개 클라이언트) 신설과 레지스트리 갱신

같은 공유 클라이언트를 쓰는 AX-IMP·AX-AMP에도 동일 패턴(`ax-imp-api`, `ax-amp-api`) 적용 여부를 함께 판단해 달라.

## 3. 범위 외

- HRP 로그인 흐름(STD-AUTH-01) 구현은 AX-HRP 과제로 별도 진행한다.
- AMP RBAC 매핑(`amp.rbac_mappings`)과 HRP 역할의 연계는 AMP 과제다.

## 4. 검증 기준 (반영 후)

- `hrp:admin` 사용자 토큰의 `roles` 클레임에 `hrp:admin` 포함
- 해당 토큰으로 `POST :4130/api/v1/hrp/payroll/settle` 호출 시 403이 아님(인가 통과)
- 역할 없는 사용자 토큰으로 같은 호출 시 403 + RFC 7807 본문
- (2.2 반영 시) 토큰 `aud`에 `ax-hrp-api` 포함
