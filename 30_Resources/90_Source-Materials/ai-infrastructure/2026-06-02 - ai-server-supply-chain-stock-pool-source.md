---
title: AI 伺服器供應鏈股票池補充原始資料
source: 使用者提供的 Inbox 筆記
created: 2026-06-02
updated: 2026-06-14
para: resource
tags: [ai-infrastructure, supply-chain, investing, watchlist]
status: source-material
---

# AI 伺服器供應鏈股票池補充原始資料

**結論：不夠完整。**
前一版比較像「核心代表股清單」，不是完整供應鏈股票池。若要做投資研究，至少還要補上 **CoWoS 設備/材料、測試設備、連接器/線束、電源供應器、機櫃/導軌、BESS/儲能、工程建置** 這幾類。

原因是 AI server bottleneck 已經不是單純 GPU、HBM、CoWoS，而是包含 rack、液冷、電源、網通、連接器、電力設備與 data center 工程。市場資料也指出台灣 AI server 供應鏈涵蓋 substrate、thermal、power、server ODM 等多段，且 data center 電力設備也成為獨立投資主題。([DIGITIMES Asia][1])

## 建議補完整版

| 瓶頸位置                              |    前表是否足夠 | 應補充的供應商 / 股票                                                                                                                                                                                                                                                                            |
| --------------------------------- | --------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CoWoS / 2.5D 先進封裝**             |        不夠 | 除 TSM、ASX、AMKR、2330、3711 外，可補 **BESI、TOWA、DISCO、Advantest、Teradyne、KLA、Onto、Camtek、Scientech 辛耘 3583、弘塑 3131、萬潤 6187、均豪 5443、志聖 2467**。重點是 CoWoS 擴產會帶動封裝設備、測試、檢查、濕製程與自動化。                                                                                                               |
| **HBM / HBM3e / HBM4**            |      部分足夠 | 前表列 MU 但不完整。應補 **SK hynix、Samsung Electronics**，只是韓股不是美股/台股；美股還可觀察 **AMAT、LRCX、KLAC、TER、ONTO、MKSI** 等記憶體與封裝設備鏈。SK hynix 因 HBM 需求大增，近期市值與獲利明顯受 AI memory 推動。([The Wall Street Journal][2])                                                                                               |
| **一般 DRAM / NAND / SSD**          |        尚可 | 可再補 **Samsung、SK hynix、Kioxia、Sandisk / WDC、Seagate、Kingston 非上市、南亞科 2408、華邦電 2344、群聯 8299、威剛 3260、十銓 4967**。                                                                                                                                                                           |
| **ABF 載板 / 高階基板**                 | 台股尚可，美股不足 | 台股 **欣興 3037、景碩 3189、南電 8046** 是核心；也可補 **臻鼎-KY 4958、台光電 2383、台燿 6274、金像電 2368、健鼎 3044**，但後幾檔較偏 PCB / CCL / server board，不是純 ABF。                                                                                                                                                        |
| **先進製程 3nm / 2nm**                |      基本足夠 | 核心仍是 **TSM / 2330**；設備鏈可補 **ASML、AMAT、LRCX、KLAC、TEL、日本設備股**。若只限美股/台股，前四檔較好用。                                                                                                                                                                                                            |
| **液冷 / 散熱模組**                     |        不夠 | 除 **VRT、NVT、MOD、2308、3017、3324、3653、2421、6284** 外，可補 **AOSL、AAON、Carrier CARR、Trane TT、Johnson Controls JCI、佳必琪 6197、奇鋐 3017、雙鴻 3324、健策 3653、建準 2421、尼得科超眾 6230、晟銘電 3013、勤誠 8210**。nVent 被市場視為 AI data center electrical connection / thermal management 受益股之一。([Investors][3])         |
| **ODM 整櫃整合 / AI server rack**     |        尚可 | 前表有 **DELL、HPE、SMCI、2317、2382、3231、6669、2356**。可再補 **廣達 2382、緯穎 6669、鴻海 2317、緯創 3231、英業達 2356、神達 3706、華碩 2357、技嘉 2376、華擎 3515、勤誠 8210、晟銘電 3013、川湖 2059**。鴻海與台灣 AI supply chain 仍受 AI server demand 帶動。([Reuters][4])                                                                    |
| **高速網通 / switch / 光模組 / 線纜**      |        不夠 | 美股可補 **NVDA、AVGO、MRVL、ANET、CIEN、COHR、LITE、AAOI、FN、GLW、APH、TEL**；台股可補 **台光電 2383、聯亞 3081、上詮 3363、眾達-KY 4977、華星光 4979、光聖 6442、波若威 3163、前鼎 4908、鴻海 2317、智邦 2345、啟碁 6285**。                                                                                                                 |
| **UPS / PDU / switchgear / 電力設備** |     美股可再補 | 前表有 **VRT、ETN、GEV、NVT、2308、1503、1519、1513**。可補 **Hubbell HUBB、Powell POWL、Emerson EMR、Rockwell ROK、Schneider ADR SBGSY、Siemens ADR SIEGY、ABB ABBNY、Legrand ADR LGRDY**。Barclays 近期列出的 AI electrical equipment 受益股包含 GE Vernova、Vertiv、Eaton、Hubbell、nVent、Powell 等。([Investing.com][5]) |
| **大型變壓器 / 配電變壓器**                 |        不夠 | 美股補 **GEV、ETN、HUBB、POWL、ABBNY、SIEGY、SBGSY**；台股補 **華城 1519、士電 1503、中興電 1513、亞力 1514、樂事綠能 1529**。GE Vernova 已揭露資料中心相關 electrification 訂單與 backlog 顯著成長。([Investors][6])                                                                                                                   |
| **資料中心機房 / 併網 / 電力接入**            |        不夠 | 美股補 **DLR、EQIX、VRT、ETN、GEV、PWR、MTZ、FIX、FLNC、NVT**；台股可看 **台達電 2308、華城 1519、士電 1503、中興電 1513、亞力 1514**。NVIDIA 相關 data center 電力架構已開始把 nVent、Siemens、Fluence 等納入合作生態。([Investors][7])                                                                                                      |

