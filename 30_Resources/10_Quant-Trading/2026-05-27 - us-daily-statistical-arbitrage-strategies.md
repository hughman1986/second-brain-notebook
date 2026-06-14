---
title: 美股日K統計套利與配對交易策略
source: 使用者提供的美股日K套利策略整理筆記
created: 2026-05-27
updated: 2026-06-14
para: resource
tags: [trading, statistical-arbitrage, pairs-trading, daily-data, backtesting]
status: distilled
---

# 美股日K統計套利與配對交易策略

## Summary

這份筆記整理只使用美股日 K 資料時，哪些套利或統計套利策略較適合研究。較適合的方向包括產業內 Long-Short 籃子、殘差均值回歸、股票 pairs trading、ETF pairs trading，以及雙股權價差套利。較不適合優先研究的是需要即時報價、交易速度、跨市場同步或盤中成交品質的策略，例如 ETF NAV 套利、期現套利、ADR 跨市場套利與高頻 market microstructure 套利。這份資料適合轉成日線回測研究清單與策略優先順序。

## Key Ideas

| 策略 | 是否適合只用日K | 是否需要搶時間 | 備註 |
|---|---|---|---|
| ETF Pairs Trading | 適合 | 低 | 例如 SPY/IVV、QQQ/QQQM、SMH/SOXX |
| 股票 Pairs Trading | 適合 | 低 | 例如 KO/PEP、V/MA、HD/LOW、GOOG/GOOGL |
| 產業內 Long-Short 籃子套利 | 很適合 | 低 | 同產業內做多落後者、做空過度領先者 |
| 殘差均值回歸 | 很適合 | 中低 | 扣除大盤、產業因子後交易個股異常偏離 |
| 雙股權 / 不同股權類別價差套利 | 適合 | 很低 | 例如 GOOG/GOOGL、FOX/FOXA、BRK.A/BRK.B |
| ETF vs 成分股籃子套利 | 不太適合 | 高 | 真正套利需要即時報價、成分股權重、iNAV |
| 期現套利 / ETF NAV 套利 / ADR 套利 | 不適合只用日K | 高 | 需要盤中資料、匯率、利率、股息或跨市場報價 |

## Highlights

- 優先研究順序：產業內 Long-Short 籃子套利、殘差均值回歸、股票 Pairs Trading、ETF Pairs Trading、雙股權價差套利。
- 不建議優先做：ETF NAV 套利、ETF vs 成分股籃子套利、期現套利、ADR 跨市場套利、高頻 bid-ask / market microstructure 套利、開盤 auction 錯價套利。
- 日 K 策略的優勢是資料取得與回測門檻較低；限制是無法處理真正仰賴盤中速度、成交順序與即時 NAV 的套利。

## Distilled Points

- **只用日K時，應把目標放在統計偏離與相對價值，不要追求真正的即時無風險套利。**
- **最值得優先回測的是產業內 Long-Short 與殘差均值回歸，因為它們較能利用日線資料並降低速度依賴。**
- **Pairs Trading 適合作為 baseline，但需要檢查關係穩定性、交易成本與價差半衰期。**
- **需要即時報價、iNAV、跨市場同步或開盤撮合品質的策略，不適合作為日 K 策略主軸。**

## Implications

- 若使用者要建立第一個美股日線統計套利 project，應先從產業內股票 universe 與 factor residual 開始。
- 策略驗證要重視交易成本、借券可得性、換手率、流動性與市場中性程度。
- 這份筆記可和 Quant Roadmap 中的 statistical arbitrage / pairs trading 資源連結，形成研究路線。

## Action Items

- 建立候選股票池：高流動性美股、同產業分組、可做空或可用 ETF 對沖。
- 先做兩個 baseline 回測：產業內 winner-loser reversal、扣除 SPY/sector beta 的 residual mean reversion。
- 對 pairs trading 增加 cointegration、rolling correlation、z-score、half-life 與交易成本測試。

## Possible Outputs

- 美股日線統計套利策略優先順序 memo
- Statistical arbitrage 回測規格
- Pairs trading 策略清單與資料需求表
- 不適合日 K 的套利策略排除清單

## Related Notes

- [BNF 與 CIS 短線交易方法比較](2026-05-27%20-%20bnf-cis-trading-methods.md)
- [Mark Minervini 成長股動能交易系統](2026-05-27%20-%20minervini-growth-stock-trading-system.md)
- [Quant Trading Roadmap Ultimate Edition](2026-05-17%20-%20quant-trading-roadmap-ultimate-edition.md)

## Questions

- 使用者要優先研究市場中性 long-short，還是較簡單的 ETF / 股票 pairs trading？
- 是否已有可用的美股日線資料源、產業分類與做空成本資料？

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-14 | v1.0 | 補上版本歷史；移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |

