# readme-generate - ドキュメント

最終更新: 2026-12-07

> [README](./README.ja.md) に戻る

## 前提条件

- Python 3.10 以上（スクリプトが `dict | None` 共用体型構文を使用）
- `SKILL.md` スキルを読み込みシェルコマンドを実行できるエージェントハーネス
- Git（`git remote` と初回コミット年の取得に使用）
- （任意）ログイン済み `gh` CLI（Step 12 の `/seo-optimize` で GitHub repo の description、topics、homepage を比較する際に使用）

## インストール

`<skills-dir>` はハーネスがスキャンするスキルディレクトリです。

### GitHub からクローン

```bash
git clone https://github.com/agenvoy/skill-readme-generate.git \
    <skills-dir>/readme-generate
```

### 手動インストール

以下のファイルを `<skills-dir>/readme-generate/` に配置します。

```
readme-generate/
├── SKILL.md                  # スキル定義とプロトコル
├── CHANGELOG.md              # 既存成果物移行用の破壊的変更リスト
├── LICENSE
├── scripts/
│   ├── analyze_project.py    # ソース解析スクリプト
│   └── setup_config.py       # 著者設定スクリプト
└── references/
    ├── examples/             # README / doc 生成ブループリント
    └── licenses/             # オープンソースライセンステンプレート
```

導入後、ハーネスから `/readme-generate` で呼び出せます。

## 設定

### 著者設定ファイル

`/readme-generate` を実行するたびに、まず `setup_config.py check` で `~/.skill-readme-generate.json` を確認します。ファイルが存在しないか項目が不足している場合、エージェントが 4 つの必須項目を質問して書き込みます。

| フィールド | 必須 | 説明 |
|------------|------|------|
| `author_name` | はい | 著者名（著作権フッターと LICENSE に表示） |
| `author_email` | はい | 連絡先メールアドレス（Proprietary LICENSE で使用） |
| `author_url` | はい | 個人 URL（LinkedIn / GitHub / 個人サイト） |
| `github_owner` | はい | GitHub ユーザー名（デフォルトの `{owner}` として使用） |

`~/.skill-readme-generate.json` の例：

```json
{
  "author_name": "張三 John Doe",
  "author_email": "dev@example.com",
  "author_url": "https://linkedin.com/in/johndoe",
  "github_owner": "johndoe"
}
```

### 手動初期化

ハーネス外から設定を作成または確認するには、ターミナルでスクリプトを直接実行します。

```bash
python3 <skills-dir>/readme-generate/scripts/setup_config.py
```

既存の設定があれば表示し、なければ `input()` で各項目を順番に質問します。stdin が TTY でない場合は exit code 2 で終了します。

### 非対話書き込み

```bash
python3 <skills-dir>/readme-generate/scripts/setup_config.py write \
    "張三 John Doe" \
    "dev@example.com" \
    "https://linkedin.com/in/johndoe" \
    "johndoe"
```

### 上書きメカニズム

コマンドラインで `REPO_PATH`（`github.com/{owner}/{repo}` を含む）を指定すると、`{owner}` はそのパスから取得され、その他の著者情報は設定ファイルから読み込まれます。`~/.skill-readme-generate.json` を編集または削除することで更新や再設定を行えます。

## 使い方

### 基本

```bash
/readme-generate
```

ハーネスの現在の作業ディレクトリで実行されます。

1. 著者設定を読み込むか新規作成する
2. プロジェクトに対して `analyze_project.py` を実行する
3. `CHANGELOG.md` の破壊的変更を読み込み、既存成果物と照合して該当箇所をその場で修正する
4. 3〜5 個の特徴を抽出し、12 の 4 言語ドキュメントを生成する（各ファイル先頭に最終更新日を記載し、内容が変わらない場合は元の日付を保持。JA/KO は EN から翻訳）
5. LICENSE が存在しない場合はデフォルトで MIT LICENSE を生成する
6. プロジェクトルートの `.gitattributes` に `doc/** linguist-documentation` がなければ追記する
7. `/seo-optimize` を実行し、README のワンライナーと GitHub repo の description、topics、homepage を比較する

### ライセンスの指定

```bash
/readme-generate Apache-2.0
```

### プライベートモード

```bash
/readme-generate private
```

README ではカバー画像、タグライン、バッジ、ライセンス、著者セクションを省略し、順序 2 には中央揃えの言語バーのみ、著作権フッターには `©️ {year}` のみを残します。

### リポジトリパスを上書き

```bash
/readme-generate github.com/foo/bar
```

すべての GitHub URL の `{owner}/{repo}` を `foo/bar` に置き換えます。

### 組み合わせ

```bash
/readme-generate private MIT github.com/foo/bar
```

引数の順序は問いません。

### ソース解析を手動実行

```bash
python3 <skills-dir>/readme-generate/scripts/analyze_project.py /path/to/project
```

