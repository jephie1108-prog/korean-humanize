# korean-humanize

**처음부터 한눈에 읽히는 한국어 AI 답변을 만드는 스킬.**

AI와 채팅으로 일하다 보면, 질문에 대한 답변을 생성할 때 결론을 맨 뒤에 숨기거나, 짧은 질문에도 불필요한 소제목과 불릿을 잔뜩 붙입니다. 그리고 한국어 화자라면 사용하지 않을 단어 조합을 사용하기도 하죠.
이로 인해 문법적으로 틀린 부분이나 어색한 부분이 없음에도 불구하고 AI의 답변을 이해하지 못하는 상황이 발생합니다.

이 스킬은 AI의 답변을 사람이 이해할 수 있는 형식으로 윤문해, 몇 번씩 읽어보고 해석하지 않고도 AI의 답변을 바로 이해하거나 다음 결정을 내릴 수 있게 만드는 데 집중합니다.

---

## 적용 대상

### 적합한 상황
- **AI 채팅 업무**: 자료 요약, 선택지 비교, 원인 분석, 작업 보고처럼 빠르게 읽고 판단해야 하는 답변
- **윤문 재요청 생략**: AI 답변을 받은 뒤 매번 “자연스럽게 고쳐 줘”라고 다시 시키지 않으려는 경우
- **업무 초안 정리**: 이미 써 둔 글의 사실·수치·원래 뜻은 지키면서 군더더기만 덜어내는 작업

### 적합하지 않은 상황
- **서사·연출 중심 글**: 블로그 에세이, 소설, 유튜브 대본, 탐사보도 등 여운과 호흡이 중요한 글 (핵심 위주로 압축해 글의 분위기가 사라짐)
- **순우리말 번역**: API, 캐시, 파이프라인, 퍼널, 리텐션 같은 실무 외래어까지 모두 우리말로 바꾸려는 작업

---

## 스킬 적용 전후 비교

AI 문장 원본: 토큰 만료 시간 비교 기준을 UTC로 통일했고, 로컬 환경의 만료 경계 테스트는 통과했다. 운영 서버의 기존 발급 토큰 갱신 동작은 아직 확인하지 않았다.

**적용 전**
> 먼저 로그인 API 로그를 확인해 보았습니다. 이어서 토큰 갱신 로직을 살펴본 결과, 만료 시간 비교 시 타임존 불일치 이슈가 확인되었습니다. 이에 따라 비교 기준을 UTC로 통일하는 수정을 진행하였습니다. 이를 통해 로그인 풀림 현상이 안전하게 해결되었으며, 향후 유사한 문제가 재발하지 않을 것으로 기대됩니다.

**적용 후**
> 로그인 풀림 원인은 토큰 만료 시간을 비교할 때 서버 로컬 시간과 UTC가 섞여 있었기 때문입니다. 비교 기준을 UTC로 통일해 수정했습니다.
>
> - 확인한 것: 로컬 환경에서 만료 경계 테스트 통과
> - 아직 확인하지 못한 것: 운영 서버의 기존 발급 토큰이 갱신될 때의 동작 (배포 직후 로그 확인 필요)

결론이 맨 앞으로 오고, 직접 확인한 내용과 아직 확인하지 못한 내용이 분명하게 나뉩니다.

---

## 설치 및 사용법

쓰는 방식은 두 가지입니다. 평소에는 **1번(상시 적용)**을 추천합니다.

### 1. 상시 적용 (추천)

#### 웹 채팅 AI (ChatGPT · Claude · Gemini)
1. [SKILL.md](SKILL.md)를 열고 맨 위 `---` 사이의 설정을 제외한 본문을 전부 복사합니다.
2. 쓰는 서비스의 지침 칸에 붙여 넣고 저장합니다.
   - **ChatGPT**: 프로젝트 → `지침(Instructions)`
   - **Claude**: 프로젝트 → `프로젝트 지침` (또는 설정 → `스타일`)
   - **Gemini**: `Gem` → `지침`

#### Claude Code
아래 명령을 터미널에 실행하면 모든 세션에 자동 적용됩니다. 이후에는 `git pull`만 하면 최신 버전이 바로 반영됩니다.

- **macOS · Linux**
```bash
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/rules" && git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize" && ln -sf "$HOME/.agents/skills/korean-humanize/SKILL.md" "$HOME/.claude/rules/korean-humanize.md"
```

- **Windows (PowerShell)** (관리자 권한 불필요)
```powershell
git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME\.agents\skills\korean-humanize"; New-Item -ItemType Directory -Force "$HOME\.claude" | Out-Null; Add-Content "$HOME\.claude\CLAUDE.md" "`n@~/.agents/skills/korean-humanize/SKILL.md"
```

#### Codex · Cursor
- **Codex 앱·웹(클라우드)**: 스킬을 설치한 뒤 `설정 → 개인 설정 → 맞춤 지침 → Codex`에 아래 두 줄을 추가합니다.
  ```text
  모든 한국어 답변에 korean-humanize 스킬을 기본으로 적용한다.
  사용자가 별도로 호출하지 않아도 항상 적용한다.
  ```
- **Codex CLI**: `~/.codex/AGENTS.md`에 [SKILL.md](SKILL.md) 본문을 붙여 넣습니다.
- **Cursor**: `.cursor/rules` 폴더에 규칙 파일로 추가합니다.

### 2. 필요 시 수동 윤문

이미 써 둔 글을 붙여 넣고 다듬고 싶을 때 씁니다. 원문의 사실, 수치, 기한, 조건은 바꾸지 않습니다.

- **설치 없이 쓰기**: 채팅창에 [SKILL.md](SKILL.md) 파일을 첨부하고 “첨부한 지침대로 아래 글을 다듬어 줘”라고 요청합니다.
- **Codex 스킬로 쓰기**: 아래 명령으로 설치한 뒤 새 세션에서 `$korean-humanize`를 입력하고 원문을 붙여 넣습니다.

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize"
```

---

## 업데이트

터미널로 설치한 경우 아래 명령을 실행합니다.

```bash
git -C "$HOME/.agents/skills/korean-humanize" pull --ff-only
```

웹 채팅 AI나 `AGENTS.md`에 본문을 직접 복사해 둔 경우에는 바뀐 [SKILL.md](SKILL.md) 본문을 다시 붙여 넣으세요.

---

## 피드백 및 개선

답답했던 AI 답변이나 개선 아이디어가 있으면 [변경 기록](CHANGELOG.md)을 먼저 확인한 뒤 GitHub Issues의 ‘윤문 피드백’에 올려 주세요. 개인 정보와 업무상 비밀은 지우고 올려야 합니다.

직접 수정해 PR을 올릴 때는 아래 네 가지만 확인해 주세요.

- 짧은 질문에 불필요한 소제목·불릿·인사말 없이 바로 답이 나오나요?
- 직접 확인한 사실과 추정한 내용이 섞이지 않나요?
- 실무에서 원래 쓰는 영어 단어(API, 캐시, 퍼널 등)를 억지로 번역하지 않나요?
- 기존 글을 다듬을 때 원문의 사실·수치·기한·조건이 그대로 남아 있나요?
