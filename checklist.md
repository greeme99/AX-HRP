# AX-HRP Checklist — P0 셸 정비·보안

기준 문서는 `docs/HRP-기능분류-UIUX-개발계획.md` v0.2 §5 P0이다. 항목 완료 시 `[x]`와 검증 근거를 적는다.

## 0. 착수 전
- [ ] X1 요청 발송: 플랫폼 팀에 realm 역할 `hrp:admin`, `hrp:supervisor` 추가 요청
- [ ] X3 요청 발송: CoWork에 C1~C4 HRP ADR 추가 요청
- [ ] 로컬 Keycloak(`ax-enterprise`)에 `hrp:admin`, `hrp:supervisor` 수동 등록, 테스트 사용자 역할 부여
- [ ] 기준선 확인: `cargo clippy -- -D warnings`, `cargo test` 현재 통과 상태 기록

## 1. 백엔드 — 역할 검사 (R9)
- [ ] 재현 테스트 먼저 작성: 역할 없는 유효 토큰으로 관리 API 호출 시 현재 200(또는 비 403)임을 확인
- [ ] `guard`에 역할 검사 추가: 관리 라우트는 `hrp:admin` 필요, 위반 시 `fail()` → RFC 7807 403
- [ ] 라우트별 허용 역할 표 확정(아래 초안)
- [ ] `openapi.yaml`에 403 응답·필요 역할 반영
- [ ] `cargo clippy -- -D warnings`, `cargo test` 통과

| 라우트 | 허용 역할 (P0 초안) |
|---|---|
| `GET /employees`, `GET /departments/tree` | `hrp:admin`, `hrp:supervisor` |
| `POST /employees`, `POST /payroll/settle`, `POST /events/publish-sync` | `hrp:admin` |
| `POST /attendance/punch` | 인증 사용자(본인) — P2 ESS 설계 전까지 현행 유지 |

## 2. 프론트 — 공통 셸 9규칙 (`AX-EP-STD-001`)
- [ ] `ax-common.js` 로드 경로를 표준(`http://localhost:3010/ax-common.js`, `defer`)으로 정렬
- [ ] 헤더 `data-ax-current-menu`, 활성 탭 `aria-current="page"` 부여
- [ ] STD-UI-01 최근 메뉴 5개(`ax_recent`) 표시, 모듈 자체 최근/MDI 탭바 없음
- [ ] STD-UI-02 헤더 우측 AX-EP 버튼
- [ ] STD-UI-03 탭 폰트 `0.9rem` / `700`
- [ ] STD-UI-04 라이트·다크 EIS 팔레트, `ax_theme` 쿠키, 토글은 사용자 설정 내부에만
- [ ] STD-UI-05 MES 홈 SVG 아이콘
- [ ] STD-UI-06 우측 사용자 메뉴 단일화(`window.AX_USER`, `window.AX_LOGOUT`)
- [ ] STD-UI-08 사이드바 토글·폭 조절(`ax_sidebar`, `ax_sidebar_w`, `data-ax-sidebar-btn`)
- [ ] STD-UI-09 알림 센터(`window.AX_NOTIFICATIONS`)
- [ ] STD-AUTH-01 Keycloak 단일 계정, scope `openid email profile ax-claims`

## 3. 프론트 — 4탭 재편·파일 분리 (R8)
- [ ] `hrp.html`을 4탭(① HR 홈 ② HRM ③ HRD ④ 애널리틱스) + LNB 골격으로 재편, 깊이 2단계 이내
- [ ] 기존 5탭 콘텐츠 이관: 탭1·2·5(발령)→②인사·조직, 탭3→②근태·휴가, 탭4→②급여·계약, 탭5(평가)→③목표·평가
- [ ] 인라인 `<script>`를 `portal/js/api.js` + 탭별 파일로 분리
- [ ] `api.js`에 Bearer 헤더·Problem(403/401) 처리 공통화
- [ ] 미구현 탭(③ 일부, ④)은 "Phase N 예정" 빈 상태 표시
- [ ] 역할별 메뉴 숨김(보조 수단) — 서버 403이 1차 차단임을 확인

## 4. 검증·마감
- [ ] 회귀: 근태 타각(`POST /attendance/punch`), 급여 정산(`POST /payroll/settle`) 버튼 동작
- [ ] 403 테스트: 역할 없는 토큰으로 관리 API 호출 시 403 + Problem 본문
- [ ] 다크모드 전환, 사이드바 폭 쿠키 복원 브라우저 확인
- [ ] `cargo clippy -- -D warnings`, `cargo test` 최종 통과
- [ ] `security-reviewer` 검토(인증·권한 변경)
- [ ] 시맨틱 커밋, `context-notes.md` 갱신
