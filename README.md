# Vivaminima · small tools for Claude Code

🇰🇷 **한국어 안내는 아래 ↓ [한국어로 보기](#한국어)**

**Last day: 15% off everything until tonight, Dec 13, 23:59 KST (6:59 AM PST).** [Vivaminima Pro - Everything: $49 → $41.65](https://vivastory4.gumroad.com/l/pro-everything/COMEBACK15?utm_source=github&utm_medium=profile&utm_campaign=comeback15). The code is already on the link.

**AI coding session heavy before you type a word?** Our AI windows re-read **6.5 million tokens** of instructions in 19 days, at every new session and after every compaction. **4.3 million** of it came before the first question (estimate, our own 12 projects, Oct 29 – Nov 16). In one project a single `@import` line loaded 46,816 tokens per session; we halved it and kept all 40 rules.

Measure yours free with [context-file-audit](https://github.com/vivaminima/context-file-audit). All 16 Pro tools in one download: **[Vivaminima Pro - Everything](https://vivastory4.gumroad.com/l/pro-everything?utm_source=github&utm_medium=profile&utm_campaign=pro-everything)** ($49; the 13 sold alone add up to $287).

We run a small company where each department is a Claude Code window. These are the tools we wrote after our own windows broke something: a key left in a ZIP, a skill that never loaded, a note that went missing between windows.

- **Small.** Most are one Python file, standard library only. Nothing to install.
- **Local.** They read your folders and write a report. Only the budget router talks to the network, to the LLM provider you call.
- **Free and MIT** in these repositories. Most have a **Pro edition ($19, one-time)** with more checks and reports, on our store: https://vivastory4.gumroad.com/?utm_source=github&utm_medium=profile&utm_campaign=store

### Install inside Claude Code

One line per tool, no download:

```
/plugin install release-gate --marketplace vivaminima/vivaminima
```

Swap `release-gate` for any tool below. Twelve of the fifteen install this way. The starter kit is a folder you copy; directive-ledger and folder-undo are one Python file you download. On older Claude Code, run `/plugin marketplace add vivaminima/vivaminima` first, then `/plugin` to pick a tool.
## Before you ship or share a folder

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/release-gate"><img src="img/release-gate.png" alt="release-gate"></a><br><b><a href="https://github.com/vivaminima/release-gate">release-gate</a></b> · free<br>A pre-release check for the ZIP or folder you are about to ship: keys, stray files, machine paths, version mismatches.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/release-gate-pro?utm_source=github&utm_medium=profile&utm_campaign=release-gate-pro">Release Gate Pro</a> ($19)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/secret-map"><img src="img/secret-map.png" alt="secret-map"></a><br><b><a href="https://github.com/vivaminima/secret-map">secret-map</a></b> · full version, free (MIT)<br>See where API keys and passwords sit in a folder before you share it. Shows locations, never values.</td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/console-safe"><img src="img/console-safe.png" alt="console-safe"></a><br><b><a href="https://github.com/vivaminima/console-safe">console-safe</a></b> · full version, free (MIT)<br>Run a Python command-line tool under several console encodings and see where it dies.</td><td width="50%" valign="top"><b><a href="https://github.com/vivaminima/release-diff">release-diff</a></b> · full version, free (MIT) · new<br>What changed between two releases: changed files, hashes that no longer match, and a CHANGELOG entry drafted from the difference.</td></tr>
</table>

## Claude Code skills

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/skill-audit-kit"><img src="img/skill-audit-kit.png" alt="skill-audit-kit"></a><br><b><a href="https://github.com/vivaminima/skill-audit-kit">skill-audit-kit</a></b> · free<br>Find out why a Claude skill does not load, does not trigger, or eats your context. Read-only.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/skill-audit-pro?utm_source=github&utm_medium=profile&utm_campaign=skill-audit-pro">Skill Audit Pro</a> ($19)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/skill-install-gate"><img src="img/skill-install-gate.png" alt="skill-install-gate"></a><br><b><a href="https://github.com/vivaminima/skill-install-gate">skill-install-gate</a></b> · free<br>Look at a Claude Code skill before you install it: a check of a temporary copy with one of three verdicts.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/skill-install-gate-pro?utm_source=github&utm_medium=profile&utm_campaign=skill-install-gate-pro">Skill Install Gate Pro</a> ($19)</sub></td></tr>
<tr><td width="50%" valign="top"><b><a href="https://github.com/vivaminima/beginner-readme-section">beginner-readme-section</a></b> · free<br>A Claude Code skill that writes a "New to this? Start here" section at the top of a README.<br><sub>Free only</sub></td></tr>
</table>

## Running several Claude windows

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/inbox-ledger"><img src="img/inbox-ledger.png" alt="inbox-ledger"></a><br><b><a href="https://github.com/vivaminima/inbox-ledger">inbox-ledger</a></b> · free<br>A receipt book for the folder your Claude windows use to pass notes: nothing counted twice, nothing lost.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/inbox-ledger-pro?utm_source=github&utm_medium=profile&utm_campaign=inbox-ledger-pro">Inbox Ledger Pro</a> ($19)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/handoff-check"><img src="img/handoff-check.png" alt="handoff-check"></a><br><b><a href="https://github.com/vivaminima/handoff-check">handoff-check</a></b> · free<br>Checks an agent's "done, I sent it" report against the disk and writes a verification receipt.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/handoff-check-pro?utm_source=github&utm_medium=profile&utm_campaign=handoff-check-pro">Handoff Check Pro</a> ($19)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/checklist-stop"><img src="img/checklist-stop.png" alt="checklist-stop"></a><br><b><a href="https://github.com/vivaminima/checklist-stop">checklist-stop</a></b> · free<br>A Stop hook for Claude Code: the session cannot finish while your Markdown checklist still has an open item.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/checklist-stop-pro?utm_source=github&utm_medium=profile&utm_campaign=checklist-stop-pro">Checklist Stop Pro</a> ($19)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/ai-company-starter-kit"><img src="img/ai-company-starter-kit.png" alt="ai-company-starter-kit"></a><br><b><a href="https://github.com/vivaminima/ai-company-starter-kit">ai-company-starter-kit</a></b> · free<br>A sample company made of folders: each folder is a department, each Claude window works as one.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/ai-company-starter-kit?utm_source=github&utm_medium=profile&utm_campaign=ai-company-starter-kit">AI Company Starter Kit (full edition)</a> ($19)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/directive-ledger"><img src="img/run/directive-ledger.png" alt="directive-ledger"></a><br><b><a href="https://github.com/vivaminima/directive-ledger">directive-ledger</a></b> · free · new<br>An append-only log of what the owner decided. New sessions read one line instead of the whole chat, and any edit to the past is caught.<br><sub>Full system: <a href="https://vivastory4.gumroad.com/l/backlog-os?utm_source=github&utm_medium=profile&utm_campaign=backlog-os">Backlog OS</a> ($39): cards, index, morning brief, session hooks</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/folder-undo"><img src="img/folder-undo.png" alt="folder-undo"></a><br><b><a href="https://github.com/vivaminima/folder-undo">folder-undo</a></b> · free · new<br>Claude Code deleted files and they're not in the Recycle Bin? Keeps a copy right before a command deletes, moves or overwrites them: the part rewind doesn't cover.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/folder-undo-pro?utm_source=github&utm_medium=profile&utm_campaign=folder-undo-pro">Folder Undo Pro</a> ($19): last 10 sessions, history per file, a report</sub></td></tr>
</table>

## Context, cost and decisions

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/context-file-audit"><img src="img/context-file-audit.png" alt="context-file-audit"></a><br><b><a href="https://github.com/vivaminima/context-file-audit">context-file-audit</a></b> · free<br>Measure what your CLAUDE.md and its @imports cost at session start.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/token-audit-kit?utm_source=github&utm_medium=profile&utm_campaign=token-audit-kit">Token Audit Kit</a> ($19) · <a href="https://vivastory4.gumroad.com/l/context-split-planner?utm_source=github&utm_medium=profile&utm_campaign=context-split-planner">Context Split Planner</a> ($19) · both in the <a href="https://vivastory4.gumroad.com/l/context-bundle?utm_source=github&utm_medium=profile&utm_campaign=context-bundle">Context Bundle</a> ($39)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/llm-budget-router-lite"><img src="img/llm-budget-router-lite.png" alt="llm-budget-router-lite"></a><br><b><a href="https://github.com/vivaminima/llm-budget-router-lite">llm-budget-router-lite</a></b> · free<br>Route LLM requests and see what each call costs. One local Python file, standard library only.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/llm-budget-router-pro?utm_source=github&utm_medium=profile&utm_campaign=llm-budget-router-pro">LLM Budget Router Pro</a> ($19)</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/vivaminima/go-no-go-verdict-skill"><img src="img/go-no-go-verdict-skill.png" alt="go-no-go-verdict-skill"></a><br><b><a href="https://github.com/vivaminima/go-no-go-verdict-skill">go-no-go-verdict-skill</a></b> · free<br>Turn one idea into a decision with explicit assumptions and stop conditions. A Claude Code skill and a small checker.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/go-no-go-verdict-pro?utm_source=github&utm_medium=profile&utm_campaign=go-no-go-verdict-pro">Go/No-Go Verdict Pro</a> ($19)</sub></td><td width="50%" valign="top"><a href="https://github.com/vivaminima/context-weigh"><img src="img/context-weigh.png" alt="context-weigh"></a><br><b><a href="https://github.com/vivaminima/context-weigh">context-weigh</a></b> · free<br>See how many tokens Claude re-reads on every reply in one chat, and whether it is getting heavy.<br><sub>Pro: <a href="https://vivastory4.gumroad.com/l/context-fold-kit?utm_source=github&utm_medium=profile&utm_campaign=context-fold-kit">Context Fold Kit</a> ($12)</sub></td></tr>
</table>

## 한국어

**오늘(12월 13일) 밤 11시 59분까지 전 상품 15% 할인이에요.** [Vivaminima Pro 전체 묶음 ₩49,000 → ₩41,650](https://vivastory4.gumroad.com/l/pro-everything-ko/COMEBACK15?utm_source=github&utm_medium=profile&utm_campaign=comeback15&utm_content=ko) 링크에 할인이 이미 들어가 있어요.

**Claude Code 창을 열 때마다, 첫 질문 전에 지침을 너무 많이 읽고 있지 않나요?** 우리 AI 창들은 19일 동안 지침을 **650만 토큰** 다시 읽었어요. 새 창을 열 때마다, 대화를 줄일 때마다요. 그중 **427만 토큰**이 첫 질문 전이었어요(추정, 우리 프로젝트 12개, 10월 29일~11월 16일). 한 프로젝트에서는 `@import` 한 줄이 창마다 46,816 토큰을 불러왔어요. 반으로 줄이고도 규칙 40개를 다 지켰어요.

내 프로젝트는 무료 [context-file-audit](https://github.com/vivaminima/context-file-audit)로 재 보세요.

우리는 부서마다 Claude Code 창 하나를 두는 작은 회사를 운영해요. 여기 도구는 우리 창들이 실제로 일을 망친 뒤에 만든 것들이에요. ZIP에 남은 키, 불러오지 않은 스킬, 창 사이에서 사라진 메모 같은 일이요.

- **작아요.** 대부분 파이썬 파일 하나, 표준 라이브러리만 써요. 따로 깔 것이 없어요.
- **내 PC에서 돌아요.** 폴더를 읽고 보고서를 써요. 네트워크를 쓰는 건 예산 라우터 하나이고, 내가 부르는 LLM 회사로만 가요.
- **무료, MIT 라이선스**예요.

### Claude Code 안에서 설치하기

도구마다 한 줄이면 돼요. 따로 내려받지 않아도 돼요.

```
/plugin install release-gate --marketplace vivaminima/vivaminima
```

`release-gate` 자리에 위 표의 도구 이름을 넣으세요. 15개 중 12개가 이렇게 깔려요. 스타터 키트는 폴더를 복사하고, directive-ledger와 folder-undo는 파이썬 파일 하나를 내려받아요. Claude Code가 옛 판이면 `/plugin marketplace add vivaminima/vivaminima`를 먼저 하고 `/plugin`에서 고르세요.

도구 16종 묶음 한국어 안내: **[Vivaminima Pro 전체 묶음 (한국어 안내)](https://vivastory4.gumroad.com/l/pro-everything-ko?utm_source=github&utm_medium=profile&utm_campaign=pro-everything-ko)**

해외 결제가 안 되는 카드라면 **[그로블에서 국내 카드·간편결제](https://www.groble.im/products/spBX9R)**로 같은 49,000원에 살 수 있어요.

---

Questions or a broken check? Open an issue in the tool's repository.

<p align="center"><sub>© 2026 Vivaminima. All rights reserved.</sub></p>
