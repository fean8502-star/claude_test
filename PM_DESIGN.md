# PM_DESIGN.md - UDP PCM-to-AMR 轉換伺服器

## 專案簡介

本專案旨在開發一個基於 Linux 平台的 UDP 伺服程式，使用 C 語言實作。主要功能為接收 8kHz、16-bit、mono PCM 音訊封包，透過 OpenCORE AMR-NB 函式庫（MR122 模式）即時壓縮成 AMR 格式，並同步完成兩項任務：將壓縮後的 AMR 資料回傳給原始發送端，以及將資料持續寫入本地錄音檔 `output.amr`。整體設計強調低延遲的單向串流處理，實現「邊收邊轉邊回傳」的即時音訊轉換架構。

---

## MVP 分級

### MVP1（核心功能 - 必須完成）
- UDP Socket 建立與監聽
- PCM 資料接收
- AMR 編碼器初始化與編碼
- AMR 資料回傳至來源端
- AMR 檔案寫入（含標準檔頭）

### MVP2（穩定性與可用性）
- 錯誤處理與日誌記錄
- 命令列參數支援（port 設定）
- 優雅關閉機制（signal handling）
- 基本效能監控

### Future（未來擴展）
- 多執行緒處理支援
- 多種 AMR 編碼模式選擇
- 統計報表輸出
- 設定檔支援
- 多來源端同時處理

---

## 任務清單

| # | 任務名稱 | 分類 | 說明 |
|---|----------|------|------|
| 1 | 建立專案目錄結構 | 環境建置 | 規劃 src/、inc/、Makefile 等基本目錄與檔案配置 |
| 2 | 設計 UDP Socket 模組 | MVP1 | 實作 socket 建立、bind、監聽指定 port 的功能 |
| 3 | 實作 PCM 資料接收邏輯 | MVP1 | 從 UDP 封包中提取 payload 並準備送入編碼器 |
| 4 | 整合 OpenCORE AMR-NB 初始化 | MVP1 | 呼叫 Encoder_Interface_init 建立編碼器實例 |
| 5 | 實作 PCM-to-AMR 編碼功能 | MVP1 | 使用 Encoder_Interface_Encode（MR122 模式）進行壓縮 |
| 6 | 實作 AMR 資料回傳功能 | MVP1 | 將編碼後的 AMR 資料透過同一 socket 回傳給來源端 |
| 7 | 實作 AMR 檔案寫入功能 | MVP1 | 建立 output.amr 並寫入標準檔頭 "#!AMR\n"，後續 append AMR 資料 |
| 8 | 實作主迴圈整合 | MVP1 | 整合接收→編碼→回傳→寫檔的完整流程 |
| 9 | 加入錯誤處理機制 | MVP2 | 處理 socket 錯誤、編碼失敗、檔案寫入失敗等情境 |
| 10 | 實作命令列參數解析 | MVP2 | 支援 -p/--port 參數指定監聽埠號 |
| 11 | 實作 Signal Handler | MVP2 | 處理 SIGINT/SIGTERM 實現優雅關閉，釋放資源 |
| 12 | 加入日誌輸出功能 | MVP2 | 記錄啟動資訊、收發封包統計、錯誤訊息 |
| 13 | 撰寫 Makefile | 環境建置 | 編寫編譯腳本，連結 libopencore-amrnb |
| 14 | 整合測試與驗證 | 測試 | 使用測試工具驗證完整流程正確性 |

---

## 後續設計與實作注意事項

### 技術考量
1. **Buffer 大小設計**：PCM 每 frame 為 160 samples（20ms @ 8kHz），即 320 bytes；AMR MR122 每 frame 約 32 bytes，需確保 buffer 配置正確。
2. **AMR 檔頭格式**：output.amr 開頭必須寫入 6 bytes 的標準檔頭 "#!AMR\n"（0x23 0x21 0x41 0x4D 0x52 0x0A）。
3. **編碼器資源管理**：需在程式結束時呼叫 Encoder_Interface_exit 釋放編碼器資源。

### 效能考量
1. **即時性要求**：編碼與回傳需在下一個封包到達前完成，避免累積延遲。
2. **檔案 I/O 優化**：考慮使用 buffered write 減少磁碟 I/O 次數。

### 相依性
1. **函式庫安裝**：需確保系統已安裝 libopencore-amrnb-dev。
2. **編譯連結**：Makefile 需加入 `-lopencore-amrnb` 連結選項。

### 測試建議
1. 使用 `nc -u` 或自製測試程式發送 PCM 資料。
2. 驗證 output.amr 可被標準 AMR 播放器正確解碼。
3. 比對回傳的 AMR 資料與檔案內容一致性。
