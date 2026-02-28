# 기여 가이드

cc-ai-toolkit에 대한 기여에 관심을 가져주셔서 감사합니다.
이 가이드는 기여 방법과 규칙을 설명합니다.

## 환영하는 기여 유형

- **스킬 개선** — 기존 스킬의 정확도 향상, 에러 처리 개선
- **신규 스킬 추가** — Figma 및 Claude Code를 활용한 새로운 워크플로 제안
- **문서 개선** — README 및 주석 수정, 사용 예시 추가
- **버그 제보** — 동작하지 않는 케이스에 대한 Issue 보고

---

## 개발 플로우

### 1. Fork 및 클론

```bash
# 저장소를 Fork 한 뒤
git clone https://github.com/<your-username>/cc-ai-toolkit.git
cd cc-ai-toolkit
```

### 2. 브랜치 생성

브랜치 이름은 프리픽스를 붙여 작성하세요.

| 프리픽스    | 용도             |
| ------- | -------------- |
| `feat/` | 신규 기능·신규 스킬 추가 |
| `fix/`  | 버그 수정          |
| `docs/` | 문서 변경          |

```bash
# 예시
git checkout -b feat/figma-component-audit
git checkout -b fix/sync-design-tokens-hsl
git checkout -b docs/setup-guide
```

### 3. 수정 후 커밋

[Conventional Commits](#conventional-commits-규칙)에 따라 작성합니다.

### 4. Pull Request 생성

`main` 브랜치를 대상으로 PR을 생성하고, [PR 가이드라인](#pr-가이드라인)을 따릅니다.

---

## Conventional Commits 규칙

커밋 메시지는 다음 형식을 따릅니다.

```
type(scope): 변경 내용 설명 (한국어)
```

### type 목록

| type       | 설명             |
| ---------- | -------------- |
| `feat`     | 신규 기능 또는 신규 스킬 |
| `fix`      | 버그 수정          |
| `docs`     | 문서 변경          |
| `refactor` | 기능 변경 없는 코드 정리 |
| `test`     | 테스트 추가/수정      |
| `chore`    | 빌드 및 도구 설정 변경  |

### scope 예시

| scope                | 대상                    |
| -------------------- | --------------------- |
| `figma-to-code`      | figma-to-code 스킬      |
| `sync-design-tokens` | sync-design-tokens 스킬 |
| `docs`               | 문서 전반                 |

### 커밋 예시

```
feat(figma-to-code): 기존 컴포넌트 재사용 판별 로직 추가
fix(sync-design-tokens): HSL 변환 시 소수점 반올림 처리 수정
docs: 셋업 가이드에 심볼릭 링크 예시 추가
chore: .gitignore에 OS 생성 파일 추가
```

---

## 스킬 파일 작성 규칙

### 위치

스킬 파일은 반드시`claude/skills/` 디렉토리에 배치합니다.

```
claude/
└── skills/
    ├── figma-to-code.md
    └── sync-design-tokens.md   ← 여기에 추가
```

### 파일명

kebab-case 형식의 `.md` 파일로 작성합니다.

```
# 좋은 예
figma-component-audit.md
sync-design-tokens.md

# 나쁜 예
FigmaComponentAudit.md
sync_design_tokens.md
```

### Frontmatter

파일 상단에 YAML frontmatter를 작성합니다.

```yaml
---
description: 스킬 개요를 한 줄로 설명
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash]
---
```

| 필드              | 필수 | 설명                            |
| --------------- | -- | ----------------------------- |
| `description`   | 필수 | 스킬 개요 (Claude Code 스킬 목록에 표시) |
| `allowed-tools` | 권장 | 스킬이 사용하는 도구 목록                |

### 플레이스홀더 사용

스킬은 프로젝트 비종속적으로 설계합니다. 프로젝트 고유 경로나 설정은 플레이스홀더를 사용합니다.

**형식:** `{{PLACEHOLDER_NAME}}`

```markdown
# 좋은 예
컴포넌트는 `{{COMPONENT_DIR}}`에 생성하세요.
설정 파일은 `{{PROJECT_ROOT}}/tailwind.config.ts`를 참조하세요.

# 나쁜 예
컴포넌트는 `src/components/ui/`에 생성하세요.
설정 파일은 `/Users/yuta/my-project/tailwind.config.ts`를 참조하세요.
```

**자주 사용하는 플레이스홀더:**

| 플레이스홀더               | 설명           |
| -------------------- | ------------ |
| `{{PROJECT_ROOT}}`   | 프로젝트 루트 디렉토리 |
| `{{COMPONENT_DIR}}`  | 컴포넌트 디렉토리    |
| `{{STYLES_DIR}}`     | 스타일 파일 디렉토리  |
| `{{FIGMA_FILE_KEY}}` | Figma 파일 식별자 |

---

## PR 가이드라인

- **변경 범위 최소화** — 1개의 PR에는 1개의 기능/스킬만 포함
- **명확한 설명 작성** — 변경 배경, 목적, 검증 방법 작성
- **Issue 참조** — `Closes #123`, `Refs #456` 형식 사용

### PR 설명 템플릿

```markdown
## 변경 내용

<!-- 무엇을 변경했는지, 왜 변경했는지 설명하십시오 -->

## 동작 확인

<!-- 변경 사항을 확인한 단계를 기재하십시오 -->

## 관련 Issue

<!-- Closes #123 -->
```

---

## 버그 리포트 작성 가이드

버그 제보 시 다음 정보를 포함하세요.

- 재현 단계
- 기대 동작
- 실제 동작
- OS
- Claude Code 버전
- Node 버전 (해당 시)

정보가 명확할수록 해결 속도가 빨라집니다.

---

## 커뮤니케이션 원칙
- 비판은 코드에, 존중은 사람에게.
- 기술적으로 토론합니다.
- 감정 소모성 논쟁은 지양합니다.
- 문제 제기는 언제나 환영입니다.
