# nexrender-asset-fix

A [Claude Code](https://claude.com/claude-code) skill that helps fix the asset unlinking problem in [nexrender](https://github.com/inlife/nexrender).

## What This Skill Does

When nexrender copies an AEP (After Effects Project) to a temp directory, all asset links break — resulting in missing footage and silent audio in rendered videos. This skill provides a proven, reliable solution using direct folder scanning and `importFile`, completely bypassing AE's broken relinking mechanism.

## Installation

Copy `SKILL.md` into your Claude Code project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
cp SKILL.md .claude/skills/
```

## Usage

In Claude Code, invoke the skill with:

```
/nexrender-asset-fix
/nexrender-asset-fix audio
/nexrender-asset-fix footage
```

| Argument | Description |
|----------|-------------|
| `audio` | Fix background music unlinking |
| `footage` | Fix image/video asset unlinking |
| *(none)* | Full check for all asset types |

## Key Takeaways

- **Do NOT use** `item.replace(file)` or `footageMissing` — they are unreliable in headless mode
- **Do use** `app.project.importFile(ImportOptions)` — the most stable AE API for this purpose
- Always set `continueOnMissing: true` in your nexrender template
- Prefer WAV over MP3 to avoid aerender audio distortion

---

# nexrender-asset-fix

一個 [Claude Code](https://claude.com/claude-code) 技能，用來修復 [nexrender](https://github.com/inlife/nexrender) 的素材斷連問題。

## 這個技能做什麼

當 nexrender 將 AEP（After Effects 專案）複製到暫存目錄後，所有素材連結都會斷開，導致渲染出的影片沒有音樂、素材缺失。此技能提供一個經過驗證的可靠方案，透過直接掃描資料夾並使用 `importFile`，完全繞過 AE 有問題的素材重連機制。

## 安裝方式

將 `SKILL.md` 複製到你的 Claude Code 專案的 `.claude/skills/` 目錄：

```bash
mkdir -p .claude/skills
cp SKILL.md .claude/skills/
```

## 使用方式

在 Claude Code 中呼叫此技能：

```
/nexrender-asset-fix
/nexrender-asset-fix audio
/nexrender-asset-fix footage
```

| 參數 | 說明 |
|------|------|
| `audio` | 修復背景音樂斷連 |
| `footage` | 修復圖片／影片素材斷連 |
| *（無參數）* | 完整檢查所有素材類型 |

## 重點摘要

- **不要使用** `item.replace(file)` 或 `footageMissing` — 在 headless 模式下不可靠
- **請使用** `app.project.importFile(ImportOptions)` — 最穩定的 AE API
- nexrender template 務必設定 `continueOnMissing: true`
- 優先使用 WAV 格式，避免 aerender 對 MP3 的音訊失真問題
