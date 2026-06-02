# 看得見的 Git：從零到實戰 · 完整手冊

> 把抽象的版本控制，變成你可以理解、可以查閱、可以動手實踐的一份完整手冊。
> 從基礎觀念到事件分析，從規則模板到 16 個實戰技巧，六個模組一次到位。
>
> FOR · QING ｜ 2026 · COMPLETE EDITION

## 目錄

- **Module 01 · 基礎篇** — 看得見的 Git
  - 01.1 為什麼需要 Git
  - 01.2 三個工作區（三區模型）
  - 01.3 Commit：不是備份，是快照
  - 01.4 分支與合併
- **Module 02 · GitHub 篇** — 本機 × 雲端怎麼同步
  - 02.1 兩個世界，各有完整歷史
  - 02.2 Push 與 Pull
  - 02.3 衝突（Conflict）
  - 02.4 Fork 與 Pull Request
  - 02.5 Rebase 與同步：把草稿接到最新版上
  - 02.6 每日實戰節奏
- **Module 03 · Worktree 篇** — 同一個 repo 多個工作目錄
  - 03.1 痛點：WIP 飄移
  - 03.2 關鍵指令 + 白話操作流程
  - 03.3 三種實戰場景
- **Module 04 · 事件分析** — 2026-04-28 分支事件
  - 04.1 事件背景
  - 04.2 完整時間線（13 步）
  - 04.3 根因分析：WIP 飄移 + 未驗證分支
- **Module 05 · 規則模板** — Git 衛生規則
  - 05.1 第一層：強制規則（MUST）
  - 05.2 第二層：建議規則（SHOULD）
  - 05.3 第三層：自動化（AUTO）+ CLAUDE.md 模板
- **Module 06 · 實戰小技巧** — 16 個 Pro Tips
  - 06.1 PR 生命週期（5 個技巧）
  - 06.2 Commit 微操作（5 個技巧）
  - 06.3 救命指令（5 個技巧）
  - 06.4 速查表
- **附錄** — 給 Qing 的下一步

---

# Module 01 · 基礎篇：看得見的 Git

> 三區模型、commit 是什麼、分支、合併。把抽象的版本控制變成你能想像的具體流程。這是後面所有模組的基礎。

## 01.1 為什麼需要 Git？

想像你正在寫一份重要的報告。很多人的做法是：`報告.docx` → `報告_修訂版.docx` → `報告_final.docx` → `報告_真的最終版.docx` → `報告_最終版_這次真的.docx`。

這個方式有幾個根本問題：不知道誰改了什麼、怕覆蓋別人的改動、回不去舊版本、人越多版本越亂、沒辦法同時工作。**Git 解決的就是這件事**——而且做得遠遠更好。它會幫你自動保存「每一次有意義的進度」，可以隨時回到任何一個過去的版本，甚至開出「平行世界」去試不同的做法。

| | |
|---|---|
| **時光機** | 隨時回到任何一個過去的版本，不怕改壞 |
| **平行世界** | 開「分支」去試不同做法，互不干擾 |
| **救命繩** | 就算刪錯、改壞，幾乎都救得回來 |
| **協作** | 多人（或多 agent）同時改不會撞 |

> **Git 和 GitHub 的差別**：Git 是裝在你電腦裡的「修改記錄本」軟體，完全離線可用；GitHub 是放在網路上、所有人共用的「雲端修改記錄本」。一句話記住——**Git 是引擎，GitHub 是搭載引擎的車**。類似 GitHub 的平台還有 GitLab、Bitbucket，底層都用 Git。

> 💬 **用自然語言操作 Git**：現在這些操作大多可以「用講的」——直接請 AI（像 Claude Code）幫你 commit、push、解衝突、開 worktree。本手冊在關鍵操作旁標了「對 AI 說」的講法。但要記住：**AI 一樣會切錯分支、會多包檔案、會在衝突裡亂選。看得懂底層，你才驗證得了它做的對不對**——這正是這本手冊存在的理由。

## 01.2 三個工作區

Git 有一個讓無數人困惑的設計：**你的檔案同時存在於三個地方**。搞懂這張圖，Git 就會了一半。

用「寄包裹」來比喻：`工作目錄`是書桌、`暫存區`是打包箱、`版本庫`是郵局紀錄。檔案從書桌進打包箱（用 `git add`），再從打包箱寄出（用 `git commit`）。

| 工作目錄（Working Directory） | 暫存區（Staging Area） | 版本庫（Repository） |
|---|---|---|
| 你正在編輯的實際檔案。Git 看得到，但還沒打包。 | 「準備打包」的檔案清單。你決定這批要寄出。 | 已建立的所有快照，永久保存。 |

```
Working ──(git add)──▶ Staging ──(git commit)──▶ Repository
```

### 常用指令

```bash
git status              # 看現在三區各自有什麼
git add <file>          # 把檔案放進暫存區
git add .               # 把所有變更加進去
git commit -m "..."     # 從暫存區建立快照
git log --oneline       # 看歷史
```

> 💬 **對 AI 說**：「幫我把這次對 CLAUDE.md 的修改 commit，訊息寫『更新 CLAUDE.md』」

> **為什麼要有中間的「暫存區」？** 這讓你可以精準控制「這一次要打包哪些檔案」。比如同時改了 5 個檔案，但只想把其中 2 個合在一起 commit，就靠暫存區來選。**這個設計也是 2026-04-28 事件能夠脫險的關鍵**——當時用了 specific filenames 而不是 add 全部，才沒把學科 WIP 誤帶進術科分支。

## 01.3 Commit — 不是備份，是快照

很多人以為 commit 是「保存檔案」。其實更精準的說法是：**commit 是整個專案在某個時刻的完整快照**。就像把書桌拍一張照，不只記錄某個檔案，而是把「此刻所有檔案的樣子」一次全部留存。

跟一般的 Ctrl+S 存檔最大的不同是：存檔會覆蓋舊版、回不去、只記錄最新狀態；而 commit **不覆蓋舊版，每個快照都永遠保留、隨時回得去**，還記錄了作者、時間（精確到秒）、說明文字。

| 元素 | 說明 |
|---|---|
| HASH | 獨一無二的識別碼，例如 `a7e9c04`（只看前 7 碼就夠用） |
| AUTHOR | 誰做的 |
| DATE | 什麼時候做的 |
| MESSAGE | 你寫的訊息，未來回頭看就靠它分辨 |
| SNAPSHOT | 所有檔案此刻的完整樣子 |
| PARENT | 指向上一個 commit，像單向鏈條 |

