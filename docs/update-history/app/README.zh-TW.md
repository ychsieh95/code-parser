# 應用程式更新記錄

機器人與 CLI 使用者能察覺的變更。

## 未發行

### 番號與漫畫解析

從訊息的每一行找出影片番號，以及 nhentai、wnacg 與 JM 漫畫編號，取得標題與封面，並回覆含連結的訊息。訊息有多行時會附上摘要。

### 直接查詢與搜尋

新增 `/parse`、`/find_code`、`/find_comic`、`/search`、`/get_latest` 與 `/get_suggestion`，以及對應的 CLI 選項 `--search`、`--filter`、`--get-latest` 與 `--get-suggestion`。

### 說明與更新記錄

新增列出命令的 `/help`、`/status`，以及顯示機器人近期變更的 `/updatelog`。

### JM 封面還原

將 JM 打亂的第一頁重組後，再存為封面。

### wnacg 漫畫

支援查詢 `w123456` 與 `wn123456` 編號的 wnacg 漫畫，先前機器人會回覆尚未支援。

### 訊息刪除

新增 `/enable_message_deletion` 與 `/disable_message_deletion`，可選擇解析後是否刪除原始訊息。

### CLI 通知

使用 `--notify` 時，會將 CLI 結果傳送到 Discord webhook 或 Telegram 頻道。

### 解析模式

新增管理員命令，可依頻道開啟或關閉番號與漫畫解析、查看所有頻道的狀態，以及設定重試次數與間隔。

### 已讀動作

新增「標示為已讀」按鈕與 `/set_read_action`。所有能看到該頻道的人都按下後，機器人會將結果標示為已移除或刪除。已讀紀錄在重新啟動後仍會保留，`/clear_invalid_message` 可移除已刪除訊息的紀錄。
