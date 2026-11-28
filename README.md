# opmc-briefings

每日產業日報（公開新聞的整理），供 OPMC 入口網站「新聞」頁自動貼文使用。

- `briefings/ar/YYYY-MM-DD.md` — AR／AI 眼鏡產業日報
- `briefings/ai/YYYY-MM-DD.md` — AI 產業新聞

每個檔案開頭是 front matter：

```
---
title: AR／AI 眼鏡產業日報 2026-11-28
date: 2026-11-28
category: AR 產業情報        # 或 AI 產業新聞
summary: 兩百字以內的重點摘要（入口網站列表顯示用）
---
（以下為日報全文，Markdown）
```

規則：
- 只放公開資訊的整理，**不得包含任何公司內部資料**（專案代號、良率、客戶未公開資訊、人名等）。
- 同一天重跑就覆蓋同一個檔案。
- 內網的 `news_sync.py`（在 johnnylin0605/qc3-knowledge-bank 的 sf-sync/）每天讀取本 repo 並寫入 SharePoint「Portal News」清單。
