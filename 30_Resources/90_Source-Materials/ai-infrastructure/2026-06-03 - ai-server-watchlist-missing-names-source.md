---
title: AI server watchlist 漏網名單補充
source: 使用者提供的 inbox 研究稿，含公司公告、Reuters、NVIDIA、Investor's Business Daily 等連結
created: 2026-06-03
updated: 2026-06-14
para: resource
tags: [ai-server, ai-infrastructure, investing, semiconductor, power, optical-networking, connectivity]
status: source-material
---

# AI server watchlist 漏網名單補充

> 原始補充資料。已整合重點到 [AI 伺服器供應鏈瓶頸與股票池研究](../../20_AI-Infrastructure/2026-06-02%20-%20ai-server-supply-chain-bottlenecks-stock-pool.md) 與 [AI Server 相關美股代號列表](../../../90_Outputs/2026-06-02%20-%20ai-server-us-stock-ticker-watchlist.md)。本檔保留來源脈絡與查證線索。

**結論：有。除了 STM，AI ASIC / AI data center watchlist 還漏掉幾個重要方向：**

1. **800VDC / SiC / GaN 電源半導體**：Infineon、onsemi、TI、Monolithic Power、Power Integrations、Navitas
2. **PCIe / CXL / retimer / connectivity**：Astera Labs、Credo、Rambus
3. **矽光子 / CPO / 光互連**：Coherent、Lumentum、MACOM、Semtech、Ciena
4. **BMC / Server management chip**：信驊 Aspeed
5. **EDA / IP / ASIC 基礎設施**：Synopsys、Cadence、Arm、Rambus
6. **儲能 / AI data center power buffering**：Fluence

---

## 建議補進 Watchlist 的漏網之魚

