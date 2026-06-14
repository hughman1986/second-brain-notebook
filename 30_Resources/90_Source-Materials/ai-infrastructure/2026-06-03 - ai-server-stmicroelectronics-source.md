---
title: AI server watchlist 補充 - STMicroelectronics
source: 使用者提供的 inbox 研究稿，含 Reuters 與 STMicroelectronics newsroom 連結
created: 2026-06-03
updated: 2026-06-14
para: resource
tags: [ai-server, ai-infrastructure, investing, semiconductor, power-semiconductor, silicon-photonics]
status: source-material
---

# AI server watchlist 補充 - STMicroelectronics

> 原始補充資料。已整合重點到 [AI 伺服器供應鏈瓶頸與股票池研究](../../20_AI-Infrastructure/2026-06-02%20-%20ai-server-supply-chain-bottlenecks-stock-pool.md) 與 [AI Server 相關美股代號列表](../../../90_Outputs/2026-06-02%20-%20ai-server-us-stock-ticker-watchlist.md)。本檔保留來源脈絡與查證線索。

**結論：有，STM 應該補進 AI ASIC / AI data center watchlist，但定位不是「ASIC 設計核心股」，而是偏向 AI 伺服器的「電源轉換、SiC/GaN、矽光子 / optics、近封裝光互連」受益股。**

STM = **STMicroelectronics**，美股代號 **STM**，同時也在歐洲掛牌。它不是 AVGO / MRVL 那種 hyperscaler custom ASIC 設計服務核心，但已經明確進入 AI data center 供應鏈。

## STM 應放在哪一類？

| 類別                      |     是否納入 STM | 理由                                                                                             |
| ----------------------- | -----------: | ---------------------------------------------------------------------------------------------- |
| **AI ASIC 設計服務 / XPU**  |       不建議列核心 | STM 不是主要 custom AI ASIC 設計服務商，這一類核心仍是 AVGO、MRVL、世芯、創意等                                         |
| **AI data center 電源轉換** |      **應納入** | STM 已推出 800VDC AI data center power conversion portfolio，並與 NVIDIA 800VDC 架構合作相關產品線            |
| **SiC / GaN 功率元件**      |      **應納入** | AI data center rack 功耗上升，會拉高高效率功率半導體需求                                                         |
| **矽光子 / AI optics**     |      **應納入** | Reuters 報導 STM 正考慮擴建 Crolles 廠，原因是 AI data center silicon photonics / near-package optics 需求上升 |
| **ASIC server 供應鏈延伸股**  | **可納入中高優先級** | STM 已上修 data center revenue 目標，代表 AI infrastructure exposure 變得更明確                             |

## 為什麼現在要補 STM？

STM 最新把 **2026 data center revenue 目標上修到約 10 億美元**，高於先前「明顯高於 5 億美元」的說法；若 AI infrastructure 需求持續，2027 年 data center revenue 可能再翻倍。這代表 STM 的 AI data center exposure 已經不是小題材。([Reuters][1])

另外，STM 正在評估於 2026 年底前進一步擴充法國 Crolles 廠，主因是 AI data center 對 **silicon photonics** 與 **near-package optics** 的需求上升；公司也表示現有 data center 產能大致可支應到 2028 年初，但會密切監控封裝 subcontractor。([Reuters][2])

STM 也已發布 AI data center 相關 **800VDC power conversion** 方案，包含 800VDC 到 12V / 6V 架構，並提到與 NVIDIA 在 AI data center power conversion portfolio 上的合作。([ST News][3])

## 建議新增到 Watchlist

| 新增類別                                 | 公司                 |      代號 | 優先級 | 觀察重點                                                                        |
| ------------------------------------ | ------------------ | ------: | --: | --------------------------------------------------------------------------- |
| **AI data center power / SiC / GaN** | STMicroelectronics | **STM** |  中高 | 800VDC 電源轉換、SiC/GaN、AI rack power architecture                              |
| **AI optics / silicon photonics**    | STMicroelectronics | **STM** |  中高 | Crolles 300mm silicon photonics、near-package optics、AWS / AI data center 客戶 |
| **AI ASIC server 延伸供應鏈**             | STMicroelectronics | **STM** |   中 | 不是 ASIC 設計核心，但會受 ASIC/GPU rack power 與 optics 升級帶動                          |

## 修正後：AI ASIC 伺服器 Watchlist 應補 STM

| 層級             | 公司                                   | 代號                             | 定位                                                      |
| -------------- | ------------------------------------ | ------------------------------ | ------------------------------------------------------- |
| ASIC 設計核心      | Broadcom                             | **AVGO**                       | Custom ASIC + networking                                |
| ASIC 設計核心      | Marvell                              | **MRVL**                       | Custom silicon + optical DSP                            |
| CSP 需求端        | Alphabet / Amazon / Microsoft / Meta | **GOOGL / AMZN / MSFT / META** | TPU / Trainium / Maia / MTIA                            |
| 晶圓與封裝          | TSMC                                 | **TSM / 2330**                 | 先進製程 + CoWoS                                            |
| 記憶體            | Micron                               | **MU**                         | HBM / DRAM                                              |
| 高速網通           | Arista                               | **ANET**                       | AI Ethernet cluster                                     |
| **電源 / 矽光子延伸** | **STMicroelectronics**               | **STM**                        | **AI data center power conversion + silicon photonics** |
| 電力 / 散熱        | Vertiv / Eaton / nVent               | **VRT / ETN / NVT**            | rack power、UPS、電力設備                                     |
| 台股 ASIC 設計     | 聯發科 / 世芯 / 創意 / 智原                   | **2454 / 3661 / 3443 / 3035**  | ASIC design service                                     |
| 台股板材 / PCB     | 台光電 / 金像電                            | **2383 / 2368**                | 高速 CCL / PCB                                            |
| 台股 ODM         | 廣達 / 鴻海 / 緯穎                         | **2382 / 2317 / 6669**         | ASIC server 整櫃                                          |

**簡化判斷：STM 要納入，但不要放在 AVGO / MRVL 那一格。它比較像 AI ASIC server 的「電源效率 + 800VDC + SiC/GaN + silicon photonics」受益股。**

[1]: https://www.reuters.com/business/stmicroelectronics-raises-data-centre-revenue-target-ai-demand-2026-06-02/?utm_source=chatgpt.com "STMicro lifts data centre revenue goals on AI demand, shares hit 25-year high"
[2]: https://www.reuters.com/business/stmicro-weighs-crolles-fab-expansion-ai-optics-demand-rises-ceo-says-2026-06-02/?utm_source=chatgpt.com "STMicro weighs Crolles fab expansion as AI optics demand rises, CEO says"
[3]: https://newsroom.st.com/media-center/press-item.html/t4766.html?utm_source=chatgpt.com "STMicroelectronics expands 800 VDC AI datacenter power ..."

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |


