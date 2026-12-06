# Team Agent Home (`agent-home`)

團隊共用的 **AI Coding Agent 指揮中心**（相容 **OpenCode**、**Claude Code**、**Antigravity**，並支援 **Herdr (`hc`) + `omo-slim` 混合雙層派工**）。

### 架構決策紀錄（ADR）與獨立外掛包
- [ADR 0001：採用 Home Repo Pattern 與漸進式揭露](docs/adr/0001-home-repo-pattern.md)
- [ADR 0002：混合派工架構（內建 Subagents + `herdr-core` 跨終端機平行 Worker）](docs/adr/0002-hybrid-agent-delegation.md)
- [**獨立外掛藍圖（給「已經有自己 Home Repo」的同事）**：`docs/addon-hybrid-review.md`](docs/addon-hybrid-review.md) — 把這個單一 `.md` 檔直接丟給現有 Home Repo 裡的 AI Agent，即可無損掛上雙層派工與 `hc-review-loop` 對抗式審查！

---

## 團隊成員快速上手（只要 2 步，免貼長篇設定）

本 Repo 已內建互動式安裝技能 **[`.agents/skills/onboard/SKILL.md`](.agents/skills/onboard/SKILL.md)**，會自動偵測你電腦上的專案資料夾、AI 工具與是否有裝 Herdr（`hc`），幫你量身產生個人層設定（且完全被 `.gitignore` 保護，不會污染團隊 Git）。

### Step 1：Clone 到你的開發總目錄下（與各專案同層）

假設你平常把專案放在 `~/dev`（或 `~/work`），請將本 repo clone 成同層的 `agent-home`：

```bash
cd ~/dev   # 或你存放各專案的母目錄
git clone https://github.com/hwd6190128/agent-home.git agent-home
cd agent-home
```

### Step 2：啟動你的 Agent 並執行 `/onboard`

在 `agent-home` 內打開 `opencode`、`claude` 或 **Antigravity**，直接輸入指令：

```text
/onboard
```
*(若你的工具未啟用斜線指令，直接貼這句話即可：`請讀取並執行 .agents/skills/onboard/SKILL.md 幫我完成個人環境初始化`)*

Agent 會自動完成三階段引導（修改任何檔案前都會先列清單請你確認）：
1. **自動盤點**：比對你本機 `../` 已有哪些團隊專案、額外有哪些私人專案，並檢查 `~/.agents/skills`、`~/.claude/skills` 與 `hc`（Herdr Core）安裝狀態。
2. **選配混合派工（Hybrid Delegation）**：若你有使用 **Herdr + OpenCode (`omo-slim`) + Claude Code**，會自動幫你匯出 `hc` skill 並設定量化分流門檻：
   - **查資料 / 單一專案 ≤ 2 檔小改動** ➔ 走極速的內建 subagents（`@explorer` / `@oracle` / `@fixer`）。
   - **跨 ≥ 2 個 Repo 修改 / ≥ 3 檔＋測試閉環** ➔ 主 Agent 擔任協調者，自動開 `git worktree` 並透過 `hc run --bg` 派外部 `claude` 窗格平行實作。
   - **強制對抗式審查門檻（`hc-review-loop`）**：不論是內建 subagent 還是外部 `hc` worker 寫完 code，都會自動啟動一個獨立、唯讀、乾淨上下文的資深 `hc` Reviewer 抓 bug 與盲點，與寫 code 的 Agent 來回討論與修正，直到拿到 `VERDICT: LGTM` 才算完工並自動清理窗格。
3. **驗證與重啟提示**：確認 `git status` 乾淨無個人檔殘留，重開一次 Agent Session 即可開始使用！

---

## 日常啟動方式與跨目錄權限

由於各專案位於 `../<repo>`（`agent-home` 同層目錄）：

- **OpenCode（建議搭配 Herdr App 執行）**：
  ```bash
  cd ~/dev/agent-home
  opencode
  ```
  *(`opencode.json` 已設定自動合併載入 `personal/*.local.md`，無個人檔時自動略過不報錯。)*
- **Claude Code**：
  ```bash
  cd ~/dev/agent-home
  claude --add-dir ..
  ```
- **Antigravity**：
  - 單純查閱或維護設定可開啟 `~/dev/agent-home`；若需單一 Session 跨多個兄弟專案寫入，建議將母目錄（如 `~/dev`）設為 Workspace。

---

## 目錄結構

```text
agent-home/
├── AGENTS.md                  # [團隊版控] 核心導覽、跨專案 worktree 規則、團隊專案指標
├── CLAUDE.md -> AGENTS.md     # [團隊版控] Claude Code 相容軟連結
├── opencode.json              # [團隊版控] 讓 OpenCode 自動載入 personal/*.local.md
├── .agents/skills/onboard/    # [團隊版控] 團隊成員一鍵初始化技能 (/onboard)
├── .claude/skills             # [團隊版控] 指向 ../.agents/skills
├── docs/adr/                  # [團隊版控] 架構決策紀錄 (ADR 0001, 0002)
│
├── CLAUDE.local.md            # [個人, gitignored] 指向 personal/AGENTS.local.md
└── personal/                  # [個人, gitignored] 個人偏好、分流門檻與私人專案索引
    ├── AGENTS.local.md
    └── repos.md
```