## 我會把股票池分成三層

### 1. 核心代表股，前表大致有涵蓋

| 類別            | 美股              | 台股                       |
| ------------- | --------------- | ------------------------ |
| 先進製程 / CoWoS  | TSM             | 2330                     |
| HBM / Memory  | MU              | 2408、8299、3260           |
| AI server ODM | DELL、HPE、SMCI   | 2317、2382、3231、6669、2356 |
| 電力設備          | VRT、ETN、GEV、NVT | 2308、1519、1503、1513      |

### 2. 應該補進研究清單

| 類別                          | 美股                                    | 台股                                           |
| --------------------------- | ------------------------------------- | -------------------------------------------- |
| 半導體設備 / 封裝設備                | ASML、AMAT、LRCX、KLAC、TER、ONTO、MKSI     | 3583、3131、6187、5443、2467                     |
| 高速網通 / 光通訊                  | AVGO、MRVL、ANET、COHR、LITE、AAOI、APH、TEL | 2383、3081、3363、4977、4979、6442、3163、2345      |
| 液冷 / 機構件                    | VRT、NVT、MOD、AAON、CARR、TT、JCI          | 3017、3324、3653、2421、6230、6197、8210、3013、2059 |
| 電力工程 / Data center buildout | PWR、MTZ、FIX、FLNC                      | 2308、1519、1503、1513、1514                     |

### 3. 較偏題材，需小心驗證營收占比

| 類別          | 例子                     | 風險                                         |
| ----------- | ---------------------- | ------------------------------------------ |
| 光通訊小型股      | AAOI、4979、3163、4908    | 波動大，客戶認證與出貨不穩                              |
| 液冷二線股       | 部分 pump、connector、機構件廠 | 題材熱，但實際 AI server 營收占比可能低                  |
| 電力設備二線股     | 小型變壓器、電機工程股            | 接單不等於獲利，交期與毛利要確認                           |
| CoWoS 設備材料股 | 部分台灣設備股                | 很多是間接受益，需確認是否真的進入 TSMC / OSAT supply chain |

## 修正後的簡化結論

**前表大約涵蓋 60～70% 的核心代表股，但不夠完整。**

最明顯缺口是：

1. **半導體 / CoWoS 設備鏈**：ASML、AMAT、LRCX、KLAC、TER、ONTO、3583、3131、6187
2. **連接器 / 線束 / 機櫃零組件**：APH、TEL、GLW、2059、8210、3013
3. **光通訊 / switch supply chain**：ANET、AVGO、MRVL、COHR、LITE、2383、3081、4979、6442
4. **AI data center 電力工程與儲能**：PWR、MTZ、FIX、FLNC、HUBB、POWL
5. **台股液冷二線與機構件**：6230、6197、8210、3013、2059

**若你的目標是建立追蹤清單，建議分成「核心股」與「延伸供應鏈」，不要全部混在同一張表，不然會把真正瓶頸供應商和題材股混在一起。**

[1]: https://www.digitimes.com/news/a20260213VL211/2026-ai-server-supply-chain-data-substrate.html?utm_source=chatgpt.com "AI server tracker: Power, substrate, and thermal split on ..."
[2]: https://www.wsj.com/business/sk-hynix-joins-trillion-dollar-club-alongside-nvidia-tsmc-b71fc8a0?utm_source=chatgpt.com "SK Hynix Joins Trillion-Dollar Club Alongside Nvidia, TSMC"
[3]: https://www.investors.com/stock-lists/stock-spotlight/ai-stock-nvent-electric-nvt-stock-eyes-new-entry-earnings-surge-ai-infrastructure/?utm_source=chatgpt.com "This AI Stock On 60% Run Eyes New Entry As Earnings Surge"
[4]: https://www.reuters.com/world/asia-pacific/taiwan-raises-2026-gdp-growth-outlook-964-2026-05-29/?utm_source=chatgpt.com "Taiwan raises 2026 GDP growth outlook to 16-year high on strong AI demand"
[5]: https://www.investing.com/news/stock-market-news/powering-ai-barclays-lists-top-us-electrical-equipment-stocks-to-own-93CH-4615761?utm_source=chatgpt.com "Powering AI: Barclays Lists Top US Electrical Equipment ..."
[6]: https://www.investors.com/news/ai-data-center-ge-vernova-gev-stock/?utm_source=chatgpt.com "AI Leader GE Vernova: Data-Center Customers 'Are Struggling To Get Projects Across The Line'"
[7]: https://www.investors.com/news/ai-data-center-supplier-fluence-soars-nvidia-partnership/?utm_source=chatgpt.com "AI Data Center Supplier Fluence Soars On Nvidia Partnership"

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |

