---
title: 可嘗試寫成程式交易的策略候選清單
source: 30_Resources/2026-05-27 - bnf-cis-trading-methods.md; 30_Resources/2026-05-27 - minervini-growth-stock-trading-system.md; 30_Resources/2026-05-27 - us-daily-statistical-arbitrage-strategies.md; 30_Resources/2026-05-17 - quant-trading-roadmap-ultimate-edition.md
created: 2026-05-28
updated: 2026-05-28
para: output
tags: [trading, algorithmic-trading, backtesting, strategy-spec, quant-trading]
status: expressed
---

# 可嘗試寫成程式交易的策略候選清單

## Summary

從現有筆記來看，最適合優先寫成程式交易或回測策略的方向有三類：成長股動能突破、日線統計套利、短線均值回歸/動能切換。第一版不應追求複雜模型，而應先做可驗證的 baseline：資料容易取得、規則清楚、可每日收盤後計算、交易不依賴秒級速度。最適合先做的是「Minervini 風格成長股突破」與「美股日 K 統計套利」，因為現有筆記已經有相對完整的篩選、進場、出場與風控條件。BNF/CIS 策略適合作為補充模組，用來測試均值回歸與趨勢動能在不同市場狀態下的效果。

## Strategy Priority

| 優先順序 | 策略 | 可程式化程度 | 資料需求 | 第一版難度 | 適合原因 |
|---:|---|---|---|---|---|
| 1 | Minervini 成長股動能突破 | 高 | OHLCV、SPY/QQQ、52 週高低、可選基本面 | 中 | 條件明確，可先做純技術版，再加入基本面。 |
| 2 | 產業內 Long-Short / Winner-Loser Reversal | 高 | OHLCV、產業分類、流動性資料 | 中 | 日 K 可做，不需要搶速度，適合測試統計偏離。 |
| 3 | 殘差均值回歸 | 高 | OHLCV、SPY/sector ETF、回歸模型 | 中高 | 可扣除大盤/產業因子，較接近統計套利。 |
| 4 | ETF / 股票 Pairs Trading | 中高 | OHLCV、成對標的、交易成本 | 中 | 容易做 baseline，但要檢查關係穩定性。 |
| 5 | BNF 跌深反彈 | 中 | OHLCV、流動性、market regime | 中 | 規則可寫，但「超跌非崩壞」需要額外過濾。 |
| 6 | CIS 動能突破 | 中 | OHLCV、相對強度、成交量 | 中 | 可與 Minervini 策略合併，不一定獨立做第一版。 |

## Candidate Specs

### 1. Minervini 成長股動能突破

**定位：** 每日收盤後選股，隔日或突破確認後進場的中短線趨勢策略。

**資料需求：**

- 股票 OHLCV 日線。
- SPY、QQQ 日線。
- 52 週高點、MA50、MA150、MA200、ATR、VolumeMA。
- 第一版可不含基本面；第二版再加入 EPS、Revenue、ROE、毛利率或營益率。

**核心流程：**

```text
Market Regime -> Trend Template -> Relative Strength -> Setup Detector -> Breakout Entry -> Stop / Exit
```

**第一版規則：**

```text
MarketRegimeScore >= 3
AND Close > MA50
AND Close > MA150
AND Close > MA200
AND MA50 > MA150
AND MA150 > MA200
AND Close >= 52WeekHigh * 0.75
AND Stock_Return_3M > SPY_Return_3M
AND Stock_Return_6M > SPY_Return_6M
AND Stock_Return_12M > SPY_Return_12M
AND ConsolidationDays between 10 and 40
AND ATR_10_Percent < ATR_20_Percent
AND VolumeMA10 < VolumeMA50
AND Close >= High_60 * 0.85
AND Pivot = HighestHigh(20)
AND Close > Pivot
AND Volume > VolumeMA50 * 1.3
AND EntryPrice <= Pivot * 1.03
AND (EntryPrice - StopLoss) / EntryPrice <= 0.08
```

**出場規則：**

- 跌破初始停損出場。
- 跌回 Pivot 下方視為突破失敗。
- 獲利 >= 10% 後，停損移到成本附近。
- 10 個交易日內獲利 >= 15%，可停利 30%-50%。
- 跌破 MA20 出清剩餘部位。
- Market Regime 轉 Risk-Off 時停止加碼，弱勢持倉出場。

**回測重點：**

- 勝率、盈虧比、最大回撤、平均持有天數。
- Risk-On / Neutral / Risk-Off 分組績效。
- 是否加入基本面後改善結果。

### 2. 產業內 Long-Short / Winner-Loser Reversal

**定位：** 同產業內做多短期落後者、做空短期過度領先者，測試相對均值回歸。

**資料需求：**

- 高流動性美股 OHLCV 日線。
- 產業分類。
- 市值、成交額、價格門檻。
- 若要更接近實盤，需借券成本與交易成本假設。

**第一版規則：**

```text
Universe = 高流動性股票
GroupBy = Industry
Lookback = 5, 10, or 20 trading days
Rank stocks by recent return within each industry
Long bottom quantile
Short top quantile
Dollar neutral within each industry
Rebalance weekly or monthly
Exit on next rebalance
```

**風控條件：**

- 排除成交額不足、股價過低、財報事件附近波動異常的標的。
- 單一產業曝險上限。
- 單一股票權重上限。
- 加入交易成本、滑價與做空限制。

**回測重點：**

- 不同 lookback 與 rebalance 頻率。
- 產業中性 vs 全市場排序。
- 交易成本後是否仍有 alpha。
- 多頭腿與空頭腿分開看績效，避免只是市場 beta。

### 3. 殘差均值回歸

**定位：** 扣除大盤或產業因子後，交易個股異常偏離。

**資料需求：**

- 股票 OHLCV 日線。
- SPY 或市場指數。
- Sector ETF 或產業因子。
- Rolling regression 或簡化 beta 模型。

**第一版規則：**

```text
For each stock:
  Estimate rolling beta to SPY and sector ETF
  Expected_Return = beta_market * SPY_Return + beta_sector * Sector_Return
  Residual = Stock_Return - Expected_Return
  Residual_Z = zscore(Residual over rolling window)

Entry:
  Long if Residual_Z < -2
  Short if Residual_Z > 2

Exit:
  Exit when Residual_Z reverts to 0
  Or max holding days reached
  Or stop loss triggered
```

**風控條件：**

- 只交易高流動性股票。
- 每個產業限制總曝險。
- 單筆最大虧損與最大持有天數。
- 檢查財報日、重大事件與停牌風險。

**回測重點：**

- Rolling window 長度。
- Z-score 門檻。
- 是否使用 sector neutral。
- 半衰期與交易成本敏感度。

### 4. ETF / 股票 Pairs Trading

**定位：** 對高度相關或具有經濟關係的標的做價差均值回歸。

**適合標的：**

- ETF pairs：SPY/IVV、QQQ/QQQM、SMH/SOXX。
- 股票 pairs：KO/PEP、V/MA、HD/LOW、GOOG/GOOGL。
- 雙股權類別：GOOG/GOOGL、FOX/FOXA、BRK.A/BRK.B。

**第一版規則：**

```text
Spread = log(AssetA) - hedge_ratio * log(AssetB)
Spread_Z = zscore(Spread over rolling window)

Entry:
  Long spread if Spread_Z < -2
  Short spread if Spread_Z > 2

Exit:
  Exit when Spread_Z crosses 0
  Stop if abs(Spread_Z) > 3
  Stop if relationship breaks down
```

**必要檢查：**

- Rolling correlation。
- Cointegration 或 spread stability。
- Hedge ratio 是否穩定。
- Half-life 是否合理。
- 交易成本後是否仍有空間。

### 5. BNF 跌深反彈

**定位：** 針對短期超跌但流動性仍足夠的股票，做短線反彈。

**第一版規則：**

