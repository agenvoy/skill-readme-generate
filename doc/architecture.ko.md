# readme-generate - 아키텍처

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    User[사용자] -->|/readme-generate| SKILL[SKILL.md<br/>오케스트레이션]
    SKILL --> Parser[인수 파서<br/>private / LICENSE_TYPE / REPO_PATH]
    SKILL --> Config[setup_config.py<br/>작성자 설정]
    SKILL --> Analyze[analyze_project.py<br/>소스 분석]
    Config --> JSON[~/.skill-readme-generate.json]
    Analyze --> Data[언어 / 타입 / 함수<br/>의존성 / 파일]
    Examples[references/examples<br/>청사진] --> Generator
    Licenses[references/licenses<br/>라이선스 템플릿] --> Generator
    Parser --> Generator[생성기<br/>ZH → EN → JA / KO]
    Data --> Generator
    JSON --> Generator
    Changelog[CHANGELOG.md<br/>호환성 변경] --> Generator
    Generator --> SEO["/seo-optimize<br/>repo description / topics"]
    Generator --> Output[README.md / doc/README.*.md<br/>doc/doc.*.md / doc/architecture.*.md<br/>LICENSE]
```

## Module: SKILL.md (오케스트레이션)

에이전트가 스킬을 실행할 때 따르는 워크플로, 섹션 순서, 검증 체크리스트를 정의합니다. 실행 코드는 포함하지 않으며 프롬프트 지시로 LLM 동작을 제어하고, 스크립트 경로는 실제 로드 위치에 따라 치환되는 `{skill_dir}`을 사용합니다.

```mermaid
graph TB
    subgraph SKILL["SKILL.md"]
        Step0[0 작성자 설정] --> Step1[1 인수 파싱]
        Step1 --> Step2[2 프로젝트 분석]
        Step2 --> Step3[3 매개변수 추출<br/>owner / repo / year]
        Step3 --> Step4[4 기존 문서 검토<br/>+ CHANGELOG 대조]
        Step4 --> Step5[5 핵심 특징 3~5개 추출]
        Step5 --> Step6[6 4개 언어 readme 생성]
        Step6 --> Step7[7 4개 언어 doc 생성]
        Step7 --> Step8[8 4개 언어 architecture 생성]
        Step8 --> Step9[9 LICENSE]
        Step9 --> Step10[10 검증 체크리스트]
        Step10 --> Step11[11 저장<br/>+ .gitattributes] --> Step12[12 /seo-optimize]
    end
    SlashCmd[/readme-generate/] --> SKILL
    SKILL --> Files[12개 출력 파일 + LICENSE]
    Changelog["CHANGELOG.md"] --> Step4
    Step12 --> GH["GitHub repo<br/>description / topics"]
```

## Module: setup_config.py (작성자 설정)

대화형 생성, 비대화형 쓰기, 존재 여부 확인을 제공합니다. 설정은 `~/.skill-readme-generate.json`에 UTF-8 JSON으로 저장되며 4개 필드 모두 비어 있지 않은 문자열이어야 합니다.

```mermaid
graph TB
    subgraph Config["setup_config.py"]
        Main[main<br/>하위 명령 디스패치] --> Check[cmd_check<br/>로드 및 검증]
        Main --> Write[cmd_write<br/>4개 인수 쓰기]
        Main --> Default[cmd_default<br/>입력 또는 출력]
        Check --> Load[load_config<br/>읽기 + 필드 검증]
        Default --> Load
        Default --> Prompt[prompt_interactive<br/>TTY 입력]
        Prompt --> Save[write_config<br/>UTF-8 JSON]
        Write --> Save
    end
    JSON[~/.skill-readme-generate.json] <--> Load
    JSON <--> Save
    SKILL[SKILL.md Step 0] -->|check / write| Main
```

**입출력**:

| 하위 명령 | stdin | stdout | stderr | Exit |
|-----------|-------|--------|--------|------|
| `check` | - | JSON | 부재 시 `MISSING` | 0 / 1 |
| `write` | - | JSON | 저장 경로 또는 오류 | 0 / 2 |
| default | TTY | JSON | 프롬프트 | 0 / 2 |

## Module: analyze_project.py (소스 분석)

주 언어를 감지하고 해당하는 추출기를 호출해 통합된 `ProjectAnalysis`를 JSON으로 직렬화합니다.

```mermaid
graph TB
    subgraph Analyzer["analyze_project.py"]
        Entry[analyze_project<br/>진입점] --> Detect[detect_language]
        Detect --> Indicators[_detect_by_indicators<br/>지표 파일]
        Detect --> Ext[_detect_by_extensions<br/>확장자 수 집계]
        Detect -->|go| Go[extract_go_info<br/>go.mod / type / func]
        Detect -->|python| Py[extract_python_info<br/>pyproject.toml / AST]
        Detect -->|javascript / typescript| JS[extract_js_ts_info<br/>package.json / export]
        Detect -->|other| Fallback[_list_generic_files<br/>파일 목록만]
        Go --> Result[ProjectAnalysis]
        Py --> Result
        JS --> Result
        Fallback --> Result
        Result --> Serialize[asdict + json.dumps]
    end
    SKILL[SKILL.md Step 2] -->|project_path| Entry
    Serialize -->|stdout JSON| SKILL
```

**데이터 클래스**:

```mermaid
classDiagram
    class ProjectAnalysis {
        +str language
        +str name
        +str description
        +str version
        +list~TypeInfo~ types
        +list~FunctionInfo~ functions
        +list~str~ files
        +list~str~ dependencies
        +list~str~ entry_points
    }
    class TypeInfo {
        +str name
        +str kind
        +list~dict~ fields
        +str doc
        +str file
    }
    class FunctionInfo {
        +str name
        +str signature
        +str doc
        +bool exported
        +str file
        +int line
    }
    ProjectAnalysis --> TypeInfo
    ProjectAnalysis --> FunctionInfo
```

`entry_points`는 데이터 클래스 필드이지만 출력 JSON에는 포함되지 않습니다.

## 데이터 흐름

단일 `/readme-generate` 호출의 전체 흐름:

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Agent as Agent Harness
    participant Skill as SKILL.md
    participant Config as setup_config.py
    participant Analyze as analyze_project.py
    participant FS as 파일 시스템

    User->>Agent: /readme-generate [args]
    Agent->>Skill: 스킬 정의 로드
    Skill->>Config: setup_config.py check
    alt 설정 누락
        Config-->>Skill: exit 1
        Skill->>User: 4개 필드 질문
        User-->>Skill: 작성자 정보
        Skill->>Config: setup_config.py write ...
        Config->>FS: ~/.skill-readme-generate.json 기록
        Config-->>Skill: JSON
    else 설정 완료
        Config-->>Skill: JSON
    end
    Skill->>Skill: PRIVATE_MODE / LICENSE_TYPE / REPO_PATH 파싱
    Skill->>Analyze: analyze_project.py <path>
    Analyze->>FS: 소스 재귀 스캔
    Analyze-->>Skill: ProjectAnalysis JSON
    Skill->>FS: CHANGELOG.md 읽기 및 기존 산출물 패치
    Skill->>FS: doc/README.zh.md → README.md → ja / ko 작성
    Skill->>FS: doc/doc.zh.md → doc/doc.md → ja / ko 작성
    Skill->>FS: doc/architecture.zh.md → doc/architecture.md → ja / ko 작성
    opt LICENSE_TYPE 지정 또는 LICENSE 부재
        Skill->>FS: LICENSE 작성
    end
    Skill->>FS: 누락 시 .gitattributes 행 추가
    Skill->>Skill: /seo-optimize가 repo description / topics 검사
    Skill-->>User: 완료 알림
```

## 인수 파싱 상태 머신

3개의 선택적 인수 감지 및 분류:

```mermaid
stateDiagram-v2
    [*] --> Token: 다음 토큰 읽기
    Token --> PrivateCheck: 토큰 존재
    Token --> Finalize: 토큰 없음
    PrivateCheck --> SetPrivate: private
    PrivateCheck --> RepoCheck: 불일치
    RepoCheck --> SetRepo: github.com/ 포함
    RepoCheck --> LicenseCheck: 불일치
    LicenseCheck --> SetLicense: 알려진 라이선스 별칭
    LicenseCheck --> Ignore: 불일치
    SetPrivate --> Token
    SetRepo --> Token
    SetLicense --> Token
    Ignore --> Token
    Finalize --> [*]: proprietary는 private 포함
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
