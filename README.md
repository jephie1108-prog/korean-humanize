# korean-humanize

**처음부터 한눈에 읽히는 한국어 AI 답변을 만드는 스킬.**

AI는 답을 쓸 때 결론을 맨 뒤에 숨기고, 짧은 질문에도 불필요한 소제목과 불릿을 잔뜩 붙입니다. 한국어 화자라면 쓰지 않을 어색한 단어 조합도 자주 섞습니다. 문법은 틀리지 않았는데도 무슨 말인지 한 번에 들어오지 않아 몇 번씩 다시 읽게 됩니다.

이 스킬은 AI가 처음 답을 쓸 때부터 결론을 앞에 두고 군더더기를 빼도록 기준을 잡습니다. 답을 받은 뒤 다시 해석하거나 고쳐 달라고 시키지 않고 바로 다음 결정을 내릴 수 있게 만듭니다.

---

## 적용 대상

### 적합한 상황
- **AI 채팅 업무**: 자료 요약, 선택지 비교, 원인 분석, 작업 보고처럼 빠르게 읽고 판단해야 하는 답변
- **윤문 재요청 생략**: AI 답변을 받은 뒤 매번 "자연스럽게 고쳐 줘"라고 다시 시키기 싫을 때
- **업무 초안 정리**: 이미 써 둔 글의 사실·수치·원래 뜻은 지키면서 군더더기만 덜어내는 작업

### 적합하지 않은 상황
- **서사·연출 중심 글**: 블로그 에세이, 소설, 유튜브 대본, 탐사보도처럼 여운과 호흡이 중요한 글 (핵심 위주로 압축해 글의 분위기가 사라짐)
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

평소에는 **1. 상시 적용**을 추천합니다. 이미 써 둔 글만 가끔 다듬고 싶으면 **2. 필요할 때만 수동 윤문**을 쓰세요.

### 1. 상시 적용 (추천)

CLI 도구는 `~/.agents/skills/` 폴더에 스킬을 내려받기만 하면 AI가 필요하다고 판단할 때만 불러옵니다. 매 세션 자동으로 적용하려면 각 도구가 세션 시작 때 읽는 규칙 파일에 연결해야 합니다. 모든 CLI 도구가 `$HOME/.agents/skills/korean-humanize` 한 폴더를 공유하므로, 여러 도구를 함께 써도 `git pull` 한 번으로 동시에 업데이트됩니다.

| 도구 | 모든 세션 자동 적용 방식 | `git pull` 자동 반영 |
|---|---|---|
| 웹 채팅 AI | 서비스별 지침 칸에 본문 붙여넣기 | 불가 (수동 재복사) |
| Claude Code | `~/.claude/rules/` 링크 (Windows는 `CLAUDE.md` 참조) | 가능 |
| Antigravity | `~/.gemini/config/rules/`에 `always_on` 규칙으로 연결 | 가능 |
| Codex CLI | `${CODEX_HOME:-~/.codex}/AGENTS.md`에 스킬 호출 지침 또는 본문 추가 | 방식에 따라 다름 |
| Cursor | `Settings → Rules → User Rules`에 본문 붙여넣기 | 불가 (수동 재복사) |

#### 웹 채팅 AI (ChatGPT · Claude · Gemini)
1. [SKILL.md](SKILL.md)를 열고 맨 위 `---` 사이의 설정을 제외한 본문을 전부 복사합니다.
2. 쓰는 서비스의 지침 칸에 붙여 넣고 저장합니다.
   - **ChatGPT**: 프로젝트 → `지침(Instructions)`
   - **Claude**: 프로젝트 → `프로젝트 지침` (또는 설정 → `스타일`)
   - **Gemini**: `Gem` → `지침`

#### Claude Code
스킬 폴더(`~/.claude/skills/`)가 아니라 규칙 폴더(`~/.claude/rules/`)에 연결해야 매 세션 자동 적용됩니다. 이미 저장소를 내려받은 상태에서 다시 실행해도 안전합니다.

