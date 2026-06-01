---
title: Minervini 成長股動能突破篩選與買賣訊號規則
source: 90_Outputs/2026-05-28 - programmable-trading-strategy-candidates.md; 30_Resources/2026-05-27 - minervini-growth-stock-trading-system.md
created: 2026-05-30
updated: 2026-05-30
para: output
tags: [trading, minervini, stock-screening, momentum, breakout, strategy-spec]
status: expressed
---

# Minervini 成長股動能突破篩選與買賣訊號規則

## Summary

這份筆記把 Minervini 成長股動能突破策略拆成可程式化條件，用來支援買賣交易訊號產生系統。`SPY` / `QQQ` 只用來判斷大盤環境，不代表從它們的成分股中選股。實際標的是從自訂美股股票池中，依流動性、趨勢、相對強度、整理型態與放量突破逐層篩選，再產生進場、加碼、停損與出場訊號。

## Flow

```text
1. Market Regime Filter
2. Tradable Universe Filter
3. Trend Template Filter
4. Relative Strength Filter
5. Setup / Consolidation Filter
6. Pivot / Breakout Filter
7. Risk / Stop Filter
8. Ranking
9. Entry Signal
10. Add-on Signal
11. Stop / Risk Control
12. Exit Signal
```

## 1. Market Regime Filter

用途：判斷大盤是否適合做多。

資料：`SPY` ETF 日線、`QQQ` ETF 日線。

條件：

```text
SPY Close > SPY 50MA
SPY 50MA > SPY 200MA
QQQ Close > QQQ 50MA
QQQ 50MA > QQQ 200MA
```

計分：

```text
每符合一項 +1 分
Risk-On: 3-4 分
Neutral: 2 分
Risk-Off: 0-1 分
```

策略規則：

```text
Risk-On:
  允許正常找新倉

Neutral:
  只看最強股票，降低部位

Risk-Off:
  不開新倉
```

## 2. Tradable Universe Filter

用途：先排除不適合程式交易或流動性不足的標的。

第一版股票池：

```text
美股普通股
排除 ETF
排除 preferred stock
排除 warrant
排除 closed-end fund
排除 ADR（第一版可先排除，降低資料與事件複雜度）
```

流動性條件：

```text
Price > 10
AverageDollarVolume20D > 20,000,000
AverageVolume20D > 500,000
```

可選條件：

```text
MarketCap > 1,000,000,000
IPO age > 250 trading days
```

## 3. Trend Template Filter

用途：只保留中長期趨勢向上的股票。

條件：

```text
Close > MA50
AND Close > MA150
AND Close > MA200
AND MA50 > MA150
AND MA150 > MA200
AND Close >= 52WeekHigh * 0.75
```

可選強化條件：

```text
Close >= 52WeekLow * 1.3
MA200 trending up for at least 20 trading days
```

## 4. Relative Strength Filter

用途：只保留明顯強於大盤的股票。

第一版條件：

```text
Stock_Return_3M > SPY_Return_3M
AND Stock_Return_6M > SPY_Return_6M
AND Stock_Return_12M > SPY_Return_12M
```

排序欄位：

```text
RelativeStrengthScore =
  Rank(Stock_Return_3M - SPY_Return_3M)
  + Rank(Stock_Return_6M - SPY_Return_6M)
  + Rank(Stock_Return_12M - SPY_Return_12M)
```

第一版篩選：

```text
只保留 RelativeStrengthScore 前 10%-20%
```

## 5. Setup / Consolidation Filter

用途：找出強勢股整理後、波動與成交量收斂的標的。

條件：

```text
ConsolidationDays between 10 and 40
AND ATR_10_Percent < ATR_20_Percent
AND VolumeMA10 < VolumeMA50
AND Close >= High_60 * 0.85
```

解讀：

```text
ConsolidationDays:
  避免追已經延伸太遠的股票

ATR_10_Percent < ATR_20_Percent:
  近期波動收縮

VolumeMA10 < VolumeMA50:
  整理後段量縮，賣壓下降

Close >= High_60 * 0.85:
  價格仍在強勢區，不是低檔弱勢反彈
```

## 6. Pivot / Breakout Filter

用途：確認股票從整理區向上突破。

Pivot 定義：

```text
Pivot = HighestHigh(20)
```

