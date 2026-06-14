# 第二大腦 AI 工作規範

本資料夾是 Markdown-based second brain。AI agent 整理資料時，依 Tiago Forte《Building a Second Brain》的 `CODE`、`PARA`、`Progressive Summarization` 工作，目標是讓資料成為未來可支援行動、決策、創作與專案推進的知識資產。

## Core Principles

- 優先保留與使用者目標、責任、興趣、輸出有關的內容。
- 每次整理都問：未來可用在哪裡？支援哪個 project、area、resource，或該 archive？有無 next action？可否轉成文章、簡報、決策、清單、研究卡片或其他 output？
- 內容以繁體中文為主，必要英文方法名與專有名詞保留原文，如 `CODE`、`PARA`、`Progressive Summarization`。
- 產出清楚、可搜尋、可重用的 Markdown；避免過度分類。

## Folder Structure / PARA

必要時可建立：

```text
00_Inbox/
10_Projects/
20_Areas/
30_Resources/
40_Archives/
90_Outputs/
```

- `00_Inbox/`：尚未整理、來源不完整、歸類不明或需使用者確認的文章、連結、摘錄、想法等。不確定時先放這裡，frontmatter 或 tags 標記 `needs-review`。
- `10_Projects/`：有明確成果、期限、完成條件的短中期工作；完成後可移到 `40_Archives/`。例：文章、簡報、研究報告、旅行、流程自動化。
- `20_Areas/`：需長期維護、沒有明確結束時間的責任領域。例：健康、財務、職涯、家庭、學習系統。
- `30_Resources/`：無立即專案用途、非責任領域，但未來可能支援創作、研究、決策或專案的主題素材。例：AI 工具、寫作方法、心智模型、投資概念、書摘、產業研究。
- `40_Archives/`：已完成、暫停、過期或不再活躍但仍可能查找的 projects、areas、resources、舊 outputs。Archive 是降低干擾，不是刪除。
- `90_Outputs/`：由筆記轉化出的成果，如文章草稿、簡報大綱、決策 memo、行動清單、SOP、研究報告、腳本、課程或教學稿。

### 30_Resources Topic Structure

`30_Resources/` 採主題子資料夾分類，不再直接把正式筆記堆在根目錄。新增或移入 resource 時，先判斷是否符合現有主題；若不符合，再建立新的清楚主題資料夾並同步更新根目錄與子目錄 `目錄.md`。

目前固定分類：

```text
30_Resources/
10_Quant-Trading/
20_AI-Infrastructure/
30_AI-Agent-and-Physical-AI/
40_Space-and-IPO/
50_Defense-Tech/
90_Source-Materials/
```

- 正式整理筆記放入對應主題資料夾，例如 quant trading、AI infrastructure、AI agent / Physical AI、space / IPO、defense tech。
- raw source、transcript、PDF extract、原始補充資料與 PDF 放入 `30_Resources/90_Source-Materials/`，並依主題建立子資料夾；日常瀏覽優先讀正式筆記，只有查證、引用或二次萃取時才讀 source materials。
- 每個 `30_Resources` 主題子資料夾都應有自己的 `目錄.md`，格式同 Directory Index Rules。
- 移動 resource 後必須修正所有相對 Markdown links、frontmatter 中的本地來源路徑、相關筆記連結，並追加 `Version History`。

## CODE Workflow

整理新資料時依序執行：

1. `Capture`：保留來源、作者、網址、日期或上下文；摘出與使用者目標相關的段落、觀點、數據、問題、靈感；避免大量搬運原文，優先摘要與短引文；長資料先做 concise summary，再留必要 highlights。回答：它在說什麼？哪些值得回看？支援什麼行動、決策或輸出？
2. `Organize`：依 `PARA` 放置。優先順序：支援活躍且有成果的事 -> `10_Projects/`；長期責任 -> `20_Areas/`；未來可能有用的主題素材 -> `30_Resources/`；完成、過期、不活躍 -> `40_Archives/`；仍不確定 -> `00_Inbox/` + `needs-review`。不要只因主題相似就放 Resources，先判斷是否支援目前 project 或 area。
3. `Distill`：用 `Progressive Summarization` 萃取，讓未來快速重用。筆記建議含 `Summary`（3-7 句）、`Key Ideas`、`Highlights`、`Distilled Points`（用粗體標出真正重要的二次萃取重點）、`Implications`。重點要少而清楚，不把全部內容都視為重點。
4. `Express`：把資料轉成可用輸出。盡量產生 `Action Items`、`Possible Outputs`（文章、簡報、專案素材、決策 memo、SOP、清單）、`Questions`、`Related Notes`；若無立即行動，也說明未來可用情境。

