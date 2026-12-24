# Memory Bank

[English](README.md) · [로컬 사용과 개인정보 보호](docs/local-usage.md) · [변경 이력](CHANGELOG.md)

Claude Code 대화에서 과거의 결정과 작업 방식을 검색하고, 해당 결정을 내린 대화까지 확인할 수 있습니다.

**저장소 버전은 1.3.1입니다.** [패키지](package.json)와 [플러그인](.claude-plugin/plugin.json)의 버전이 같습니다. 1.3.0에서 추가된 일괄 분류와 재시도 제한 등의 기능을 1.3.1 문서에 반영했습니다.

## 설치

아래 주소는 플러그인에 등록된 원본 프로젝트의 마켓플레이스입니다. 설치되는 버전은 해당 배포처를 따릅니다. Claude Code에서 다음 명령을 실행합니다.

```text
/plugin marketplace add https://github.com/jung-wan-kim/memory-bank
/plugin install memory-bank
```

## 빠른 시작

터미널에서 `memory-bank` 명령을 사용할 수 있는지 확인하세요. 사용 권한이 있는 대화를 동기화한 뒤, 색인 통계와 검색 결과를 확인합니다.

```bash
memory-bank sync
memory-bank stats
memory-bank search "React 인증"
```

`memory-bank analyze`로 현재 색인의 수집 범위를 확인할 수 있습니다. [분석 안내](docs/local-usage.md#analysis)에서 추가 추출 작업과의 차이를 확인하세요.

**개인정보 보호.** 대화 기록과 검색 결과에는 개인 메시지와 도구 출력이 포함될 수 있습니다. 정보 추출과 누락 자료 처리에는 모델 제공자가 관여할 수 있습니다. 다른 클라이언트를 연결하거나 보고서를 공유하기 전에 [데이터 처리 범위](docs/local-usage.md)를 확인하세요.

## 업데이트

```text
/plugin update memory-bank
```

![아키텍처](docs/architecture.svg)

![데모](docs/fact-consolidation-demo.gif?v=2)

## 주요 기능

- **대화 검색** -- 모든 과거 대화에서 시맨틱 벡터 검색
- **팩트 추출** -- 대화에서 결정, 선호, 패턴을 자동 추출
- **팩트 통합** -- 중복 감지, 모순 처리, 변화 추적
- **범위 격리** -- 프로젝트 팩트는 해당 프로젝트에만, 글로벌 팩트는 공유
- **MCP 연동** -- Claude용 `search`, `read`, `search_facts` 도구 제공
- **Web UI** -- 대화 탐색 및 검색을 위한 다크 테마 웹 인터페이스

## 동작 원리

```mermaid
graph LR
    A[세션 종료] -->|동기화| B[JSONL 파싱]
    B --> C[임베딩 생성]
    C --> D[SQLite + sqlite-vec]

    A -->|추출| E[Haiku LLM]
    E --> F[팩트 테이블]

    G[세션 시작] -->|통합| H[벡터 검색]
    H --> I[Haiku LLM]
    I -->|병합/교체/진화| F
    F -->|관련 항목 선택| J[컨텍스트 주입]
```

## 팩트 시스템

세션 종료 시 팩트를 자동 추출하고, 세션 시작 시 통합합니다.

| 카테고리 | 예시 |
|----------|------|
| `decision` | "상태 관리에 Riverpod 사용" |
| `preference` | "Named export만 사용" |
| `pattern` | "에러 시 bug-fixer 3회 재시도" |
| `knowledge` | "API 엔드포인트: /api/v2/" |
| `constraint` | "localStorage 사용 금지" |

### 통합 규칙

![팩트 생명주기](docs/fact-lifecycle.svg)

| 관계 | 처리 |
|------|------|
| DUPLICATE | 병합 (count++) |
| CONTRADICTION | 기존 팩트 교체 + 수정 이력 |
| EVOLUTION | 업데이트 + 수정 이력 |
| INDEPENDENT | 양쪽 유지 |

### 범위 격리

```mermaid
graph TB
    subgraph "프로젝트 A"
        FA1[팩트: Riverpod 사용]
        FA2[팩트: Flutter 아키텍처]
    end
    subgraph "프로젝트 B"
        FB1[팩트: Redux 사용]
        FB2[팩트: React 아키텍처]
    end
    subgraph "글로벌"
        FG1[팩트: Named export]
        FG2[팩트: 한글 응답]
    end

    FG1 -.->|공유| FA1
    FG1 -.->|공유| FB1
    FA1 x--x FB1
```

프로젝트 A에서 보이는 팩트: 프로젝트 A 팩트 + 글로벌 팩트 (프로젝트 B는 절대 안 보임).

## MCP 도구

| 도구 | 설명 |
|------|------|
| `search` | 대화 시맨틱/텍스트 검색 |
| `read` | JSONL 대화 전체 표시 |
| `search_facts` | 카테고리 필터로 팩트 검색 |

### search_facts 예시

```json
{
  "query": "상태 관리",
  "category": "decision",
  "include_revisions": true,
  "limit": 10
}
```

## Web UI

대화 기록을 탐색하고 검색할 수 있는 시네마틱 다크 테마 웹 인터페이스입니다.

![Web UI](docs/ui-projects.png)

### 기능

- **프로젝트 뷰** -- 카테고리별 그룹, 최신/최다/A-Z 정렬로 전체 프로젝트 탐색
- **검색** -- 전체 대화에서 텍스트 검색
- **사용자 프롬프트** -- 사용자 메시지만 조회 및 검색
- **상세 보기** -- 사용자/어시스턴트 전체 메시지와 도구 호출 이력 확인
- **Hue OS 퍼블리케이션** -- `~/.codex/personal-mirror`의 개인 미러 산출물 기반 질의응답 전용 대화 인터페이스

### 실행

```bash
node ui/server.cjs
# Memory Bank UI: http://localhost:3847
# Hue OS: http://localhost:3847/hue-os
```

먼저 `memory-bank sync`를 실행하세요. 대화 데이터베이스가 없어도 Hue OS는 개인 미러 자료를 불러올 수 있습니다. 대화 탐색 화면은 비공개로 유지하고, 공유 전에는 기본 비밀번호를 변경하세요. [웹 화면과 접근 제한](docs/local-usage.md#web-interface)에서 설정을 확인할 수 있습니다.

## Claude Desktop 연동

연동한 클라이언트에서 대화와 추출 정보를 읽을 수 있습니다. 연결 전에 [MCP 설정 및 접근 범위](docs/local-usage.md#desktop-integration)를 확인하세요.

## 설정

[모델 선택과 추출 한도](docs/local-usage.md#configuration)를 참고하세요. 인증 정보는 추적되는 파일에 저장하지 마세요.

## 아키텍처

```
~/.config/superpowers/
├── conversation-archive/    # 아카이브된 JSONL 파일
└── conversation-index/
    └── db.sqlite            # SQLite + sqlite-vec
        ├── exchanges        # 대화 데이터 + 임베딩
        ├── facts            # 추출된 팩트 + 임베딩
        ├── fact_revisions   # 변경 이력
        ├── vec_exchanges    # 벡터 인덱스 (384차원)
        └── vec_facts        # 벡터 인덱스 (384차원)
```

## 개발

```bash
npm install && npm test && npm run build
```

## 라이선스

[MIT](LICENSE)