突破條件：

```text
Close > Pivot
AND Volume > VolumeMA50 * 1.3
AND EntryPrice <= Pivot * 1.03
```

解讀：

```text
Close > Pivot:
  收盤突破整理區高點

Volume > VolumeMA50 * 1.3:
  突破有成交量確認

EntryPrice <= Pivot * 1.03:
  避免離 pivot 太遠才追高
```

## 7. Risk / Stop Filter

用途：確認進場點的風險距離合理。

停損定義：

```text
StopLoss = LastConsolidationLow
```

風險條件：

```text
(EntryPrice - StopLoss) / EntryPrice <= 0.08
```

若找不到明確整理區低點：

```text
StopLoss = EntryPrice * 0.92
```

拒絕交易：

```text
如果 StopLoss 距離 EntryPrice 超過 8%，不進場
```

## 8. Ranking

當同一天有多檔股票符合條件時，依以下順序排序：

```text
1. RelativeStrengthScore 越高越好
2. 距離 52WeekHigh 越近越好
3. Volume / VolumeMA50 越高越好
4. Stop distance 越小越好
5. AverageDollarVolume20D 越高越好
```

第一版可只取：

```text
每日最多新進 3-5 檔
單一股票最大部位 5%-10%
同產業曝險上限 20%-30%
```

## 9. Entry Signal

用途：把通過篩選的標的轉成買進訊號。

訊號名稱：

```text
BUY
```

產生條件：

```text
MarketRegimeScore >= 3
AND 通過 Tradable Universe Filter
AND 通過 Trend Template Filter
AND 通過 Relative Strength Filter
AND 通過 Setup / Consolidation Filter
AND Close > Pivot
AND Volume > VolumeMA50 * 1.3
AND EntryPrice <= Pivot * 1.03
AND (EntryPrice - StopLoss) / EntryPrice <= 0.08
AND 目前沒有持有該股票
```

進場價格定義：

```text
第一版回測:
  EntryPrice = signal day close 或 next day open

較保守版本:
  EntryPrice = min(next day open, Pivot * 1.03)
  若 next day open > Pivot * 1.03，取消進場
```

訊號失效條件：

```text
如果隔日開盤跳空超過 Pivot * 1.03:
  不追價，取消 BUY signal

如果突破當天成交量未達 VolumeMA50 * 1.3:
  不產生 BUY signal

如果停損距離超過 8%:
  不產生 BUY signal
```

第一版部位大小：

```text
RiskPerTrade = AccountEquity * 0.005 to 0.01
Shares = RiskPerTrade / (EntryPrice - StopLoss)
PositionValue <= AccountEquity * 0.10
```

## 10. Add-on Signal

用途：只在原始交易已經證明正確後加碼，不攤平虧損部位。

訊號名稱：

```text
ADD
```

產生條件：

```text
MarketRegimeScore >= 3
AND 已持有該股票
AND CurrentPositionProfit > 0
AND Close > OriginalEntryPrice
AND 股價形成第二個整理區
AND NewPivot = SecondConsolidationHigh
AND Close > NewPivot
AND Volume > VolumeMA50 * 1.3
AND AddEntryPrice <= NewPivot * 1.03
AND 加碼後單一股票總部位 <= AccountEquity * 0.10
```

第二個整理區定義：

```text
SecondConsolidationDays between 5 and 25
AND ATR_5_Percent < ATR_20_Percent
AND VolumeMA5 < VolumeMA20
AND Close remains above MA20
```

加碼限制：

```text
只在 Risk-On 加碼
只加碼已有獲利的交易
不在跌破 MA20 後加碼
不在 MarketRegimeScore <= 2 時加碼
每日最多加碼 1-2 檔
```

加碼後停損處理：

```text
OriginalStopLoss 可上移到 breakeven 附近
AddStopLoss = SecondConsolidationLow
若加碼後跌回 NewPivot 下方，優先賣出加碼部位
```

## 11. Stop / Risk Control

用途：保護本金，避免突破失敗或單筆虧損擴大。

初始停損：

```text
InitialStopLoss = LastConsolidationLow
```

若無明確整理區低點：

```text
InitialStopLoss = EntryPrice * 0.92
```

停損距離限制：

