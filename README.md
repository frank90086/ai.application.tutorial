# AI 應用工程師 8 週課程

八週後交出一個部署上線、附評估數據的金流情境 AI agent，以及對應「AI 應用工程師」職缺的五個核心能力：**LLM API、RAG、Agent、Evals、安全合規**。

每兩週學會一個能力並交出一個里程碑，所有程式碼逐週疊加在同一個畢業專題上——**金流異常處理助手**：客服人員用自然語言問交易問題，agent 查交易、查文件、擬回覆，遇到退款先停下來等人核准。

👉 **[開始上課：AI 應用工程師 8 週課程](https://ai.tutorial.cafaemon.com/)**（GitHub Pages，首頁會自動轉到課程索引；在本機則直接用瀏覽器打開 `lessons/index.html`，每一課都是自給自足的 HTML，不需要架伺服器）

## 適合誰

- 有程式開發經驗（例如 C#/.NET 或其他後端背景）、想轉向 AI 應用開發的工程師；第 1 課含 Python 語法速成，並用 .NET 概念對照。
- 想用一個完整專題、而不是零散範例，累積 RAG / Agent / Evals / MCP 實作證據的人。
- 特別適合有金流或高合規系統背景的人：錯誤碼、對帳、退款風險這些細節，正是這門課的差異化。

## 怎麼進行

- **標準版**：8 週，每週約 10 小時（平日每天 1 小時 + 週末 5 小時）。
- **衝刺版**：4 週，每週約 20 小時，兩個標準週併成一週，先省略標記為「加分」的項目，之後再補（對照表見學習計畫）。
- **每週節奏**：週間學概念、做小練習；週末把本週技能疊加到畢業專題；週日 commit 並寫 3 行學習筆記。每課的任務清單可以勾選，進度存在瀏覽器裡。
- **環境**：Python 3.12（用 [uv](https://docs.astral.sh/uv/) 管理）、Docker Desktop、VS Code；範例以 Mac（Apple Silicon）為準。
- **API 預算**：Claude 與 OpenAI 各儲值小額並設好用量上限；開發用小模型，品質比較時才用大模型，本地實驗用 Ollama。
- **資料原則**：全程只用公開文件與自己產生的假資料，不碰公司內部資料或真實卡號、真實個資。

## 課表

| 週 | 課程 | 本週產出 |
| --- | --- | --- |
| W1 | [LLM API 基本功](lessons/01-llm-api-basics.html) | `llm-basics` 練習 + 三模型比較表（品質 / 延遲 / 每千次成本） |
| W2 | [Tool calling 與 Prompt 設計](lessons/02-tool-calling-mcp.html) | 查交易對話機器人（手寫 tool-use 迴圈）+ MCP server |
| W3 | [RAG 基礎](lessons/03-rag-basics.html) | 金流文件問答 v1（附引用）+ 檢索失敗案例筆記 |
| W4 | [RAG 進階與第一批 Evals](lessons/04-rag-evals.html) | 30 題黃金測試集 + 評估對照表 + 可重跑的 eval 腳本 |
| W5 | [Agent 與工作流](lessons/05-agent-langgraph.html) | LangGraph agent（含退款人工核准）+ 流程圖 |
| W6 | [Evals 與可觀測性](lessons/06-evals-observability.html) | Langfuse trace + CI 回歸測試 + 換模型決策紀錄 |
| W7 | [安全、合規與部署](lessons/07-security-deploy.html) | 公開 demo + 紅隊測試結果 + 金管會指引對照頁 |
| W8 | [收尾與求職準備](lessons/08-portfolio-jobhunt.html) | 完整作品集（repo + demo 影片 + 文章）+ 新版履歷 |

每兩週一個里程碑；里程碑 4（公開 demo）是開始大量投履歷的門檻。

## 檔案說明

- [AI 應用工程師 4–8 週學習計畫.md](AI%20%E6%87%89%E7%94%A8%E5%B7%A5%E7%A8%8B%E5%B8%AB%204%E2%80%938%20%E9%80%B1%E5%AD%B8%E7%BF%92%E8%A8%88%E7%95%AB.md)：完整的逐週計畫、衝刺版對照與推薦資源，是這門課的規格書。
- `lessons/`：8 課 HTML 教材與索引頁。共用樣式與互動在 `lessons/assets/`，改完執行 `python3 lessons/build.py` 會內嵌回每一課（細節見 [CLAUDE.md](CLAUDE.md)）。
- `index.html`：轉址到課程索引，供 GitHub Pages 使用。

## 注意事項

- 教材裡的 Claude 模型 ID、價格與參數對照 2026 年 9 月的官方 SDK 文件，MCP 部分對照官方教學。LLM API 變動很快，開始每週前先確認官方快速入門有沒有更新；與教材不一致時，以官方文件為準。
- 這是個人學習教材與作品集專案，不是官方課程；範例中的金額、交易與測試數字都是假資料或示意。

## 授權

教材內容（課程文字、學習計畫與圖表）採用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)：可以自由分享與改作，包含商業用途，但必須標示原作者與出處。程式碼（`lessons/build.py`、`lessons/assets/` 與範例程式碼片段）採用 MIT License。詳見 [LICENSE](LICENSE)。
