---
title: AI Server 台股供應鏈 ADR / DR 對應補充原始資料
source: 使用者提供的 Inbox 筆記
created: 2026-06-02
updated: 2026-06-14
para: resource
tags: [ai-server, adr, taiwan-stocks, us-stocks, investing]
status: source-material
---

# AI Server 台股供應鏈 ADR / DR 對應補充原始資料

**結論：上面那批台股裡，真正有明確美國 ADR / DR 可對應的不多。核心大概只有：台積電、日月光投控、鴻海、台達電、廣達；緯創有 GDR，但不是美國 ADR。**

> 注意：美國 OTC 上看到的 5 碼代號，很多是 **F-share / 外國普通股報價**，不一定是 ADR。ADR、GDR、OTC 外國普通股要分開看。ADR 是美國存託憑證；GDR 是全球存託憑證，可能在倫敦或盧森堡交易，不一定在美國交易。([Investopedia][1])

## 有 ADR / DR 對應的台股

|     台股代號 | 公司                    | ADR / DR / OTC 代號         | 市場                        | 類型                   | 備註                                                                                                   |
| -------: | --------------------- | ------------------------- | ------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| **2330** | 台積電 TSMC              | **TSM**                   | NYSE                      | ADR                  | 官方 IR 明列 TWSE:2330、NYSE:TSM。([TSMC][2])                                                              |
| **3711** | 日月光投控 ASE Technology  | **ASX**                   | NYSE                      | ADR                  | 官方 IR 明列 TWSE:3711、NYSE:ASX。([ASE Global][3])                                                        |
| **2317** | 鴻海 Hon Hai / Foxconn  | **HNHPF / HNHAF / HNHAY** | OTC                       | OTC ADR / DR / 外國股報價 | OTC 與 Investing 可查到 Hon Hai Precision ADR / OTC 代號；流動性與資訊透明度低於 NYSE ADR。([Yahoo Finance][4])         |
| **2308** | 台達電 Delta Electronics | **DLELY**                 | OTC                       | 144A GDR / OTC DR    | OTC Markets 顯示 DLELY 為 Delta Electronics 144A GDR，1 ADS : 5 ordinary；但目前報價資訊可能不活躍。([OTC Markets][5]) |
| **2382** | 廣達 Quanta Computer    | **QUCPY / QUCCF**         | OTC / PORTAL / Luxembourg | DR / OTC 報價          | Citi DR directory 可查到 QUCPY；MarketWatch / Barron’s 可查到 QUCCF。需注意流動性。([Citi Depositary Receipts][6])  |
| **3231** | 緯創 Wistron            | **3231.q.l / WIS**        | Luxembourg                | GDR                  | 緯創官方表示 GDR 在盧森堡交易，每單位 GDR 代表 10 股普通股；這不是美國 ADR。([Wistron][7])                                        |

## 上面清單中「未查到明確 ADR」的台股

| 類別                     | 台股代號                                              |
| ---------------------- | ------------------------------------------------- |
| **記憶體 / SSD / 模組**     | 2408、8299、3260、2344、4967                          |
| **ABF / PCB / CCL**    | 3037、3189、8046、4958、2383、6274、2368、3044           |
| **CoWoS / 半導體設備鏈**     | 3583、3131、6187、5443、2467                          |
| **散熱 / 液冷 / 機構件**      | 3017、3324、3653、2421、6284、6197、6230、8210、3013、2059 |
| **AI Server ODM / 板卡** | 6669、2356、3706、2357、2376、3515                     |
| **光通訊 / 網通**           | 3081、3363、4977、4979、6442、3163、4908、2345、6285      |
| **電力設備 / 變壓器**         | 1503、1519、1513、1514、1529                          |

## 補充：如果你把「台灣公司 ADR」也納入，但不限定上面股票池

|     台股代號 | 公司                        | ADR 代號   | 市場                 |
| -------: | ------------------------- | -------- | ------------------ |
| **2303** | 聯電 UMC                    | **UMC**  | NYSE               |
| **2412** | 中華電信 Chunghwa Telecom     | **CHT**  | NYSE               |
| **6239** | 力成 ChipMOS / ChipMOS Tech | **IMOS** | NASDAQ             |
|        — | 奇景光電 Himax                | **HIMX** | NASDAQ，但不是台股掛牌代號對應 |
|        — | 慧榮 Silicon Motion         | **SIMO** | NASDAQ，但不是台股掛牌代號對應 |

Investing 的 Taiwan ADR 清單也列出台積電 TSM、聯電 UMC、日月光 ASX、奇景 HIMX、中華電 CHT、ChipMOS IMOS 等。([Investing.com India][8])

**簡化結論：若只看你前面 AI 供應鏈台股名單，真正可用的美國 ADR/DR 替代標的主要是：**

| 台股         | 美國對應                                |
| ---------- | ----------------------------------- |
| 2330 台積電   | **TSM**                             |
| 3711 日月光投控 | **ASX**                             |
| 2317 鴻海    | **HNHPF / HNHAF / HNHAY，OTC，流動性較差** |
| 2308 台達電   | **DLELY，OTC / 144A GDR，可能不活躍**      |
| 2382 廣達    | **QUCPY / QUCCF，OTC / DR，流動性需確認**   |
| 3231 緯創    | **盧森堡 GDR，非美國 ADR**                 |

投資實務上，**TSM、ASX** 是最乾淨、流動性與資訊透明度較好的 ADR；其他如鴻海、台達電、廣達，多半屬 OTC / GDR / 外國股報價，交易前要特別確認成交量、買賣價差與券商是否支援。

[1]: https://www.investopedia.com/articles/investing/111913/investing-foreign-stocks-adrs-and-gdrs.asp?utm_source=chatgpt.com "Investing in Foreign Stocks: A Beginner's Guide to ADRs and GDRs"
[2]: https://investor.tsmc.com/english/shareholder-services/stock-quotes?utm_source=chatgpt.com "Stock Quotes - Taiwan Semiconductor Manufacturing ..."
[3]: https://ir.aseglobal.com/html/ir_profile.php?utm_source=chatgpt.com "Company Profile"
[4]: https://finance.yahoo.com/quote/HNHPF/?utm_source=chatgpt.com "Hon Hai Precision Industry Co., Ltd. (HNHPF)"
[5]: https://www.otcmarkets.com/stock/DLELY/profile?utm_source=chatgpt.com "DLELY - Delta Electronics, Inc. | Company Profile"
[6]: https://depositaryreceipts.citi.com/adr/guides/uig.aspx?active=A&company_name=Q&pageId=8&subPageId=159&utm_source=chatgpt.com "Citi's Depositary Receipt Services"
[7]: https://www.wistron.com/Investors/ShareholdersServices/StockQuotes?utm_source=chatgpt.com "Stock Quotes"
[8]: https://in.investing.com/equities/taiwan-adrs?utm_source=chatgpt.com "A Full List of Taiwan ADRs"

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |

