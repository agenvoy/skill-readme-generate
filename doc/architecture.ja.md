# readme-generate - アーキテクチャ

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    User[ユーザー] -->|/readme-generate| SKILL[SKILL.md<br/>オーケストレーション]
    SKILL --> Parser[引数パーサー<br/>private / LICENSE_TYPE / REPO_PATH]
    SKILL --> Config[setup_config.py<br/>著者設定]
    SKILL --> Analyze[analyze_project.py<br/>ソース解析]
    Config --> JSON[~/.skill-readme-generate.json]
    Analyze --> Data[言語 / 型 / 関数<br/>依存関係 / ファイル]
    Examples[references/examples<br/>ブループリント] --> Generator
    Licenses[references/licenses<br/>ライセンステンプレート] --> Generator
    Parser --> Generator[ジェネレーター<br/>ZH → EN → JA / KO]
    Data --> Generator
    JSON --> Generator
    Changelog[CHANGELOG.md<br/>破壊的変更] --> Generator
    Generator --> SEO["/seo-optimize<br/>repo description / topics"]
    Generator --> Output[README.md / doc/README.*.md<br/>doc/doc.*.md / doc/architecture.*.md<br/>LICENSE]
```

## Module: SKILL.md（オーケストレーション）

スキル実行時にエージェントが従うワークフロー、セクション順、検証チェックリストを定義します。実行コードは含まずプロンプト指示で LLM の挙動を制約し、スクリプトパスは実際の読み込み位置に応じた `{skill_dir}` を使用します。

```mermaid
graph TB
    subgraph SKILL["SKILL.md"]
        Step0[0 著者設定] --> Step1[1 引数解析]
        Step1 --> Step2[2 プロジェクト解析]
        Step2 --> Step3[3 パラメータ抽出<br/>owner / repo / year]
        Step3 --> Step4[4 既存ドキュメント確認<br/>+ CHANGELOG 照合]
        Step4 --> Step5[5 3〜5 個の特徴抽出]
        Step5 --> Step6[6 4 言語 readme 生成]
        Step6 --> Step7[7 4 言語 doc 生成]
        Step7 --> Step8[8 4 言語 architecture 生成]
        Step8 --> Step9[9 LICENSE]
        Step9 --> Step10[10 検証チェックリスト]
        Step10 --> Step11[11 保存<br/>+ .gitattributes] --> Step12[12 /seo-optimize]
    end
    SlashCmd[/readme-generate/] --> SKILL
    SKILL --> Files[12 出力ファイル + LICENSE]
    Changelog["CHANGELOG.md"] --> Step4
    Step12 --> GH["GitHub repo<br/>description / topics"]
```

## Module: setup_config.py（著者設定）

対話形式の作成、非対話書き込み、存在チェックを提供します。設定は UTF-8 JSON として `~/.skill-readme-generate.json` に保存され、4 フィールドすべてが空でない文字列である必要があります。

```mermaid
graph TB
    subgraph Config["setup_config.py"]
        Main[main<br/>サブコマンド分岐] --> Check[cmd_check<br/>読み込みと検証]
        Main --> Write[cmd_write<br/>4 引数書き込み]
        Main --> Default[cmd_default<br/>プロンプトまたは出力]
        Check --> Load[load_config<br/>読み込み + 項目検証]
        Default --> Load
        Default --> Prompt[prompt_interactive<br/>TTY 入力]
        Prompt --> Save[write_config<br/>UTF-8 JSON]
        Write --> Save
    end
    JSON[~/.skill-readme-generate.json] <--> Load
    JSON <--> Save
    SKILL[SKILL.md Step 0] -->|check / write| Main
```

**入出力**：

| サブコマンド | stdin | stdout | stderr | Exit |
|--------------|-------|--------|--------|------|
| `check` | - | JSON | 不在時は `MISSING` | 0 / 1 |
| `write` | - | JSON | 保存パスまたはエラー | 0 / 2 |
| default | TTY | JSON | プロンプト | 0 / 2 |

## Module: analyze_project.py（ソース解析）

主要言語を検出し、対応する抽出器を呼び出して統一された `ProjectAnalysis` を JSON にシリアライズします。

```mermaid
graph TB
    subgraph Analyzer["analyze_project.py"]
        Entry[analyze_project<br/>エントリ] --> Detect[detect_language]
        Detect --> Indicators[_detect_by_indicators<br/>指標ファイル]
        Detect --> Ext[_detect_by_extensions<br/>拡張子カウント]
        Detect -->|go| Go[extract_go_info<br/>go.mod / type / func]
        Detect -->|python| Py[extract_python_info<br/>pyproject.toml / AST]
        Detect -->|javascript / typescript| JS[extract_js_ts_info<br/>package.json / export]
        Detect -->|other| Fallback[_list_generic_files<br/>ファイル一覧のみ]
        Go --> Result[ProjectAnalysis]
        Py --> Result
        JS --> Result
        Fallback --> Result
        Result --> Serialize[asdict + json.dumps]
    end
    SKILL[SKILL.md Step 2] -->|project_path| Entry
    Serialize -->|stdout JSON| SKILL
```

**データクラス**：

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

`entry_points` はデータクラスのフィールドですが、出力 JSON には含まれません。

## データフロー

単一の `/readme-generate` 呼び出しにおける全体フロー：

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Agent as Agent Harness
    participant Skill as SKILL.md
    participant Config as setup_config.py
    participant Analyze as analyze_project.py
    participant FS as ファイルシステム

    User->>Agent: /readme-generate [args]
    Agent->>Skill: スキル定義を読み込む
    Skill->>Config: setup_config.py check
    alt 設定不在
        Config-->>Skill: exit 1
        Skill->>User: 4 フィールドを質問
        User-->>Skill: 著者情報
        Skill->>Config: setup_config.py write ...
        Config->>FS: ~/.skill-readme-generate.json を書き込む
        Config-->>Skill: JSON
    else 設定完全
        Config-->>Skill: JSON
    end
    Skill->>Skill: PRIVATE_MODE / LICENSE_TYPE / REPO_PATH を解析
    Skill->>Analyze: analyze_project.py <path>
    Analyze->>FS: ソースを再帰走査
    Analyze-->>Skill: ProjectAnalysis JSON
    Skill->>FS: CHANGELOG.md を読み込み既存成果物を修正
    Skill->>FS: doc/README.zh.md → README.md → ja / ko を書き込む
    Skill->>FS: doc/doc.zh.md → doc/doc.md → ja / ko を書き込む
    Skill->>FS: doc/architecture.zh.md → doc/architecture.md → ja / ko を書き込む
    opt LICENSE_TYPE 指定または LICENSE 不在
        Skill->>FS: LICENSE を書き込む
    end
    Skill->>FS: 不足時に .gitattributes 行を追記
    Skill->>Skill: /seo-optimize が repo description / topics を確認
    Skill-->>User: 完了通知
```

## 引数解析状態機械

3 つの任意引数の検出と分類：

```mermaid
stateDiagram-v2
    [*] --> Token: 次のトークンを読む
    Token --> PrivateCheck: トークンあり
    Token --> Finalize: トークンなし
    PrivateCheck --> SetPrivate: private
    PrivateCheck --> RepoCheck: 不一致
    RepoCheck --> SetRepo: github.com/ を含む
    RepoCheck --> LicenseCheck: 不一致
    LicenseCheck --> SetLicense: 既知のライセンスエイリアス
    LicenseCheck --> Ignore: 不一致
    SetPrivate --> Token
    SetRepo --> Token
    SetLicense --> Token
    Ignore --> Token
    Finalize --> [*]: proprietary は private を含意
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
