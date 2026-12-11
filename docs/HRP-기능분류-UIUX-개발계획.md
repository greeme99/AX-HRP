# AX-HRP 기능분류 및 UI/UX 개발계획 v0.2

- 입력: `인사관리종합포털-벤치마킹.md` (Workday HCM · flex · 다우오피스 HR)
- 기준선: `AX-EP/AGENTS.md`, `Project_document/28_*`(Mother 모듈 규격·`AX-EP-STD-001` 9대 UI 규칙), `32_*`(7대 기준정보 SSOT), `06_*` ADR
- 상태: 결정사항 확정(2026-12-11). C1~C4는 HRP ADR 승인 대기(§0), P0은 병행 착수 가능.

| 버전 | 일자 | 변경 |
|---|---|---|
| v0.1 | 2026-12-11 | 초안 |
| v0.2 | 2026-12-11 | D1~D5 및 세부 결정 확정, MVP=P0~P2, RBAC 역할명 정렬, 외부 요청 3건 추가 |

## 0. 기준선 충돌 조정 (HRP ADR 추가 요청 대상)

벤치마킹 원안은 아래 4건에서 기존 기준선과 충돌한다. 기준선 우선(AGENTS 권한 우선순위 2~3)으로 조정했고, CoWork에 `06_Platform_Standard_ADR` HRP 항목 추가를 요청한다. P0은 C1~C4와 무관하므로 병행 착수한다.

| # | 벤치마킹 원안 | 기존 기준선 | 조정안 |
|---|---|---|---|
| C1 | HRP가 전 임직원용 마이포탈(ESS) 제공 | 문서 28: AX-HRP는 인사/조직/급여 관리자 전용. GNB 표준: 홈/마이워크는 AX-EP 포털 소관 | ESS 위젯은 AX-EP 홈, 처리 화면은 HRP 최소 딥링크 화면(D1) |
| C2 | HRP가 법인·사업장 코드 보유 | 문서 32: 회사·사업장 SSOT는 ERP/AMP, HRP는 부서 SSOT | HRP는 `company_code`·`plant_code`를 읽기전용 Projection으로 참조 |
| C3 | 급여 산식 Rule 분리, 지급은 UniERP | 문서 28 HRP-04: HRP 급여대장 산출 → ERP 전표 | 산출·마감은 HRP(Rule 테이블), 전표·지급은 ERP |
| C4 | HRP에서 계정·권한 관리 | 문서 08: 계정 SoR=Keycloak, RBAC=AMP | HRP는 `com.ax.hrp.employee.synced.v1` 발행만, 권한은 토큰 역할 + API 가드 |

## 1. 확정 결정사항

| ID | 영역 | 결정 |
|---|---|---|
| D1 | ESS 위치 | AX-EP 홈 위젯(HRP는 API 제공) + HRP 최소 딥링크 화면(휴가 신청·급여명세서 조회) |
| D2 | 결재 | P2는 HRP 내부 부서장 1단계 승인, 신청 기본값 `PENDING`. AMP 결재 엔진 제공 시 이관 |
| D3 | 출입기록 수집 | MVP는 HRP 표준 CSV 업로드. Phase 3에 장비 API 폴링 추가(동일 표준 형식으로 수용) |
| D4 | 해외 범위 | 1차는 한국 근로기준법만. 해외 법인은 조직·인원 조회만. 근무정책 키로 해외 확장 대비 |
| D5 | HRD 범위 | MVP 이후 첫 HRD는 법정교육 + 평가·KPI. 역량 매트릭스·승계·교육 신청은 P3. LMS·영상 서버 미구축 |
| R1 | MVP | P0 셸 정비 + P1 인사·조직 + P2 근태·급여 |
| R2 | RBAC | §2.2 역할표. 부서장 사업장 범위는 `sub`→`employees.keycloak_user_id`로 HRP DB에서 판정 |
| R3 | 승인자 | `departments.leader_emp_no`. 부서장 공석 또는 본인 신청이면 상위 부서장. 부재 위임은 AMP 조회 API 제공 후 적용(R3-1) |
| R3-1 | 위임 조회 | AMP에 `GET /api/v1/amp/workflows/delegations?empNo&date` 요청. 제공 전과 호출 실패 시 R3 부서장 규칙으로 처리. AMP DB 직접 조회 금지 |
| R4 | 급여 Rule | 요율(4대보험, 연장근로 가산율) + 간이세액표 업로드 + 수당 산식(정액·정률 2유형). 범용 산식 엔진(DSL) 금지. 결과는 ERP 대사로 검증 |
| R5 | 근무정책 키 | `company_code + plant_code + job_family(사무/생산) + shift_pattern(주간/2교대/3교대)` |
| R6 | 출입기록 CSV | 컬럼 `emp_no, tagged_at, device_id, direction(IN/OUT)`. 장비별 변환은 업로드 전 처리 |
| R7 | 평가 | 반기 평가. 자기평가 + 1차 부서장 평가 + 다면평가 + 상시 피드백(P3). 등급 S/A/B/C/D |
| R8 | 프론트엔드 | 정적 HTML + 순수 JS 유지, 탭별 `portal/js/*.js` 분리, 공통 셸 `ax-common.js` 사용. SPA 빌드 도구 미도입 |
| R9 | 보안 | P0에서 역할 검사 추가. audience 검증(`validate_aud`)은 HRP Keycloak 클라이언트 생성 후 활성화 |