| 類別                                        | 公司                 |                 代號 | 為什麼要補                                                                                                                                     |
| ----------------------------------------- | ------------------ | -----------------: | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **800VDC / SiC / GaN 電源半導體**              | Infineon           | **IFNNY / IFX.DE** | 已加入 NVIDIA MGX AI Factory ecosystem，支援 800VDC power architecture；產品涵蓋 Si、SiC、GaN，從 800V 轉到 50V、12V、6V。([Semiconductor Today][1])          |
| **800VDC / SiC 電源半導體**                    | onsemi             |             **ON** | 與 NVIDIA 合作推動 800VDC power architecture，用於下一代 AI data center。([onsemi][2])                                                                |
| **800VDC 電源 IC**                          | Texas Instruments  |            **TXN** | TI 發布與 NVIDIA 合作的 800VDC AI data center power solution，目標是從 800V 到處理器供電只需兩段轉換。([Texas Instruments][3])                                    |
| **高效率電源管理 IC**                            | Monolithic Power   |           **MPWR** | AI server / data center power density 上升，MPWR 是高效率 power management 代表股；但需追蹤 AI data center 營收占比。                                         |
| **GaN 電源**                                | Power Integrations |           **POWI** | 公司針對 next-generation AI data center 推出 1250V / 1700V PowiGaN，對應 800VDC 架構。([Power Integrations][4])                                       |
| **GaN / SiC 電源**                          | Navitas            |           **NVTS** | Navitas 白皮書直接對應 NVIDIA 800VDC AI computing infrastructure，屬高風險小型題材股。([Navitas Semiconductor][5])                                          |
| **AI connectivity / PCIe / CXL / UALink** | Astera Labs        |           **ALAB** | Astera 定位為 rack-scale AI connectivity，產品涵蓋 CXL、Ethernet、NVLink Fusion、PCIe、UALink。([Astera Labs][6])                                      |
| **AEC / data center connectivity**        | Credo              |           **CRDO** | Credo 是 AI data center connectivity 供應商，AEC 產品用於降低功耗與延伸連接距離；近期收購 DustPhotonics，切入矽光子。([Barron's][7])                                      |
| **CPO / Optical DSP / custom silicon**    | Marvell            |           **MRVL** | 已在前表，但應提高權重；Marvell 預期 custom chip business 到 FY2029 超過 100 億美元，且 800G / 1.6T optical interconnect 需求強。([Reuters][8])                     |
| **矽光子 / 光通訊**                             | Coherent           |           **COHR** | NVIDIA 宣布投資 Coherent，用於 photonics 技術與產能擴張。([Reuters][9])                                                                                  |
| **矽光子 / 光通訊**                             | Lumentum           |           **LITE** | NVIDIA 宣布投資 Lumentum，用於 photonic technology；Lumentum 將擴建新 fab。([Reuters][9])                                                              |
| **光通訊 / CPO 延伸**                          | MACOM              |           **MTSI** | 可列入光互連 / RF / optical components 延伸觀察，但 ASIC server 直接度低於 COHR、LITE、MRVL。                                                                 |
| **光通訊 / signal integrity**                | Semtech            |           **SMTC** | 可列入 data center optical / signal chain 延伸觀察，直接度中等。                                                                                        |
| **高速光網路設備**                               | Ciena              |           **CIEN** | AI data center 對 optical networking 需求提高；市場已把 Ciena 視為 AI optical networking 受益者之一。([Investors.com][10])                                  |
| **BMC / server management chip**          | 信驊 Aspeed          |        **5274.TW** | AI server rack 使用 BMC 數量增加，信驊曾表示 GB200/NVL72 rack 的 BMC 用量較 H100 rack 大幅提升。([Taipei Times][11])                                           |
| **記憶體介面 / IP**                            | Rambus             |           **RMBS** | HBM、DDR5、CXL、PCIe 等高速記憶體與介面 IP 受 AI ASIC / server 架構升級帶動。                                                                                 |
| **EDA / ASIC design flow**                | Synopsys           |           **SNPS** | AI ASIC tape-out 增加，EDA、IP、verification 工具使用量上升。                                                                                          |
| **EDA / ASIC design flow**                | Cadence            |           **CDNS** | 同上，受益於 CSP / ASIC design service / advanced-node tape-out 增加。                                                                             |
| **CPU / IP / chiplet ecosystem**          | Arm                |            **ARM** | AI ASIC、DPU、控制晶片與資料中心自研晶片可能使用 Arm IP。                                                                                                     |
| **儲能 / power buffering**                  | Fluence            |           **FLNC** | Fluence 與 NVIDIA、Siemens、nVent 合作 AI data center reference electrical / power architecture，用儲能處理 AI workload 對電網的衝擊。([Investors.com][12]) |

---

## 我會優先補進的 10 檔

| 優先級 | 代號                 | 公司                 | 放入原因                                                     |
| --: | ------------------ | ------------------ | -------------------------------------------------------- |
|   高 | **ALAB**           | Astera Labs        | AI rack-scale connectivity、PCIe/CXL/UALink/NVLink Fusion |
|   高 | **CRDO**           | Credo              | AEC + data center connectivity + silicon photonics       |
|   高 | **IFNNY / IFX.DE** | Infineon           | 800VDC、SiC、GaN、NVIDIA MGX power ecosystem                |
|   高 | **ON**             | onsemi             | 800VDC AI data center power architecture                 |
|   高 | **TXN**            | Texas Instruments  | 800VDC 電源 IC reference design                            |
|   高 | **COHR**           | Coherent           | NVIDIA photonics 投資、光互連產能                                |
|   高 | **LITE**           | Lumentum           | NVIDIA photonics 投資、雷射 / optical components              |
|  中高 | **5274.TW**        | 信驊                 | AI server BMC / management chip                          |
|  中高 | **POWI**           | Power Integrations | GaN power，對應 800VDC AI data center                       |
|  中高 | **FLNC**           | Fluence            | AI data center power buffering / 儲能架構                    |

---

## 修正後的 AI ASIC / AI data center 分層

| 分層                                        | 核心股票                                               |
| ----------------------------------------- | -------------------------------------------------- |
| **ASIC 設計 / Custom silicon**              | AVGO、MRVL、GOOGL、AMZN、MSFT、META、2454、3661、3443、3035 |
| **晶圓 / 封裝 / HBM**                         | TSM、2330、MU、ASX、3711                               |
| **AI connectivity / retimer / CXL / AEC** | **ALAB、CRDO、RMBS**                                 |
| **矽光子 / CPO / 光互連**                       | **COHR、LITE、MTSI、SMTC、CIEN、STM**                   |
| **800VDC / SiC / GaN / 電源半導體**            | **STM、IFNNY、ON、TXN、MPWR、POWI、NVTS**                |
| **高階 PCB / CCL / ABF**                    | 2383、2368、3037、3189、8046、6274                      |
| **ODM / 整櫃 / 機構件**                        | 2382、2317、6669、3231、2356、8210、2059                 |
| **液冷 / 電力設備 / 儲能**                        | VRT、ETN、GEV、NVT、FLNC、2308、1519、1503、1513           |
| **Server management / BMC**               | **5274.TW**                                        |

---

## 最容易被忽略但值得追的三條線

### 1. **AI connectivity：ALAB、CRDO**

AI ASIC server 不只缺晶片，也會卡在 scale-up / scale-out connectivity。Astera 的定位涵蓋 CXL、Ethernet、NVLink Fusion、PCIe、UALink；Credo 則主打 AEC 與 data center connectivity，且收購 DustPhotonics 後切入矽光子。([Astera Labs][6])

### 2. **800VDC power semiconductor：IFNNY、ON、TXN、POWI**

NVIDIA 指出 AI rack power density 正從數十 kW 走向 100kW 以上，甚至未來每 rack 可能接近 MW 等級；800VDC 架構的目的就是降低銅線、降低損耗、提高效率。這條線除了 VRT、ETN、GEV，也應看功率半導體。([NVIDIA Developer][13])

### 3. **矽光子 / CPO：COHR、LITE、STM、MRVL、CRDO**

NVIDIA 對 Lumentum、Coherent 的投資，以及 STM PIC100 進入 300mm 高量產，都顯示 AI data center 的瓶頸正在從單純算力延伸到光互連。STM 表示 PIC100 產能計畫到 2027 年增加超過四倍，且客戶有長期產能預留。([Reuters][9])

**簡化結論：除了 STM，最該補的漏網之魚是：ALAB、CRDO、IFNNY、ON、TXN、POWI、COHR、LITE、5274.TW、FLNC。**

[1]: https://www.semiconductor-today.com/news_items/2026/may/infineon-nvidia-290526.shtml "Infineon joins NVIDIA’s MGX AI Factory ecosystem"
[2]: https://www.onsemi.com/company/news-media/press-announcements/en/onsemi-collaborates-with-nvidia-to-accelerate-transition-to-800-vdc-power-solutions-for-next-generation-ai-data-centers?utm_source=chatgpt.com "onsemi Collaborates with NVIDIA to Accelerate Transition ..."
[3]: https://www.ti.com/about-ti/newsroom/news-releases/2026/2026-03-16-ti-unveils-complete-800-vdc-power-architecture-for-future-generation-ai-data-centers-with-nvidia.html?utm_source=chatgpt.com "TI unveils complete 800 VDC power architecture for future ..."
[4]: https://www.power.com/ai-data-center?utm_source=chatgpt.com "PowiGaN for Next-Generation AI Data Centers"
[5]: https://navitassemi.com/wp-content/uploads/2025/10/Redefining-Data-Center-Power-GaN-and-SiC-Technologies-for-Next-Gen-800-VDC-Infrastructure.pdf?utm_source=chatgpt.com "GaN and SiC Technologies for Next-Gen 800 VDC ..."
[6]: https://asteralabs.gcs-web.com/?utm_source=chatgpt.com "Investor Relations - Astera Labs"
[7]: https://www.barrons.com/articles/credo-technology-earnings-stock-price-cf919da4?utm_source=chatgpt.com "Credo Stock Falls. Why 157% Revenue Growth Isn't Enough in the AI Era."
[8]: https://www.reuters.com/technology/marvell-technology-forecasts-quarterly-revenue-above-estimates-2026-05-27/?utm_source=chatgpt.com "Marvell sees custom chip revenue topping $10 billion by 2029 as AI demand grows"
[9]: https://www.reuters.com/technology/nvidia-invest-2-billion-photonic-product-maker-lumentum-2026-03-02/?utm_source=chatgpt.com "Nvidia to invest $2 billion each in Lumentum, Coherent to bolster AI processors"
[10]: https://www.investors.com/research/earnings-preview/broadcom-stock-fiber-optic-leader-ciena-lead-another-ai-earnings-bonanza/?utm_source=chatgpt.com "Broadcom Stock, Fiber Optic Leader Ciena Lead Another AI Earnings Bonanza"
[11]: https://www.taipeitimes.com/News/biz/archives/2024/11/16/2003826961?utm_source=chatgpt.com "Aspeed posts bullish outlook on AI"
[12]: https://www.investors.com/news/ai-data-center-supplier-fluence-soars-nvidia-partnership/?utm_source=chatgpt.com "AI Data Center Supplier Fluence Soars On Nvidia Partnership"
[13]: https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/ "Building the 800 VDC Ecosystem for Efficient, Scalable AI Factories | NVIDIA Technical Blog"

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |


