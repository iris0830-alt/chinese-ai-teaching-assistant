# 華語 AI 備課助手

## 檔案
- `index.html`：整合首頁
- `vocab_slides.html`：生詞簡報提示詞
- `grammar_slides.html`：語法簡報提示詞
- `visual_prompt.html`：生詞圖／影片提示詞
- `level_compare.html`：教材程度檢核與官方資源入口
- `info_gap.html`：Information Gap 工作單提示詞
- `sentence_lab.html`：自創生詞例句生成器
- `speaking_lab.html`：自創口語活動設計器
- `feedback_lab.html`：自創錯誤診斷回饋器
- `style.css`：共用樣式

## 部署 GitHub Pages
1. 登入 GitHub，建立一個新的 **Public** repository，例如 `chinese-ai-teaching-assistant`。
2. 將本資料夾內所有檔案（不是外層資料夾）上傳至 repository 根目錄。
3. 開啟 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
6. 等待部署完成，網址通常為 `https://你的GitHub帳號.github.io/chinese-ai-teaching-assistant/`。
7. 開啟首頁並逐一測試 8 個工具連結。

## 重要說明
本版本是可操作的前端原型：會在瀏覽器產生提示詞、工作單架構與檢核草稿，不含付費 AI API，也不會自動呼叫 ChatGPT。若要實現自動 AI 生成，需另建安全的後端（例如 Streamlit）並將 API 金鑰存放於伺服器 Secrets，不能把金鑰寫進 HTML。