## 2. 기능분류

### 2.1 대분류 4탭 (메뉴 깊이 2단계 이내)

기존 `hrp.html` 5탭은 ②·③ 하위로 흡수한다.

| 대분류 | 중분류 (LNB) | 주요 기능 | 벤치마킹 패턴 | 기존 자산 | Phase |
|---|---|---|---|---|---|
| **① HR 홈** | 할 일 | 승인 대기(휴가·연장근로·발령), 출입기록 이상자, 법정교육 마감 | flex 카드 | 신규 | P0 골격, P2 데이터 |
| | 요약 | 법인·사업장별 재직 인원, 금월 입·퇴사 | Workday 위젯 | 신규 | P1 |
| **② HRM 인사행정** | 인사·조직 | 인사기록카드, 조직도(법인→사업장→부서→사원), 발령 이력, 주재원 파견·귀임 | Workday 드릴다운 + Slide-over | 탭1·탭2·탭5(발령) | P1 |
| | 근태·휴가 | 근무정책, 교대 편성표, 출입기록 CSV 업로드·이상자 일괄 처리, 연장근로 52h 게이지, 연차촉진, 휴가·연장근로 승인 | 다우오피스 고밀도 그리드 | 탭3 | P2 |
| | 급여·계약 | 급여 Rule 설정, 월 마감·ERP 전표 연계, 명세서, 근로계약 | 다우오피스 + flex | 탭4 | P2 (계약은 P3) |
| **③ HRD 인재육성** | 목표·평가 | KPI, 반기 평가(자기·부서장·다면), 상시 피드백, 등급 분포 | flex 타임라인 | 탭5(평가) | P3 |
| | 교육·자격 | 법정의무교육 이수, 직군별 자격(안전·품질·GMP) | 다우오피스 그리드 | 신규 | P3 |
| | 역량·경력 | 직무-역량 매트릭스, 갭 분석, 승계 후보군, 교육 신청 | Workday 히트맵 | 신규 | P3 |
| **④ HR 애널리틱스** | 대시보드 | 인원 증감, 이직률, 연장근로 추이, 평가 분포 | Workday 차트 | 신규. EIS로 지표 제공 | P4 |

ESS 딥링크 화면(휴가 신청·명세서 조회)은 4탭과 별도 경로로 두고 로그인 사용자 본인 데이터만 다룬다(P2·P4).

### 2.2 RBAC

Keycloak 역할명은 realm 규칙(`모듈:등급`)을 따른다. 판정은 API 레벨에서 하고, 프론트 메뉴 숨김은 보조 수단이다.

| 역할 | 신규 여부 | 접근 범위 |
|---|---|---|
| `hrp:admin` (HR팀) | 신규(플랫폼 팀 요청) | 전 탭, 급여·평가 원본 |
| `hrp:supervisor` (부서장·현장 관리자) | 신규(플랫폼 팀 요청) | 소속 부서·`plant_code` 범위의 근태 승인·평가 입력. 급여 원본 불가 |
| `platform:executive` (경영진) | 기존 재사용 | ④ 애널리틱스 집계값만. 개인 급여 불가 |
| 역할 없음(일반 임직원) | — | 인증만 확인, ESS 딥링크 화면에서 본인 데이터만 |

