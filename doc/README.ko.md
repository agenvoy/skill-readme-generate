최종 업데이트: 2026-12-07

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.<br>
> 이 skill의 구현은 모두 agent가 생성했으며, 개발자는 입출력만 조정했습니다.

***

<p align="center">
<strong>MULTI-LANGUAGE READMES AUTO-GENERATED FROM YOUR SOURCE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-readme-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

***

> 6개 파일 이중 언어 문서, CHANGELOG 기반 마이그레이션, SEO 동기화 한 줄 요약을 제공하는 Python 기반 Agent Skill README 생성기

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `<skills-dir>/readme-generate/`에 설치 · [문서](./doc.ko.md)

- **12개 파일 4개 언어 출력** — 한 번의 실행으로 README, doc, architecture를 영어·번체 중국어·일본어·한국어로 생성해 구조와 용어를 일관되게 유지합니다.
- **소스 코드 기반 분석** — `analyze_project.py`가 Python(AST), Go, JS, TS의 공개 타입, 함수 시그니처, 의존성을 추출하며 PHP와 Swift는 파일 수준으로 감지합니다.
- **CHANGELOG 기반 마이그레이션** — 실행마다 기존 산출물을 스킬의 호환성 변경 목록과 대조해 제자리에서 수정하므로 여러 버전 뒤처진 프로젝트도 한 번에 최신화할 수 있습니다.
- **하나의 포지셔닝을 세 표면에 공유** — `/seo-optimize`가 설계한 한 줄 요약을 README, GitHub repo description, topics가 함께 사용해 내용 불일치를 방지합니다.
- **7종 내장 라이선스 템플릿** — MIT, Apache-2.0, GPL-3.0, BSD-3-Clause, ISC, Unlicense, Proprietary를 내장하며 미지정 및 LICENSE 부재 시 MIT를 기본 생성합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    User[사용자] -->|/readme-generate| SKILL[SKILL.md<br/>오케스트레이션]
    SKILL --> Config[setup_config.py<br/>작성자 설정]
    SKILL --> Analyze[analyze_project.py<br/>소스 분석]
    SKILL --> Changelog[CHANGELOG.md<br/>호환성 변경 검사]
    Config --> JSON[~/.skill-readme-generate.json]
    Analyze --> Output[12개 다국어 파일<br/>+ LICENSE]
    Changelog --> Output
    Output --> SEO["/seo-optimize<br/>repo description / topics"]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE) 라이선스를 따릅니다.

## Author

Just [open an issue](https://github.com/agenvoy/skill-readme-generate/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-readme-generate/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-readme-generate&cache_bust=2026-12-07" alt="skill-readme-generate contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