**macOS · Linux**
```bash
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/rules" &&
if [ -d "$HOME/.agents/skills/korean-humanize/.git" ]; then
  git -C "$HOME/.agents/skills/korean-humanize" pull --ff-only
else
  git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize"
fi &&
ln -sf "$HOME/.agents/skills/korean-humanize/SKILL.md" "$HOME/.claude/rules/korean-humanize.md"
```

**Windows (PowerShell)** (관리자 권한 불필요)
```powershell
$repo = "$HOME\.agents\skills\korean-humanize"
$claudeDir = "$HOME\.claude"
$claudeMd = "$claudeDir\CLAUDE.md"
$line = "@~/.agents/skills/korean-humanize/SKILL.md"

New-Item -ItemType Directory -Force "$HOME\.agents\skills", $claudeDir | Out-Null
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only } else { git clone https://github.com/jephie1108-prog/korean-humanize.git $repo }
if ($LASTEXITCODE -eq 0 -and (!(Test-Path $claudeMd) -or !(Select-String -Path $claudeMd -SimpleMatch $line -Quiet))) {
  Add-Content -Path $claudeMd -Value "`n$line" -Encoding UTF8
}
```

- **적용 확인**: 새 세션에서 `/memory` 또는 `/context`를 입력해 `korean-humanize.md`(Windows는 `CLAUDE.md`와 불러온 `SKILL.md`)가 목록에 뜨는지 확인합니다.
- `CLAUDE_CONFIG_DIR` 환경변수를 따로 지정했다면 `$HOME/.claude` 대신 그 경로를 쓰세요.

#### Antigravity (`agy` CLI · App · IDE)
Antigravity는 `~/.gemini/config/rules/` 안의 규칙 파일에 `trigger: always_on` 설정이 있어야 매 세션 자동 적용합니다. [SKILL.md](SKILL.md)에는 `trigger` 항목이 없어 파일을 그대로 링크하면 무시됩니다. 아래처럼 `@[이름](경로)` 구문으로 연결하면 `trigger: always_on`을 유지하면서 `git pull` 내용도 바로 반영됩니다.

**macOS · Linux**
```bash
rule="$HOME/.gemini/config/rules/korean-humanize.md"
mkdir -p "$HOME/.agents/skills" "$HOME/.gemini/config/rules" &&
if [ -d "$HOME/.agents/skills/korean-humanize/.git" ]; then
  git -C "$HOME/.agents/skills/korean-humanize" pull --ff-only
else
  git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize"
fi &&
if [ -L "$rule" ]; then rm -f "$rule"; fi &&
cat <<'EOF' > "$rule"
---
trigger: always_on
description: "처음부터 한눈에 읽히는 한국어 AI 답변 기준"
---
@[korean-humanize](~/.agents/skills/korean-humanize/SKILL.md)
EOF
```

**Windows (PowerShell)**
```powershell
$repo = "$HOME\.agents\skills\korean-humanize"
$rulesDir = "$HOME\.gemini\config\rules"
$rule = Join-Path $rulesDir "korean-humanize.md"