역할이 realm export에 반영되기 전까지는 로컬 Keycloak에 수동 등록해 개발한다.

## 3. UI/UX 설계 원칙

### 3.1 공통 셸 (`AX-EP-STD-001`, 필수)
- `http://localhost:3010/ax-common.js` 로드, `data-ax-current-menu`, 활성 탭 `aria-current="page"`.
- 최근 메뉴 5개(`ax_recent`), AX-EP 버튼, 탭 폰트 `0.9rem/700`, 라이트·다크(`ax_theme`, EIS 팔레트), MES 홈 SVG, 사용자 메뉴 단일화, 사이드바 토글·폭 조절(`ax_sidebar_w`), 알림 센터(`window.AX_NOTIFICATIONS`), Keycloak 단일 계정.
- 벤치마킹의 좌측 슬림 사이드바는 STD-UI-08 사이드바로 구현한다. HRP 전용 셸 금지.

### 3.2 화면 유형별 패턴 (3종만 사용)

| 유형 | 적용 화면 | 규칙 |
|---|---|---|
| **카드형** (flex) | HR 홈, 목표·평가 | 카드 1개 = 할 일 1건, 클릭 시 처리 화면 직행 |
| **드릴다운 + Slide-over** (Workday) | 조직도, 인사카드, 역량 매트릭스 | 상단 법인·사업장 필터 바, 우측 패널에서 상세. 페이지 이동 최소화 |
| **고밀도 그리드** (다우오피스) | 교대 편성, 출입기록 이상자, 연차촉진, 급여대장 | 체크박스 일괄 승인, 고정 헤더, 엑셀 내보내기. 행 높이 축소 |

- 상태 배지는 4종(진행중/승인/반려/마감)으로 통일하고 색상과 텍스트를 함께 표시한다.
- ESS 딥링크 화면은 최소 터치 영역 44px, 단일 컬럼.

### 3.3 프론트 파일 구조 (R8)

```
portal/
  hrp.html          # 셸 + 4탭 골격 (#<탭>/<하위메뉴> 해시 딥링크)
  mother-portal.css
  hrp/              # :3010 공유 디렉터리 충돌 방지를 위해 hrp/ 폴더 사용
    api.js          # fetch 래퍼(Bearer, Problem 응답 처리)
    shell.js        # 4탭·LNB 전환, aria-current, data-ax-current-menu
    hrm.js          # HRM 화면 동작. 이후 탭별 파일은 기능이 생길 때 추가
```

원본은 `AX-HRP/portal`이다. 반영 시 `AX-Platform/platform/apps/all-in-one-portal/`의 `hrp.html`과 `hrp/`로 복사하고 AX-Platform 저장소에 별도 커밋한다(2026-12-11 결정).

## 4. 데이터·API 영향

새 마이그레이션 파일로만 추가한다(기존 파일 수정 금지). API 변경 시 `openapi.yaml`을 동시에 갱신한다.

| Phase | 테이블 추가/변경 | API |
|---|---|---|
| P0 | 없음 | 전 라우트에 역할 검사 추가(R9) |
| P1 | `employees`에 `company_code`, `plant_code`, `job_family` 추가. `assignments`(발령·주재원 이력) | `GET /org/tree?company&plant`, `GET/POST /assignments` |
| P2 | `work_policies`(R5 키), `shift_schedules`, `access_tags`(R6), `leave_requests.approval_status` 기본값 `PENDING`(새 마이그레이션), 연장근로 집계 뷰 | `POST /attendance/tags/upload`, `GET /attendance/anomalies`, `POST /approvals/bulk`, `GET /approvals/pending` |
| P2 | `pay_rates`, `income_tax_table`, `allowance_rules`(정액·정률) | 기존 `POST /payroll/settle`을 Rule 테이블 기반으로 전환 |
| P3 | `evaluations` 확장(평가 유형·평가자 구분), `feedbacks`, `kpis`, `trainings`, `training_records`, `competencies`, `job_competency_matrix` | `/hrd/*` |
| P4 | 집계 뷰 | `GET /analytics/*`(EIS 제공), ESS 위젯 API |

