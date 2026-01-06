# PM_DESIGN.md - UDP PCM-to-AMR 即時轉碼伺服器

## 專案簡介

本專案旨在開發一個基於 Linux 平台的 UDP 伺服程式，使用 C 語言撰寫，主要功能為即時接收 PCM 音訊封包、壓縮為 AMR 格式後回傳，並同步錄音存檔。系統採用 OpenCORE AMR-NB 函式庫進行音訊編碼，支援 8kHz、16-bit、mono 格式的 PCM 輸入，輸出為 MR122 模式的 AMR-NB 壓縮資料。整體設計為單向串流處理，達成「邊收邊轉邊回傳邊錄音」的即時需求。

---

## MVP 分級

### MVP1 - 核心功能（必要）
- UDP socket 建立與監聽
- PCM 封包接收與解析
- AMR-NB 編碼器初始化與編碼
- AMR 資料即時回傳
- AMR 檔案寫入（含標準檔頭 `#!AMR\n`）

### MVP2 - 穩定性與可用性
- 命令列參數支援（port 設定）
- 錯誤處理與日誌輸出
- 優雅關閉機制（signal handling）
- 基本效能監控（封包計數）

### Future - 未來擴充
- 多客戶端支援（session 管理）
- 動態 AMR bitrate 切換
- 雙向通訊支援
- 網路抖動緩衝（jitter buffer）
- 統計報表輸出

---

## 任務清單

| # | 任務名稱 | 分類 | 說明 |
|---|----------|------|------|
| 1 | 建立專案結構 | 環境準備 | 建立 src/、inc/ 目錄，撰寫 Makefile，確認 libopencore-amrnb 可正常連結 |
| 2 | UDP socket 初始化 | MVP1 | 實作 socket 建立、bind 指定 port、設定 non-blocking（視需求）|
| 3 | PCM 封包接收迴圈 | MVP1 | 實作 recvfrom 主迴圈，取得封包內容與來源位址 |
| 4 | AMR 編碼器初始化 | MVP1 | 呼叫 Encoder_Interface_init() 建立編碼器實例 |
| 5 | PCM-to-AMR 編碼實作 | MVP1 | 呼叫 Encoder_Interface_Encode()，使用 MR122 模式將 PCM 轉為 AMR |
| 6 | AMR 資料回傳 | MVP1 | 使用 sendto 將編碼後的 AMR 資料傳回原發送端 |
| 7 | AMR 檔案寫入 | MVP1 | 開啟 output.amr，首次寫入檔頭，後續 append AMR frame |
| 8 | 命令列參數處理 | MVP2 | 支援 `-p <port>` 參數設定監聽埠號 |
| 9 | Signal 處理機制 | MVP2 | 捕捉 SIGINT/SIGTERM，優雅關閉 socket 與檔案 |
| 10 | 錯誤處理與日誌 | MVP2 | 統一錯誤訊息輸出格式，加入關鍵操作的 log |
| 11 | 編碼器資源釋放 | MVP2 | 程式結束時呼叫 Encoder_Interface_exit() 釋放資源 |
| 12 | 整合測試 | 驗證 | 使用測試工具發送 PCM 封包，驗證回傳與錄音功能正確性 |

---

## 後續設計與實作注意事項

### 音訊格式相關
- AMR-NB 每個 frame 處理 160 samples（20ms @ 8kHz）
- 輸入 PCM 為 16-bit signed little-endian，每 frame 需 320 bytes
- UDP 封包大小應為 320 bytes 的倍數，否則需處理不完整 frame

### 編碼器使用注意
- MR122 模式每 frame 輸出約 32 bytes（含 frame header）
- 編碼器為有狀態物件，不可多執行緒共用同一實例
- 編碼失敗時應 log 並跳過該 frame，不中斷服務

### 網路與檔案 I/O
- UDP 為無連線協定，需保存每個封包的來源位址以便回傳
- 檔案寫入應考慮 buffering 策略，避免頻繁 disk I/O
- 程式異常終止時應確保檔案正確關閉（signal handler 處理）

### 效能考量
- 單執行緒設計應足以應付單一串流
- 若需支援多客戶端，考慮使用 select/poll/epoll 或多執行緒架構
- AMR 編碼為 CPU 密集操作，需評估處理延遲

### 相依性
- 編譯時需連結 `-lopencore-amrnb`
- 執行環境需安裝 libopencore-amrnb（如 Ubuntu: `apt install libopencore-amrnb0`）
