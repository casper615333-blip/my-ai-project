# AI 新聞結構化分析工具

本專案使用 Python 與 OpenAI LLM 打造自動化結構化分析工具，能將新聞文章自動濃縮為 JSON 格式的**標題**、**三重點摘要**與**情緒評估**，並透過網頁呈現執行成果。

- **線上作品展示頁（GitHub Pages）**：[https://casper615333-blip.github.io/my-ai-project/](https://casper615333-blip.github.io/my-ai-project/)
- **程式碼儲存庫（GitHub Repo）**：[https://github.com/casper615333-blip/my-ai-project](https://github.com/casper615333-blip/my-ai-project)

---

## 專案特色與功能說明

1. **自動化新聞解析**：讀取輸入之新聞文本，交由大型語言模型進行語意理解與資訊萃取。
2. **結構化 JSON 輸出**：穩定產出包含 `title`（新聞標題）、關鍵三重點與情緒傾向評估的標準 JSON 格式。
3. **輕量化環境管理**：採用 `uv` 管理 Python 套件與執行環境，透過 `.env` 安全控管 API 金鑰。
4. **線上作品展示頁**：彙整專案簡介、執行步驟、實測結果與心得，部署於 GitHub Pages。

---

## 系統架構與技術棧

- **程式語言與套件管理**：Python / `uv`
- **AI 模型**：OpenAI LLM（`gpt-4o-mini`）
- **前端展示**：HTML5 / CSS3（GitHub Pages）

---

## 實測資訊與效能紀錄

| 測試項目 | 使用模型 | 測試內容 | 推論耗時 | 測試時間 | 輸出狀態 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 新聞結構化摘要與情緒評估 | `gpt-4o-mini` | 金融科技新聞（「臺灣開放銀行導入 AI 審查」） | `1.42 秒` | `2026-12-03 00:18` | 成功輸出完整 JSON |

---

## 本機執行方式

1. 複製專案至本機並進入目錄：
   ```bash
   git clone [https://github.com/casper615333-blip/my-ai-project.git](https://github.com/casper615333-blip/my-ai-project.git)
   cd my-ai-project
