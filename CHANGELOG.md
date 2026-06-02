# 更動紀錄 — 看得見的 Git 教學

本網站的版本變更紀錄。線上版：https://qingcaila.github.io/visible-git-tutorial/

格式參考 [Keep a Changelog](https://keepachangelog.com/)，日期為 `YYYY-MM-DD`。

---

## 2026-06-03

### 新增「機敏資料 / 祕密管理」教學

補上 Git 教學常被漏掉、但後果最嚴重的一塊：哪些東西不能 commit、怎麼預防、誤推了怎麼處置。

**新增**
- `rules.html`：AUTO 層後新增「🔐 機敏資料：什麼不能進 Git」區塊，分三部分——A 不該 commit 什麼（key/token/.env/私鑰/連線字串/個資）、B 預防（.gitignore + specific filenames + commit 前掃描 + gitleaks/git-secrets）、C 外洩處置（**先 rotate 作廢、再 `git filter-repo` 清歷史**）。「貼進 CLAUDE.md 的精簡版」加第 6 條，場景對照表加 2 列。
- `animations.html`：新增**第 8 個互動動畫「祕密外洩」**——commit `.env` → push 到 public（爬蟲掃走）→ 刪檔但歷史仍在 → rotate + 清歷史。含「對 AI 說」框。
- `git-handbook-source.html` / `git-handbook.md`：Module 05 加「05.4 機敏資料」章節（A/B/C），Module 06 加「TIP 16 · 不小心把 key commit 上去了」，Pro Tips 計數 15→16，速查表加一列。
- `git-handbook.pdf`：以 weasyprint 重新產生（42 → **44 頁**）。

**核心觀念**：祕密的損害在「外洩」不在「commit」——所以誤推後**第一步永遠是 rotate（作廢 key）**，清歷史只是第二步。

### 新增 `git-hygiene-rules.md` 可攜規則檔

新增一份自包含、可直接丟進任何專案的 Git 規則檔：含「貼進 CLAUDE.md 的版本」（6 條強制規則）+ 完整三層規則（MUST/SHOULD/AUTO）+ 🔐 機敏資料 + 應用場景速查表。同時補掉手冊 / 動畫頁尾長期引用但不存在的 `git-hygiene-rules.md`（dangling reference）。

## 2026-06-02

### 新增「對 AI 說」自然語言對照（`372e522`）

讓教學同時呈現「指令」與「自然語言」兩種操作 Git 的方式——因為現在可以直接請 AI（像 Claude Code）用講的操作 Git。核心訊息：**用講的也能做，但看得懂底層才驗證得了 AI 做的對不對**。

**新增**
- `index.html`：開頭加「💬 為什麼還值得看」框架說明（指令 + 自然語言並陳，及為什麼仍要懂底層）。
- `animations.html`：開頭加說明，七個動畫各加一個 teal「💬 對 AI 說」配對框（三區 / Push-Pull / 衝突 / Rebase / Worktree / PR / Reflog）。
- `rules.html`：12 條衛生規則（MUST 5 / SHOULD 5 / AUTO 2）各加一句「對 AI 說」自然語言講法。
- `git-handbook-source.html`：PDF 原稿同步加框架說明 + 七個「對 AI 說」框（teal callout，不含 emoji 以免 PDF 變空白方框）。
- `git-handbook.md`：Markdown 純內容版同步加入對照（引用框格式）。
- `git-handbook.pdf`：以 weasyprint 重新產生（42 頁，含七個對照框、頁尾頁碼、Noto Serif TC 中文）。
- `CLAUDE.md`：專案說明（結構、設計慣例、部署流程、Git 衛生規則）。

**樣式**
- 統一用 teal 色票 + 「💬 對 AI 說」標籤，與既有深色終端機框形成對照。
- 沿用各檔既有 CSS 變數與半形逗號文案風格。

### 網站建立與首次部署（`97042f4`）

- 建立四個檔案：`index.html`（著陸頁）、`animations.html`（七個互動動畫）、`rules.html`（三層衛生規則）、`git-handbook.pdf`（41 頁完整手冊）。
- 建立 GitHub repo `qingcaila/visible-git-tutorial`（Public）。
- 啟用 GitHub Pages（`main` 分支根目錄，HTTPS），網站正式上線。

---

## 維護備忘

- **更新網站**：改檔後 `git add` →`git commit` → `git push`，GitHub Pages 約 1 分鐘自動重新建置。
- **重新產生 PDF**：改 `git-handbook-source.html` 後，於備妥 weasyprint + Noto CJK 字型的環境執行 `weasyprint git-handbook-source.html git-handbook.pdf`。
- `git-handbook.pdf` 不會因原稿更新而自動重生，須手動重轉。
- 設計慣例與 Git 衛生規則詳見 `CLAUDE.md`。
