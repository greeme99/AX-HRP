<!-- AX-HRP 기능 경계 4건(C1~C4)을 Platform Standard ADR에 등재해 달라고 CoWork에 요청하는 제안 문서다. -->
# ADR 제안 — AX-HRP 기능 경계 조정 (CoWork 수신용)

| 항목 | 내용 |
|---|---|
| 문서 ID | REQ-HRP-ADR-001 (계획서 X3) |
| 버전 | v1 (2026-12-11) |
| 요청 주체 | AX-HRP |
| 수신 | Claude CoWork (Enterprise/Solution Architect) |
| 반영 대상 | `Project_document/06_Platform_Standard_ADR_v1.md` 신규 ADR (번호는 CoWork 부여, 현재 최종 ADR-025) |
| 근거 | `AX-HRP/docs/HRP-기능분류-UIUX-개발계획.md` v0.2 §0, `EDP-SPEC-028`, `EDP-MDM-032`, `08_IAM_SSO_설계서_v1.md`, `GNB_Great-Navigation-Bar.md` |
| 선행 조건 | 본 ADR 승인 전까지 AX-HRP P1(인사·조직) 착수 보류 |

---

## 1. 요청 요지

벤치마킹(Workday HCM · flex · 다우오피스 HR) 기반 HRP 개발계획이 기존 기준선과 4건에서 충돌한다. AX-HRP는 기준선 우선으로 조정안을 정했으며, 이를 Platform Standard ADR로 확정해 달라고 요청한다.

## 2. ADR 초안

### ADR-0XX. AX-HRP 기능 경계 — ESS·조직 계층·급여·계정 (v1.13 제안)

**Status.** Proposed (2026-12-11, AX-HRP 제안)

**Context.** AX-HRP는 `EDP-SPEC-028`에서 인사/조직/급여 관리자 전용 Mother 모듈로 정의됐다. 벤치마킹 원안은 ① 전 임직원 마이포탈(ESS)을 HRP에 두고 ② 법인·사업장 코드를 HRP가 보유하며 ③ 급여 산식을 별도 Rule로 분리해 지급은 ERP로 넘기고 ④ HRP에서 계정·권한을 관리하는 구조를 제안한다. ①은 GNB 표준(홈/마이워크=AX-EP 포털)과, ②는 `EDP-MDM-032`(회사·사업장 SSOT=ERP/AMP)와, ④는 `08_IAM_SSO_설계서`(계정 SoR=Keycloak, RBAC=AMP)와 충돌한다. ③은 `EDP-SPEC-028 HRP-04`와 역할 분담을 명확히 할 필요가 있다.

**Decision.**

- **H-1 ESS 위치 (C1).** 일반 임직원 요약 위젯(연차·근무시간·할 일)은 AX-EP 홈/마이워크에 둔다. AX-HRP는 위젯용 API만 제공한다. 휴가 신청·급여명세서 조회 같은 처리 화면은 HRP 내부 최소 딥링크 화면으로 두며, 로그인 사용자 본인 데이터만 반환한다. HRP 4대 탭(HR 홈·HRM·HRD·애널리틱스)은 HR 관리자·부서장·경영진용으로 유지한다.
- **H-2 조직 계층 소유권 (C2).** 조직 계층은 법인(`company_code`)→사업장(`plant_code`)→부서(`dept_code`)→사원(`emp_no`) 4계층으로 고정한다. 법인·사업장은 ERP/AMP가 SSOT이며 HRP는 읽기 전용 Projection으로만 참조한다. 부서·사원은 HRP가 SSOT다. 4계층 외 계층 추가는 별도 ADR을 요구한다.
- **H-3 급여 역할 분담 (C3).** 급여 산출·월 마감은 HRP가 관리자 설정 Rule 테이블(요율·간이세액표·정액/정률 수당)로 수행한다. 세율·요율 하드코딩과 범용 산식 엔진(DSL)은 금지한다. 회계 전표·실지급은 ERP가 수행하고, HRP 산출 결과는 ERP 대사로 검증한다.
- **H-4 계정·권한 (C4).** 계정 SoR은 Keycloak, RBAC 매핑은 AMP다. HRP는 `com.ax.hrp.employee.synced.v1`·`com.ax.hrp.department.synced.v1` 발행만 하고 계정을 생성하지 않는다. HRP API 인가는 Keycloak realm 역할(`roles` 클레임) `hrp:admin`, `hrp:supervisor`, `platform:executive`로 API 레벨에서 판정한다. 부서장의 사업장·부서 범위는 토큰 `sub`→`hrp.employees.keycloak_user_id`로 HRP DB에서 판정한다.

**대안 검토.** ① HRP 내 전 임직원 포털 — GNB 표준의 홈/마이워크와 중복되고 `EDP-SPEC-028` 관리자 전용 정의와 충돌해 기각. ② HRP가 법인·사업장 마스터 보유 — `EDP-MDM-032` S-1 단일 SSOT 위반(Dual Write)으로 기각. ③ 급여 계산을 전부 ERP로 이관 — 근태·인사 데이터와 분리돼 HRP-04 계약을 깨므로 기각. ④ 부서장 범위를 `plant_codes` 클레임으로 판정 — 발령이 Keycloak 속성에 즉시 반영되지 않아 기각(HRP SSOT 직접 판정이 정확).

**Consequences.** HRP P1에서 `hrp.employees`에 `company_code`·`plant_code`·`job_family`가 추가되고 `assignments`(발령·주재원 이력)가 신설된다. AX-EP 홈 위젯은 P4에서 HRP API를 소비한다. ERP/AMP는 법인·사업장 변경 이벤트(`com.ax.mdm.org.updated.v1`)를 HRP에 전파해야 한다. Keycloak에 `hrp:*` 역할이 추가된다(REQ-HRP-IAM-001).

## 3. 승인 시 AX-HRP 후속 조치

- 계획서 v0.2 §0 상태를 "ADR 승인"으로 갱신하고 P1 착수
- `context-notes.md`에 ADR 번호 기록

## 4. 회신 요청

- 승인 / 수정 의견 / 기각 중 회신
- 수정 시 H-1~H-4 중 어느 항목인지 명시
