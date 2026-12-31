# 盤勢站

將本目錄的 HTML、CSS、JavaScript、圖示及 manifest.webmanifest 放入網站的 market-board 子目錄，保留相對路徑。無須建置，請勿發布 .git 目錄。

首次開啟請輸入 HTTPS 行情服務網址，或貼上完整的 /api/quotes 網址，按「驗證並儲存」。日後可在「編輯」的「行情 API 設定」修改、測試或清除。網址只保存在目前瀏覽器的 localStorage，同來源頁面也能讀取。請勿填入金鑰、帳密或含憑證的網址。

行情服務須允許網站來源以 GET 讀取下列介面。/api/config 提供初始卡片，/api/quotes 提供行情快照，/api/sparks 提供歷史走勢，/api/stream 提供 SSE 推播。反向代理應停用推播緩衝和快取。卡片版面只存於瀏覽器。推播尚未接通或重連期間保留「快照」標示。
