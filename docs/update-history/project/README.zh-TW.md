# 專案更新記錄

部署、工具與文件的變更。

## 未發行

### 機器人結構

將機器人拆分為 `bot/main.py`、`bot/db.py` 與 `bot/commands/` 下的命令群組，並將共用的爬蟲與傳送程式移至 `utils/`。

### 程式開發代理指示

新增 `CLAUDE.md`，說明提交訊息規則：不要加入 `Co-Authored-By:` trailer 或其他 AI 署名。

### 貢獻、隱私與安全性文件

新增 `docs/CONTRIBUTING.md`、`docs/PRIVACY.md`、`docs/SECURITY.md` 與本更新記錄。內容涵蓋貢獻者的手動檢查與命令規則；機器人讀取的訊息、儲存的資料與連線的網站；以及權杖、特權 intent 與部署的信任邊界。

### 部署腳本

新增將機器人安裝為 systemd 使用者服務的 `quick-build.sh`、`deploy/discord-bot-code-parser.service` 單元檔，以及 `scripts/copy_to_ubuntu.sh`。

### README

重寫 README，加入徽章、完整的 CLI 選項、必要的 intent、`quick-build.sh`，以及修正後的訊息刪除行為。