> **好的 commit 訊息長什麼樣？** 原則是「讓六個月後的自己看一眼就知道這次做了什麼」。好的例子：「完成第三章初稿，新增結論段落」、「修正摘要中的錯誤引用格式」。壞的例子：「update」、「fix」、「改了一些東西」。

### HEAD 是什麼？

HEAD 是「你現在站在哪裡」的指標。通常它指著某個分支的最新 commit。**但這個「站在哪裡」是事實問題，不是推論問題**——任何時候都可以用 `git branch --show-current` 確認。這是 Module 04 事件分析會反覆出現的關鍵指令。

## 01.4 分支與合併

分支是 Git 最強大的功能之一。它讓「試錯」變得完全無風險——開一個平行世界去試，好就保留、不好就丟掉，原本完全不動。

核心心法只有一條：**永遠不要直接在 Main（主線）上工作**。Main 代表團隊「目前確認過最正確的版本」。所有改動都先開分支、在草稿區做，完成後再合回去。就像不要在正式合約上直接塗改——永遠先在草稿紙上寫，確認後才謄寫進去。

### 常用指令

```bash
git branch                          # 看目前有哪些分支
git checkout -b feature/login       # 建立並切換到新分支
git checkout main                   # 切回主分支
git merge feature/login             # 把分支合進當前分支
git branch --show-current           # 顯示「現在站在哪個分支」
```

### 分支命名慣例

- `feature/xxx` — 新功能，例如 `feature/login`
- `fix/xxx` — 修 bug，例如 `fix/memory-leak`
- `experiment/xxx` — 實驗性嘗試
- `docs/xxx` — 只改文件

### 合併的兩種情況

- **A · Fast-forward（快轉）**：主分支從 feature 分岔後沒有新 commit，Git 直接把指標往前推。乾淨俐落，沒有衝突。
- **B · 3-way Merge（三方合併）**：兩條線都有新進度。如果改到同一行，會出現「衝突」，需要手動裁決。

---

# Module 02 · GitHub 篇：本機 × 雲端怎麼同步

> 第一個模組教完了本機的 Git。現在加上 GitHub——這個世界上很少有事情比「兩個地方的檔案怎麼對齊」更容易搞混。

## 02.1 兩個世界，各有完整歷史

本機的 `.git/` 和 GitHub 上的遠端倉庫，**都是完整的 Git 倉庫**——都有完整歷史、都能獨立運作。它們只是透過 push 和 pull 兩個動詞保持同步。

這跟 Google Drive 很不一樣：Drive 是「真相在雲端、本機只有檔案」；Git 是「兩邊都有一份真相」。GitHub 掛掉時，你的所有歷史都還在本機。

> **最重要的觀念：Push 之前，只有你自己看得到。** 所有的 stage、commit，都只在你自己的電腦上。push 之後才上傳到 GitHub，其他人才看得到。換句話說——**push 之前，你隨時可以反悔、修改、重來；push 是從「草稿」到「公開」的那一道門。**

- **Push** — 把本機有、GitHub 還沒有的 commits 送上去
- **Pull** — 把 GitHub 有、本機還沒有的 commits 抓下來
- **衝突** — 兩邊都改了同一處，Git 請你裁決
- **PR** — 「我改好了，請看看能不能合進主線」

## 02.2 Push 與 Pull

幾個核心動詞。`origin` 是你給遠端取的暱稱，預設就叫 origin。

```bash
git clone <url>         # 從 GitHub 抓完整專案下來（第一次）
git push origin main    # 把本機 commits 推上去
git pull origin main    # 把遠端的拉下來並合併
git fetch origin        # 只下載、不合併（先看看有沒有新東西）
```

> 💬 **對 AI 說**：「先拉一下遠端最新的，再把我的 commit 推上去」

`fetch`（查看更新）和 `pull`（拉下來）的差別常被搞混：**fetch 只是去 GitHub 看有沒有新東西、把它下載到本機，但不動你的工作目錄；pull 則是下載完直接合併進來。** 想先看看別人改了什麼再決定，就用 fetch；確定要同步，就用 pull。

### 為什麼 push 會被拒絕？

因為「遠端比本機新」——有人（可能是隊友、或是你在別台電腦的自己）搶先 push 了東西。Git 不會讓你直接覆蓋別人的工作，你必須先 pull 把別人的變更合進本機，再 push。下一節的衝突就是從這裡開始。

> 幾個你一定要注意的事：① **push 之前必須先 commit**——push 只處理已經 commit 的東西。② **pull 之前最好先 commit 或 stash**——避免工作目錄的改動被覆蓋。③ **習慣每天開工先 pull**——避免下午發現隊友早上改了同個檔案。

## 02.3 衝突（Conflict）

衝突是 Git 最讓人緊張的時刻，但它其實很單純：**你和遠端在同一個檔案的同一行都做了改動**，Git 不知道該聽誰的，所以停下來請你裁決。

> **衝突不是錯誤，是資訊。** 它代表「兩個人改了同一個地方」，這不是誰的錯，是 Git 在告訴你「需要人工判斷」。解衝突的第一步，其實是先跟改同一處的人溝通，而不是直接覆蓋別人的改動。

### 衝突標記長什麼樣

Git 會在檔案裡插入特殊文字標記：

```
<<<<<<< HEAD
這是你本機的版本
=======
這是遠端（或要合併進來的分支）的版本
>>>>>>> origin/main
```

你要做的事就三步：

1. 打開檔案，把 `<<<` 到 `>>>` 這段改成你真正想要的最終版本（可以是其中一版、可以是兩者組合）。
2. 把那三行標記全部刪掉。
3. `git add` 這個檔案告訴 Git「解好了」，再 `git commit` 完成合併。

> 💬 **對 AI 說**：「pull 衝突了，README 第 2 行兩個版本都留，幫我解掉再 commit」

> 衝突其實是 Git 在保護你——它寧可停下來問你，也不願意自動選一邊、把另一邊的工作默默蓋掉。

## 02.4 Fork 與 Pull Request

當你想貢獻到**別人的專案**，或是團隊多人協作時，會用到兩個概念：**Fork** 和 **Pull Request**（PR）。完整流程七步：

1. **Fork** — 在 GitHub 網站把原作者的 repo 複製到你帳號下
2. **Clone** — 把你的 fork clone 到本機
3. **開分支** — 不要在 main 上直接改
4. **Commit & Push** — 推到你自己 fork 的分支
5. **開 PR** — 從你的 fork 送請求到原作者的 repo
6. **Review** — 來回討論，繼續 push 會自動更新 PR
7. **Merge** — 維護者按下合併按鈕

> 💬 **對 AI 說**：「開一條 feat/login 分支，commit 推上去，再幫我開 PR」

