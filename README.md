# 第二大腦使用說明

這是用 Markdown 管理的 Second Brain，用來保存、整理、萃取並利用資料。知識庫採用 Tiago Forte《Building a Second Brain》的核心方法：

- `CODE`：Capture、Organize、Distill、Express
- `PARA`：Projects、Areas、Resources、Archives
- `Progressive Summarization`：逐層萃取重點，讓筆記未來可重用

`README.md` 是給人看的快速入口；`AGENTS.md` 是給 AI agent 讀的完整工作規範。請 AI 整理資料時，直接要求它依照 `AGENTS.md` 執行。

## 資料夾

```text
00_Inbox/       尚未整理、來源不完整、歸類不明或需確認的資料
10_Projects/    有明確成果、期限或完成條件的專案資料
20_Areas/       需要長期維護、沒有明確結束時間的責任領域
30_Resources/   未來可能有用的主題、研究素材與參考內容
40_Archives/    已完成、暫停、過期或不再活躍但仍可查找的資料
90_Outputs/     從筆記轉化出的文章、簡報、清單、SOP、報告等成果
toolbox/         YouTube 字幕與 PDF 抽取等固定工具
```

每個主要資料夾都有 `目錄.md`。找資料時先看目錄，再決定是否打開完整筆記；新增、更新、移動或封存筆記後，也要同步更新相關目錄。

## 最簡單流程

1. 新資料先放 `00_Inbox/`，或直接貼給 AI。
2. 請 AI 依 `AGENTS.md` 執行 `CODE` 和 `PARA`。
3. AI 先判斷用途，再決定放到 Project、Area、Resource、Archive 或 Inbox。
4. AI 整理成可重用 Markdown，補上摘要、重點、萃取、行動與可能輸出。
5. AI 同步更新對應資料夾的 `目錄.md`。
6. 可轉成成果的內容，放入 `90_Outputs/`。

常用指令：

```text
請依照 AGENTS.md，用 CODE 和 PARA 整理 00_Inbox 裡的新資料，並同步更新目錄.md。
```

```text
請先讀各資料夾的目錄.md，再找與這個問題相關的筆記；只有必要時才讀完整筆記。
```

## PARA 判斷

整理資料時先判斷用途，不要只看主題：

```text
這會幫助我完成某個有期限或成果的事情嗎？
-> 10_Projects

這是我需要長期維持標準或負責的領域嗎？
-> 20_Areas

這是未來可能有用的主題、素材或興趣嗎？
-> 30_Resources

這已完成、暫停、過期或不再活躍嗎？
-> 40_Archives

以上都不確定嗎？
-> 00_Inbox + needs-review
```

例：一篇 AI 寫作文章，如果正在支援某個文章專案，放 `10_Projects/`；如果只是未來參考，才放 `30_Resources/`。

## CODE 整理

- `Capture`：保留來源、作者、網址、日期、上下文、核心摘要、重要觀點、數據、問題、靈感。
- `Organize`：依 `PARA` 放到最能支援行動的位置。
- `Distill`：用 `Progressive Summarization` 萃取；`Summary` 建議 3-7 句，`Distilled Points` 要用粗體標出真正重要的二次萃取重點。
- `Express`：產生下一步行動、可能輸出、後續問題與相關筆記。可能輸出包含文章、簡報、專案素材、決策 memo、SOP、清單等。

## 筆記格式

整理後筆記建議使用：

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
```

檔名建議：

```text
YYYY-MM-DD - descriptive-title.md
```

例：

```text
2026-05-17 - building-a-second-brain-code-para.md
```

讀寫 Markdown 與 `目錄.md` 時一律使用 UTF-8；在 PowerShell 處理繁中內容時明確指定 `-Encoding UTF8`。

## 固定工具

處理 YouTube 或 PDF 時，優先使用 `toolbox/` 裡的固定工具，不手寫一次性腳本。抽取結果只算 `Capture`，若要變成可用筆記，還要再請 AI 依 `CODE` / `PARA` 整理。

指定 Python：

```text
C:\Users\User\anaconda3\envs\py_3_13_13\python.exe
```

YouTube 字幕：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' toolbox/youtube_transcript_to_inbox.py "<youtube-url>"
```

PDF 抽取：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' toolbox/pdf_extract_to_inbox.py "<pdf-path>"
```

必要套件：

```powershell
& 'C:\Users\User\anaconda3\envs\py_3_13_13\python.exe' -m pip install youtube-transcript-api yt-dlp pymupdf
```

## 日常維護

建議每週檢查一次：

1. 清理 `00_Inbox/` 的未整理資料。
2. 將可判斷用途的內容移到 PARA 對應資料夾。
3. 為重要筆記補上 `Distilled Points`、`Action Items`、`Possible Outputs`。
4. 將完成或不活躍的專案移到 `40_Archives/`。
5. 更新所有有變動資料夾的 `目錄.md`。
6. 從重要筆記挑一個轉成 `90_Outputs/` 裡的成果。

## 常用 AI 指令

```text
請整理 00_Inbox 裡尚未整理的資料，依照 AGENTS.md 執行 CODE 和 PARA。
```

```text
請判斷這份筆記應屬於 Project、Area、Resource 還是 Archive，並說明理由。
```

```text
請把這份筆記做 Progressive Summarization，補上 Summary、Key Ideas、Distilled Points、Action Items、Possible Outputs。
```

```text
請從 30_Resources 找出可以轉成文章或簡報的素材，產生到 90_Outputs。
```

```text
請檢查所有目錄.md 是否和資料夾內筆記一致，並更新過期索引。
```