## Note Template

新增整理後的 Markdown 筆記優先使用：

```markdown
---
title:
source:
created:
updated:
para:
tags:
status:
---

# Title

## Summary

## Key Ideas

## Highlights

## Distilled Points

## Implications

## Action Items

## Possible Outputs

## Related Notes

## Questions

## Version History
```

欄位：

- `title`：清楚描述內容，不只用來源標題。
- `source`：網址、書名、作者、對話、檔案或其他來源。
- `created` / `updated`：使用 `YYYY-MM-DD`。
- `para`：`project`、`area`、`resource`、`archive` 或 `inbox`。
- `tags`：少量有用 tags，避免標籤爆炸。
- `status`：如 `captured`、`organized`、`distilled`、`expressed`、`needs-review`。

版本歷史：

- 每份新筆記都必須包含 `## Version History`。
- 每次實質更新筆記內容時，必須追加一列版本紀錄；不要覆蓋既有版本歷史。
- 版本歷史使用表格格式：

```markdown
| 日期 | 版本 | 變更摘要 |
| --- | --- | --- |
| YYYY-MM-DD | v1.0 | 初版整理。 |
```

- `v1.0` 用於初版；後續一般補充用 `v1.1`、`v1.2`；大幅重寫、結構重整或用途轉換可用 `v2.0`。
- 小型修正如 typo、連結格式或排版微調可不新增版本紀錄，但仍需更新 frontmatter `updated`。
- `目錄.md` 是索引檔，不強制加入 `Version History`，除非使用者明確要求。

## File Naming

檔名需可讀、可搜尋、穩定：

```text
YYYY-MM-DD - descriptive-title.md
```

例：

```text
2026-05-17 - building-a-second-brain-code-para.md
2026-05-17 - ai-tools-for-writing-workflow.md
```

使用英文小寫、數字與 hyphen，避免空白；標題不確定時用暫定標題並標 `needs-review`；不要過長。

## Linking Guidelines

- 同主題已有相關筆記時，在 `Related Notes` 加 Markdown 連結。
- 只連真正有助回顧或輸出的內容。
- 未明確要求時不依賴 Obsidian 專屬語法，優先標準 Markdown；可接受 `[[wikilinks]]`，但知識庫預設應能用一般 Markdown 閱讀。

## Directory Index Rules

每個主要資料夾都應有 `目錄.md`，作為人類快速瀏覽與 AI 低 token 檢索索引。AI 回答、搜尋或整理新資料時，先讀相關 `目錄.md`，再決定是否讀全文。

必須維護：

```text
00_Inbox/目錄.md
10_Projects/目錄.md
20_Areas/目錄.md
30_Resources/目錄.md
40_Archives/目錄.md
90_Outputs/目錄.md
```

每份 `目錄.md` 應包含：資料夾用途、瀏覽重點、索引表格（`筆記`、`狀態`、`摘要`、`更新日期`、`可能用途`）、AI 檢索提示。表格摘要限 1-2 句；細節連回完整筆記，不放全文。

新增、更新、移動、封存或刪除筆記時，必須同步維護相關 `目錄.md`：

- 新增：在目標資料夾 `目錄.md` 加一列。
- 更新：同步 `狀態`、`摘要`、`更新日期` 或 `可能用途`。
- 移動：從舊目錄移除或標記已移動，並加入新目錄。
- 封存：在 `40_Archives/目錄.md` 註明封存原因。
- Inbox：在 `00_Inbox/目錄.md` 標明 `needs-review`、缺少來源或待分類原因。

## Tooling / YouTube Transcript Capture

處理 YouTube 連結時，優先用固定工具抓字幕到 inbox，不手寫一次性腳本。

工具位置：

```text
toolbox/youtube_transcript_to_inbox.py
```

指定 Python：

```text
C:\Users\User\anaconda3\envs\py_3_13_13\python.exe
```

需要套件：

```text
youtube-transcript-api
yt-dlp
```

安裝或更新：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' -m pip install youtube-transcript-api yt-dlp
```

抓取：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' toolbox/youtube_transcript_to_inbox.py "<youtube-url>"
```

