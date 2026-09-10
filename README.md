# Hogo 실행

**Fast Render 비활성화 (변경 즉시 반영)** :

```bash
hugo server -D --disableFastRender
```

## 프로젝트 디렉터리 구조

```tree
.
├─ .git # Git 버전 관리 디렉터리
├─ .github # GitHub 워크플로우 설정 파일
├─ .gitignore # Git 추적 제외 대상 파일 목록
├─ .gitmodules # Git 서브모듈 설정
├─ .hugo_build.lock # Hugo 빌드 락 파일
├─ AGENTS.md # 에이전트 동작 규칙 및 지침
├─ CLAUDE.md # Claude 개발 가이드
├─ README.md # 프로젝트 설명 및 빌드 안내
├─ archetypes/ # 신규 콘텐츠 생성용 프론트매터 템플릿
├─ content/ # 블로그 포스트 및 페이지 마크다운 소스
├─ data/ # 템플릿 렌더링에 사용되는 데이터 파일 (JSON, YAML)
├─ hugo.toml # Hugo 사이트 설정 파일
├─ layouts/ # 테마 레이아웃 오버라이드 및 HTML 템플릿
├─ package.json # Node.js 의존성 및 스크립트 관리 파일
├─ pnpm-lock.yaml # 의존성 고정을 위한 pnpm 락 파일
├─ public/ # 정적 빌드 결과물 산출 폴더 (Git 제외)
├─ scripts/ # 배포 및 배포 자동화 지원 스크립트
├─ themes/ # Hugo 테마 파일 (PaperMod) 및 원본 폴더
```

## VLOG

- VELOG_ACCESS_TOKEN : Cookie(access_token)
- VELOG_REFRESH_TOKEN : Cookie(refresh_token)
- VELOG_USERNAME : Cookie(사용자계정) 예 : anabasis