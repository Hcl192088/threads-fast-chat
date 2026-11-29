# AGENTS.md

本資料夾為 `threads-fast-chat` 獨立 Git 倉庫（`origin`：`https://github.com/Hcl192088/threads-fast-chat.git`），供電腦 Tampermonkey 與 iPhone Safari 腳本管理器直接從 GitHub 更新。

## 修改與發布規範
1. **同步版本號**：每次修改 `threads-fast-chat.user.js` 時，務必同步遞增以下三處版本號：
   - `threads-fast-chat.meta.js` 的 `@version`
   - `threads-fast-chat.user.js` 的 `@version`
   - `threads-fast-chat.user.js` 的 `SCRIPT_VERSION`
2. **語法驗證**：提交前先執行 `node --check threads-fast-chat.user.js` 確認無語法錯誤。
3. **自動提交並推送至 GitHub**：每次完成本資料夾的檔案修改並驗證通過後，直接執行 `git add`、`git commit` 與 `git push origin main` 推送到 GitHub，無需等使用者另外提醒。