이벤트는 문서 32 규격(`com.ax.hrp.employee.synced.v1`, `com.ax.hrp.department.synced.v1`)을 따른다.

## 5. 단계별 실행 계획

MVP는 P0~P2다.

| Phase | 범위 | 완료 기준 (검증) |
|---|---|---|
| **P0 셸 정비·보안** | `hrp.html` 4탭+LNB 재편, 공통 셸 9규칙, 탭별 JS 분리, 기존 5탭 콘텐츠 이관, API 역할 검사 | 9규칙 체크리스트 통과, 다크모드 전환, 기존 근태 타각·급여 정산 회귀 없음, 역할 없는 토큰으로 관리 API 호출 시 403 테스트 |
| **P1 인사·조직** | 4계층 조직도 + Slide-over, 인사카드, 발령·주재원 이력 | `cargo clippy -- -D warnings`·`cargo test` 통과, 조직 트리 API 테스트, E2E-GATE-03(사원 등록→AMP 동기화) 유지 |
| **P2 근태·급여** | 근무정책 분기, 교대 편성 그리드, CSV 업로드·이상자 일괄 처리, 52h 게이지, 부서장 승인(R3), Rule 기반 급여 마감→ERP 전표, ESS 휴가 신청·명세서 화면 | 52h 초과·교대 경계·상위 부서장 승계 단위 테스트, `hrp:supervisor`의 타 `plant_code` 조회 403, 급여 결과 ERP 대사 |
| **P3 HRD·확장** | 평가(R7)·KPI·법정교육, 역량 매트릭스·승계·교육 신청, 근로계약, 출입기록 장비 API 폴링 | 평가→역량 갭 FK 일원화, 직군별 화면 분기 |
| **P4 애널리틱스·ESS 연계** | 대시보드, AX-EP 홈 위젯 API | `platform:executive`는 집계값만 수신(개인 급여 필드 없음) 테스트 |

각 Phase 착수 전 `checklist.md`·`context-notes.md`를 갱신한다(AGENTS 7조). P2·P3 변경은 `security-reviewer` 검토 대상이다.

## 6. 외부 요청 (AGENTS 비간섭 규칙에 따라 요청으로 처리)

| # | 대상 | 요청 | 필요 시점 | 미제공 시 대안 |
|---|---|---|---|---|
| X1 | 플랫폼 팀 | realm export에 `hrp:admin`, `hrp:supervisor` 추가. 이후 HRP Keycloak 클라이언트 생성 | P0 | 로컬 Keycloak 수동 등록. audience 검증 보류 |
| X2 | AX-AMP | `GET /api/v1/amp/workflows/delegations?empNo&date` 조회 API | P2 | 부서장 규칙(R3)만 적용 |
| X3 | CoWork | C1~C4 HRP ADR 추가 | P1 착수 전 | P0만 진행, P1 이후 보류 |

요청서 초안은 `docs/requests/`에 있다(X1 `REQ-HRP-IAM-001`, X2 `REQ-HRP-AMP-001`, X3 `REQ-HRP-ADR-001`). 발송은 사용자가 수행한다.

## 7. 리스크

- **급여·세무 정확성**: AI 생성 산식 오류 위험. Rule 값은 HR 담당자 검수 후 적용하고 결과는 ERP 대사로 확인한다.
- **개인정보**: 급여·평가·연락처는 역할별로 응답 필드를 제한한다. 로그에 개인정보를 출력하지 않는다.
- **토큰 audience 미검증**: X1 클라이언트 생성 전까지 HRP 역할 보유자가 타 클라이언트 토큰으로 HRP API를 호출할 수 있다. 역할 검사로 범위를 한정하고 X1 완료 즉시 활성화한다.
- **범위 팽창**: Workday 객체 모델 모방 금지. 4계층(법인-사업장-부서-사원) 외 계층 추가는 ADR 필요.
- **외부 의존**: X1~X3 지연 시 §6 대안으로 진행하되 X3 미승인 상태로 P1에 착수하지 않는다.
