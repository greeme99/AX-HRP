# CLAUDE.md (AX-HRP)

상위 `../CLAUDE.md`(AX-EP 워크스페이스 하네스)와 자동 병합된다. 이 파일은 스택·명령·경계만 다룬다.

## 개요
인사·조직·근태·급여 마스터(SSOT) 포털. git submodule(`greeme99/AX-HRP`, branch `main`) — 커밋은 이 저장소에서, 상위 AX-EP는 포인터만 갱신.

## 스택·위치
- Backend: `services/ax-hrp` — Rust 2021, Axum 0.7, sqlx 0.8(Postgres), tokio. 포트 `4130`(`PORT` env로 변경), `127.0.0.1` 바인딩.
- Frontend: `portal/hrp.html`, `portal/mother-portal.css` (단독 `:3013`, 통합 포털 `:3010/hrp.html`).
- DB: PostgreSQL `:15432`, 스키마 `hrp` — `employees`, `departments`, `attendances`, `leave_requests`, `payrolls`, `evaluations`. 마이그레이션 `services/ax-hrp/migrations/YYYYMMDDNNNN_*.sql`.
- 계약: `services/ax-hrp/openapi.yaml`. 라우트(`/api/v1/hrp/*`)는 `src/main.rs`의 `Router`와 일치해야 한다.
- 인증: `src/auth.rs` — Keycloak JWKS로 Bearer JWT 검증. `/api/v1/health/ready` 외 전 라우트에 `guard` 적용.

## 환경변수
- `DATABASE_URL` (필수), `PORT`, `KEYCLOAK_ISSUER`(기본 `http://localhost:8081/realms/ax-enterprise`), `ARCHIVE_URL`(기본 `http://127.0.0.1:4050/api/v1/internal/events/archive`).
- `.env*`는 git 제외. 값 출력·커밋 금지.

## 검증 명령
Windows `\\wsl.localhost` 경로에서 직접 빌드하지 말고 WSL 안에서 실행한다.

```bash
wsl -d Ubuntu -- bash -lc 'cd ~/workspace/AX-EP/AX-HRP/services/ax-hrp && cargo clippy -- -D warnings && cargo test'
```

- 기존 소스는 압축 스타일이라 `cargo fmt --check` 실패. 승인 없이 전체 포맷 금지.

## 코딩 규칙
- 오류 응답은 `fail()` → RFC 7807 `Problem` 형식 유지. DB 오류 상세를 응답에 노출 금지.
- SQL은 `sqlx::query(...).bind()` 파라미터 바인딩만 사용. 문자열 조립 금지.
- 응답 JSON 키는 camelCase, `{"success":..., "data":...}` 형태 유지.
- 스키마 변경은 새 마이그레이션 파일 추가. 기존 마이그레이션 수정 금지.
- API 변경 시 `openapi.yaml` 동시 갱신.

## Compact instructions
- 보존: 변경 파일 경로, cargo test/clippy 결과, 결정사항, 미해결 TODO. 버림: 탐색 로그, 빌드 전체 출력.
- 무관한 작업 전환 시 /compact 대신 /clear. cargo 장문 출력은 서브에이전트로 격리.
