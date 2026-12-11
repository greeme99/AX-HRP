<!-- AX-HRP 승인자 결정에 필요한 부재 위임 조회 API를 AX-AMP에 요청하는 문서다. -->
# AX-AMP 부재 위임 조회 API 요청 (AMP 수신용)

| 항목 | 내용 |
|---|---|
| 문서 ID | REQ-HRP-AMP-001 (계획서 X2) |
| 버전 | v1 (2026-12-11) |
| 요청 주체 | AX-HRP |
| 수신 | AX-AMP |
| 근거 | `EDP-SPEC-028` AMP-02(부재자 대결 등록), ADR-025 S-1(도메인 간 DB 직접 JOIN 금지) |
| 필요 시점 | HRP P2(근태·휴가 승인) |
| 미제공 시 | HRP는 부서장 규칙만 적용(위임 미반영) |

---

## 1. 배경

HRP P2는 휴가·연장근로 신청의 승인자를 아래 순서로 정한다.

1. 신청자 부서의 `departments.leader_emp_no`
2. 부서장이 공석이거나 신청자 본인이 부서장이면 상위 부서장
3. 정해진 승인자에게 유효한 부재 위임이 있으면 대리인

3단계의 위임 규칙은 `amp.workflow_delegations`가 원본이다. AMP는 현재 등록 API(`POST /api/v1/amp/workflows/delegations`)만 제공한다. HRP가 `amp` 스키마를 직접 읽는 것은 ADR-025 S-1 위반이므로 조회 API를 요청한다.

## 2. 요청 API

`GET /api/v1/amp/workflows/delegations?empNo={사번}&date={YYYY-MM-DD}`

- 인증: Bearer JWT(기존 AMP guard). 호출 주체는 HRP 서비스 또는 HRP 사용자 토큰. 서비스 계정 방식이 필요하면 AMP가 지정해 달라.
- 의미: `empNo`가 `date`에 부재로 위임한 활성 규칙을 반환한다.

응답 예시는 아래와 같다(`{"success":..., "data":...}` 공통 형식).

```json
{
  "success": true,
  "data": [
    {
      "delegationId": "uuid",
      "delegatorEmpNo": "EMP-2024-001",
      "delegateEmpNo": "EMP-2025-018",
      "startDate": "2026-12-10",
      "endDate": "2026-12-20",
      "scope": "ALL"
    }
  ]
}
```

- 활성 위임이 없으면 `data: []`, 200.
- 오류는 RFC 7807 Problem. 존재하지 않는 사번도 200 + 빈 배열로 응답해 사번 존재 여부를 노출하지 않기를 권장한다.
- `scope`(결재 유형 한정)가 `amp.workflow_delegations`에 없으면 생략해도 된다. HRP는 생략 시 전체 위임으로 해석한다.

## 3. HRP 측 처리 (참고)

- 승인자 결정 시점마다 동기 호출한다. 호출량은 신청 건수 수준이다.
- 타임아웃·오류 시 위임을 적용하지 않고 부서장 규칙으로 진행한다(fail-safe).

## 4. 검증 기준 (반영 후)

- `POST /workflows/delegations`로 등록한 위임이 기간 내 날짜 조회에서 반환됨
- 기간 밖 날짜 조회 시 빈 배열
- `openapi.yaml`(AMP)에 계약 반영