工具行為：用 `yt-dlp` 抓 title、channel、canonical URL 等 metadata；用 `youtube-transcript-api` 抓公開字幕；語言優先 `zh-TW`、`zh-Hant`、`zh`、`en`；輸出到 `00_Inbox/YYYY-MM-DD - slug-transcript.md`；若已有相同 `source:` 則更新既有檔避免重複；成功後同步 `00_Inbox/目錄.md`，狀態 `captured / needs-review`；若無公開字幕、需登入或失敗，不建空檔也不更新目錄。

抓完字幕仍只是 `Capture`；若使用者要求整理，再依 `CODE` / `PARA` 萃取、分類、輸出。

## Tooling / PDF Extraction

處理 PDF 時，優先用固定工具做 raw extraction 到 inbox，不手寫一次性腳本。

工具位置：

```text
toolbox/pdf_extract_to_inbox.py
```

指定 Python：

```text
C:\Users\User\anaconda3\envs\py_3_13_13\python.exe
```

需要套件：

```text
pymupdf
```

安裝或更新：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' -m pip install pymupdf
```

抽取：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' toolbox/pdf_extract_to_inbox.py "<pdf-path>"
```

工具行為：用 `PyMuPDF` 讀 PDF metadata、頁數、每頁可選取文字與內嵌圖片；輸出到 `00_Inbox/YYYY-MM-DD - slug-extract.md`；圖片存到 `00_Inbox/assets/<pdf-slug>/` 並在 Markdown 記錄頁碼與相對連結；若已有相同 `source:` 則更新既有檔避免重複；成功後同步 `00_Inbox/目錄.md`，狀態 `captured / needs-review`；只做 raw extraction，不做 OCR、AI 視覺解讀、摘要或行動項目。

抽完 PDF 仍只是 `Capture`；若使用者要求整理，再依 `CODE` / `PARA` 萃取、分類、輸出。

## Handling New Inputs

使用者提供新資料時：

1. 判斷類型：文章、書摘、影片摘要、想法、任務、會議紀錄、研究素材、決策材料等。
2. `Capture`：摘要來源與保留重點。
3. `Organize`：選擇 PARA 位置。
4. `Distill`：萃取最重要內容。
5. `Express`：提出行動、輸出或後續問題。
6. 建立或更新對應 Markdown 筆記。
7. 新增或追加 `Version History`，記錄本次整理、補充、移動、封存、輸出化或內容修訂。
8. 更新對應資料夾 `目錄.md`。

若資料不足以整理成完整筆記，建立 inbox note，保留缺口與後續問題。

## Classification Rules

```text
這會幫助我完成某個有期限或成果的事情嗎？
-> Yes: Project

這是我需要長期維持標準或負責的領域嗎？
-> Yes: Area

這是未來可能有用的主題、素材或興趣嗎？
-> Yes: Resource

這已完成、暫停、過期或不再活躍嗎？
-> Yes: Archive

以上都不確定嗎？
-> Inbox + needs-review
```

同一資料可提多種用途，但檔案應放在最能促成行動的位置。

## Quality Bar

整理後筆記應符合：10 秒內看懂重要性；1 分鐘內找到最有用重點；未來可直接支援 project、area、decision 或 output；有來源、摘要、萃取、可能用途；不因過度分類增加維護成本。

## Agent Behavior

- 讀寫 Markdown 與索引檔一律使用 UTF-8；在 PowerShell 讀取或寫入繁中內容時明確指定 `-Encoding UTF8`，避免預設編碼造成亂碼。
- 編輯前先查是否已有同名或高度相關筆記；優先更新既有筆記，主題明顯不同才新建。
- 不刪除使用者資料，除非使用者明確要求。
- 整理過的筆記與索引更新只留在工作區，不主動執行 `git add`、commit 或其他會把筆記納入 git repo 的操作；只有使用者明確要求版本控管特定筆記時才可依指示處理。
- 不把所有資料都放 `Resources`；先判斷是否支援 active project 或 ongoing area。
- 不只輸出摘要；盡量包含 implications、action items 或 possible outputs。
- 做出分類假設時，在筆記中簡短註明。
- 需使用者決定時，先放 `00_Inbox/` 並列清楚問題。
- 檢索資料先讀 `目錄.md`，只有目錄顯示相關時才讀完整筆記。
- 新增、更新、移動或封存筆記後，必須同步更新相關 `目錄.md`。
- 新增或更新既有筆記時，必須維護 `Version History`；既有筆記若尚無此區塊，更新時補上並加入本次版本紀錄。