> **關鍵心法**：PR 不是「最終提交」，是「對話的開始」。你 push 新 commit 到同一個分支，PR 會自動更新——不需要重新開一個。這個觀念在 Module 06 的 Pro Tips 會更深入解釋。

## 02.5 Rebase — 把草稿接到最新版上

這是很多人最怕的一個詞，但用報告比喻其實一點都不難。

**情境：** 你在寫第三章草稿的這段期間，第二章被別人更新了、而且已經合進 Main。你的草稿是從「**舊版的 Main**」長出來的，跟最新版有了落差。這時候你有兩種選擇，而 `rebase` 是其中比較乾淨的那種。

> **Rebase（更新基礎）白話解釋**：Re = 重新、Base = 基礎。意思就是「**把我這條草稿，重新接到最新版報告的基礎上**」。原本你的草稿接在三天前的舊 Main 上，rebase 之後，它就像是「從今天最新的 Main 才開始長出來的」一樣。

具體會發生什麼：rebase 之後，你原本的 commit a、b 會變成 a'、b'（內容一樣，只是「接點」換成最新版），然後你可以繼續在這個新基礎上做新的 commit c。

### 初學者只要記這一條

```bash
# 同步別人的更新（把 Main 最新版拿進來，接到你的草稿底下）
git pull --rebase --autostash origin main
# --rebase：用 rebase 的方式同步，歷史比較乾淨
# --autostash：先把你還沒 commit 的改動自動暫存，
#             rebase 完再自動還原，不用你手動 stash
```

> 💬 **對 AI 說**：「main 有新東西了，把我的草稿 rebase 到最新 main，記得 autostash」

至於「把草稿合進 Main」這件事，你**不用自己手動 merge**——透過 PR，讓有權限的人在 GitHub 上按合併鈕就好。

> **一條鐵則：永遠不要 rebase 已經 push 上 GitHub 的分支。** rebase 會改寫 commit 的「接點」（等於改歷史），如果這條分支別人已經拉下來了，你一改寫，大家的版本就對不上，會造成嚴重混亂。Rebase 只用在「還沒公開、只有你自己看得到」的本機草稿上。

### Merge vs Rebase 一句話分辨

| 面向 | Merge（合併） | Rebase（更新基礎） |
|---|---|---|
| 做什麼 | 把兩條線合成一條，保留分叉歷史 | 把你的草稿「重新接」到最新版上 |
| 歷史長相 | 看得到分叉與合併點 | 一條直線，比較乾淨 |
| 用在哪 | 把完成的分支合進 Main（通常透過 PR） | 同步別人更新到自己的草稿 |
| 已 push 的分支 | ✅ 安全 | ⛔ 禁止 |

## 02.6 每日實戰節奏

### 節奏 A · 一個人用 GitHub 備份（最單純）

```bash
# 段落完成時（一天 3-5 次）
git add .
git commit -m "完成 xxx"
git push

# 換電腦繼續工作時
git pull
```

### 節奏 B · 團隊共用 repo（標準工作流）

```bash
# 1. 從主線開始，拉最新版
git checkout main && git pull origin main

# 2. 開新分支（不要在 main 上直接改）
git checkout -b feat/第三章初稿

# 3. 工作、存版（重複多次）
git add 報告第三章.md
git commit -m "完成第三章第一節"

# 4. 同步主線最新版（如果別人有更新）
git pull --rebase --autostash origin main

# 5. 推上 GitHub
git push -u origin feat/第三章初稿

# 6. 在 GitHub 開 PR → 7. 等審查 → Merge
```

> **幾個保命的習慣**：每天先 pull、重要工作開分支做、commit 訊息寫得像樣、push 被拒絕就先 pull、不確定就 `git status`。**多一個習慣：每次 checkout 之後跑 `git branch --show-current`**——Module 04 的事件就是栽在這個沒跑。

---

# Module 03 · Worktree 篇：同一個 repo 多個工作目錄

> git worktree 是 Git 裡少有的「神器」——一旦你開始用，會立刻明白沒它怎麼活。對 Claude Code + Codex CLI 並行的多 agent 工作流幾乎是天作之合。

## 03.1 痛點先講

想像你正在 `feature/new-login` 改到一半，老闆說「main 上有緊急 bug 要修！」傳統做法（只有一個工作目錄）會逼你 stash → checkout → 修 → checkout 回來 → stash pop，一來一回很煩，而且開著的編輯器、跑著的 dev server、Claude Code session 全部都要中斷。

還有一個更日常的痛點：**同一時間只能簽出一個分支**。假設你要測試兩種演算法實作並比較效能，你開了 `feature/algorithm1` 和 `feature/algorithm2` 兩個分支，但你沒辦法「同時」看到兩邊的檔案——切到 algorithm1 就只看得到它，切到 algorithm2 另一邊就消失了。而且只要手邊有改一半、還沒 commit 的東西，想換分支還會被卡住。

### worktree 的解法

讓**同一個 repo，同時在不同資料夾，各自 checkout 不同分支**。每個資料夾看起來、用起來都像普通目錄，可以直接在編輯器裡開、可以各自獨立編譯、跑測試、benchmark，完全不用擔心 commit 或 stash 做到一半的工作。但底層仍由同一份 `.git/` 統一追蹤（歷史只存一次）。

> **對你工作流的意義**：這幾乎就是為「多 agent 並行」量身打造的。一個資料夾給 Claude Code、一個給 Codex CLI、一個給你自己手動實驗。不再有「現在切到哪個分支了？」的困惑。

## 03.2 關鍵指令 + 白話操作

### 四個關鍵指令

```bash
git worktree add <路徑> <分支>     # 建立新 worktree
git worktree list                  # 列出所有 worktree
git worktree remove <路徑>         # 移除 worktree
git worktree prune                 # 清理已不存在的紀錄
```

### 白話操作流程：幫「已存在的分支」開 worktree

假設你的專案在 `/home/alex/projects/kodekloud`，已經有 `feature/algorithm1` 和 `feature/algorithm2` 兩個分支，想讓它們同時可用：

```bash
# 前提：不能對「你正站著的那個分支」開 worktree，
#       所以先切到別的分支（例如 master）
git switch master

# 為兩個已存在的分支各開一個 worktree
git worktree add ../kodekloud-algo1 feature/algorithm1
git worktree add ../kodekloud-algo2 feature/algorithm2
```

> 💬 **對 AI 說**：「我想同時比較 algo1 和 algo2，各開一個 worktree，不要一直切分支」

結果會在專案的**上一層目錄**多出兩個資料夾，各自裝著對應分支的檔案：