New-Item -ItemType Directory -Force "$HOME\.agents\skills", $rulesDir | Out-Null
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only } else { git clone https://github.com/jephie1108-prog/korean-humanize.git $repo }
if ($LASTEXITCODE -eq 0) {
  $existing = Get-Item -LiteralPath $rule -Force -ErrorAction SilentlyContinue
  if ($existing -and (($existing.Attributes -band [IO.FileAttributes]::ReparsePoint) -or $existing.LinkType)) {
    Remove-Item -LiteralPath $rule -Force
  }
@"
---
trigger: always_on
description: "처음부터 한눈에 읽히는 한국어 AI 답변 기준"
---
@[korean-humanize](~/.agents/skills/korean-humanize/SKILL.md)
"@ | Set-Content -Path $rule -Encoding UTF8
}
```

- **적용 확인**: CLI, App, IDE 모두 같은 경로를 읽으며 재시작 없이 다음 메시지부터 반영됩니다. Antigravity App에서는 `Settings → Projects → Customizations`에서, CLI에서는 새 세션에 "현재 적용 중인 규칙 목록을 알려줘"라고 물어 확인합니다.

#### Codex (CLI · 앱 · 웹)

**Codex CLI**는 상황에 따라 아래 두 방식 중 하나를 고릅니다. `CODEX_HOME` 환경변수를 따로 지정했다면 `~/.codex` 대신 그 폴더를 씁니다.
- **스킬 연결 방식 (추천)**: 프로젝트 `AGENTS.md`가 크거나 `git pull` 자동 반영을 원할 때 씁니다. 지침 용량 한도(기본 32 KiB)를 거의 쓰지 않습니다. 다만 매 세션 AI가 스킬을 불러오는 방식이라 아주 짧은 질문에서는 간혹 건너뛸 수 있습니다.
- **본문 직접 붙여넣기**: 매 턴 빠짐없이 적용돼야 할 때 씁니다. `${CODEX_HOME:-~/.codex}/AGENTS.md`(Windows 기본: `%USERPROFILE%\.codex\AGENTS.md`, `CODEX_HOME` 지정 시 `%CODEX_HOME%\AGENTS.md`)에 [SKILL.md](SKILL.md) 본문(맨 위 `---` 설정 제외)을 붙여 넣습니다. 본문이 약 14.4 KiB로 기본 한도(전체 `AGENTS.md` 합산 32 KiB)의 절반 가까이를 차지하므로, 프로젝트 `AGENTS.md`가 크다면 같은 폴더의 `config.toml`에 `project_doc_max_bytes = 65536`을 추가하세요.

**스킬 연결 방식 (macOS · Linux)**
```bash
codex_dir="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$HOME/.agents/skills" "$codex_dir" &&
if [ -d "$HOME/.agents/skills/korean-humanize/.git" ]; then
  git -C "$HOME/.agents/skills/korean-humanize" pull --ff-only
else
  git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize"
fi &&
if ! grep -Fq "korean-humanize 스킬을 기본으로 적용한다." "$codex_dir/AGENTS.md" 2>/dev/null; then
  cat <<'EOF' >> "$codex_dir/AGENTS.md"

모든 한국어 답변에 korean-humanize 스킬을 기본으로 적용한다.
사용자가 별도로 호출하지 않아도 항상 적용한다.
EOF
fi
```

**스킬 연결 방식 (Windows PowerShell)**
```powershell
$repo = "$HOME\.agents\skills\korean-humanize"
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
$agentsMd = Join-Path $codexDir "AGENTS.md"
$marker = "korean-humanize 스킬을 기본으로 적용한다."

New-Item -ItemType Directory -Force "$HOME\.agents\skills", $codexDir | Out-Null
if (Test-Path "$repo\.git") { git -C $repo pull --ff-only } else { git clone https://github.com/jephie1108-prog/korean-humanize.git $repo }
if ($LASTEXITCODE -eq 0 -and (!(Test-Path $agentsMd) -or !(Select-String -Path $agentsMd -SimpleMatch $marker -Quiet))) {
  Add-Content -Path $agentsMd -Value "`n모든 한국어 답변에 korean-humanize 스킬을 기본으로 적용한다.`n사용자가 별도로 호출하지 않아도 항상 적용한다." -Encoding UTF8
}
```

- **주의**: `${CODEX_HOME:-~/.codex}/AGENTS.override.md` 파일이 있으면 Codex CLI는 같은 폴더의 `AGENTS.md`를 읽지 않습니다. 또 `AGENTS.md`를 수정한 뒤에는 새 세션을 시작해야 반영됩니다.
- **적용 확인**: 새 세션에서 "현재 불러온 지침 파일 목록을 알려줘"라고 물어 `${CODEX_HOME:-~/.codex}/AGENTS.md`가 포함됐는지 확인합니다.

**Codex 앱 · 웹(클라우드)**은 스킬을 설치한 뒤 `설정 → 개인 설정 → 맞춤 지침 → Codex`에 아래 두 줄을 추가합니다.
```text
모든 한국어 답변에 korean-humanize 스킬을 기본으로 적용한다.
사용자가 별도로 호출하지 않아도 항상 적용한다.
```

#### Cursor
- **모든 프로젝트에 자동 적용**: `Settings → Rules → User Rules`에 [SKILL.md](SKILL.md) 본문(맨 위 `---` 설정 제외)을 붙여 넣습니다.
- **특정 프로젝트에만 적용**: `.cursor/rules/korean-humanize.mdc` 파일을 만들고 맨 위에 아래 설정을 넣은 뒤 [SKILL.md](SKILL.md) 본문을 붙여 넣습니다. 확장자가 `.mdc`이고 `alwaysApply: true`가 있어야 매 세션 자동 적용됩니다.

```markdown
---
alwaysApply: true
---
```

### 2. 필요할 때만 수동 윤문

이미 써 둔 글을 붙여 넣고 다듬고 싶을 때 씁니다. 원문의 사실, 수치, 기한, 조건은 바꾸지 않습니다.

- **설치 없이 쓰기**: 채팅창에 [SKILL.md](SKILL.md) 파일을 첨부하고 "첨부한 지침대로 아래 글을 다듬어 줘"라고 요청합니다.
- **CLI에서 스킬로 호출하기**: 위 상시 적용 명령을 실행하지 않았다면 먼저 스킬을 내려받습니다.

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/jephie1108-prog/korean-humanize.git "$HOME/.agents/skills/korean-humanize"
```

내려받은 뒤 새 세션에서 아래처럼 호출합니다.
- **Codex CLI**: `$korean-humanize`를 입력하고 원문을 붙여 넣습니다.
- **Antigravity CLI**: `/skills`에서 `korean-humanize`가 보이는지 확인한 뒤 윤문을 요청합니다.

---

## 업데이트

터미널로 내려받았다면 아래 명령만 실행하면 됩니다. Claude Code, Antigravity, Codex CLI(스킬 연결 방식)는 별도 복사 없이 최신 버전이 반영됩니다.

```bash
git -C "$HOME/.agents/skills/korean-humanize" pull --ff-only
```

웹 채팅 AI, Cursor, Codex CLI(본문 직접 붙여넣기)는 바뀐 [SKILL.md](SKILL.md) 본문을 다시 붙여 넣으세요.

---

## 상시 적용 해제

소설·에세이처럼 이 기준이 맞지 않는 작업을 오래 하거나 사용을 중단할 때는 도구별 연결만 지우면 됩니다.

- **Claude Code**: macOS·Linux는 `rm -f "$HOME/.claude/rules/korean-humanize.md"` 실행, Windows는 `~/.claude/CLAUDE.md`에서 `@~/.agents/skills/korean-humanize/SKILL.md` 줄 삭제
- **Antigravity**: macOS·Linux는 `rm -f "$HOME/.gemini/config/rules/korean-humanize.md"` 실행, Windows는 `%USERPROFILE%\.gemini\config\rules\korean-humanize.md` 삭제
- **Codex CLI**: `${CODEX_HOME:-~/.codex}/AGENTS.md`(Windows 기본 `%USERPROFILE%\.codex\AGENTS.md`, `CODEX_HOME` 지정 시 `%CODEX_HOME%\AGENTS.md`)에서 추가한 내용 삭제
- **내려받은 저장소까지 완전 삭제**: `rm -rf "$HOME/.agents/skills/korean-humanize"` (Windows는 `%USERPROFILE%\.agents\skills\korean-humanize` 폴더 삭제)

---

## 피드백 및 개선

답답했던 AI 답변이나 개선 아이디어가 있으면 [변경 기록](CHANGELOG.md)을 먼저 확인한 뒤 GitHub Issues의 '윤문 피드백'에 올려 주세요. 개인 정보와 업무상 비밀은 지우고 올려야 합니다.

직접 수정해 PR을 올릴 때는 다음 기준을 지켰는지 확인해 주세요.

- 짧은 질문에 불필요한 소제목·불릿·인사말 없이 바로 답이 나오나요?
- 직접 확인한 사실과 추정한 내용이 섞이지 않나요?
- 실무에서 원래 쓰는 영어 단어(API, 캐시, 퍼널 등)를 억지로 번역하지 않나요?
- 기존 글을 다듬을 때 원문의 사실·수치·기한·조건이 그대로 남아 있나요?
