# DNS 解析之旅 — 遞迴查詢模擬器

單檔 `index.html`（無外部相依），zh-Hant UI，手機優先。

## 功能
- 輸入網域與紀錄類型（A / AAAA / CNAME / MX / TXT），動畫呈現 Stub → 遞迴解析器 → Root → TLD → 權威伺服器的查詢路徑，含每跳延遲。
- 自動播放與逐步模式。
- 真實快取邏輯：答案、CNAME 與 NXDOMAIN 負回應皆依 TTL 快取，介面即時倒數、到期移除；快取命中走捷徑。
- CNAME 連鎖跟隨（含跨區域、迴圈偵測 → SERVFAIL）、NXDOMAIN（未知 TLD／未註冊 SLD／區域內無此名）、NODATA。
- 內建區域資料庫（example.com / .net / .tw / .org）在頁面上完整公開。

## 運作方式
`resolve(name, type, cache, now)` 是純函式引擎：先查快取，未命中則依序向 Root、TLD、權威伺服器做迭代查詢並處理轉介，CNAME 則遞迴跟隨目標。延遲為各層級基準值加名稱雜湊抖動（確定性）。`window.__app` 暴露引擎供測試。

## 注意（簡化）
每層級只畫一台代表伺服器；不模擬 DNSSEC、EDNS、任播、DoH/DoT；只快取答案與負回應（不快取 NS 委派）；IP 皆為 RFC 5737 文件保留位址。教育用途，非真實解析。
