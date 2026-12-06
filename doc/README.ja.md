最終更新: 2026-12-07

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。<br>
> この skill の実装はすべて agent によって生成され、開発者は入出力の調整のみを行っています。

***

<p align="center">
<strong>MULTI-LANGUAGE READMES AUTO-GENERATED FROM YOUR SOURCE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-readme-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a>
</p>

***

> 6 ファイルのバイリンガルドキュメント、CHANGELOG 駆動の移行、SEO 同期ワンライナーを備えた Python 製 Agent Skill README ジェネレーター

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `<skills-dir>/readme-generate/` に導入 · [ドキュメント](./doc.ja.md)

- **12 ファイル・4 言語出力** — 1 回の実行で README、doc、architecture を英語・繁体字中国語・日本語・韓国語で生成し、構造と用語を統一します。
- **ソースコード駆動の解析** — `analyze_project.py` が Python（AST）、Go、JS、TS の公開型、関数シグネチャ、依存関係を抽出し、PHP と Swift はファイル単位で検出します。
- **CHANGELOG 駆動の移行** — 実行ごとに既存成果物をスキルの破壊的変更リストと照合してその場で修正し、複数リビジョン遅れたプロジェクトも一度で追従できます。
- **1 つのポジショニングを 3 面に共有** — `/seo-optimize` が設計したワンライナーを README、GitHub repo description、topics で共有し、乖離を防ぎます。
- **7 種類の内蔵ライセンステンプレート** — MIT、Apache-2.0、GPL-3.0、BSD-3-Clause、ISC、Unlicense、Proprietary を同梱し、未指定かつ LICENSE 不在時は MIT を生成します。

## アーキテクチャ

> [完全なアーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    User[ユーザー] -->|/readme-generate| SKILL[SKILL.md<br/>オーケストレーション]
    SKILL --> Config[setup_config.py<br/>著者設定]
    SKILL --> Analyze[analyze_project.py<br/>ソース解析]
    SKILL --> Changelog[CHANGELOG.md<br/>破壊的変更チェック]
    Config --> JSON[~/.skill-readme-generate.json]
    Analyze --> Output[12 の多言語ファイル<br/>+ LICENSE]
    Changelog --> Output
    Output --> SEO["/seo-optimize<br/>repo description / topics"]
```

## ライセンス

本プロジェクトは [MIT LICENSE](../LICENSE) の下でライセンスされています。

## Author

Just [open an issue](https://github.com/agenvoy/skill-readme-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-readme-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-readme-generate&cache_bust=2026-12-07" alt="skill-readme-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