```text
(EntryPrice - InitialStopLoss) / EntryPrice <= 0.08
```

停損訊號：

```text
SELL_STOP if Close <= InitialStopLoss
```

突破失敗訊號：

```text
SELL_FAIL if Close < Pivot
```

保本停損：

```text
if ProfitPercent >= 0.10:
  StopLoss = EntryPrice
```

風險上限：

```text
單筆交易最大風險: AccountEquity 的 0.5%-1%
單一股票最大部位: AccountEquity 的 10%
同產業最大曝險: AccountEquity 的 20%-30%
Risk-Off 不開新倉，不加碼
```

## 12. Exit Signal

用途：產生完整賣出訊號，避免只會買進、不知道何時退出。

訊號名稱：

```text
SELL
```

出場條件：

```text
SELL_STOP:
  Close <= InitialStopLoss

SELL_FAIL:
  Close < Pivot

SELL_TREND:
  Close < MA20

SELL_REGIME:
  MarketRegimeScore <= 1

SELL_TIME:
  HoldingDays >= 20
  AND ProfitPercent <= 0

SELL_PARTIAL_PROFIT:
  HoldingDays <= 10
  AND ProfitPercent >= 0.15
```

出場動作：

```text
SELL_STOP:
  全部出場

SELL_FAIL:
  全部出場或至少減碼 50%-100%

SELL_TREND:
  出清剩餘部位

SELL_REGIME:
  停止加碼，弱勢持倉出場；獲利持倉可依 MA20 或 trailing stop 管理

SELL_TIME:
  出場，釋放資金給更強標的

SELL_PARTIAL_PROFIT:
  停利 30%-50%，剩餘部位用 MA20 或 breakeven stop 管理
```

第一版可簡化成：

```text
if Close <= InitialStopLoss:
  action = SELL

else if Close < Pivot:
  action = SELL

else if Close < MA20:
  action = SELL

else if MarketRegimeScore <= 1:
  action = SELL

else if HoldingDays <= 10 AND ProfitPercent >= 0.15:
  action = REDUCE

else if ProfitPercent >= 0.10:
  action = HOLD
  StopLoss = EntryPrice

else:
  action = HOLD
```

## Complete First-Version Filter

```text
MarketRegimeScore >= 3
AND Price > 10
AND AverageDollarVolume20D > 20,000,000
AND AverageVolume20D > 500,000
AND Close > MA50
AND Close > MA150
AND Close > MA200
AND MA50 > MA150
AND MA150 > MA200
AND Close >= 52WeekHigh * 0.75
AND Stock_Return_3M > SPY_Return_3M
AND Stock_Return_6M > SPY_Return_6M
AND Stock_Return_12M > SPY_Return_12M
AND RelativeStrengthScore in top 10%-20%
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

## Signal State Machine

第一版系統可用以下狀態管理每檔股票：

```text
WATCHLIST:
  通過股票池、趨勢、相對強度與 setup，但尚未突破

BUY_SIGNAL:
  符合 breakout、volume、entry distance、stop distance 條件

OPEN_POSITION:
  已進場，追蹤 entry、pivot、stop、holding days、profit percent

ADD_SIGNAL:
  已獲利，形成第二個整理區並再次突破

REDUCE_SIGNAL:
  快速獲利後部分停利

SELL_SIGNAL:
  觸發停損、突破失敗、跌破 MA20、Risk-Off 或時間停損

CLOSED_POSITION:
  已出場，保留交易紀錄
```

## Output Columns

程式篩選與交易訊號結果建議輸出以下欄位：

```text
symbol
date
state
action
signal_reason
close
pivot
entry_price
stop_loss
initial_stop_loss
stop_distance_pct
position_size
shares
holding_days
profit_percent
volume
volume_ma50
volume_ratio
rs_3m_vs_spy
rs_6m_vs_spy
rs_12m_vs_spy
relative_strength_score
market_regime_score
atr_10_percent
atr_20_percent
average_dollar_volume_20d
industry
rank
```

## Related Notes

- [可嘗試寫成程式交易的策略候選清單](2026-05-28%20-%20programmable-trading-strategy-candidates.md)
- [Mark Minervini 成長股動能交易系統](../30_Resources/2026-05-27%20-%20minervini-growth-stock-trading-system.md)
