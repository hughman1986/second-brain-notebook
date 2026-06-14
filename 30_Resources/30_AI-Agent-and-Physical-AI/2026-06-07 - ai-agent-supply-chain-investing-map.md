---
title: AI Agent 供應鏈投資地圖
source: 00_Inbox/AI agent 供應鏈.md；Gartner、Microsoft、Salesforce、ServiceNow、Palantir、NVIDIA、Snowflake、arXiv、Reuters 公開資料
created: 2026-06-07
updated: 2026-06-14
para: resource
tags: [ai-agent, investing, supply-chain, enterprise-ai, watchlist]
status: distilled
---

# AI Agent 供應鏈投資地圖

> 本筆記是投資研究素材，不是買進建議。原始資料包含公開報導與 AI 整理稿，個別公司產品滲透率、AI 收入占比、估值、財報與時效性仍需二次驗證。

## Summary

AI Agent 供應鏈不像 AI Server 那麼偏硬體，投資主軸會從 GPU / server 擴散到推論成本、企業資料、工作流程、資安治理與企業 SaaS。可分成 7 層：模型與雲端推論、Agent 開發平台、企業流程入口、資料 / RAG、自動化 / RPA、安全治理、Edge AI / AI PC。Gartner 一方面預估 Agentic AI 會逐步內建進企業軟體與日常決策，另一方面也提醒許多專案可能因成本、ROI 不明與落地困難而取消。因此投資研究不能只看「有 Agent 故事」，要優先找能控制企業資料、能執行工作流程、已有企業客戶、且能收 AI 附加費的公司。

## Key Ideas

- AI Agent 的核心價值不只是聊天，而是把模型、企業資料、權限與 workflow action 串起來。
- 直接受益公司多在既有企業入口：Microsoft、Salesforce、ServiceNow、Palantir、Snowflake。
- 推論用量會支撐 NVIDIA、AMD、Broadcom、TSMC 等硬體與雲端基礎設施，但 AI Agent 題材本身更偏軟體與工作流。
- Data / RAG、AgentOps、observability、identity、privileged access 會因 Agent 可代替人或系統執行任務而變重要。
- RPA 不一定被 LLM Agent 立即取代，短期更可能是傳統流程自動化與 LLM Agent 的混合模式。
- 台股的 AI Agent 受益邏輯多半是推論基礎建設、AI server、edge AI SoC 與 AI PC，不是純 Agent 軟體收入。
- 非美股硬體鏈若用美股帳戶追蹤，`TSM` 是最乾淨的 NYSE ADR；其他台股 / 港股 OTC 或 GDR 代號需另外檢查流動性與交易管道。

## Highlights

- 核心分層：模型與雲端推論、Agent 平台、企業 workflow、資料 / RAG、自動化、安全治理、Edge AI / AI PC。
- 核心名單：MSFT、CRM、NOW、PLTR、NVDA、SNOW。
- 配套基礎建設：GOOGL、AMZN、META、IBM、MDB、ESTC、CFLT、DDOG、CRWD、PANW、ZS、OKTA、CYBR、PATH。
- 台股 / Edge 基礎建設：TSM、2330.TW、6669.TW、2382.TW、2317.TW、3231.TW、2454.TW、2357.TW、2353.TW。
- 主要風險：Agentic AI 專案可能因成本、ROI 不明、流程複雜與企業資料整合困難而延後或取消。

## Distilled Points

- **AI Agent 的投資主軸應從「算力供給」升級為「企業資料 + 工作流入口 + 權限治理 + 可收費 AI 功能」。**
- **最值得優先驗證的公司，是能把 Agent 嵌入既有 CRM、ITSM、辦公、資料平台或決策系統的企業軟體公司。**
- **硬體鏈仍受益於推論用量，但 AI Agent 與 AI Server 不應混成同一個投資籃子；前者偏軟體滲透率，後者偏供應鏈瓶頸。**
- **資安、身份與權限管理會變成 Agent 落地的必要層，因為 Agent 能代表人或系統執行動作。**
- **台股相關標的要用 inference server、edge AI、AI PC 需求來驗證，不宜直接套用美股 enterprise SaaS 的 Agent 收入邏輯。**

## AI Agent Supply Chain Map

