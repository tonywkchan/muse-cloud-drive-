# 雲端硬碟 · GitHub Drive（獨立版）

一個單檔、零依賴嘅雲端硬碟網頁 app，**直接用你自己嘅 GitHub repo 做儲存**。
唔經 Muse、唔經任何第三方伺服器：瀏覽器直接呼叫 GitHub REST API。

> English summary: a single-file, dependency-free cloud-drive web app that uses
> your own GitHub repository as storage via the GitHub REST API, called directly
> from the browser. No backend, no third-party server. UI is Traditional Chinese.

## 功能

- 深藍＋青綠介面、繁體中文；頂部「儲存空間」卡顯示 **真實數字**：
  檔案總大小、檔案／資料夾數目、GitHub 報告嘅 repo 大小。
  GitHub repo 冇固定總配額，所以**唔會顯示假嘅總量／可用空間**；
  進度條以 1 GB 為參考刻度（GitHub 建議 repo 保持 1 GB 以下），唔係配額。
- 單擊資料夾開啟、單擊檔案預覽（文字／Markdown／JSON 原始碼、圖片）；
  麵包屑＋返回、搜尋（全 repo 過濾）、排序（名稱／大小）、清單／格狀切換。
  - 註：Git Trees API 唔提供檔案修改時間，所以冇「修改時間」排序，唔會造假。
- 拖曳檔案入視窗上傳（有 overlay 同上傳佇列），或撳「上傳檔案」；
  新建資料夾（用 `.gitkeep` 佔位，介面唔顯示佢）；下載；刪除（要確認）。
- **每次上傳／刪除／新建資料夾都係一個 Git commit**，舊版本留喺 Git 歷史。
- 載入／下載失敗會停留喺原頁／原查看器，顯示原因同「重新載入」，唔會自動返主頁。
- 重新載入頁面會回復你所在資料夾同開緊嘅檔案。
- 改名／移動：未提供（經 API 安全實作需要逐檔 commit，容易出錯，所以寧願唔做假功能；
  需要時喺 GitHub 網頁做）。

## 點樣用

### 1. 準備一個 repo

喺 GitHub 開一個新 repo（**建議 Private**），例如 `muse-cloud-drive`。
可以係空 repo，第一個檔案上傳時會自動建立分支。

### 2. 建立 fine-grained token（約 1 分鐘）

1. GitHub → 右上頭像 → **Settings** → 左下 **Developer settings** →
   **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
   （或者直接去 <https://github.com/settings/personal-access-tokens/new>）。
2. **Token name** 隨意，例如 `cloud-drive`；**Expiration** 揀一個到期日（例如 90 日）。
3. **Repository access** 揀 **Only select repositories**，只揀你嘅雲端硬碟 repo。
4. **Permissions → Repository permissions → Contents** 揀 **Read and write**。
   其他權限全部唔好俾。
5. 撳 **Generate token**，複製 token（只會顯示一次）。

### 3. 開 app 連接

開 `index.html`（本機檔案、GitHub Pages 或任何靜態 hosting 都得），
填 owner（你嘅 GitHub 用戶名）、repo 名、分支（通常 `main`）同 token，
撳「儲存並連接」。

### Token 安全（重要）

- Token **只儲存在你部裝置瀏覽器嘅 localStorage**，唔會寫入程式碼或 repo，
  亦唔會傳去 GitHub 以外任何地方。
- 任何攞到 token 嘅人都可以讀寫呢個 repo，所以：只俾一個 repo、只俾 Contents
  權限、設定到期日、唔好喺公用電腦用。
- 唔用嗰陣撳 app 入面「移除 token／登出」；亦可以隨時喺 GitHub
  Settings → Developer settings 撤銷 token。
- **唔好將 token 貼入任何檔案、commit 或聊天訊息。**

## 限制（老實講）

- **單檔上限 50 MB**（超過會被 app 阻止；25 MB 以上上傳前會警告）。
  原因：GitHub Contents API 用 base64 傳檔（體積脹約 1/3），GitHub 單檔硬上限
  100 MB，瀏覽器記憶體亦要負荷。大檔請用 GitHub 網頁或 git 工具上傳。
- Repo 總大小：GitHub 建議保持 1 GB 以下（硬性上限約 5 GB 會被警告／限制）。
  呢個唔係 150 GB 雲端硬碟，係一個 git repo。
- 每次上傳都係 commit，刪咗嘅檔案仍留喺 Git 歷史，repo 大小唔會即時縮細。
- 檔案清單用 Git Trees API 一次過載入；repo 檔案極多時 GitHub 可能截斷清單，
  app 會顯示警告，唔會扮完整。
- 上傳進度：瀏覽器 fetch 唔提供上傳百分比，佇列只顯示階段（讀取／編碼／上傳中），
  唔會顯示假百分比。
- 預覽：文字檔 2 MB 以下、圖片可預覽；其他格式請下載後開啟。

## 部署方式：一個 repo 定兩個 repo？

| 方案 | 點運作 | 取捨 |
|---|---|---|
| **A. 一個 private repo（程式＋檔案）** | `index.html` 同你嘅檔案放同一個 private repo；喺自己電腦開檔案用，或用任何靜態 hosting 私下部署 | 檔案最私隱。**但 GitHub Pages 免費版唔支援 private repo**（Pages 要 public repo，或付費 GitHub Pro/Team 先可以用 private repo 發佈 Pages），所以冇免費公開網址，要本機開或者自己 hosting |
| **B. Public 程式 repo + Private 檔案 repo（建議）** | 呢個 app 放 public repo 用 GitHub Pages 免費發佈網址；你嘅檔案放另一個 private repo，app 用 token 連去 private repo | 有免費網址、任何裝置開到；檔案仍然 private（token 只俾 private repo）。Public repo 入面只有 app 程式碼，冇你嘅檔案同 token，公開冇問題 |

無論邊個方案，**檔案 repo 都應該係 private**，token 只授權俾檔案 repo。

## 本機測試

```sh
cd github-independent-drive
python3 -m http.server 8000
# 開 http://localhost:8000
```

直接雙擊 `index.html`（file://）亦可以開到介面；連接 GitHub API 需要網絡。
