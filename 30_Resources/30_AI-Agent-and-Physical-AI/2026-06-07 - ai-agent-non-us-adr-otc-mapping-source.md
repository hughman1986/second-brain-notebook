---
title: AI Agent 非美股標的 ADR / OTC 對應補充
source: 00_Inbox/aiagent 補充ADR.md；Yahoo Finance、Quanta、Wistron、TWSE、Lenovo IR、Investopedia 等公開資料
created: 2026-06-07
updated: 2026-06-14
para: resource
tags: [ai-agent, adr, otc, investing, watchlist]
status: distilled
---

# AI Agent 非美股標的 ADR / OTC 對應補充

> 本筆記是 AI Agent watchlist 的交易代號與市場可用性補充，不是買進建議。ADR / OTC / GDR 代號可能有流動性、價差、交易管道與資料品質問題，使用前仍需查證券商支援與即時成交量。

## Summary

AI Agent watchlist 裡的非美股公司，只有部分有美國 ADR 或 OTC 可交易代號。最標準、流動性與資訊透明度最好的仍是台積電 `TSM`。聯想 `LNVGY` 有官方 ADR 資訊，但屬 OTC ADR；鴻海、廣達、緯創、華碩等可查到 OTC / DR 類代號，但不宜直接和 NYSE / Nasdaq 股票混成同一層。緯穎、聯發科、宏碁的美國替代代號較不完整或流動性可能不足，若需要完整曝險，直接使用原股、支援台港股的券商或相關 ETF 可能更實用。

## Key Ideas

- `TSM` 是 AI Agent 非美股硬體供應鏈中最乾淨的美國上市替代標的。
- `LNVGY` 可作為聯想的美國 OTC ADR 觀察代號，但仍需檢查成交量與 bid-ask spread。
- `HNHPF`、`QUCCF`、`QUCPY`、`WICOF`、`ASUUY` 可列入可查詢代號，但應標記為 OTC / DR / 低流動性風險。
- `MDTKF`、緯穎 GDR、宏碁 LSE 代號不適合直接當作美股主要替代 exposure。
- AI Agent watchlist 應把原股、NYSE ADR、OTC ADR / DR、GDR、非美國交易所代號分開，避免回測或流動性判斷失真。

## Highlights

| 公司 | 原掛牌代號 | 美國 / 海外對應 | 類型判斷 | 使用提醒 |
| --- | --- | --- | --- | --- |
| 台積電 TSMC | 2330.TW | TSM | NYSE ADR | 最標準、流動性最好。 |
| 鴻海 Hon Hai / Foxconn | 2317.TW | HNHPF | 美國 OTC | 可查詢但非主流 ADR，需檢查流動性。 |
| 廣達 Quanta | 2382.TW | QUCCF / QUCPY | 美國 OTC / DR | 可查詢，但需確認報價品質與券商支援。 |
| 緯創 Wistron | 3231.TW | WICOF；另有 Luxembourg GDR | 美國 OTC / GDR | 需分開看 OTC 與 GDR。 |
| 緯穎 Wiwynn | 6669.TW | WICOS / WICOA GDR | GDR 為主 | 非常見美國 ADR。 |
| 聯發科 MediaTek | 2454.TW | MDTKF | OTC 普通股 / 非主流 ADR | 不建議優先用美國代號替代。 |
| 華碩 ASUS | 2357.TW | ASUUY | 美國 OTC ADR / GDR 類 | 可查詢但需確認成交量。 |
| 宏碁 Acer | 2353.TW | LSE: ACID | 非美國 ADR | 未確認可靠美國 ADR。 |
| 聯想 Lenovo | 0992.HK | LNVGY | 美國 OTC ADR | 有官方 ADR 資訊。 |

## Distilled Points

- **AI Agent watchlist 的非美股 exposure 應優先使用 `TSM`；其他 OTC / DR 代號只能作為查詢或低流動性替代，不應與美股核心名單等權重處理。**
- **台股 AI Agent 硬體鏈若要用美股帳戶追蹤，應先檢查成交量、價差、券商支援與是否為 sponsored ADR。**
- **若目標是交易或回測，冷門 OTC 可能比原股或 ETF 更容易造成價格失真。**

## Implications

- AI Agent Stock Watchlist 應新增 `ADR / OTC / Non-US Notes`，將 `TSM`、`LNVGY`、`HNHPF`、`QUCCF`、`QUCPY`、`WICOF`、`ASUUY`、`MDTKF` 分層。
- 若做回測，應排除或另列低流動性 OTC，避免把可查詢代號誤當成可交易 universe。
- 若只是追蹤 AI Agent / AI server 硬體供應鏈曝險，台股原股、港股原股或 ETF 可能比 OTC 替代更合適。

## Action Items

- [ ] 在 AI Agent watchlist 補上 ADR / OTC / Non-US Notes。
- [ ] 對 `HNHPF`、`QUCCF`、`QUCPY`、`WICOF`、`ASUUY`、`LNVGY`、`MDTKF` 補查成交量與 bid-ask spread。
- [ ] 將低流動性 OTC 與核心 NYSE / Nasdaq 代號分開管理。

## Possible Outputs

- AI Agent watchlist ADR / OTC 分層表
- 美股帳戶追蹤台股 AI Agent / AI server 硬體鏈替代清單
- 低流動性 OTC 排除規則

## Related Notes

- [AI Agent 供應鏈投資地圖](2026-06-07%20-%20ai-agent-supply-chain-investing-map.md)
- [AI Agent Stock Watchlist](../../90_Outputs/2026-06-07%20-%20ai-agent-stock-watchlist.md)
- [AI Server 台股供應鏈 ADR / DR 對應補充原始資料](../90_Source-Materials/ai-infrastructure/2026-06-02%20-%20ai-server-taiwan-adr-dr-mapping-source.md)

## Source Links

- Yahoo Finance TSM: https://finance.yahoo.com/quote/TSM/
- Yahoo Finance HNHPF: https://finance.yahoo.com/quote/HNHPF/
- Quanta investor services: https://www.quantatw.com/quanta/english/investment/services_sq.aspx
- Wistron stock quotes: https://www.wistron.com/en/Investors/ShareholdersServices/StockQuotes
- TWSE 6669 company information: https://www.twse.com.tw/IIH2/en/company/stock.html?code=6669
- MediaTek reference: https://en.wikipedia.org/wiki/MediaTek
- Yahoo Finance ASUUY: https://finance.yahoo.com/quote/ASUUY/
- Acer reference: https://zh.wikipedia.org/zh-tw/%E5%AE%8F%E7%A2%81
- Lenovo investor stock information: https://investor.lenovo.com/en/ir/stockinfo.php
- Investopedia ADR / GDR overview: https://www.investopedia.com/articles/investing/111913/investing-foreign-stocks-adrs-and-gdrs.asp

## Questions

- 使用者是否要把 OTC 代號納入實際交易 watchlist，還是只保留為參考查詢代號？
- 是否需要另外建立台股 / 港股原股版本的 AI Agent 硬體供應鏈 watchlist？

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-07 | v1.0 | 從 inbox 補充資料整理 AI Agent 非美股 ADR / OTC / GDR 對應與流動性提醒。 |
| 2026-06-14 | v1.1 | 移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |


