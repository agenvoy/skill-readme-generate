# readme-generate - 문서

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Python 3.10 이상 (스크립트에서 `dict | None` 유니온 타입 문법 사용)
- `SKILL.md` 스킬을 로드하고 셸 명령을 실행할 수 있는 에이전트 하네스
- Git (`git remote` 및 최초 커밋 연도 조회용)
- (선택 사항) 인증된 `gh` CLI (Step 12 `/seo-optimize`에서 GitHub repo description, topics, homepage 비교 시 사용)

## 설치

`<skills-dir>`은 하네스가 스캔하는 스킬 디렉터리입니다.

### GitHub에서 클론

```bash
git clone https://github.com/agenvoy/skill-readme-generate.git \
    <skills-dir>/readme-generate
```

### 수동 설치

다음 파일들을 `<skills-dir>/readme-generate/` 아래에 배치합니다.

```
readme-generate/
├── SKILL.md                  # 스킬 정의 및 프로토콜
├── CHANGELOG.md              # 기존 산출물 마이그레이션용 호환성 변경 목록
├── LICENSE
├── scripts/
│   ├── analyze_project.py    # 소스 분석 스크립트
│   └── setup_config.py       # 작성자 설정 스크립트
└── references/
    ├── examples/             # README / doc 생성 청사진
    └── licenses/             # 오픈소스 라이선스 템플릿
```

설치 후 하네스에서 `/readme-generate`로 호출합니다.

## 설정

### 작성자 설정 파일

`/readme-generate` 실행 시 먼저 `setup_config.py check`로 `~/.skill-readme-generate.json`을 확인하며, 파일이 없거나 필드가 누락된 경우 에이전트가 4개 필드를 질문해 기록합니다.

| 필드 | 필수 | 설명 |
|------|------|------|
| `author_name` | 예 | 저작권 바닥글과 LICENSE에 표시되는 작성자 이름 |
| `author_email` | 예 | 연락처 이메일 (Proprietary LICENSE에서 사용) |
| `author_url` | 예 | 개인 URL (LinkedIn / GitHub / 개인 홈페이지) |
| `github_owner` | 예 | 기본 `{owner}`로 사용되는 GitHub 사용자명 |

예시 `~/.skill-readme-generate.json`:

```json
{
  "author_name": "張三 John Doe",
  "author_email": "dev@example.com",
  "author_url": "https://linkedin.com/in/johndoe",
  "github_owner": "johndoe"
}
```

### 수동 초기화

하네스 외부에서 설정을 생성하거나 확인하려면 터미널에서 스크립트를 실행합니다.

```bash
python3 <skills-dir>/readme-generate/scripts/setup_config.py
```

설정이 이미 있으면 출력하고, 없으면 `input()`으로 각 필드를 묻습니다. stdin이 TTY가 아니면 exit code 2로 종료합니다.

### 비대화형 쓰기

```bash
python3 <skills-dir>/readme-generate/scripts/setup_config.py write \
    "張三 John Doe" \
    "dev@example.com" \
    "https://linkedin.com/in/johndoe" \
    "johndoe"
```

### 재정의

명령줄에 `REPO_PATH`(`github.com/{owner}/{repo}`)를 전달하면 `{owner}`는 해당 경로에서 가져오고 나머지 작성자 필드는 설정 파일을 따릅니다. `~/.skill-readme-generate.json`을 수정하거나 삭제해 정보를 갱신하거나 재설정을 트리거할 수 있습니다.

## 사용법

### 기본 실행

```bash
/readme-generate
```

하네스의 현재 작업 디렉터리에서 실행됩니다.

1. 작성자 설정 로드 또는 생성
2. 프로젝트에 대해 `analyze_project.py` 실행
3. `CHANGELOG.md`의 호환성 변경 사항을 읽어 기존 산출물과 대조하고 해당 항목을 제자리에서 수정
4. 3~5개의 핵심 특징을 추출하고 12개의 4개 언어 문서 생성 (각 파일 첫머리에 최종 업데이트 날짜 표시, 내용 변경이 없으면 기존 날짜 유지. JA/KO는 EN에서 번역)
5. LICENSE가 없으면 기본 MIT LICENSE 생성
6. 프로젝트 루트 `.gitattributes`에 `doc/** linguist-documentation`이 없으면 추가
7. `/seo-optimize`를 실행해 README 한 줄 요약과 GitHub repo description, topics, homepage 비교

### 라이선스 선택

```bash
/readme-generate Apache-2.0
```

### 비공개 모드

```bash
/readme-generate private
```

README에서 커버, 태그라인, 배지, 라이선스, 작성자 섹션을 건너뛰고 순서 2에는 가운데 정렬 언어 바만, 저작권 바닥글에는 `©️ {year}`만 남깁니다.

### 저장소 경로 재정의

```bash
/readme-generate github.com/foo/bar
```

모든 GitHub URL의 `{owner}/{repo}`를 `foo/bar`로 바꿉니다.

### 조합 사용

```bash
/readme-generate private MIT github.com/foo/bar
```

인수 순서는 무관합니다.

### 소스 분석 수동 실행

```bash
python3 <skills-dir>/readme-generate/scripts/analyze_project.py /path/to/project
```

언어, 이름, 버전, 파일 목록, 공개 타입, 함수, 의존성이 담긴 JSON을 출력하며 디버깅이나 다른 도구 연동에 활용할 수 있습니다.

## CLI 레퍼런스

### 슬래시 명령 인수

| 인수 | 형식 | 설명 |
|------|------|------|
| `private` | 키워드 (대소문자 무관) | 커버, 태그라인, 배지, 라이선스, 작성자 섹션 생략 |
| `LICENSE_TYPE` | 라이선스 식별자 | 해당 LICENSE 파일 생성 |
| `REPO_PATH` | `github.com/{owner}/{repo}` | 자동 감지된 소유자 및 저장소 재정의 |

### 지원 라이선스

| 유형 | 별칭 (대소문자 무관) |
|------|----------------------|
| MIT | `mit` |
| Apache-2.0 | `apache`, `apache2`, `apache-2.0` |
| GPL-3.0 | `gpl`, `gpl3`, `gpl-3.0` |
| BSD-3-Clause | `bsd`, `bsd3`, `bsd-3-clause` |
| ISC | `isc` |
| Unlicense | `unlicense`, `public-domain` |
| Proprietary | `proprietary` (`private` 모드 자동 적용) |

### 출력 파일

| 파일 | 설명 |
|------|------|
| `README.md` | 프로젝트 루트의 영어 메인 문서 |
| `doc/README.zh.md` / `doc/README.ja.md` / `doc/README.ko.md` | 번체 중국어 / 일본어 / 한국어 README |
| `doc/doc.md` | 영어 상세 기술 문서 |
| `doc/doc.zh.md` / `doc/doc.ja.md` / `doc/doc.ko.md` | 번체 중국어 / 일본어 / 한국어 상세 기술 문서 |
| `doc/architecture.md` | 영어 상세 아키텍처 다이어그램 |
| `doc/architecture.zh.md` / `doc/architecture.ja.md` / `doc/architecture.ko.md` | 번체 중국어 / 일본어 / 한국어 상세 아키텍처 다이어그램 |
| `LICENSE` | 지정 유형으로 생성. 미지정 및 부재 시 기본 MIT |
| `.gitattributes` | 누락 시 `doc/** linguist-documentation` 추가하여 GitHub 언어 통계에서 doc/ 제외 |

### setup_config.py 하위 명령

| 명령 | stdout | Exit |
|------|--------|------|
| `setup_config.py` | 설정 JSON (부재 시 대화형 입력) | `0` (TTY가 아니면 `2`) |
| `setup_config.py check` | 설정 JSON (부재 시 빈 stdout 및 stderr `MISSING`) | `0` / `1` |
| `setup_config.py write NAME EMAIL URL OWNER` | 기록된 설정 JSON | `0` (인수 개수 오류 또는 빈 값 시 `2`) |

### analyze_project.py

| 인수 | 설명 |
|------|------|
| `<project_path>` | 분석할 프로젝트 루트. 생략 시 exit 1, 경로 부재 시 `{"error": ...}` 출력 |

언어 감지는 먼저 지표 파일(`go.mod`, `pyproject.toml`, `package.json`, `tsconfig.json`, `composer.json`, `Package.swift`)을 확인한 뒤 가장 빈도가 높은 소스 확장자로 폴백합니다. 전체 파싱 대상은 Python(AST), Go, JavaScript, TypeScript이며 기타 언어는 파일 목록만 출력합니다. 출력 JSON 필드: `language`, `name`, `description`, `version`, `files`, `types`, `functions`, `dependencies`.

### 해석 우선순위

`{owner}`와 `{repo}`는 다음 순서로 결정됩니다.

1. 명령줄 `REPO_PATH` (최우선)
2. `~/.skill-readme-generate.json`의 `github_owner`
3. 로컬 `git remote get-url origin`
4. 현재 폴더 이름 (최하위)

### 한 줄 요약 출처

| 상태 | 출처 |
|------|------|
| `<skills-dir>/seo-optimize/.doc/{domain}/config.json`에 `one_liner` 존재 | `one_liner.en` / `one_liner.zh` 그대로 사용 (`ja` / `ko` 미설정 시 `one_liner.en`에서 번역) |
| `one_liner` 없음 | 고정 형식 `A [tech] [what it is] with [feature 1], [feature 2], and [feature 3]`로 생성 후 Step 12 `/seo-optimize`에서 설계 및 교체 |

`<skills-dir>/seo-optimize/`에 `/seo-optimize`가 없으면 자동으로 `git clone --depth 1 https://github.com/agenvoy/skill-seo-optimize`를 실행하며, 클론 실패 시 repo description 및 topics 검사를 건너뜁니다.

### CHANGELOG.md

호환성 변경 사항만 기록하며("기존 산출물에서 찾을 항목 → 변경할 내용" 형식으로 한 줄씩 최신순 기재, 버전 번호 없음) 추가 및 수정은 재생성 시 자동 반영되므로 기록하지 않습니다. `SKILL.md`, `scripts/`, `references/` 변경 시 최종 변경 날짜를 갱신합니다.

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
