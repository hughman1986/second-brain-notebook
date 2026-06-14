---
title: BNF 與 CIS 短線交易方法比較
source: 使用者提供的交易策略整理筆記
created: 2026-05-27
updated: 2026-06-14
para: resource
tags: [trading, short-term-trading, mean-reversion, momentum, backtesting]
status: distilled
---

# BNF 與 CIS 短線交易方法比較

## Summary

這份筆記整理 BNF 與 CIS 兩種日本短線交易者代表風格。BNF 偏向逆勢交易，核心是買進短期超跌、乖離過大的股票，等待技術性反彈後快速出場。CIS 偏向順勢交易，核心是買進正在轉強、突破或資金流入的股票，讓趨勢延續創造報酬。兩者都適合轉化成可回測策略，但需要搭配市場 regime、流動性、停損與持有週期控制。這份資料可作為短線策略研究、回測規則設計與交易風格比較的素材。

## Key Ideas

| 交易者 | 核心方法 | 策略類型 | 主要特徵 |
|---|---|---|---|
| BNF | 買進短期跌太深的股票，等待反彈 | 逆勢交易、均值回歸 | 買弱、買超跌、賺反彈 |
| CIS | 買進正在轉強或持續上漲的股票，跟隨趨勢 | 順勢交易、動能交易 | 買強、追資金流、賺趨勢 |

- BNF 的進場重點是「價格偏離合理區間」與「賣壓可能過度」，適合震盪盤、恐慌後修復盤或短期超跌環境。
- CIS 的進場重點是「價格轉強」與「資金確認」，適合多頭盤、題材盤或資金集中行情。
- 兩種方法不是互斥，而是對應不同市場狀態：Risk-On 偏 CIS，震盪或急跌止穩偏 BNF，Risk-Off 則降低交易頻率。
- 回測時應分成兩套策略模型，避免把均值回歸與動能突破混成同一套訊號。

## Highlights

### BNF：跌深反彈 / 均值回歸

```text
股價短期大跌
-> 相對均線乖離過大
-> 確認成交量與流動性足夠
-> 買進等待反彈
-> 反彈後快速出場
```

可回測化條件可包含：成交量足夠、股價不要太低、股價低於 25MA 一定比例、近 N 日跌幅過大、賣壓接近衰竭、反彈到 5MA/10MA/25MA 或固定獲利比例出場。

### CIS：順勢突破 / 動能交易

```text
市場或個股轉強
-> 價格突破或趨勢向上
-> 成交量與資金流入確認
-> 順勢買進
-> 趨勢轉弱或判斷錯誤就停損
```

可回測化條件可包含：股價站上 25MA、短均線上彎、突破近 N 日高點、成交量放大、近 N 日報酬率強於大盤、跌破突破點或相對強度轉弱出場。

## Distilled Points

- **BNF 與 CIS 的差異，本質上是均值回歸與趨勢跟隨的差異。**
- **策略選擇應先看市場環境，而不是固定偏好某一種交易風格。**
- **BNF 型策略的最大風險是把反彈單變成長期套牢；CIS 型策略的最大風險是假突破後不認錯。**
- **回測時應把勝率、盈虧比、最大回撤、持有天數與市場 regime 分開評估。**

## Implications

- 若要建立短線回測系統，可先做兩個 baseline：跌深反彈策略與動能突破策略。
- 若要做交易 SOP，應先加入 Market Regime Filter，再決定啟用 BNF 或 CIS 類策略。
- 若使用美股日線資料，CIS 類突破策略可能更容易接到既有 Minervini / Trend Template 筆記；BNF 類策略則需要更明確定義「超跌但非基本面崩壞」。

## Action Items

- 定義 BNF 型策略的量化規則：乖離率、N 日跌幅、成交量條件、停損與出場。
- 定義 CIS 型策略的量化規則：相對強度、突破條件、成交量確認、假突破出場。
- 回測時將市場狀態分成 Risk-On、Neutral、Risk-Off，觀察兩種策略在哪些 regime 有效。

## Possible Outputs

- BNF vs CIS 交易風格比較文章
- 均值回歸與動能突破策略回測規格
- 短線交易策略選擇 SOP
- 交易系統中的 Market Regime 策略切換模組

## Related Notes

- [Mark Minervini 成長股動能交易系統](2026-05-27%20-%20minervini-growth-stock-trading-system.md)
- [美股日K統計套利與配對交易策略](2026-05-27%20-%20us-daily-statistical-arbitrage-strategies.md)
- [Quant Trading Roadmap Ultimate Edition](2026-05-17%20-%20quant-trading-roadmap-ultimate-edition.md)

## Questions

- 使用者想優先回測 BNF 型跌深反彈，還是 CIS 型動能突破？
- 是否要把這兩套策略轉成明確 Python 回測規格？

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |

