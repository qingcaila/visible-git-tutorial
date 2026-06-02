# CLAUDE.md — 看得見的 Git 教學

純靜態教學網站（HTML + PDF），部署在 GitHub Pages。把抽象的版本控制做成可互動、可查閱、可隨身帶的教材，並示範「指令 ↔ 自然語言」兩種操作 Git 的方式。

## 專案結構

| 檔案 | 角色 |
|------|------|
| `index.html` | 著陸頁。三張卡片導向另外三份資源 + 框架說明（`.framing`） |
| `animations.html` | 主內容。七個互動動畫（三區 / Push-Pull / 衝突 / Rebase / Worktree / PR / Reflog），純 vanilla JS，無框架。每個 demo 有一個 `Player` 物件自動播放 |
| `rules.html` | 三層 Git 衛生規則（MUST / SHOULD / AUTO），附可貼進 CLAUDE.md 的精簡模板 |
| `git-handbook.pdf` | 41 頁完整手冊，離線參考（1.3 MB） |

無建置流程、無相依套件、無 `node_modules`。直接開 HTML 即可預覽。

## 設計慣例（改動時務必遵守）

- **繁體中文**內容。正文用**半形逗號 `,`**（既有風格，勿改成全形）。
- **CSS 設計變數**集中在每個檔案的 `:root`（`--amber` / `--teal` / `--rust` / `--violet` 等暖色調 + `--mono` / `--serif` / `--sans` 三套字型）。新增元素一律用既有變數，不要寫死色碼。
- **行動優先**：`.wrap` 最大寬度 720px，手機直接滑。
- 標題用 serif、終端機框（`.term`，深色 `#0d0917`）用 mono。
- **`.say`「💬 對 AI 說」元件**（teal 框）：每個動畫 / 規則底下的自然語言對照。新增教學內容時，同步補一句 `.say`，維持「指令 + 口語並陳」的一致體驗。
- 動畫的指令字串放在 `term`、解說放 `caption`（`.ok` teal / `.warn` rust / `.violet` 三種語氣色）。

## 部署

- **Repo**：`qingcaila/visible-git-tutorial`（Public）
- **線上**：https://qingcaila.github.io/visible-git-tutorial/
- **來源**：GitHub Pages，`main` 分支根目錄，HTTPS 強制
- **更新流程**：改檔 → `git -C . add -A` → `git commit` → `git push` → Pages 約 1 分鐘自動重新建置
- git 身分用全域隱私身分 `qingcaila <67329372+qingcaila@users.noreply.github.com>`（此 repo 為 local 設定，與全域一致）

## Git 衛生規則（本網站教的，自己也遵守）

操作本 repo 的 Git 時，以下為強制規則：

1. 切分支後、寫檔前先 `git branch --show-current` 驗證，不靠對話脈絡假設
2. commit 用 specific filenames（`git add <檔案>`），不用 `git add -A` / `.`（除非明確指示且已看過 `git status`）
3. 切分支前先 `git status` 檢查 WIP，有未提交改動先停下來問（commit / stash / worktree 三選一）
4. 兩條檔案不重疊的並行工作線，預設用 `git worktree`
5. 跑預覽 / 測試前先驗證分支；「功能怎麼不見了」第一個檢查分支位置

> 核心心法：切分支後跑一次 `git branch --show-current`，變成肌肉記憶。
