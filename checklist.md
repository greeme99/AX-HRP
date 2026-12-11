# AX-HRP Checklist — P0 셸 정비·보안

기준 문서는 `docs/HRP-기능분류-UIUX-개발계획.md` v0.2 §5 P0이다. 항목 완료 시 `[x]`와 검증 근거를 적는다.

## 0. 착수 전
- [ ] X1 요청 발송: 플랫폼 팀에 realm 역할 `hrp:admin`, `hrp:supervisor` 추가 요청
- [ ] X3 요청 발송: CoWork에 C1~C4 HRP ADR 추가 요청
- [ ] 로컬 Keycloak(`ax-enterprise`)에 `hrp:admin`, `hrp:supervisor` 수동 등록, 테스트 사용자 역할 부여
- [x] 기준선 확인 — `cargo test` 1 pass. `cargo clippy -- -D warnings`는 변경 전부터 8건 실패(context-notes 참조)

## 1. 백엔드 — 역할 검사 (R9)
- [x] 재현 테스트 먼저 작성 — `allowed` 미정의로 컴파일 실패(red) 확인
- [x] `guard`에 역할 검사 추가, 위반 시 `fail()` → RFC 7807 403, 거부 로그 `tracing::warn!`
- [x] 라우트별 허용 역할 표 확정(아래, 초안대로 적용). HEAD는 GET 정책 적용
- [x] `openapi.yaml`에 401/403 응답·`x-required-roles` 반영 — YAML 파싱·역할 일치 확인
- [x] `cargo test` 8 pass. clippy는 기존 8건 외 신규 오류 없음

| 라우트 | 허용 역할 |
|---|---|
| `GET /employees`, `GET /departments/tree` | `hrp:admin`, `hrp:supervisor` |
| `POST /employees`, `POST /payroll/settle`, `POST /events/publish-sync` | `hrp:admin` |
| `POST /attendance/punch` | 인증 사용자 전체 — P2 ESS 설계 시 본인 확인 추가 |

## 2. 프론트 — 공통 셸 9규칙 (`AX-EP-STD-001`)
- [x] `ax-common.js` 로드 경로를 표준(`http://localhost:3010/ax-common.js`, `defer`)으로 정렬
- [x] 헤더 `data-ax-current-menu`, 활성 탭 `aria-current="page"` 부여 — 브라우저 확인
- [x] STD-UI-01 최근 메뉴 5개 — 공통 스크립트 장착 확인(`AX-HRP HRM 인사행정 > 인사·조직`)
- [x] STD-UI-02 AX-EP 버튼 — 장착 확인
- [x] STD-UI-03 탭 폰트 — 기존 `mother-portal.css` 유지(규칙집 §9 HRP 적용)
- [ ] STD-UI-04 라이트·다크 — 공통 스크립트 제공. 사용자 설정에서 전환하는 브라우저 확인은 미실시
- [ ] STD-UI-05 홈 아이콘 — 탭바 첫 항목이 `⌂` 글리프로 남아 있음. 공통 스크립트 치환 여부 확인 필요
- [x] STD-UI-06 사용자 메뉴 — 장착 확인. `window.AX_USER`/`AX_LOGOUT` 훅은 SSO 연동(STD-AUTH-01) 시 구현
- [ ] STD-UI-08 사이드바 토글·폭 조절 — 브라우저 확인 미실시
- [x] STD-UI-09 알림 센터 — 종 아이콘·배지 장착 확인
- [ ] STD-AUTH-01 Keycloak 단일 계정 — 로그인 흐름 미구현(`window.AX_ACCESS_TOKEN` 미설정 시 401)

## 3. 프론트 — 4탭 재편·파일 분리 (R8)
- [x] `hrp.html` 4탭(① HR 홈 ② HRM ③ HRD ④ 애널리틱스) + LNB, 깊이 2단계, `#탭/하위메뉴` 딥링크
- [x] 기존 5탭 콘텐츠 이관: 사원·조직도·발령→②인사·조직, 근태→②근태·휴가, 급여→②급여·계약
- [x] 인라인 `<script>`를 `portal/hrp/api.js`·`shell.js`·`hrm.js`로 분리
- [x] `api.js`에 Bearer 헤더·Problem(401/403) 메시지 공통화 — 401 메시지 브라우저 확인
- [x] 미구현 화면(① 할 일·요약, ③ 전체, ④)은 "Phase N 예정" 표시
- [ ] 역할별 메뉴 숨김(보조) — `window.AX_USER.roles` 확보 후 진행. 서버 403이 1차 차단

## 4. 검증·마감
- [x] 회귀: 근태 타각·급여 정산 버튼이 API를 호출하고 실패 사유 표시(토큰 없음 → 401)
- [ ] 403 실측: 역할 없는 실제 토큰으로 관리 API 호출 — 4130 재기동과 로컬 역할 등록 후 실시
- [x] :3013(AX-HRP 원본)·:3010(통합 포털 동기화본) 화면 전환·딥링크 확인
- [x] `security-reviewer` 검토 — 우회 경로 없음, Low 2건 반영, Medium 1건 P2 이관
- [ ] 시맨틱 커밋 — AX-HRP, AX-Platform 각각
