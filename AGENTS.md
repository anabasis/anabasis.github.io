# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 기본 규칙

- 항상 한국어로 답변
- 화면 검증이 필요하면 개발 서버를 실행하고 브라우저에서 확인한 뒤 종료
- `public/` 디렉터리는 빌드 산출물이므로 직접 수정하지 않음
- `themes/` 내부를 직접 수정하지 않음 — 최상위 오버라이드 디렉터리 사용
- `CLAUDE.md`는 `AGENTS.md`의 심볼릭 링크 — 내용 수정은 `AGENTS.md`에서 하고 링크를 일반 파일로 바꾸지 않음

## 명령어

```bash
# 프로덕션 빌드 (변경 검증용 — 테스트·린트는 없음)
hugo --gc --minify

# 개발 서버 (화면 검증용)
hugo server -D --disableFastRender

# 새 포스트 생성 (archetypes/default.md 기반)
hugo new posts/<slug>.md

# Node 스크립트 의존성 설치
pnpm install

# Velog 로컬 수동 배포 — 실제로 게시됨. VELOG_ACCESS_TOKEN 또는 VELOG_REFRESH_TOKEN 필요
# 대상 목록인 changed_posts.txt가 없으면 아무것도 하지 않고 종료 (커밋하지 말 것)
echo "content/posts/<slug>.md" > changed_posts.txt
pnpm publish:velog
```

## 아키텍처

### GitHub Actions 이중 워크플로우

| 파일 | 트리거 | 역할 |
|------|--------|------|
| `.github/workflows/hugo.yaml` | `main` push (전체) | Hugo 빌드 → GitHub Pages 배포 |
| `.github/workflows/publish.yaml` | `main` push (`content/posts/**`) | Velog 자동 게시 |

`publish.yaml`은 완료 후 `data/velog-index.json`을 `[skip ci]` 커밋으로 push하여 무한 루프를 방지.
섹션만 재게시할 때는 수동 실행에서 `sections_only: true`를 선택.
특정 글만 재게시할 때는 수동 실행의 `posts`에 경로를 공백으로 구분해 입력 (예: `gh workflow run publish.yaml -f posts="content/posts/a.md"`). 둘 다 비우고 수동 실행하면 모든 글이 재게시됨.

### PaperMod 테마 커스터마이징 구조

`themes/PaperMod`는 서브모듈이 아니라 저장소에 직접 커밋된 사본이고, 나머지 테마는 미사용 서브모듈이다.

가능하면 PaperMod의 훅 파셜(hook partial)에 코드를 추가:

- `layouts/_partials/extend_head.html` — 전역 CSS 전체 (타이포그래피, TOC, 홈 히어로, 사이드바 등)
- `layouts/_partials/extend_post_content.html` — 포스트 본문 하단 JS (읽기 진행 바 스크립트, 맨 위로 버튼)

훅으로 불가능한 부분은 테마 파일을 복사해 오버라이드했으므로, PaperMod 업데이트 시 원본과 diff하여 다시 맞춰야 함:

- `layouts/baseof.html` — 사이드바 레이아웃(`.site-layout`) 삽입, `.Language.Direction` 사용
- `layouts/rss.xml`, `layouts/_partials/templates/opengraph.html` — `site.Language.Locale` 사용
- `layouts/list.html`, `layouts/archives.html`, `layouts/index.json` — 섹션 `_index.md`를 포스트·태그·아카이브·검색 목록에 포함

`Direction`/`Locale`은 Hugo v0.158+에서 폐기 예정된 `LanguageDirection`/`LanguageCode`를 대체한 것이므로 되돌리지 않음. CI는 Hugo `latest`를 사용하므로 로컬 버전과 다를 수 있음.

테마 변수(`--primary`, `--border`, `--theme`, `--code-bg`)를 통해 다크/라이트 모드가 자동 대응됨.
`disableScrollToTop = true`로 테마 내장 버튼을 비활성화하고, `extend_post_content.html`의 커스텀 버튼으로 대체.

### 왼쪽 사이드바 메뉴

