---
name: generate-post
description: Hugo 새 포스트 생성 및 front matter 설정 자동화 스킬
---

# Generate Post Skill

이 스킬은 블로그에 새로운 Hugo 포스트를 일관된 형식으로 생성하도록 에이전트를 가이드합니다.

## 실행 규칙

1. 사용자가 새 블로그 글이나 포스트 작성을 요청하는 경우 본 스킬이 활성화됩니다.
2. 에이전트는 포스트 제목(slug)을 영문 소문자와 하이픈(-) 조합으로 설정하여 `hugo new posts/<slug>.md` 명령어를 실행할 준비를 해야 합니다.
3. 생성된 포스트의 front matter에 기본 템플릿(YAML 혹은 TOML)이 잘 적용되었는지 검증하고, `velog: true` 플래그가 필요한지 사용자에게 묻습니다.

## 예제

```bash
hugo new posts/hello-antigravity.md
```
