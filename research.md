# Codex 코드베이스 리서치 (구조 + 작업 방법)

## 1) 한 줄 요약
- 이 저장소는 **Rust 기반의 Codex CLI/TUI/App Server를 중심**으로, 보조적으로 **레거시 TypeScript CLI**와 **TypeScript SDK**, **Shell MCP 서버**를 함께 유지하는 **멀티-런타임 모노레포**다.
- 실질적인 제품 중심은 `codex-rs` 워크스페이스이며, 사용자 진입점은 `codex-rs/cli`의 `codex` 바이너리다.

## 2) 최상위 구조(왜 이렇게 나뉘는가)

### A. `codex-rs/` (핵심)
- Rust 워크스페이스. `codex-*` 접두어 크레이트 다수를 하나의 제품으로 조립한다.
- `codex-core`: 도메인/비즈니스 로직 중심.
- `codex-cli`: 멀티툴 엔트리포인트(`codex`, `codex exec`, `codex app-server`, `codex mcp-server` 등).
- `codex-tui`: 인터랙티브 터미널 UX.
- `codex-app-server`: IDE 같은 외부 클라이언트와 JSON-RPC로 통신하는 서버.
- `codex-protocol` + `codex-app-server-protocol`: wire type, 프로토콜 타입 계층.
- 그 외 인증, 샌드박스, 상태 저장, MCP, 검색, OTEL, 유틸성 크레이트들이 옆에서 받쳐주는 구조.

### B. `codex-cli/` (레거시 TypeScript CLI)
- 루트 README와 별도 README 모두에서 **Rust 구현으로 대체되었음**을 명시.
- 따라서 신규 아키텍처 이해/수정 관점에서는 참고 자료에 가깝고, 제품 중심은 아니다.

### C. `sdk/typescript/` (공식 SDK)
- Node에서 `codex` 바이너리를 자식 프로세스로 띄우고 JSONL 이벤트를 주고받는 얇은 래퍼.
- Thread/Turn 추상화를 제공해 앱 임베딩을 단순화한다.

### D. `shell-tool-mcp/`
- Bash의 `execve` 지점에서 명령 실행을 가로채는 실험적 MCP 서버.
- `.rules` 기반 allow/prompt/forbidden 정책으로 에이전트 명령 안전성을 세밀하게 제어.

## 3) 실행 관점 아키텍처

## 3.1 CLI 엔트리와 서브커맨드 팬아웃
- 진입점: `codex-rs/cli/src/main.rs`.
- `MultitoolCli`가 실제 제품 기능을 서브커맨드로 라우팅.
- 주요 흐름:
  - 인터랙티브 기본 모드 → `codex-tui`
  - 비대화형 실행 → `codex-exec`
  - app-server 실행 → `codex-app-server`
  - mcp-server 실행 → `codex-mcp-server`
  - sandbox/debug/execpolicy/login 등 운영·관리 기능 동시 제공

핵심 포인트: 단일 바이너리(`codex`)가 **UI + 자동화 + 서버 모드**를 모두 품어 제품 표면적을 통합한다.

## 3.2 Core 중심 계층
- `codex-core/src/lib.rs`는 모듈 목록만 봐도 역할이 명확함:
  - auth/config/instructions/mcp/sandboxing/state_db/rollout/thread_manager/tools 등
- 즉, `codex-core`는 “화면(TUI)과 전송(App Server)을 제외한 거의 모든 도메인 결정”을 담당.
- TUI와 App Server는 core를 의존해 “표현/전달”을 다르게 하는 어댑터 레이어에 가깝다.

## 3.3 Protocol 분리 전략
- `codex-protocol` README는 “types 중심, 비즈니스 로직 최소화” 원칙을 명시.
- 이 분리는 장점이 큼:
  1. 서버/클라이언트/테스트/도구가 같은 타입을 공유
  2. 직렬화/호환성 변경의 blast radius 감소
  3. 도메인 로직과 wire contract를 분리해 변경 난이도 하향

## 3.4 App Server의 포지션
- `codex app-server`는 VS Code 같은 rich client를 위한 공식 인터페이스.
- 통신은 JSON-RPC 2.0 스타일(헤더 생략 wire 형태), stdio 우선 + websocket 실험 지원.
- 스레드/턴/아이템을 1급 객체로 취급하고, initialize/initialized 핸드셰이크, 이벤트 스트리밍, 승인(approval) 흐름을 명확히 분리.
- 백프레셔(과부하 시 재시도 가능한 오류 코드)까지 문서화되어 있어, “로컬 에이전트 엔진의 안정적 서비스화” 방향이 뚜렷함.

## 4) 데이터/세션 모델 이해
- 여러 문서에서 일관되게 `Thread -> Turn -> Item` 계층을 사용.
- 세션 영속성은 `~/.codex/sessions` 축을 중심으로 동작하며, 재개(resume)/포크(fork)/아카이브 흐름이 API/CLI 양쪽에서 대응된다.
- 이 모델 덕분에 인터랙티브 TUI와 외부 클라이언트(App Server, SDK)가 공통 개념으로 접속할 수 있다.