```
projects/
├── kodekloud/          # 原始專案
├── kodekloud-algo1/    # → feature/algorithm1
└── kodekloud-algo2/    # → feature/algorithm2
```

> **路徑為什麼用 `../`？** `..`（雙點）代表「目前專案目錄的上一層」。把 worktree 建在上層目錄，而不是塞在專案資料夾裡面，可以保持主專案目錄乾淨、有條理（也避免 worktree 的檔案被誤當成主專案的一部分）。

### 三個新手最容易卡住的點

**雷 ① · 不能對「正在站著的分支」開 worktree**
同一個分支不能同時在兩個地方被簽出。所以要為某分支開 worktree 前，得先 `git switch` 到別的分支（例如 master）。這也是為什麼上面的流程第一步是先切走。

**雷 ② · 用 `-b` 可以「一次建新分支 + 開 worktree」**
如果分支還沒建立，不用先 `git branch` 再 `git worktree add`，一個指令搞定：

```bash
git worktree add -b feature/algorithm3 ../kodekloud-algo3
```

這會同時新增分支 `feature/algorithm3` 並在上層目錄建好對應的 worktree。

**雷 ③ · 切進 worktree 目錄會自動是對應分支**
當你 `cd` 進某個 worktree 資料夾（例如 `kodekloud-algo3/`），你就自動站在它對應的分支（`feature/algorithm3`）上了，不需要再手動 checkout。每個資料夾「天生」綁定一個分支。

### 跟其他做法比一比

| 面向 | git checkout 切分支 | 複製整個資料夾 | git worktree |
|---|---|---|---|
| 同時看兩個分支 | ❌ 辦不到 | ✅ 可以 | ✅ 可以 |
| 磁碟空間 | ✅ 最省 | ❌ 兩倍 | ✅ 幾乎一份 |
| commit 互通 | ✅ 同個 repo 自然互通 | ❌ 兩邊獨立 | ✅ 共用 .git/ |
| 設定 / 工具 | ✅ 完全共用 | ❌ 每份都要重裝 | ✅ 完全共用 |

## 03.3 三種實戰場景

### 情境 A · 緊急 hotfix（經典場景）

```bash
git worktree add ../myapp-hotfix main
cd ../myapp-hotfix
# 修 bug、commit、push，原本的工作目錄完全不動
cd ../myapp && git worktree remove ../myapp-hotfix
```

### 情境 B · Claude Code + Codex CLI 並行（你的核心場景）

```bash
git worktree add ../myapp-claude feature/claude-task
git worktree add ../myapp-codex  feature/codex-task
# 在兩個資料夾各跑一個 agent，互不干擾
# 在主 worktree 做整合決策
```

### 情境 C · 看舊版本 vs 新版本對照

```bash
git worktree add ../myapp-v1 v1.0
# VS Code 同時打開兩個資料夾，並排比對
git worktree remove ../myapp-v1
```

> **2026-04-28 事件的反事實**：當時的學科 / 術科兩條線檔案完全不重疊（`src/data/emergency/` vs `src/modules/practical-exam/`）——這是 worktree 的最佳場景。如果當時開了兩個 worktree，WIP 飄移、切換前要 stash、跑 dev server 跑錯分支，**全部都不會發生**。下個模組會詳細復盤這個事件。

---

# Module 04 · 事件分析：2026-04-28 分支事件

> 真實發生過的「差點搞砸」事件。從時間線、根因到風險暴露，完整復盤。所有前面學到的概念，都會在這裡看到實際應用。

## 04.1 事件背景

2026 年 4 月 28 日，在同一個工作日同時推進兩條獨立工作線：

- **學科線** `dev-a/emergency-procedures-bugs` — 修學科緊急處置程序的內容 bug，最終成為 PR #29。檔案在 `src/data/emergency/`。
- **術科線** `dev-a/exam-emergency-flight-l1` — 原本要新開分支做 L1「緊急處置程序-飛行」demo，最終成為 PR #30。檔案在 `src/modules/practical-exam/`。

兩條線雖然都圍繞「緊急處置」主題，但屬於不同模組，**檔案完全不重疊**——這個事實之後會變得很重要。

> **結果預告**：無資料損失，但流程暴露多處風險。「幾步之差就會出現嚴重問題」——特別是 commit 時若用 `add -A`。

## 04.2 事件時間線

13 個動作，按發生順序。圖示：✓ 一致 · ✗ 偏離 · ⚠ 警訊。

| # | | 動作 |
|---|---|---|
| #1 | ✓ | 在學科分支留下未 commit 的 `procedures.json` + `status.md`（**WIP 暫存中**） |
| #2 | · | 開發者要求轉做術科緊急 demo |
| #3 | ✗ | 助理建議執行 `git checkout -b dev-a/exam-emergency-flight-l1`，但**指令未被實際執行**（誤以為已切） |
| #4 | ✗ | 開發者問「這是另一個分支沒錯吧」，助理答「對」，**但實際仍在學科分支** |
| #5-6 | ✗ | 建立 `emergencyFlightDemoExam.js` 等檔，多輪修改測試——**檔案實際全部寫在學科分支的工作目錄** |
| #7 | ⚠ | 開發者要求 commit，助理才發現分支不對 |
| #8 | ✓ | **補救成功**：補開新分支再 commit。commit 用 specific filenames，只 add 術科檔，學科 WIP 留在工作目錄 |
| #9-11 | ✓ | PR #30 push + merge、處理 PR #28 衝突（2 個檔案，純加法衝突）、PR #28 merge，全部成功 |
| #12 | ⚠ | 自動切回 `dev-a/emergency-procedures-bugs`（仍帶學科 WIP） |
| #13 | ⚠ | 開發者反映「動畫不見了」——**站在學科分支跑 dev server，當然看不到 PR #28 / #30 的內容** |

> **三個關鍵失誤點都集中在 #3-#6**。如果在 #3 之後立刻跑 `git branch --show-current`，後面所有問題不會發生。如果在 #7 commit 時用了 `git add -A` 而不是 specific filenames，術科 PR 會混入學科 WIP，造成不可逆的歷史污染。

## 04.3 單一根因 + 兩個程序疏忽

### 根因

> **在同一個工作目錄並行兩條獨立工作線，但學科線的 WIP 從未被任何形式（commit / stash）暫存，造成分支邊界模糊。**

### 兩個疊加的疏忽

**疏忽 ① · WIP 飄移：未 commit 的改動跟著切分支走**

這是 Git 的**預設行為**，不是 bug——只要未 commit 的改動和目標分支沒衝突，Git 就讓它跟著切過去。設計者的本意是「讓你切過去繼續做」，但對這個場景剛好相反：**你想要的是切過去後，工作目錄完全是新分支的樣子**。