言語、名前、バージョン、ファイル一覧、公開型、関数、依存関係を含む JSON を出力し、デバッグや他ツールとの連携に利用できます。

## CLI リファレンス

### スラッシュコマンド引数

| 引数 | 形式 | 説明 |
|------|------|------|
| `private` | キーワード（大文字小文字を区別しない） | カバー、タグライン、バッジ、ライセンス、著者セクションを省略 |
| `LICENSE_TYPE` | ライセンス識別子 | 対応する LICENSE ファイルを生成 |
| `REPO_PATH` | `github.com/{owner}/{repo}` | 自動検出されたオーナーとリポジトリを上書き |

### サポートされるライセンス

| 種類 | エイリアス（大文字小文字を区別しない） |
|------|----------------------------------------|
| MIT | `mit` |
| Apache-2.0 | `apache`、`apache2`、`apache-2.0` |
| GPL-3.0 | `gpl`、`gpl3`、`gpl-3.0` |
| BSD-3-Clause | `bsd`、`bsd3`、`bsd-3-clause` |
| ISC | `isc` |
| Unlicense | `unlicense`、`public-domain` |
| Proprietary | `proprietary`（`private` モードを暗黙的に有効化） |

### 出力ファイル

| ファイル | 説明 |
|----------|------|
| `README.md` | プロジェクトルートに配置する英語メインドキュメント |
| `doc/README.zh.md` / `doc/README.ja.md` / `doc/README.ko.md` | 繁体字中国語 / 日本語 / 韓国語 README |
| `doc/doc.md` | 英語の詳細技術ドキュメント |
| `doc/doc.zh.md` / `doc/doc.ja.md` / `doc/doc.ko.md` | 繁体字中国語 / 日本語 / 韓国語の詳細技術ドキュメント |
| `doc/architecture.md` | 英語の詳細アーキテクチャ図 |
| `doc/architecture.zh.md` / `doc/architecture.ja.md` / `doc/architecture.ko.md` | 繁体字中国語 / 日本語 / 韓国語の詳細アーキテクチャ図 |
| `LICENSE` | 指定種類で生成。未指定かつ不在時はデフォルトで MIT |
| `.gitattributes` | 欠落時に `doc/** linguist-documentation` を追記し、GitHub の言語統計から doc/ を除外 |

### setup_config.py サブコマンド

| コマンド | stdout | exit |
|----------|--------|------|
| `setup_config.py` | 設定 JSON（不在時は対話プロンプト） | `0`（TTY でない場合は `2`） |
| `setup_config.py check` | 設定 JSON（不在時は空の stdout と stderr に `MISSING`） | `0` / `1` |
| `setup_config.py write NAME EMAIL URL OWNER` | 書き込まれた設定 JSON | `0`（引数数不正または空値の場合は `2`） |

### analyze_project.py

| 引数 | 説明 |
|------|------|
| `<project_path>` | 解析対象のプロジェクトルート。省略時は exit 1、パス不在時は `{"error": ...}` を出力 |

言語検出はまず指標ファイル（`go.mod`、`pyproject.toml`、`package.json`、`tsconfig.json`、`composer.json`、`Package.swift`）を確認し、一致しない場合は最多のソース拡張子にフォールバックします。完全解析対象は Python（AST）、Go、JavaScript、TypeScript で、その他の言語はファイル一覧のみを出力します。出力 JSON フィールド：`language`、`name`、`description`、`version`、`files`、`types`、`functions`、`dependencies`。

### 解決優先順位

`{owner}` と `{repo}` は以下の順序で決定されます。

1. コマンドラインの `REPO_PATH`（最優先）
2. `~/.skill-readme-generate.json` の `github_owner`
3. ローカルの `git remote get-url origin`
4. 現在のフォルダ名（最低優先）

### ワンライナーの取得元

| 状態 | 取得元 |
|------|--------|
| `<skills-dir>/seo-optimize/.doc/{domain}/config.json` に `one_liner` がある | `one_liner.en` / `one_liner.zh` をそのまま使用（`ja` / `ko` がない場合は `one_liner.en` から翻訳） |
| `one_liner` がない | 固定形式 `A [tech] [what it is] with [feature 1], [feature 2], and [feature 3]` で生成し、Step 12 の `/seo-optimize` で設計・置換 |

`<skills-dir>/seo-optimize/` に `/seo-optimize` がない場合は自動で `git clone --depth 1 https://github.com/agenvoy/skill-seo-optimize` を実行し、クローン失敗時は repo description / topics チェックをスキップします。

### CHANGELOG.md

破壊的変更のみを記録し（「既存成果物で何を探すか → 何に変えるか」を 1 行ずつ新しい順に記述、バージョン番号なし）、追加や修正は再生成で自動反映されるため記録しません。`SKILL.md`、`scripts/`、`references/` を変更したら「最終変更」日付を更新します。

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