`layouts/_partials/sidebar.html`이 `hugo.toml`의 `[[menu.sidebar]]`를 재귀 렌더링한다 (상단 메뉴는 별도의 `[[menu.main]]`). 메뉴 항목을 추가·변경할 때는 다음을 함께 맞춤:

1. `docs/MENU.md` — 메뉴 구조의 기준 문서
2. `hugo.toml` — `identifier`, `parent`(상위 항목의 identifier), `url`, `weight`
3. `content/<url 경로>/_index.md` — 해당 섹션 페이지 (`title`, `description`)
4. 최상위 항목이면 `sidebar.html`의 identifier별 아이콘 분기 (없으면 기본 아이콘)

현재 위치 강조와 펼침은 메뉴 URL과 페이지 URL의 접두사 일치로 결정되므로, 하위 페이지는 상위 메뉴 URL 아래에 둠.
사이드바 섹션은 `content/posts/<섹션>/_index.md`에 두고, 기존 `/posts/` 밖 URL은 front matter의 `aliases`로 유지.

### Velog 배포 파이프라인

Velog는 공식 API가 없어 `https://v3.velog.io/graphql` 비공식 GraphQL을 사용.
인증은 `VELOG_REFRESH_TOKEN`이 있으면 `refresh_token` 쿠키로 매번 액세스 토큰을 새로 발급받고, 없을 때만 `VELOG_ACCESS_TOKEN`을 그대로 사용함. 액세스 토큰은 수명이 짧아 직접 사용 시 곧 만료됨.

```
content/posts/**/*.md 중 변경분 (changed_posts.txt, velog: true이고 draft가 아닌 것)
  → scripts/publish-velog.js
      → gray-matter로 front matter 파싱
      → access_token 확보 (VELOG_ACCESS_TOKEN 또는 refreshToken mutation)
      → data/velog-index.json 조회
          없음 → writePost mutation (신규, id 저장)
          있음 → editPost mutation  (수정, id는 input 안에 포함 — 빈 응답이 오므로 본문 재조회로 반영 검증)
      → data/velog-index.json에 slug → postId(UUID) 저장 (신규 글마다 즉시 저장)
```

주의점:

- 일반 포스트 slug는 파일명이고, 섹션 `_index.md`는 `section-`과 상위 디렉터리 경로를 결합한 slug를 사용한다. 일반 포스트에서 동일한 파일명을 여러 디렉터리에 두면 여전히 충돌함
- 신규 글의 id는 글마다 `data/velog-index.json`에 저장하며, 워크플로는 중간 실패 시에도 해당 파일을 커밋함
- 본문은 마크다운 원문 그대로 전송되어 Hugo 숏코드가 렌더링되지 않음
- 파일을 삭제해도 Velog 글은 삭제되지 않음

GitHub Secrets (토큰은 둘 중 하나 필수, Velog 로그인 후 브라우저 쿠키에서 추출):
- `VELOG_REFRESH_TOKEN` — `refresh_token` 쿠키, 장기 만료
- `VELOG_ACCESS_TOKEN` — `access_token` 쿠키, refresh token이 없을 때만 사용
- `VELOG_USERNAME` — (선택) 성공 로그 URL 출력용

## 포스트 Front Matter

아키타입(`archetypes/default.md`)은 TOML(`+++`) 형식이고 `draft = true`가 기본값이며 `velog` 항목이 없음. 기존 포스트는 모두 YAML(`---`)을 사용. 파일명은 영문 소문자·하이픈 형식.

새 포스트 작성 절차는 `.agents/skills/generate-post/SKILL.md` 참고 — `velog: true` 여부는 사용자에게 확인.

```yaml
---
title: "포스트 제목"
date: 2026-06-15T10:00:00+09:00
draft: false
tags: ["tag1", "tag2"]
velog: true    # 생략하거나 false이면 Velog 배포 건너뜀
---
```

## 사이트 설정 (`hugo.toml`)

- `baseURL`: `https://anabasis.github.io`
- 활성 테마: `PaperMod` (대안 테마는 주석 처리됨 — stack, coder, LoveIt 등)
- 홈 출력 포맷: `HTML, RSS, JSON` (JSON은 Fuse.js 클라이언트 검색에 필요)
