---
title: Mark Minervini 成長股動能交易系統
source: 使用者提供的 Market Regime / Trend Template / Setup Detector 整理筆記
created: 2026-05-27
updated: 2026-06-14
para: resource
tags: [trading, momentum, growth-stocks, minervini, trend-template, backtesting]
status: distilled
---

# Mark Minervini 成長股動能交易系統

## Summary

這份筆記把 Mark Minervini 類型的成長股動能交易流程轉成可程式化的第一版規格。流程從判斷大盤環境開始，再建立股票池、套用 Trend Template、篩選基本面成長股、排名相對強度，最後尋找 VCP / Base / Pivot 類型的整理後突破訊號。核心用途是避免在 Risk-Off 市場做多弱勢股，並把「強勢股整理後放量突破」轉成可回測條件。這份資料適合支援美股成長股篩選器、突破交易回測或交易 SOP。

## Key Ideas

```text
1. 判斷大盤環境
2. 建立可交易股票池
3. 套用 Trend Template
4. 篩選基本面成長股
5. 排名相對強度
6. 找 VCP / Base / Pivot
7. 突破進場
8. 停損、加碼、出場
```

- Market Regime Filter 使用 SPY + QQQ 的日線均線條件，分成 Risk-On、Neutral、Risk-Off。
- Trend Template 確認股票處於中長期上升趨勢：Close > MA50/150/200、MA50 > MA150 > MA200、Close >= 52WeekHigh * 0.75。
- 基本面篩選聚焦 EPS / Revenue 成長、成長加速、ROE 與毛利率或營益率持平改善。
- 相對強度先用 3M / 6M / 12M 報酬率是否強於 SPY 作為簡化版。
- Setup Detector 不先強制辨識 VCP、Flat Base、Cup with Handle，而是抓共同特徵：整理、波動收縮、量縮、Pivot、放量突破、停損距離合理。

## Highlights

### Market Regime Filter

| 條件 | 分數 |
|---|---:|
| SPY Close > SPY 50MA | +1 |
| SPY 50MA > SPY 200MA | +1 |
| QQQ Close > QQQ 50MA | +1 |
| QQQ 50MA > QQQ 200MA | +1 |

| 狀態 | 分數條件 | 操作建議 |
|---|---|---|
| Risk-On | 3-4 分 | 可正常找 VCP / Pivot Breakout，允許新倉 |
| Neutral | 2 分 | 降低部位，只做最強股票 |
| Risk-Off | 0-1 分 | 不開新倉，現金為主 |

### 第一版完整進場條件

```text
ConsolidationDays between 10 and 40
AND ATR_10_Percent < ATR_20_Percent
AND VolumeMA10 < VolumeMA50
AND Close >= High_60 * 0.85
AND Pivot = HighestHigh(20)
AND Close > Pivot
AND Volume > VolumeMA50 * 1.3
AND EntryPrice <= Pivot * 1.03
AND (EntryPrice - StopLoss) / EntryPrice <= 0.08
```

### 加碼與出場

- 只在 Risk-On 加碼，且原始部位已有獲利。
- 加碼點應來自第二個整理區突破，且距離新 Pivot 不超過 3%。
- 跌破初始停損或跌回 Pivot 下方出場；獲利 10% 後可把停損移到成本附近；10 個交易日內獲利 15% 可停利一部分；跌破 MA20 出清剩餘部位。

## Distilled Points

- **這套系統的核心不是單一買點，而是 Market Regime、強勢股篩選、整理突破與風險控制的串接。**
- **第一版不必過度辨識型態名稱，先抓共同的「強勢股整理後放量突破」即可。**
- **Risk-Off 時不開新倉，比在弱市中優化個股訊號更重要。**
- **停損距離 <= 8% 是進場品質檢查，不只是進場後的風控。**

## Implications

- 若要實作選股器，資料需求至少包含 OHLCV、SPY/QQQ 日線、52 週高點、EPS/Revenue/ROE/利潤率資料。
- 如果基本面資料不易取得，可先做技術版 baseline，再逐步加入財報條件。
- 這份筆記可以直接轉成回測規格，也能作為 discretionary 交易前的檢查清單。

## Action Items

- 先實作純技術版：Market Regime + Trend Template + 相對強度 + Setup Detector。
- 再加入基本面條件，觀察是否改善勝率、盈虧比與最大回撤。
- 將出場規則拆成「失敗出場」「保本移動」「部分停利」「趨勢結束」四個模組測試。

## Possible Outputs

- 成長股動能選股器規格
- Minervini 風格突破交易回測
- Market Regime Filter 程式模組
- VCP / Base / Pivot 共通偵測器
- 交易前檢查清單

## Related Notes

- [BNF 與 CIS 短線交易方法比較](2026-05-27%20-%20bnf-cis-trading-methods.md)
- [美股日K統計套利與配對交易策略](2026-05-27%20-%20us-daily-statistical-arbitrage-strategies.md)
- [Quant Trading Roadmap Ultimate Edition](2026-05-17%20-%20quant-trading-roadmap-ultimate-edition.md)

## Questions

- 第一版回測是否先忽略基本面資料，只驗證技術訊號？
- 相對強度要維持與 SPY 比較，還是升級成全市場百分位排名？

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |

