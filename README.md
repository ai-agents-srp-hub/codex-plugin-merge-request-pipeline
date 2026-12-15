# codex-plugin-merge-request-pipeline

> **OpenAI Codex Plugin (단일 기능)** — `ai-agents-srp-hub` 독립 저장소

## 개요

GitHub/GitLab PR·MR을 작업 브랜치에서 develop, main까지 순차 생성하고 병합 감지 후 브랜치를 fast-forward로 현행화하는 Codex 플러그인입니다.

## 포함 스킬

- `.agents/skills/merge-request-pipeline/SKILL.md`

## 설치 및 연결

```bash
git clone git@github.com:ai-agents-srp-hub/codex-plugin-merge-request-pipeline.git
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/codex-plugin-merge-request-pipeline`

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법 및 스킬 디렉토리/프론트매터 이름 정합성을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