副作用：切過去後工作目錄看起來「兩個分支沒差別」（因為 WIP 一直浮在最上面）、Git 沒主動標記哪些是 WIP、一旦用了 `git add -A`，學科檔就被混進術科 commit。

**疏忽 ② · 未驗證分支就動手：「對話脈絡上應該已切」不能取代「指令確認」**

這是助理那邊的問題。Git 的狀態是**事實問題，不是推論問題**。當開發者反問「這是另一個分支沒錯吧」，助理的「對」是基於假設而非事實。

這個錯誤的危險之處：後果完全取決於後續用什麼指令 commit。`git add <specific files>` 救你一命，`git add -A` 就毀掉一個 PR。中間只差幾個按鍵。

### 為什麼這次能脫險？

> **當被要求 commit 時，助理用了 specific filenames（`git add src/modules/...`），沒打 `git add .`**。這個習慣是這次脫險的真正關鍵。如果當時打的是 `git add . && git commit`，後面什麼補救都來不及。
>
> **換句話說：你已經有「commit 時要選檔」這個防禦性習慣，只是還沒有「切分支前要先處理 WIP」這個前置習慣。** 前者是事後補救、後者是事前隔離，兩者搭配才完整。下個模組的規則就是把「事前隔離」也建立起來。

---

# Module 05 · 規則模板：Git 衛生規則

> 把事件提煉成永久規則。設計哲學：Git 的狀態是事實問題，不是推論問題。三層規則：強制（MUST）、建議（SHOULD）、自動化（AUTOMATION）。

## 05.1 強制規則（MUST）· 給 AI 助理

AI 在執行任何 Git 相關動作時，必須遵守以下五條，無例外。每一條都對應到 2026-04-28 事件中至少一個沒被擋下的失誤點。

### RULE A1 · 切分支後必須驗證

執行 `git checkout`、`git switch`、`git checkout -b` 之後，**下一個寫檔/編輯動作前**，必須先執行 `git branch --show-current` 並把實際輸出回報。

**判斷標準**：如果上一個動作是「建議切分支」，而下一個動作是「寫程式」，中間沒出現 `git branch --show-current` 的實際輸出，即違反此規則。

### RULE A2 · commit 永遠用 specific filenames

預設使用 `git add <specific-file-paths>`，不使用 `git add -A` / `git add .` / `git commit -a`。

唯一例外：開發者明確指示「全部加進去」之類的字眼，而且當下 `git status` 已被檢視，確認沒有跨工作線污染風險。

### RULE A3 · 切分支前必檢查 WIP

執行 `git checkout` 切換分支之前，必須先 `git status`。如果發現 unstaged 或 staged 改動，**停下來、回報、等開發者決策**，從以下三選一：

1. **Commit**：把 WIP 在當前分支 commit（用 specific filenames）
2. **Stash**：`git stash push -m "描述"` 暫存
3. **Worktree**：不切分支，改成在別的目錄開 worktree

### RULE A4 · 並行工作線預設用 worktree

當開發者同時推進**兩條（以上）獨立工作線**，且兩條檔案範圍可預期不重疊時，預設建議使用 `git worktree`，而不是「同一個工作目錄反覆切分支」。

**判斷標準**：檔案範圍不重疊 = 兩條線涉及的目錄/模組沒交集。例如「`src/data/...` vs `src/modules/...`」屬於不重疊；「同一個元件的兩種重構方案」則屬於重疊。

### RULE A5 · 預覽/測試前必驗證分支

跑 `npm run dev`、`npm test`、Storybook、預覽部署、或任何「看到實際結果」的動作前，先 `git branch --show-current` 並回報。

如果開發者問「為什麼新功能不見了 / 壞了」，**第一個檢查項必定是「現在站在哪個分支」**，在懷疑功能本身之前。

## 05.2 建議規則（SHOULD）· 給開發者本人

這層是給你自己的習慣養成，不強制，但養成後會大幅減少 Git 困擾。

- **RULE B1 · 每次 commit 前先 git status**：養成「commit 前先看一眼」的肌肉記憶。一秒鐘的事，可以擋掉八成意外。
- **RULE B2 · git add -A 前先 git diff --staged**：如果你真的要 `add -A`，先看一眼即將被加進去的差異是不是你預期的。特別是工作目錄裡有「不確定還在不在的舊檔」時。
- **RULE B3 · 跑預覽前先看分支**：`npm run dev` 之前先 `git branch --show-current`。要看「最新合併進 main 的功能」必須先 `git checkout main && git pull`。不能站在舊分支等著看新功能。
- **RULE B4 · 完全不重疊的並行工作線 → 直接開 worktree**：當你發現自己準備同時推進兩條工作線，且兩條檔案完全不重疊，先停下來，開 worktree：`git worktree add ../專案名-第二條線 <分支名>`。WIP 飄移的成本遠大於開 worktree 的設定成本。
- **RULE B5 · 重要的 WIP 不過夜**：如果某段 WIP 你打算明天繼續做，今晚至少 stash 起來：`git stash push -m "明天繼續：..."`。明天 `git stash list` 看，`git stash pop` 取回。比讓 WIP 飄一整晚安全得多。

## 05.3 自動化層（AUTO）+ CLAUDE.md 模板

### RULE C1 · .gitignore 必須包含的條目

編輯器（`.vscode/`、`.idea/`）、系統檔案（`.DS_Store`、`Thumbs.db`）、環境變數（`.env` 系列）、相依套件（`node_modules/`）、建置產物（`dist/`）、Claude/AI 工具的本地設定（`.claude/settings.local.json`）。

### RULE C2 · Shell prompt 顯示當前分支（強烈推薦）

讓終端機 prompt 永遠顯示你站在哪個分支。這比每次手動 `git branch --show-current` 更有效——你**眼睛掃到 prompt 就會看到**。Git Bash（Windows）在 `~/.bashrc` 加上：

```bash
parse_git_branch() {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \w\$(parse_git_branch) $ "
```

之後 prompt 會長這樣：`qing@windows ~/myapp (feature/login) $`

### 貼進 CLAUDE.md 的精簡版

把這一段直接放進專案根目錄的 CLAUDE.md，Claude Code 就會在每次 Git 操作時遵守：

