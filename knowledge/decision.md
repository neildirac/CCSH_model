# 決策紀錄

只記錄目前無法由 repo 或已連線服務自行解決的阻塞項目，並附上建議做法。條件改變後回來更新結果。

## 推送目的地

- **狀態：已解決**。已建立 `neildirac/CCSH_model` fork，設為 `origin`；原 repo `timcsy/CCSH_model` 設為 `upstream`。本地文件變更已推送至 fork 的 `main`，並抓取遠端確認內容一致。
- **結果：**直接 `git push` 因本機缺少 GitHub 憑證無法完成；改用已連線的 GitHub 寫入功能推送。後續可用 `origin`/`upstream` 清楚區分個人 fork 和來源 repo。

## W01、W02 影像

- **狀態：待素材**。`references/inbox/` 只有 `.gitkeep`，repo 中沒有對應原片或畫格。
- **推薦：**提供 W01、W02 影片，或各自包含梯級、入口矮牆、木扶手及桌子位置的連續畫格。素材加入後先登記在素材分析紀錄，再實作幾何校正。
- **後續：**素材未到前，繼續處理不依賴這些影像的文件與程式工作；不猜測樓梯尺寸或路線接點。

## 遠端非預設分支

- **狀態：已檢視，暫不合併**。`upstream/codex/west-landing-370` 比 `main` 多 30 個 commit，包含多處西棟模型、路線、測試和校正文件修改；GitHub 搜尋沒有找到這個分支的 pull request。該分支文件說明照片、影片和比對圖留在本機，現有 checkout 也沒有這些素材。
- 原始 repo 的 `upstream/main` 已抓取；相較 fork `main` 沒有額外 commit。`origin/main` 多出的兩個 commit 是本次知識文件提交。
- **推薦：**先保留為獨立工作線，不直接合併到 `main`。大量場景幾何及路線改動需要同素材核對，且非預設分支沒有 PR 說明或審查紀錄。
- **後續：**目前按 `main` 路線繼續；取得對應素材或有正式合併依據後，再比較該分支的改動。
