最後更新：2026-12-07

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。<br>
> 此 skill 的實作內容全由 agent 生成，開發者僅針對 input / output 進行調整。

***

<p align="center">
<strong>MULTI-LANGUAGE READMES AUTO-GENERATED FROM YOUR SOURCE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-readme-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a>
</p>

***

> Python Agent Skill README 產生器，具備六檔雙語文件、CHANGELOG 驅動遷移與 SEO 同步定位句

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)
- [Author](#author)

## 功能特點

> 部署至 `<skills-dir>/readme-generate/` · [完整文件](./doc.zh.md)

- **十二檔四語輸出** — 單次執行產出 README、doc、architecture 各英、繁中、日、韓四版，確保跨語系術語與結構一致。
- **原始碼驅動分析** — `analyze_project.py` 對 Python（AST）/ Go / JS / TS 解析匯出型別、函式簽章與相依，PHP 與 Swift 僅做檔案層級偵測。
- **CHANGELOG 驅動遷移** — 每次執行都以 skill 的「破壞性變更」清單逐項比對既有產物並直接修正，落後多版的專案一次就能追上最新規範。
- **一句定位三處共用** — 簡短描述交由 `/seo-optimize` 設計，README、GitHub repo description 與 topics 共用同一份，避免各自漂移。
- **七種內建授權範本** — MIT、Apache-2.0、GPL-3.0、BSD-3-Clause、ISC、Unlicense、Proprietary 全內建，未指定且無 LICENSE 時預設 MIT。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    User[使用者] -->|/readme-generate| SKILL[SKILL.md<br/>流程協調]
    SKILL --> Config[setup_config.py<br/>作者設定]
    SKILL --> Analyze[analyze_project.py<br/>原始碼分析]
    SKILL --> Changelog[CHANGELOG.md<br/>破壞性變更比對]
    Config --> JSON[~/.skill-readme-generate.json]
    Analyze --> Output[十二檔四語文件<br/>+ LICENSE]
    Changelog --> Output
    Output --> SEO["/seo-optimize<br/>repo description / topics"]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。

## Author

Just [open an issue](https://github.com/agenvoy/skill-readme-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-readme-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-readme-generate&cache_bust=2026-12-07" alt="skill-readme-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