| 供應鏈層 | 代表公司 / 代號 | 受益邏輯 | 觀察重點 |
| --- | --- | --- | --- |
| 模型 / 雲端推論 | MSFT, GOOGL, AMZN, META, IBM | Agent 消耗模型 API、雲端推論與企業雲服務 | Copilot、Gemini、Bedrock、watsonx、企業導入案例 |
| 推論硬體 / ASIC | NVDA, AMD, AVGO, TSM | Agent 增加 inference workload 與 AI ASIC 需求 | 推論收入、NIM / NeMo 採用、ASIC backlog、先進製程需求 |
| 企業 Agent 平台 | CRM, NOW, PLTR | CRM、ITSM、ontology 與企業流程可直接內建 Agent | Agentforce、AI Agent Studio、AIP 商業客戶 |
| 辦公 / 文件 / 財務 / HR | TEAM, ADBE, INTU, WDAY | Agent 進入知識工作、文件流程、SMB 財務與 HR 系統 | AI attach rate、付費模組、使用量 |
| Data / RAG / AgentOps | SNOW, MDB, ESTC, CFLT, DDOG | Agent 需要企業資料查詢、向量搜尋、事件流與監控 | Cortex Agents、Vector Search、LLM observability |
| 自動化 / RPA | PATH | RPA + LLM Agent 混合自動化 | Agentic automation 使用率、企業流程穩定性 |
| Security / Identity | CRWD, PANW, ZS, OKTA, CYBR | Agent 需要身份、權限、資料外洩與 SOC 自動化防護 | Non-human identity、Zero Trust、PAM、AI security |
| Edge AI / AI PC | QCOM, DELL, HPQ, 0992.HK, 2454.TW | Agent 從雲端延伸到 PC、手機與終端裝置 | AI PC 出貨、NPU 採用、企業換機週期 |

## Implications

- 若建立投資 watchlist，應把「Agent 平台核心」與「推論 / 硬體配套」分開追蹤。
- 研究企業 SaaS 時，優先看 AI 功能是否能轉成付費 attach rate，而不是只看發表會 demo。
- 研究資料平台與資安公司時，應補查 Agent connector、MCP、生產環境治理、identity、audit log 與權限控管能力。
- 台股標的應回到 AI server、inference server、edge AI SoC、AI PC 出貨與毛利率，而不是直接假設會拿到 Agent 軟體收益。
- 非美股代號應分成原股、NYSE ADR、OTC ADR / DR、GDR 與非美國交易所，避免把可查詢代號誤當成可交易 universe。

## Action Items

- [ ] 追蹤 MSFT、CRM、NOW、PLTR、NVDA、SNOW 的 Agent 付費用戶、AI attach rate、導入案例與財報揭露。
- [ ] 建立 AI Agent watchlist 欄位：ticker、供應鏈層、直接性、AI 收入證據、企業 workflow 深度、主要風險、下一次財報。
- [ ] 分別建立 Agent 平台核心、資料 / AgentOps、安全治理、推論硬體、Edge AI / AI PC 五個子籃子。
- [ ] 補查 Gartner、公司公告與財報資料，驗證 Agentic AI 專案取消風險是否已反映在估值或市場預期。
- [ ] 對非美股硬體鏈補查 ADR / OTC / GDR 交易可用性、成交量與 bid-ask spread。

## Possible Outputs

- [AI Agent Stock Watchlist](../../90_Outputs/2026-06-07%20-%20ai-agent-stock-watchlist.md)
- AI Agent 企業落地檢查清單
- AI Agent vs AI Server 投資主軸比較 memo
- Enterprise AI attach rate 追蹤表
- Agent identity / governance 資安研究卡片
- AI Agent 非美股 ADR / OTC 分層清單

## Related Notes

- [AI 伺服器供應鏈瓶頸與股票池研究](../20_AI-Infrastructure/2026-06-02%20-%20ai-server-supply-chain-bottlenecks-stock-pool.md)
- [AI Server Stock Watchlist](../../90_Outputs/2026-06-02%20-%20ai-server-us-stock-ticker-watchlist.md)
- [Token 經濟學與 AI 時代的新貨幣戰爭](2026-05-27%20-%20token-economics-ai-era-currency-war.md)
- [AI Agent 非美股標的 ADR / OTC 對應補充](2026-06-07%20-%20ai-agent-non-us-adr-otc-mapping-source.md)

## Source Links

- Gartner: https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
- Microsoft 365 Copilot: https://adoption.microsoft.com/en-us/copilot/
- Salesforce Agentforce: https://www.salesforce.com/ap/agentforce/
- ServiceNow AI Agents: https://www.servicenow.com/products/ai-agents.html
- Palantir: https://www.palantir.com/
- NVIDIA AI Enterprise: https://www.nvidia.com/en-us/data-center/products/ai-enterprise/
- Snowflake Cortex Agents: https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents
- arXiv RPA comparison: https://arxiv.org/abs/2509.04198
- Reuters Computex / NVIDIA AI PC: https://www.reuters.com/world/china/nvidia-ceo-kick-off-dominate-computex-gathering-taipei-2026-05-31/

## Questions

- 使用者想把 AI Agent watchlist 用於長期主題投資、短線動能觀察，還是基本面研究優先排序？
- 是否需要把美股、台股、港股分開成可匯入券商或試算表的清單？
- 哪些公司已有可量化的 AI 收入、付費 attach rate 或明確財報揭露？

## Version History

| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| 2026-06-07 | v1.0 | 初版整理 AI Agent 供應鏈投資地圖、核心分層、觀察指標與 possible outputs。 |
| 2026-06-07 | v1.1 | 補充非美股 ADR / OTC / GDR 交易可用性提醒與相關筆記連結。 |
| 2026-06-14 | v1.2 | 移入 Resources 主題子資料夾，並更新相對連結與索引分類。 |