## 5) 샌드박스/보안 모델 이해
- macOS: Seatbelt, Linux: Landlock/보조 메커니즘, Windows: 별도 샌드박스 경로를 분리.
- `codex-core` README와 CLI 서브커맨드 구조를 함께 보면, 샌드박스는 단순 옵션이 아니라 **플랫폼별 실행 인프라 계층**으로 설계됨.
- shell-tool-mcp는 여기에서 더 나아가 “실행 명령 단위 정책 제어”를 제공해, 승인/에스컬레이션 UX를 강화.

## 6) 빌드·테스트·운영 방법(실무용)

### 6.1 기본 루틴
- 루트 `justfile`의 working directory는 `codex-rs`로 고정.
- 따라서 `just fmt`, `just fix -p <crate>`, `cargo test -p <crate>` 패턴이 기본 작업 루프.
- `cargo-nextest`가 있으면 `just test`로 전반 테스트 가속.

### 6.2 Bazel 공존 전략
- Cargo가 source of truth, Bazel은 hermetic build/배포 정합성 강화용.
- 의존성 변경 시:
  1. Cargo 잠금파일 갱신
  2. `just bazel-lock-update`
  3. `just bazel-lock-check`
- 즉, 이 저장소는 “로컬 개발(Cargo)”과 “재현 가능한 대형 빌드(Bazel)”를 분리해 관리한다.

### 6.3 API/스키마 동기화 포인트
- app-server 프로토콜 변화 시 `just write-app-server-schema` 워크플로를 통해 스키마 산출물 동기화.
- config 타입 변화 시 `just write-config-schema` 필요.
- 문서와 스키마를 코드와 함께 버전 관리한다는 점이 유지보수 핵심.

## 7) SDK 관점에서 본 통합 방식
- TypeScript SDK는 자체 추론 엔진이 아니라 `codex` 바이너리 실행 래퍼.
- `runStreamed()`로 이벤트를 비동기 스트림 처리하고, `run()`은 완료 결과를 합성.
- 출력 스키마(JSON Schema 파일), 이미지 입력, 재개 thread ID 등 제품 기능을 그대로 노출하므로, “CLI 기능을 앱으로 임베딩”하기에 구조적으로 유리.

## 8) 실제로 이 코드베이스를 빠르게 파악하는 방법

1. **엔트리부터 내려가기**
   - `codex-rs/cli/src/main.rs`에서 내가 건드릴 서브커맨드를 먼저 찾는다.
2. **도메인 책임 확인**
   - 구현이 `core` 책임인지(`codex-core`) / 표현 책임인지(`tui`·`app-server`) 분리한다.
3. **프로토콜 영향도 체크**
   - 타입/와이어 변경이면 `codex-protocol`, `codex-app-server-protocol`, README/스키마까지 한 번에 본다.
4. **플랫폼/샌드박스 영향 확인**
   - 명령 실행·권한 관련 변경은 macOS/Linux/Windows 경로를 모두 스캔한다.
5. **검증 루프 최소화**
   - 우선 `cargo test -p <affected-crate>`로 좁게 검증 후 필요 시 확장.
6. **문서/스키마 동기화**
   - API/설정 변경은 README + schema 생성 커맨드까지 한 세트로 처리.

## 9) 결론
- 이 저장소의 본질은 “**공통 도메인 엔진(core) + 다중 프런트(터미널/TUI, app-server, SDK)**”다.
- 코드 읽기와 변경 전략도 이 구조를 따라가면 효율이 급격히 좋아진다:
  - entrypoint에서 흐름 확인
  - core에서 정책/상태/도메인 로직 확인
  - protocol/app-server에서 계약과 호환성 확인
  - 마지막에 TUI/SDK에서 사용자 노출 형태 점검

---

## 부록: 이번 리서치에 직접 참조한 핵심 파일
- `README.md`
- `docs/install.md`, `docs/contributing.md`
- `justfile`
- `codex-rs/Cargo.toml`
- `codex-rs/cli/src/main.rs`
- `codex-rs/core/README.md`, `codex-rs/core/src/lib.rs`
- `codex-rs/protocol/README.md`, `codex-rs/protocol/src/lib.rs`
- `codex-rs/app-server/README.md`, `codex-rs/app-server/src/lib.rs`
- `codex-rs/docs/codex_mcp_interface.md`, `codex-rs/docs/bazel.md`
- `codex-rs/cli/Cargo.toml`, `codex-rs/tui/Cargo.toml`, `codex-rs/app-server/Cargo.toml`
- `codex-cli/README.md`, `codex-cli/package.json`
- `sdk/typescript/README.md`, `sdk/typescript/src/{index.ts,codex.ts,thread.ts}`
- `shell-tool-mcp/README.md`
