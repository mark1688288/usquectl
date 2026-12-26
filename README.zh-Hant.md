# usquectl

[English](README.md) | **繁體中文**

一個零外部依賴嘅純 Zsh 管理腳本，用於喺 macOS 上以 `launchd` 使用者服務穩定運行 [usque](https://github.com/Diniboy1123/usque)（Cloudflare WARP MASQUE SOCKS5 代理），並內建免 `sudo`、不斷線嘅背景自動 log 輪替功能。

---

## 點解需要 `usquectl`？

直接透過 macOS `launchd` 執行 `usque socks --always-reconnect` 時，日常維護會遇到幾個常見痛點：

- `launchd` 會以附加模式（`O_APPEND`）開啟 log 檔案，但唔會自動輪替或截斷，長期運行會令 log 無限膨脹。
- 服務運行期間直接刪除或重新命名 log 檔，磁碟空間並唔會即時釋放，因為 `launchd` 仍持有原本嘅檔案描述子（FD）。
- 直接手打 `launchctl` 指令既繁瑣，亦容易遇到 `bootout` → `bootstrap` 非同步競爭錯誤（`Bootstrap failed: 5`），或喺重啟時誤殺正在連線中嘅代理。

`usquectl` 將成套生命週期封裝成單一 `/bin/zsh` 腳本，提供安全嘅 `launchd` 控制、統一 log 檔、自動 `copytruncate` + `gzip` 輪替、外置設定檔同清晰嘅診斷輸出。

---

## 主要功能

- **macOS `launchd` 服務管理**
  - 於使用者 GUI domain（`gui/$UID`）安裝及管理 `com.user.usque`（啟用 `RunAtLoad`、`KeepAlive`、`ThrottleInterval=5`）。
  - 安裝時自動清除 `usque` 執行檔嘅 macOS 隔離屬性（`com.apple.quarantine`）。
  - 卸載時輪詢等待非同步 `launchctl bootout` 完成，避免 `Bootstrap failed: 5` 競爭錯誤。
  - 冪等 `start`（服務已在運行時唔會誤殺重啟而斬斷連線）；`restart` 會自動重新載入設定並更新 plist。
  - 產生 plist 時自動跳脫 XML 特殊字元，經 `plutil -lint` 驗證後原子覆寫（內容無變更時自動略過重複寫入）。
- **高效能零 Fork（Zero-Fork）原生架構**
  - 善用 macOS `/bin/zsh` 內建模組 `zsh/stat`（`zstat`）、`zsh/datetime`（`$EPOCHSECONDS`、`strftime`）、原生浮點運算及 `REPLY` 變數回傳機制，徹底消除外部 `awk`、`stat`、`date`、`cat`、`id` 子程序與 `$(...)` subshell 開銷。
  - 採用按需載入（Lazy Loading）單一覆寫式 i18n 字典；每小時背景 `logs rotate --quiet` 檢查喺未達容量門檻時**全程 0 fork、耗時 < 2 ms** 即刻返回。
  - 單次 `launchctl print` 純 Zsh 解析服務狀態，並優先以 `lsof -a -p <PID>` 精準檢查單一程序埠號。
  - 於 macOS APFS 檔案系統上優先使用寫入時複製（Copy-on-Write，`cp -c` / `clonefile`）瞬間建立零寫入日誌快照（非 APFS 磁碟自動無縫切換至 `cp -p`）。
- **免 `sudo`、不斷線自動 Log 輪替**
  - 將 `stdout` 與 `stderr` 合併寫入單一 `usque.log`。
  - 同步安裝獨立背景 LaunchAgent（`com.user.usque.logrotate`，設為 `ProcessType=Background` 及 `LowPriorityBackgroundIO=true`），透過 `< 2 ms` 零 Fork 極速路徑定時檢查檔案大小（預設每小時一次）。
  - 採用 **APFS CoW 瞬間快照 + 原地截斷**（`cp -c` → `: > usque.log` → 離線 `gzip`），保留原檔 inode，唔會中斷現有 SOCKS5 連線。
  - 以目錄鎖防止並發輪替衝突（附殘留鎖自動復原），並自動淘汰超出數量上限嘅舊 `.gz` 備份。
- **就手嘅 Log 管理 CLI**
  - 支援即時追蹤（`tail -F`）、單次檢視（`--no-follow`）、自訂行數（`-n`）、空間統計（`logs size`）、手動／強制輪替（`logs rotate`），以及一鍵清理並匯報釋放空間（`logs clear`）。
- **外置設定檔（`usquectl.conf`）**
  - 無需修改腳本本身即可自訂監聽位址、埠號、額外 `usque` 參數及 log 輪替上限，並內建數值驗證同 `usquectl config init` 範本產生器。
- **清晰診斷工具與設定漂移偵測（Config Drift Detection）**
  - `status` 顯示真實運行狀態、PID、已運行時間、port 監聽／衝突偵測、log 容量、輪替排程健康度與設定來源。
  - **設定漂移偵測**：當修改咗 `usquectl.conf` 但尚未重啟時，`usquectl status` 會以純 Zsh 自動比對現有已載入嘅 LaunchAgent plist，針對**實際運行中嘅埠號**檢查監聽狀態（避免改 port 後誤判服務離線），並醒目提示待套用變更（例如 `[待重啟套用 -> 127.0.0.1:1099]`）及提醒執行 `usquectl restart`。
  - `test` 透過 SOCKS5 代理連線至 Cloudflare `cdn-cgi/trace`（附逾時保護與純 Zsh 解析），以 HTTP Keep-Alive 重用連線同時量測真實 1-RTT 延遲與首次連線（含 TLS 握手）總耗時，並摘要 WARP 狀態、出口 IP、地區／節點及協定。
- **Zsh Tab 自動補全**
  - 內建 `usquectl completion zsh` 補全腳本產生器，完整支援所有主指令、子指令（`logs`、`config`、`completion`）及選項參數（`--lang`、`--purge`、`--force`、`--timeout` 等）嘅自動補全與說明提示。
- **內建多語言（i18n：英文與繁體中文）**
  - 預設統一使用英文（`en`），確保終端機與 `launchd` 環境行為一致；採用按需載入單一字典設計，可隨時透過 `--lang zh`、環境變數 `USQUECTL_LANG=zh` 或 `usquectl.conf` 切換至繁體中文。

---

## 前置需求

- macOS 與系統內建 `/bin/zsh`
- 已準備好 `usque` 執行檔及註冊完成嘅 `config.json`，並放於以下路徑：
  ```text
  ~/Library/Application Support/usque/
  ├── usque         # 可執行檔（chmod +x）
  └── config.json   # 已註冊嘅 usque WARP 設定檔
  ```

---

## 安裝與設定

### 1. 加上執行權限（並可選加入 `PATH`）

```zsh
chmod +x /path/to/usquectl

# 可選：建立符號連結至 PATH 目錄（例如 ~/.local/bin 或 /usr/local/bin）
mkdir -p ~/.local/bin
ln -sf /path/to/usquectl ~/.local/bin/usquectl
```

> **提示：** 若路徑包含空格（例如放於 `~/Library/Application Support/usque/usquectl`），請使用 `"$HOME/Library/Application Support/usque/usquectl"` 或 `~/"Library/Application Support/usque/usquectl"`（雙引號內嘅 `~` 唔會展開）。
>
> **備註：** 產生 logrotate LaunchAgent 時，`usquectl` 會透過 `${0:A}` 解析符號連結嘅真實路徑。日後若搬動腳本本體位置，重新執行一次 `usquectl install` 即可（`usquectl status` 亦會主動提醒路徑失效）。

### 2. 安裝並啟動 LaunchAgents

```zsh
usquectl install
```

執行後會自動完成：
1. 移除 `~/Library/Application Support/usque/usque` 嘅 `com.apple.quarantine` 屬性。
2. 產生並載入 `~/Library/LaunchAgents/com.user.usque.plist` 與 `~/Library/LaunchAgents/com.user.usque.logrotate.plist`。
3. 啟動 SOCKS5 代理（預設 `127.0.0.1:1080`）及每小時自動 log 輪替排程。
4. 若由舊版升級，會自動清理殘留嘅 `stdout.log` 與 `stderr.log`。

### 3. 驗證服務狀態

```zsh
usquectl status
usquectl test
```

![usquectl status 輸出畫面，顯示服務、代理監聽、日誌容量、輪替排程與設定狀態](imgs/usquectl_status.png)

### 4. 啟用 Zsh Tab 自動補全（可選）

`usquectl` 內建 Zsh 自動補全腳本產生器（`usquectl completion zsh`），按 `Tab` 即可即時顯示指令、子指令同選項說明：

![usquectl 主指令 Zsh Tab 自動補全選單](imgs/usquectl_main_menu.png)

可任選以下其中一種方式啟用：

**方式一：於 `~/.zshrc` 動態載入（最簡單）**

```zsh
# 加入至 ~/.zshrc（放於 compinit 或 Oh My Zsh 之後）
source <(usquectl completion zsh)
```

**方式二：寫入 `$fpath` 補全目錄（啟動速度更快，推薦）**

可直接複製以下通用一鍵指令執行（會自動檢查並建立 `~/.zshrc`、將 `fpath` 置於 `nvm` 嘅 `bash_completion` 等提前執行 `compinit` 嘅工具之前、若尚未啟用 `compinit`／Oh My Zsh 則自動補加、清除舊 `.zcompdump` 快取並重載 Zsh；重複執行亦安全冪等）：

```zsh
mkdir -p ~/.zsh/completions && usquectl completion zsh > ~/.zsh/completions/_usquectl
touch ~/.zshrc
grep -qxF 'fpath=(~/.zsh/completions $fpath)' ~/.zshrc || {
  { echo 'fpath=(~/.zsh/completions $fpath)'; cat ~/.zshrc; } > ~/.zshrc.tmp && mv ~/.zshrc.tmp ~/.zshrc
}
grep -Eq 'compinit|oh-my-zsh\.sh' ~/.zshrc || echo 'autoload -Uz compinit && compinit' >> ~/.zshrc
rm -f ~/.zcompdump* && exec zsh
```

> **Powerlevel10k 用戶提示：** 若有啟用 Powerlevel10k Instant Prompt，建議改為手動將 `fpath=(~/.zsh/completions $fpath)` 放於 instant-prompt 區塊**之後**（並位於 `oh-my-zsh.sh`／`compinit` **之前**），再執行 `rm -f ~/.zcompdump* && exec zsh`。

---

## 自訂設定（`usquectl.conf`）

`usquectl` 開箱即用。如需調整埠號、參數或 log 上限而唔想直接修改腳本，可於以下路徑建立設定檔：

```text
~/Library/Application Support/usque/usquectl.conf
```

可直接執行以下指令產生附註解嘅範本（加上 `--lang zh` 可直接產生繁體中文註解並預設寫入 `USQUECTL_LANG="zh"`）：

```zsh
usquectl --lang zh config init
# 或產生預設英文範本：
usquectl config init
```

### 設定檔範例與項目說明

設定檔採用標準 Zsh 語法：

```zsh
# 介面語言（"en" = 英文 [預設]，"zh" = 繁體中文）
USQUECTL_LANG="zh"

# SOCKS5 監聽位址與埠號
BIND="127.0.0.1"
PORT=1080

# 傳遞給 `usque socks` 的額外參數（zsh 陣列）
EXTRA=(-s zt-masque.cloudflareclient.com)

# 自動日誌輪替設定（copytruncate + gzip，不會中斷連線）
LOG_MAX_SIZE_MB=5        # 單一 usque.log 超過多少 MB 時觸發輪替（>= 1）
LOG_KEEP_COUNT=3         # 最多保留幾份 .gz 壓縮備份（設為 0 則僅截斷清空而不留備份）
LOG_CHECK_INTERVAL=3600  # 背景排程檢查間隔（秒，預設 3600 = 每小時，>= 60）
```

| 變數名稱 | 預設值 | 限制條件 | 說明 |
| --- | --- | --- | --- |
| `USQUECTL_LANG` | `"en"` | `"en"` 或 `"zh"`（亦支援 `zh-Hant`、`zh-HK`、`zh-TW`） | CLI 輸出與說明訊息嘅顯示語言 |
| `BIND` | `"127.0.0.1"` | 不可為空 | `usque socks -b` 綁定位址 |
| `PORT` | `1080` | 整數 `1–65535` | `usque socks -p` 監聽 TCP 埠號 |
| `EXTRA` | `(-s zt-masque.cloudflareclient.com)` | Zsh 陣列 | 附加至 `usque socks` 嘅額外參數（唔需要時可設為 `EXTRA=()`） |
| `LOG_MAX_SIZE_MB` | `5` | 整數 `>= 1` | 觸發自動輪替嘅檔案大小門檻（MB） |
| `LOG_KEEP_COUNT` | `3` | 整數 `>= 0` | 保留 `.gz` 壓縮檔份數上限（`usque.log.1.gz` … `.N.gz`）；設為 `0` 表示只截斷唔留備份 |
| `LOG_CHECK_INTERVAL` | `3600` | 整數 `>= 60` | 背景 logrotate LaunchAgent 嘅 `StartInterval` 檢查間隔（秒） |

### 語言切換與優先順序（`i18n`）

`usquectl` 嚴格預設為英文（`en`），唔會讀取或修改系統 POSIX `LANG` / `LC_ALL`，避免影響子程序編碼。語言決定優先順序由高至低如下：

1. **CLI 全域參數**：`usquectl --lang zh status`（或 `usquectl status --lang=zh`）
2. **環境變數**：`USQUECTL_LANG=zh usquectl status`
3. **設定檔**：`~/Library/Application Support/usque/usquectl.conf` 內嘅 `USQUECTL_LANG="zh"`
4. **內建預設值**：`en`

修改完 `usquectl.conf` 後，執行重啟即可將新設定套用到兩個 LaunchAgent plist：

```zsh
usquectl restart
```

> **備註：** 若修改咗 `usquectl.conf` 但未執行重啟，`usquectl status` 會自動偵測設定漂移（Config Drift），繼續檢查目前實際運行中嘅監聽埠號，並提醒你執行 `usquectl restart` 套用新設定。

隨時可檢視目前生效嘅完整設定及是否已載入 `usquectl.conf`：

```zsh
usquectl config show
```

---

## 指令參考

### 服務管理

| 指令 | 說明 |
| --- | --- |
| `usquectl install` | 產生兩個 plist、啟動主服務與背景輪替排程，並自動清走舊版 `stdout.log`／`stderr.log` |
| `usquectl start` | 啟動服務（已在運行時唔會誤殺重啟）；若輪替排程未載入亦會同步啟用 |
| `usquectl stop` | 卸載 `com.user.usque` 並等待 `bootout` 完成 |
| `usquectl restart` | 停止、重新讀取 `usquectl.conf` 重新產生兩個 plist（套用所有已變更設定）並重啟 |
| `usquectl status` | 預設指令。顯示服務狀態、PID／運行時間、實際 port 監聽狀況、log 容量、輪替狀態、設定來源及未套用嘅設定漂移提示 |
| `usquectl uninstall` | 卸載並刪除兩個 LaunchAgent plist（預設保留 logs 與設定檔） |
| `usquectl uninstall --purge` | 同上，並一併清空 `logs/` 目錄（永遠保留 `usque`、`config.json` 與 `usquectl.conf`） |

### Log 管理

![usquectl logs 子指令 Zsh Tab 自動補全選單](imgs/usquectl_logs_menu.png)

| 指令 | 說明 |
| --- | --- |
| `usquectl logs` | 以 `tail -n 80 -F` 即時追蹤 `usque.log`（自動適應截斷與輪替） |
| `usquectl logs -n 200 --no-follow` | 只輸出最後 200 行後結束 |
| `usquectl logs size` | 顯示現行 log 大小與門檻比例、`.gz` 備份清單與時間、總佔用空間及排程狀態（別名：`stats`） |
| `usquectl logs rotate` | 當 `usque.log` 超過 `LOG_MAX_SIZE_MB` 時執行輪替 |
| `usquectl logs rotate --force` | 無論目前大小為何，立即強制執行一次 copytruncate + gzip 輪替 |
| `usquectl logs clear` | 原地清空 `usque.log`、刪除所有 `.gz` 備份及任何殘留舊檔，並顯示釋放空間（別名：`clean`） |
| `usquectl logs clear --current-only` | 只原地清空現行 `usque.log`，保留 `.gz` 備份 |
| `usquectl logs clear --archives-only` | 只刪除 `.gz` 備份（及殘留舊檔），保留現行 `usque.log` |

### 診斷與設定

| 指令 | 說明 |
| --- | --- |
| `usquectl test` | 經 `socks5h://${BIND}:${PORT}` 測試連線，摘要顯示 WARP 狀態、IP、地區／節點、HTTP／TLS 協定、真實 1-RTT 延遲與首次握手耗時 |
| `usquectl test --raw` | 輸出完整原始 `https://cloudflare.com/cdn-cgi/trace` 內容 |
| `usquectl test --timeout 15` | 自訂 `curl` 最大逾時秒數（預設：`10` 秒） |
| `usquectl config [show]` | 檢視目前生效設定與設定檔載入狀態 |
| `usquectl config init [--force]` | 建立附註解嘅 `usquectl.conf` 範本（加 `--force` 覆寫現有檔案） |
| `usquectl config path` | 輸出 `usquectl.conf` 檔案路徑（方便搭配 `open` 或 `$EDITOR`） |
| `usquectl completion [zsh]` | 輸出 Zsh Tab 自動補全腳本（可執行 `usquectl completion --help` 查看安裝說明） |
| `usquectl help` / `-h` / `--help` | 顯示指令說明 |

> **提示：** 任何指令均可加上 `--lang <en|zh>` 臨時切換顯示語言；設定環境變數 `NO_COLOR=1` 則可停用終端機彩色輸出（當輸出導向 pipe 時亦會自動停用）。

---

## 檔案與目錄結構

```text
~/Library/Application Support/usque/
├── usque                         # usque 執行檔（需自行準備）
├── config.json                   # usque WARP 設定檔（需自行準備）
├── usquectl.conf                 # 可選嘅 usquectl 自訂設定檔
└── logs/
    ├── usque.log                 # 統一現行 log（合併 stdout + stderr）
    ├── usque.log.1.gz            # 最新一份輪替壓縮檔
    ├── usque.log.2.gz            # 次新輪替壓縮檔
    └── usque.log.3.gz            # 最舊保留壓縮檔

~/Library/LaunchAgents/
├── com.user.usque.plist          # 主 SOCKS5 代理 LaunchAgent
└── com.user.usque.logrotate.plist# 背景定時 log 輪替 LaunchAgent
```

---

## 授權條款

本專案採用 [MIT 授權條款](LICENSE)。
