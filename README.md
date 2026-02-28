# Claude Code AI Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/gaebalai/cc-ai-toolkit)](https://github.com/gaebalai/cc-ai-toolkit/stargazers)

## 概要

CC AI Toolkit은 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)를 활용한 개발 지원 툴킷입니다.

Figma 디자인으로부터 UI 컴포넌트를 구현하거나, 디자인 토큰을 코드에 동기화하는 작업을 Claude Code의 Skills(커스텀 커맨드)로 정의하고 공유합니다. 반복적으로 발생하는 디자인 → 구현 워크플로를 자동화하여 개발자의 생산성을 향상시키는 것을 목표로 합니다.

## 구성

```
ai-toolkit/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── config.yml
│   └── pull_request_template.md
├── claude/
│   └── skills/                     # Claude Code Skills
│       ├── figma-to-code.md        # Figma 디자인 → UI 컴포넌트 구현
│       └── sync-design-tokens.md   # Figma 디자인 토큰 → Tailwind CSS 동기화
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Claude Code Skills

### `/figma-to-code` - Figma 디자인에서 UI 구현

Figma 디자인을 기반으로 UI 컴포넌트의 요구사항을 정의하고, 구현을 지원하는 스킬입니다.

**주요 기능:**
- Figma MCP를 통해 디자인 정보를 자동으로 가져오기
- 기존 컴포넌트 재사용 여부 판단 (fileKey + node-id 기준으로 고유 식별)
- 컴포넌트 트리 생성 및 Plan 모드 기반 승인 프로세스
- 신규 컴포넌트만 상세 조회하여 컨텍스트 최소화

**기술 스택:** React / Next.js, Tailwind CSS, TypeScript, Figma MCP

### `/sync-design-tokens` - 디자인 토큰 동기화

Figma에서 정의된 디자인 토큰(Variables)을 Tailwind CSS로 동기화하는 스킬입니다.

**주요 기능:**
- Figma Variables JSON → CSS 변수(HSL 형식) 변환
- Tailwind config에 자동 통합
- Typography 데이터 MCP 기반 자동 동기화
- 변경분 감지 기반 최소 업데이트

## 설치 방법

### 리포지토리 클론

```bash
git clone https://github.com/gaebalai/cc-ai-toolkit.git
cd cc-ai-toolkit
```

### Skills 사용 방법

프로젝트의 `.claude/commands/`경로에 스킬 파일을 복사하거나 심볼릭 링크를 생성하세요.

```bash
# 예: 심볼릭 링크로 배치
ln -s /path/to/cc-ai-toolkit/claude/skills/figma-to-code.md .claude/commands/figma-to-code.md
ln -s /path/to/cc-ai-toolkit/claude/skills/sync-design-tokens.md .claude/commands/sync-design-tokens.md
```

스킬 파일 내 플레이스홀더는 프로젝트 환경에 맞게 수정해야 합니다.

| 플레이스홀더            | 설명           |
| ----------------- | ------------ |
| `React / Next.js` | 사용하는 프레임워크   |
| `Tailwind CSS`    | 사용하는 CSS 솔루션 |
| `TypeScript`      | 사용하는 언어      |

### 사전 요구사항

- [Figma Desktop](https://www.figma.com/downloads/) 설치 및 실행
- [Figma MCP](https://www.figma.com/community/plugin/figma-mcp) 설정 완료
- [Export/Import Variables](https://www.figma.com/community/plugin/1256972111705530093/export-import-variables) 플러그인 설치 (sync-design-tokens용)

## 기여

버그 제보, 기능 제안, Pull Request를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.

## 라이선스

이 프로젝트는  [MIT License](LICENSE)로 공개되어 있습니다.
