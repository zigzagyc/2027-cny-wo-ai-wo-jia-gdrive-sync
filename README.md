# 🎭《我「AI」我家》（Google Docs 自動同步展示版）

本倉庫為 **`gdrive-stage-publisher` 獨立展示與自動同步測試站**（與原倉庫 `2027-cny-wo-ai-wo-jia` 完全分開，互不干擾）。

- **🌐 線上互動排練與演出台（獨立 GitHub Pages）**：https://zigzagyc.github.io/2027-cny-wo-ai-wo-jia-gdrive-sync/
- **📄 綁定的 Google Docs 劇本源**：[《我「AI」我家》2027 春節短劇劇本（自動同步源）](https://docs.google.com/document/d/1r3GkQ3aQwzqsAwa8Lrcxz3QcKGtZVST_kNNeFQjZ8DE/edit)
- **⏰ 排程同步**：每日美東午夜 `00:00`（`CRON_TZ=America/New_York 0 0 * * *`）自動增量比對同步，亦支援寫手在 Google Docs 留批註 `#更新`／`#發布` 或頂部 `[立即更新]` 觸發更新。
- **📜 變更日誌**：見 [sync_changelog.md](sync_changelog.md)