```text
MarketRegime != Risk-Off
AND DollarVolume above threshold
AND Price above threshold
AND Close < MA25 * 0.90
AND Return_3D or Return_5D below threshold
AND Volume spike or selloff exhaustion signal

Entry:
  Buy next open or after stop-down confirmation

Exit:
  Sell near MA5 / MA10 / MA25
  Or fixed profit target
  Or stop loss
  Or max holding days reached
```

**主要風險：**

- 接到下跌趨勢中的刀。
- 基本面崩壞或消息事件導致超跌不反彈。
- 若沒有硬停損，反彈單容易變成套牢單。

**回測重點：**

- 震盪盤、急跌後止穩、Risk-Off 分組績效。
- 固定停損 vs 均線出場。
- 持有 1-5 日與 5-10 日的差異。

### 6. CIS 動能突破

**定位：** 買進正在轉強、突破或資金流入的股票，快速認錯停損。

**第一版規則：**

```text
MarketRegime == Risk-On
AND Close > MA25
AND MA5 rising
AND Close > HighestHigh(N)
AND Volume > VolumeMA50 * 1.3
AND Return_ND > SPY_Return_ND

Entry:
  Buy breakout

Exit:
  Close < breakout point
  OR Close < MA5 / MA10
  OR relative strength weakens
  OR no follow-through after entry
```

**實作建議：**

- 不必獨立於 Minervini 策略一開始就做完整版本。
- 可以先作為 Minervini 策略的簡化動能 baseline。

## Not Recommended First

以下策略現階段不建議優先寫成程式交易，因為它們需要即時資料、盤中速度、複雜交易基礎設施或更高執行品質：

- ETF NAV 套利。
- ETF vs 成分股籃子套利。
- 期現套利。
- ADR 跨市場套利。
- 高頻 bid-ask / market microstructure 套利。
- 開盤 auction 錯價套利。

## First Implementation Roadmap

1. 先做純日線資料管線：OHLCV、調整後價格、成交額、SPY/QQQ、基本技術指標。
2. 實作 Market Regime Filter，作為所有做多策略的共用模組。
3. 先回測 Minervini 技術版，不加入基本面，確認交易邏輯與出場規則可運作。
4. 同步做一個統計套利 baseline：產業內 winner-loser reversal 或 pairs trading。
5. 建立統一績效報表：CAGR、Sharpe、max drawdown、win rate、profit factor、turnover、average holding days、exposure。
6. 加入交易成本、滑價、流動性限制，再決定是否值得進一步優化。

## Distilled Points

- **第一個程式交易版本應以日線資料為主，不要碰需要盤中速度的套利。**
- **最有行動價值的兩條線是：Minervini 動能突破與美股日 K 統計套利。**
- **BNF/CIS 適合作為策略風格模組，幫助比較均值回歸與趨勢跟隨在不同 market regime 的效果。**
- **所有策略都應先加入交易成本與風控，否則回測結果很容易失真。**

## Action Items

- 決定第一個要寫的 baseline：`Minervini 技術版` 或 `產業內 Long-Short`。
- 確認可用資料源：美股 OHLCV、SPY/QQQ、產業分類、基本面資料是否可取得。
- 建立共用回測框架需求清單：資料清洗、訊號生成、下單假設、部位管理、績效報表。

## Related Notes

- [BNF 與 CIS 短線交易方法比較](../30_Resources/2026-05-27%20-%20bnf-cis-trading-methods.md)
- [Mark Minervini 成長股動能交易系統](../30_Resources/2026-05-27%20-%20minervini-growth-stock-trading-system.md)
- [美股日K統計套利與配對交易策略](../30_Resources/2026-05-27%20-%20us-daily-statistical-arbitrage-strategies.md)
- [Quant Trading Roadmap Ultimate Edition](../30_Resources/2026-05-17%20-%20quant-trading-roadmap-ultimate-edition.md)

## Questions

- 第一個回測要偏「做多成長股突破」還是「市場中性統計套利」？
- 是否要限制只用免費資料源，還是可以使用付費資料源？
- 程式交易目標是研究回測、半自動選股，還是未來接券商 API 自動下單？