```markdown
## Git 衛生規則（嚴格遵守）

執行任何 Git 相關動作時，以下六條為強制規則：

1. 切分支後，寫檔前先 `git branch --show-current` 驗證，
   不根據對話脈絡假設

2. commit 永遠用 specific filenames，不用 `git add -A` / `.`
   （除非開發者明確指示）

3. 切分支前必跑 `git status` 檢查 WIP，有 WIP 先停下來問
   開發者（commit / stash / worktree 三選一）

4. 兩條檔案不重疊的並行工作線，預設建議用 `git worktree`，
   不要在同個目錄切換

5. 跑預覽/測試前必驗證當前分支，「功能消失」類問題
   第一動檢查分支位置

6. 絕不 commit 祕密（.env、API key、token、私鑰），
   commit 前主動掃描；誤推先 rotate 再清歷史

完整規則參見 docs/git-hygiene-rules.md
```

### 應用場景對照表

| 情境 | 適用規則 | 動作 |
|---|---|---|
| AI 建議切分支，我要驗證 | A1 | `git branch --show-current` |
| 有 WIP 但要切分支 | A3, B5 | commit / stash / worktree |
| 兩條獨立工作線並行 | A4, B4 | 開 worktree |
| 「為什麼新功能消失了」 | A5, B3 | 第一動檢查分支位置 |
| terminal 沒顯示分支 | C2 | 設定 prompt（治本） |
| 怕把祕密 commit 上去 | 🔐 A, B | .gitignore + 掃描，specific filenames |
| 不小心把 key 推上 public | 🔐 C | 先 rotate 作廢，再清歷史 force push |

> **結語**：你已經有資深工程師才有的「事後復盤」習慣——把單次經驗轉化成永久規則。這就是 OQ 哲學的本質：把程序疏忽從「會重複發生」變成「不可能再發生」。這份規則的所有條款，都對應到 2026-04-28 事件中**至少一個沒被擋下的失誤點**。

## 05.4 機敏資料：什麼不能進 Git

把 key 或祕密 commit 上 public repo，是用 AI 寫程式的人**最常見、後果最嚴重**的災難。這跟「操作對不對」無關，而是「會不會出大事」——獨立記住。

### A · 永不 COMMIT 的東西

- **API key / token**：OpenAI `sk-…`、GitHub `ghp_`/`gho_`、Google `AIza…`、Telegram bot token…
- **環境變數檔**：`.env`、`.env.local`
- **私鑰**：`id_rsa`、`*.pem`、`-----BEGIN PRIVATE KEY-----`
- **含帳密的連線字串**：`postgres://user:pass@host/db`
- **個資 / 本機資訊**：私人 email、電話、內網 IP、本機路徑
- **工具本地設定**：`.claude/settings.local.json`、`.vscode/`

### B · 預防：三道防線，擋在 commit 之前

1. **`.gitignore` 先擋**：把上面那些列進去（清單見 RULE C1）。沒有 `.gitignore` 的 repo，遲早誤推。
2. **specific filenames**：`git add <檔案>` 指定要加什麼，不要 `git add -A`（RULE A2）。
3. **commit 前看一眼**：`git status` + `git diff --staged`。

> 進階：用 `gitleaks` 或 `git-secrets` 設 pre-commit hook，自動掃描並攔截含祕密的 commit。

> 💬 **對 AI 說**：「commit 前幫我掃一下，有沒有把 .env、key、token 之類的祕密加進去」

### C · 萬一推上去了——刪檔不夠！

把祕密刪掉再 commit **沒有用**：它永遠留在 Git 歷史裡，而且 public repo 幾秒內就被爬蟲掃走。正確處置三步，順序不能反：

```bash
# ① 第一要務：立刻把那把 key 作廢／重新產生（rotate）
#    假設它已外洩——去服務商後台 revoke、產生新的

# ② 從 Git 歷史徹底清掉（不只刪最新版）
git filter-repo --invert-paths --path .env
git push --force

# ③ 假設已外洩：檢查有無被濫用、通知相關方
```

> **順序鐵則**：祕密的損害在「外洩」，不在「commit」。所以**第一步永遠是 rotate（作廢 key）**，清歷史只是第二步——你 force push 前，對方的爬蟲可能早就抓走了。

---

# Module 06 · 實戰小技巧：16 個 Pro Tips

> 前面五個模組打底完了。最後這個模組是你日常會反覆遇到的小情境——PR 開了之後還能加東西嗎？commit 訊息打錯怎麼改？手滑刪錯救得回嗎？分成三組：PR 生命週期、Commit 微操作、救命指令。

## 06.1 PR 生命週期

很多人以為 PR 一開就「定稿」了。錯。**PR 是一個會持續更新的對話框，不是一次性提交**。

### TIP 01 · PR 開了之後繼續加 commit

**情境：** 你開了 PR，reviewer 留言「能不能再加個錯誤處理？」
**做法：** 不需要關掉 PR 重開。直接在**同一個分支**繼續 commit 和 push，PR 頁面會自動更新，把新 commit 也納入這個 PR。

```bash
# 你正在 fix/login-bug 分支上，PR #42 已開
git status                       # 確認還在 fix/login-bug
nano src/login.tsx               # 加錯誤處理
git add src/login.tsx
git commit -m "加入錯誤處理"
git push
# PR #42 自動顯示這個新 commit
```

> 關鍵在「同一個分支」。PR 是「分支 → 目標分支」的綁定關係，只要分支沒換，新 commit 就會自動進這個 PR。

### TIP 02 · PR 已合併後又想改？開新 PR

**情境：** PR #42 已經 merge 進 main，合完才發現有個小錯字。
**做法：** 不能改原 PR（它已關閉）。開新分支、新 PR。

```bash
git checkout main && git pull
git checkout -b fix/login-typo
nano src/login.tsx && git commit -am "修正錯字"
git push -u origin fix/login-typo
# 在 GitHub 開新 PR
```

> 已 merge 的 PR 是歷史紀錄，不該被改動。新問題用新 PR 處理是正確的做法。

### TIP 03 · PR 還沒合併但想暫時收回

**情境：** PR 開了，但你想再思考一下，暫時不希望別人 review。
**做法：** 在 GitHub PR 頁面點「Convert to draft」（轉為草稿）。需要 review 時再點「Ready for review」。

> Draft PR 不會出現在 reviewer 的待辦清單，但你還是可以繼續 push 累積進度。比直接關掉 PR 好——關掉的 PR 雖然可以重開，但會讓討論串看起來很亂。

### TIP 04 · PR 想改目標分支（從 main 改成 develop）

**情境：** PR 開錯了，要合進 develop 不是 main。
**做法：** 在 GitHub PR 頁面，標題下方的 base 分支標籤可以直接點開下拉選單改。不需要關掉 PR 重開。

> 注意改了之後 GitHub 會重新計算 diff，如果原本基於 main 的變更跟 develop 已經有衝突，會在 PR 頁面顯示。

### TIP 05 · PR review 收到一堆建議，我想一次採納

**情境：** Reviewer 在 PR 上留了 8 個「Suggested change」，逐個按「Commit suggestion」很煩。
**做法：** PR 頁面有「Add suggestion to batch」可以收集多個建議，然後一次「Commit suggestions」變成一個 commit。

> 這比手動接受每一個建議再合併乾淨得多——只多一個 commit，不會把 PR 歷史搞亂。

## 06.2 Commit 微操作

Commit 已經做了，才發現訊息有錯字、漏 add 一個檔案、或是想把兩個 commit 合併——這些都不需要 reset 重來。

### TIP 06 · 改最後一個 commit 的訊息

**情境：** 剛 commit 完，發現訊息打錯字。還沒 push。

```bash
git commit --amend -m "修正後的訊息"
```

> ⚠️ **注意：** 已經 push 上去的 commit 不要 amend——這會改變 commit hash，push 上去會被拒絕，強推（`--force`）又會搞亂別人的本機。已 push 的 commit 訊息有錯字就接受吧，或開個新 commit 寫「修正前一個 commit 的描述」。

### TIP 07 · commit 完才發現漏 add 一個檔案

**情境：** 剛 commit 三個檔，結果第四個檔案忘了 add，但其實它應該屬於同一個 commit。還沒 push。
**做法：** add 那個漏掉的檔，然後 amend（不改訊息）：

```bash
git add 漏掉的檔案.md
git commit --amend --no-edit
# --no-edit 沿用原訊息，只把新 staged 的檔案合併進去
```

> 同樣只能用在還沒 push 的 commit 上。

### TIP 08 · 分批 commit：同一個檔案的不同改動

**情境：** 你在一個檔案裡同時做了兩件事——修 bug + 重構。想分成兩個 commit，讓歷史更清楚。
**做法：** 用 `git add -p`（patch 模式），Git 會逐段問你「這段要不要加進暫存區？」

```bash
git add -p src/login.tsx
# @@ -10,7 +10,7 @@
# Stage this hunk [y,n,q,a,d,s,e,?]? y
# @@ -50,7 +50,7 @@
# Stage this hunk [y,n,q,a,d,s,e,?]? n

git commit -m "修正登入驗證 bug"
git add src/login.tsx && git commit -m "重構登入元件"
```

> y = 加、n = 不加、s = 切更小段、q = 結束。這個技巧高手必備，可以讓你的 commit 歷史像精修過的書，而不是隨手記的便條紙。

### TIP 09 · Commit 訊息寫得像樣的格式

**情境：** 過幾週回頭看自己的 commit 歷史，看到 `fix`、`update`、`修改` 這種訊息——然後完全不記得改了什麼。
**做法：** 用 Conventional Commits 格式。範例：

```
feat: 新增登入頁面的記住我選項
fix: 修正手機版選單 z-index 問題
docs: 更新 README 安裝步驟
refactor: 把 login 邏輯抽出成獨立 hook
test: 加入緊急程序的單元測試
chore: 升級 React 到 19
```

> 常用前綴：`feat`（新功能）、`fix`（修 bug）、`docs`（文件）、`refactor`（重構）、`test`（測試）、`chore`（雜事）、`style`（格式）。原則：讓六個月後的自己看一眼就知道這次做了什麼。

### TIP 10 · 把多個 commit 壓成一個（squash）

**情境：** 你在一個分支做事，做了 8 個小 commit（"試試看 A"、"再試試"、"修個 typo"...）。要 merge 進 main 了，不想讓歷史看起來這麼髒。
**做法：** 在 PR 合併時選「Squash and merge」，GitHub 會自動把整個分支的所有 commit 壓成一個 commit 進 main。

> 這是 GitHub 上最常用的合併策略之一，特別適合「探索式開發」的分支。本機操作：`git rebase -i HEAD~8` 然後把後面幾個 `pick` 改成 `squash`（這個比較進階，通常用 GitHub UI 就好）。

## 06.3 救命指令

Git 最有名的特色是「幾乎什麼都救得回來」，但前提是你知道怎麼救。

### TIP 11 · ⭐ 最重要：git reflog — 時光機的時光機

**情境：** 你 reset 太多、checkout 跳錯、或不小心刪掉一個分支——以為某個 commit 永遠消失了。
**做法：** `git reflog` 列出你**所有 HEAD 移動的紀錄**，包括那些「已經沒被任何分支指到」的 commit。30 天內幾乎都救得回來。

```bash
git reflog
# a7e9c04 HEAD@{0}: reset: moving to HEAD~3
# 3f2a8b1 HEAD@{1}: commit: 那個被我 reset 掉的 commit
# 9c1d4e2 HEAD@{2}: commit: 上一個 commit

# 想救回 3f2a8b1?
git reset --hard 3f2a8b1
# 或建一個新分支指過去
git branch rescue 3f2a8b1
```

> 💬 **對 AI 說**：「我剛 reset 太多，重要功能的 commit 不見了，用 reflog 幫我找回來」

> 把這個指令背起來。Claude Code 改壞東西、你 reset 太多、不小心刪分支——**第一反應永遠是先 `git reflog` 看看**，而不是慌張地嘗試「修復」。

### TIP 12 · 放棄工作目錄的修改（還沒 add）

**情境：** Claude Code 改了一堆檔案，改壞了。還沒 add、沒 commit。想全部退回上一個 commit 的狀態。

```bash
git restore .            # 新版語法
git checkout -- .        # 舊版語法，效果一樣

# 只要放棄某個檔案
git restore src/login.tsx
# 把已 stage 的檔案退出暫存區（但保留改動）
git restore --staged 檔案名
```

> ⚠️ **不可逆！** `git restore .` 放棄之後就真的沒了（reflog 也救不回——因為它從來沒被 commit 過）。執行前一定要確定。

### TIP 13 · stash — 暫時放一邊，等等回來

**情境：** 你在改一半，突然要切到別的分支處理另一件事，但又不想為這個半成品做 commit。

```bash
git stash push -m "登入頁面改一半"
# 切過去處理別的事...
git checkout other-branch
# 處理完回來
git checkout original-branch
git stash list           # 看有哪些 stash
git stash pop            # 取最新一個出來
```

> 如果你已經學了 worktree（M03），那 stash 用得會比較少——大部分情境直接開新 worktree 更乾淨。但 stash 還是有它的位置，特別是「真的只是切過去 5 分鐘就回來」的快速操作。

### TIP 14 · cherry-pick — 只挑一個 commit 過來

**情境：** 另一個分支有個很好用的 commit，你只想要那一個，不想 merge 整個分支。

```bash
# 在 feature/A 分支上，看到 feature/B 有個好用的 commit a7e9c04
git checkout feature/A
git cherry-pick a7e9c04
# 把 a7e9c04 的內容複製一份套到 feature/A 上
```

> cherry-pick 在「修了個 bug 在某個分支，想立刻把這個修復套到 main」的場景特別好用。

### TIP 15 · ⭐ 救命卡：出大事了，凍結現場

**情境：** 事情明顯不對了——可能 reset 錯、可能 push 上去的東西有問題、可能 merge 出意外狀況。**停。不要再下指令了。**
**做法：** 立刻做這幾件事：

```bash
# 1. 看清現狀
git status
git log --oneline -10
git reflog | head -20

# 2. 整個資料夾複製一份再說（物理級備份）
cp -r ../myapp ../myapp-backup-$(date +%Y%m%d-%H%M)

# 3. 想清楚再動。需要時找懂的人或 Claude 看這份輸出
```

> 最大的 git 災難都不是某個指令造成的，而是「指令下完發現不對，然後慌張地下更多指令想修復」造成的。**慌張的時候，最重要的指令是停下來。** 另外：如果是已經 push 出去的東西要撤銷，用 `git revert <hash>`（新增一個反向 commit，不改歷史），**永遠不要用 `git push --force`** 去覆蓋公開歷史。

### TIP 16 · 🔐 安全：不小心把 key commit 上去了

**情境：** 你發現 `.env` 或一把 API key 被 commit 了，甚至已經 push 上 public repo。
**做法：** 記住——**刪檔再 commit 沒用**，key 永遠留在歷史，而且 public repo 幾秒內就被爬蟲掃走。三步，順序不能反：

```bash
# ① 第一要務：立刻作廢那把 key（rotate）——假設它已外洩
#    到服務商後台 revoke、產生新的

# ② 從 Git 歷史徹底清掉
git filter-repo --invert-paths --path .env
git push --force

# ③ 把 .env 加進 .gitignore，根治
```

> 為什麼 rotate 排第一？因為祕密的損害在「被盜用」，不在「還在歷史裡」。你 force push 清歷史**之前**，對方的爬蟲可能早就抓走了——作廢 key 才是真正止血。詳見 Module 05 的「機敏資料」一章。

## 06.4 指令速查表

| 想做的事 | 指令 |
|---|---|
| 看現在狀態 | `git status` |
| 看歷史 | `git log --oneline -20` |
| 看當前分支 | `git branch --show-current` |
| 看所有移動紀錄（救命用） | `git reflog` |
| 複製專案到本機 | `git clone <url>` |
| 建立並切換分支 | `git checkout -b <name>` |
| 切換已有分支 | `git checkout <name>` |
| 把檔案放進暫存區 | `git add <file>` |
| 分段加入（精準控制） | `git add -p <file>` |
| 建立快照 | `git commit -m "..."` |
| 改最後 commit 訊息 | `git commit --amend -m "..."` |
| 補 add 漏掉的檔到上一個 commit | `git add X && git commit --amend --no-edit` |
| 放棄未 add 的修改 | `git restore .` |
| 退出暫存區（保留改動） | `git restore --staged .` |
| 暫存當前進度 | `git stash push -m "..."` |
| 取回暫存 | `git stash pop` |
| 退回上一個 commit（保留變更） | `git reset HEAD~1` |
| 退回上一個 commit（丟掉變更） | `git reset --hard HEAD~1` |
| 安全撤銷已 push 的 commit | `git revert <hash>` |
| 從別處挑一個 commit | `git cherry-pick <hash>` |
| 合併分支 | `git merge <branch>` |
| 同步主線（用 rebase 接最新版） | `git pull --rebase --autostash origin main` |
| 只查看遠端有沒有更新（不合併） | `git fetch origin` |
| 推到遠端 | `git push origin <branch>` |
| 第一次推新分支（設定對應） | `git push -u origin <branch>` |
| 建立 worktree | `git worktree add <path> <branch>` |
| 建立 worktree + 新分支 | `git worktree add -b <branch> <path>` |
| 列出 / 移除 worktree | `git worktree list / remove <path>` |
| 把祕密從歷史徹底清掉 | `git filter-repo --invert-paths --path .env` |

---

# 附錄 · 給 Qing 的下一步

讀完這六個模組，你不缺概念了。差的是「把概念轉成日常肌肉記憶」這一步。下面是針對你具體情境的部署清單，按優先順序排列。

### ① 立刻可做（10 分鐘）

設定 shell prompt 顯示當前分支（規則 C2）。Git Bash 的話，打開 `~/.bashrc`，把 Module 05 第三層的那段腳本貼進去。重開終端機，你的 prompt 會永遠提醒你站在哪個分支。這是**單次設定、永久受益**的事，也是 2026-04-28 事件最簡單就能擋下的環節。

### ② 本週可做（1 小時）

把 Module 05 第三層那段「貼進 CLAUDE.md 的精簡版」放到你常用專案的 CLAUDE.md。先挑兩三個你最常用 Claude Code 的專案，把規則段落貼進各自的 CLAUDE.md，讓 Claude Code 在這些專案裡自動遵守。

### ③ 下次有「兩條獨立工作線」時試 worktree

下次當你發現自己準備同時推進兩條檔案不重疊的工作線（像 2026-04-28 的學科 / 術科那樣），**不要再用切分支的方式**。直接開兩個 worktree（別忘了：先 `git switch` 離開要開 worktree 的分支，新分支用 `-b` 一次建好）。第一次嘗試會有點不習慣，但用過一次之後，「在同一目錄反覆切分支」會變成你不想做的事。

### ④ 把這份手冊歸檔進你的知識庫

這份 Markdown 加上前面提到的 `git-hygiene-rules.md` 規則模板，放進你的筆記庫對應的技術筆記分類。未來你需要參考、需要傳給別人、需要寫文章時，這份就是你的素材庫。

## 結語

這份手冊的真正價值不在 Git 的指令——那些任何文件都查得到。它的價值在於把「**程序紀律**」這件事變得具體：從 2026-04-28 的真實失誤，提煉出規則，讓未來的 Claude Code 和未來的你，都不會再栽在同個地方。

你已經有資深工程師才有的事後復盤習慣。把單次經驗轉化成永久規則——**這就是 OQ 哲學的本質，也是這份手冊存在的理由**。

> Git 的指令再多，都比不上一個簡單的習慣：**切分支後跑一次 `git branch --show-current`**。把這個動作變成肌肉記憶，你已經贏過 90% 的開發者。

*— 完 —*
