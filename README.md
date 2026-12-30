# 《說好一起當吊車尾，妳神化全開？》

作者：星之皮卡丘
Penana：https://www.penana.com/story/216000/說好一起當吊車尾-妳神化全開

本 repo 是小說的正文備份、Canon 資料庫與 Agent 寫作工作流。

## 結構

| 路徑 | 用途 |
|---|---|
| `novel/chapters/` | 解析後正文 #000–#065（保持原文，不改寫） |
| `novel/source/` | 原始 DOCX／PDF／封面與 Penana 同步資料（唯讀） |
| `novel/canon/` | 已確認設定：人物、世界、能力、武器、派系、地點、關係、術語、時間線 |
| `novel/plot/` | 當前弧線、未來規劃（[PROPOSED]）、伏筆、未解問題 |
| `novel/review/` | Canon 衝突、提案與推論追蹤、作者決策表 |
| `novel/editor/` | Context Builder、Writer、Consistency Gate、Canon Adoption 工具與規則 |
| `novel/drafts/`、`novel/adoptions/` | 草稿與 Canon 採用紀錄（未經作者確認不算正式章節） |
| `scripts/` | Penana 同步、解析、稽核與測試腳本 |
| `web/` | 本地寫作 Studio UI（`node web/server.js`，預設 http://localhost:3000） |
| `docs/` | 檔案盤點與資料更新報告 |

## 資料優先級

作者明確指示 > 正式正文 > 已確認 Canon > 設定文件 > [INFERRED] > [PROPOSED] > [AI IDEA]。

[INFERRED]、[PROPOSED]、[AI IDEA] 不得自動升級為 Canon；只有作者明確確認後才能採用。未解決衝突見 `novel/review/conflicts.md`，作者決策入口見 `novel/review/author-decisions.md`。

## 狀態

- 正文：#000–#065（66 章）
- 作者後續規劃：#066–#070（[PROPOSED]，見 `novel/plot/future.md`；#060–#065 已發布）
- 最近資料更新：2026-12-30 同步 Penana 已發布 #060–#065 正文並更新時間線、人物與當前弧線（見 `docs/DATA_UPDATE_2026-12-30.md`）
