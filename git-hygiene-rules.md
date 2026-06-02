# Git 衛生規則

> 一份可直接放進任何專案的 Git 規則。目標是讓「程序疏忽」無法疊加成「資料損失」。
>
> **怎麼用：**
> 1. 把這個檔放進專案根目錄或 `docs/`。
> 2. 把下方「貼進 CLAUDE.md 的版本」那段，複製到專案的 `CLAUDE.md`，Claude Code 每次 Git 操作就會自動遵守。
> 3. 人看完整版規則；AI 吃精簡版。
>
> 設計哲學：**Git 的狀態是事實問題，不是推論問題。** 任何「我以為應該已經切過去了」都不算數——動手前，分支狀態必須經過指令驗證，而不是靠對話推論。

---

## 貼進 CLAUDE.md 的版本（給 AI 助理）

```markdown
## Git 衛生規則（嚴格遵守）

執行任何 Git 相關動作時，以下六條為強制規則：

1. 切分支後，寫檔前先 `git branch --show-current` 驗證，
   不根據對話脈絡假設
2. commit 永遠用 specific filenames，不用 `git add -A` / `.`
   （除非開發者明確指示）
3. 切分支前必跑 `git status` 檢查 WIP，有 WIP 先停下來問
   開發者（commit / stash / worktree 三選一）
4. 兩條檔案不重疊的並行工作線，預設用 `git worktree`
5. 跑預覽 / 測試前必驗證分支，「功能消失」類問題
   第一動檢查分支位置
6. 絕不 commit 祕密（.env、API key、token、私鑰），
   commit 前主動掃描；誤推先 rotate 再清歷史
```

---

## 完整規則

### 第一層 · 強制（MUST）— 給 AI 助理

- **A1 切分支後必須驗證**：執行 `git checkout` / `git switch` / `git checkout -b` 後，下一個寫檔動作前，先跑 `git branch --show-current` 並回報實際輸出。不靠對話脈絡假設已切。
- **A2 commit 永遠用 specific filenames**：預設用 `git add <檔案路徑>`，不用 `git add -A` / `git add .` / `git commit -a`。唯一例外：開發者明確指示「全部加進去」，且當下已檢視 `git status` 確認沒有跨工作線污染。
- **A3 切分支前必檢查 WIP**：切換分支前先 `git status`。發現未提交改動，**停下來、回報、等決策**——commit / stash / worktree 三選一。
- **A4 並行工作線預設用 worktree**：同時推進兩條以上、檔案範圍不重疊的工作線時，預設用 `git worktree`，而非反覆切分支。
- **A5 預覽 / 測試前必驗證分支**：跑 `npm run dev` / 測試前先 `git branch --show-current`。「為什麼新功能不見了」類問題，第一個檢查項必定是當前分支。

### 第二層 · 建議（SHOULD）— 給開發者本人

- **B1 每次 commit 前先 `git status`**：一秒鐘，擋掉八成意外。
- **B2 `add -A` 前先 `git diff --staged`**：真要全加，先看一眼即將進去的差異。
- **B3 跑預覽前先看分支**：要看「最新合併進 main 的功能」，先 `git checkout main && git pull`。
- **B4 不重疊的並行工作線 → 直接開 worktree**：`git worktree add ../專案-第二條線 <分支>`。
- **B5 重要的 WIP 不過夜**：打算明天繼續的 WIP，今晚至少 `git stash push -m "明天繼續：…"`。

### 第三層 · 自動化（AUTO）— 設定一次，永久受益

- **C1 `.gitignore` 必含條目**：編輯器（`.vscode/`、`.idea/`）、系統（`.DS_Store`、`Thumbs.db`）、環境變數（`.env` 系列）、相依套件（`node_modules/`）、建置產物（`dist/`）、AI 工具本地設定（`.claude/settings.local.json`）。
- **C2 Shell prompt 顯示當前分支**：讓終端機永遠顯示你站在哪個分支。Git Bash 在 `~/.bashrc` 加：

  ```bash
  parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
  }
  export PS1="\u@\h \w\$(parse_git_branch) $ "
  ```

---

## 🔐 機敏資料：什麼不能進 Git

把 key 或祕密 commit 上 public repo，是用 AI 寫程式的人最常見、後果最嚴重的災難。

**A · 永不 COMMIT 的東西**

- API key / token：OpenAI `sk-…`、GitHub `ghp_`/`gho_`、Google `AIza…`、Telegram bot token…
- 環境變數檔：`.env`、`.env.local`
- 私鑰：`id_rsa`、`*.pem`、`-----BEGIN PRIVATE KEY-----`
- 含帳密的連線字串：`postgres://user:pass@host/db`
- 個資 / 本機資訊、工具本地設定（`.claude/settings.local.json`）

**B · 預防（三道防線）**

1. `.gitignore` 先擋（清單見 C1）。
2. specific filenames（`git add <檔案>`，不要 `git add -A`）。
3. commit 前 `git status` + `git diff --staged`。進階：用 `gitleaks` / `git-secrets` 設 pre-commit hook 自動攔截。

**C · 萬一推上去了——刪檔不夠！**

祕密刪掉再 commit 沒用，它永遠留在歷史，且 public repo 幾秒內被爬蟲掃走。三步，順序不能反：

```bash
# ① 第一要務：立刻作廢那把 key（rotate）——假設它已外洩
# ② 從 Git 歷史徹底清掉
git filter-repo --invert-paths --path .env
git push --force
# ③ 檢查有無被濫用、通知相關方
```

> **順序鐵則**：祕密的損害在「外洩」不在「commit」。所以第一步永遠是 rotate（作廢 key），清歷史只是第二步。

---

## 應用場景速查

| 情境 | 規則 | 動作 |
|---|---|---|
| AI 建議切分支，要驗證 | A1 | `git branch --show-current` |
| 有 WIP 但要切分支 | A3, B5 | commit / stash / worktree |
| 兩條獨立工作線並行 | A4, B4 | 開 worktree |
| 「新功能怎麼消失了」 | A5, B3 | 先檢查分支位置 |
| terminal 沒顯示分支 | C2 | 設定 prompt（治本） |
| 怕把祕密 commit 上去 | 🔐 A, B | .gitignore + 掃描，specific filenames |
| 不小心把 key 推上 public | 🔐 C | 先 rotate 作廢，再清歷史 force push |

---

核心心法只有一條：**切分支後跑一次 `git branch --show-current`**，把它變成肌肉記憶。

完整教學見搭配的 `git-handbook.pdf`，或線上互動版 <https://qingcaila.github.io/visible-git-tutorial/>。
