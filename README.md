# Team Agent Home (`agent-home`)

團隊共用的 **AI Coding Agent 指揮中心**（相容 **OpenCode**、**Claude Code**、**Antigravity** 等支援 `AGENTS.md` / `CLAUDE.md` 的工具）。

架構設計背景與取捨請見 ADR：[docs/adr/0001-home-repo-pattern.md](docs/adr/0001-home-repo-pattern.md)。

---

## 為什麼要用這個 Repo？

1. **單一維護點（One place for steering & skills）**：團隊規範、跨專案文件與共用 skills 集中管理，不再到每個專案複製貼上 `AGENTS.md` / `CLAUDE.md`。
2. **單一啟動點（One place to run agents）**：從 `agent-home` 啟動 agent，透過相對路徑指標（`../<repo>`）按需讀取各服務程式碼。
3. **跨專案單一 Session 修改 + 個人層隔離**：支援用 `git worktree` 在單一對話中同時修改前後端多個 repo；同時透過被 `.gitignore` 保護的 `personal/` 目錄，讓每位成員保有自己的語言偏好、個人筆記與私人專案索引，**絕不誤推上團隊 Git**。
4. **漸進式揭露（Progressive Disclosure）**：根目錄 `AGENTS.md` 只保留高頻指標，詳細文件與個人專案清單只在觸發條件滿足時才載入，節省 token 與模型注意力。

---

## 團隊成員快速上手（2 步驟）

### Step 1：Clone 到你的開發總目錄下（與其他專案同層）

假設你平常把專案都放在 `~/dev`（或 `~/work`），請把本 repo clone 成同層的 `agent-home` 資料夾，讓 `../<repo>` 相對路徑能直接對齊：

```bash
cd ~/dev   # 或你存放各專案的母目錄
git clone <TEAM_HOME_REPO_URL> agent-home
cd agent-home
```

### Step 2：把下面這段 Onboarding Prompt 貼給你的 Agent

在 `agent-home` 目錄下啟動你慣用的工具（`opencode`、`claude` 或在 Antigravity 開啟目錄），直接貼上以下 Prompt，讓 Agent 自動根據你的電腦環境完成個人化設定：

```text
請幫我完成這個 Home Repo 的個人環境初始化（請嚴格依照以下三階段執行，在確認前不要修改任何檔案）：

【階段 1：環境與目錄盤點（唯讀）】
1. 讀取本目錄的 `AGENTS.md`、`.gitignore` 與 `docs/adr/0001-home-repo-pattern.md` 了解架構規範。
2. 掃描上層母目錄（`..`）底下的所有資料夾：
   - 對照 `AGENTS.md` 的 Team Repositories，列出我本機「已存在」、「缺少」或「資料夾名稱不同」的團隊專案。
   - 找出母目錄中「不在團隊清單內」的其他個人／練習 Git 專案（讀取其 git remote 與主要技術棧標記如 package.json / go.mod / build.gradle / pyproject.toml）。
3. 檢查我本機使用的 AI 工具全域設定目錄（如 `~/.agents/skills`、`~/.claude/skills`、`~/.config/opencode`、`~/.gemini`），確認是否有已安裝的全域 skills 尚未互通（例如 `~/.agents/skills` 有裝但 `~/.claude/skills` 沒連結）。

【階段 2：提出個人化設定計畫（等待我確認）】
請向我報告盤點結果，並列出你準備建立的個人層檔案草稿（必須全部位於 `.gitignore` 忽略範圍內，不可污染團隊 Git）：
1. `personal/AGENTS.local.md`：詢問或預設我的個人溝通偏好（例如回覆語言、習慣），並加上條件式 Context Pointer 指向 `personal/repos.md`（若本機有團隊專案名稱與 `AGENTS.md` 不同，也在此標註本機路徑覆寫）。
2. `personal/repos.md`：收納我本機額外的個人／練習專案索引（採漸進式揭露，平時不自動載入）。
3. 若我有使用 Claude Code，建立 `CLAUDE.local.md -> personal/AGENTS.local.md` 軟連結。
   ⚠️ 注意：請勿將 `AGENTS.local.md` 軟連結到全域 `~/.claude/CLAUDE.md` 或 `~/.gemini/GEMINI.md`，避免在 `agent-home` 啟動時發生雙重載入（Double-loading）。
4. 若 `~/.agents/skills` 與 `~/.claude/skills` 有需要補齊的單向軟連結，列出將建立的連結（不可覆蓋或刪除既有檔案）。

【階段 3：執行與驗證】
等我回覆確認後再建立檔案與軟連結，最後在 `agent-home` 執行 `git status` 驗證所有個人檔案皆已被 Git 忽略（working tree 乾淨無未追蹤的個人檔），並提醒我在我目前使用的工具中如何開啟跨上層目錄（`..`）的讀寫權限。
```

---

## 日常使用方式與工具權限提示

由於各專案位於 `../<repo>`（`agent-home` 的同層目錄），啟動 Agent 時請確認跨目錄存取方式：

- **Claude Code**：
  ```bash
  cd ~/dev/agent-home
  claude --add-dir ..
  ```
  （或在對話中輸入 `/add-dir ..`）
- **OpenCode**：
  ```bash
  cd ~/dev/agent-home
  opencode
  ```
- **Antigravity**：
  - 若只需查閱或聚焦設定，開啟 `~/dev/agent-home` 為 Workspace。
  - 若要在單一 Session 無縫跨多個兄弟專案寫入程式碼，建議將母目錄（如 `~/dev`）設為 Workspace，或在沙盒提示時放行目標專案路徑。

---

## 目錄規範速覽

```text
agent-home/
├── AGENTS.md                  # [團隊版控] 核心導覽、跨專案 worktree 規則、團隊專案指標
├── CLAUDE.md -> AGENTS.md     # [團隊版控] Claude Code 相容軟連結
├── .agents/skills/            # [團隊版控] 團隊專屬共用 skills
├── .claude/skills             # [團隊版控] 指向 ../.agents/skills
├── docs/adr/                  # [團隊版控] 架構決策紀錄（按需建立，不預建空目錄）
│
├── CLAUDE.local.md            # [個人, gitignored] 指向 personal/AGENTS.local.md
└── personal/                  # [個人, gitignored] 個人偏好與私人專案索引（絕不上傳）
    ├── AGENTS.local.md
    └── repos.md
```
