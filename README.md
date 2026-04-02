# 結構化提示詞工程 — 互動式教學平台

一個完整的互動式網頁教學平台，帶你從零學會用 XML 標籤設計 Claude 結構化提示詞。

[![Live Demo](https://img.shields.io/badge/Live_Demo-Netlify-00C7B7?logo=netlify&logoColor=white)](https://neon-biscochitos-40d4461.netlify.app/)
![HTML](https://img.shields.io/badge/HTML-Single_File-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow)
![License](https://img.shields.io/badge/License-MIT-blue)

> **🌐 線上體驗：[https://neon-biscochitos-40d4461.netlify.app/](https://neon-biscochitos-40d4461.netlify.app/)**

## 📖 課程內容

共 **8 章正課 + 附錄 + 互動實作區**，採用「教學內容 → 實作範例 → 問答測驗」三段式結構：

| 章節 | 主題 | 核心概念 |
|------|------|----------|
| 第 1 章 | 什麼是結構化提示詞？ | 自然語言 vs 結構化、工作手冊類比 |
| 第 2 章 | 為什麼要結構化？ | 五大常見問題、幻覺（Hallucination）、critical 規則 |
| 第 3 章 | 什麼時候需要結構化？ | 判斷標準、複雜度對照表 |
| 第 4 章 | XML 標籤 | 為何用 XML、XML vs Markdown 選擇指南、撰寫規範 |
| 第 5 章 | 構件全覽 | 十大分類、核心構件詳解（role / rules / skills / workflow 等） |
| 第 6 章 | 思維鍊、驗證鍊、反問機制 | CoT、Verification Chain、Clarification、「問→想→查」順序 |
| 第 7 章 | 架構組裝 | 建議排列順序、5W1H 設計方法論、近因效應 |
| 第 8 章 | 完整實戰 | 從零設計餐廳客服機器人的結構化提示詞 |
| 附錄 | 品質自查表 | 設計完成後的逐項檢查清單 |
| 互動實作 | 結構化提示詞產生器 | 選擇 XML 構件 → 填寫內容 → 即時預覽 → 一鍵複製 |

## ✨ 功能特色

- **6 種互動題型** — 單選、多選、配對、排序、填空、拖拉組合
- **關卡鎖定機制** — 必須全對才能進入下一章，確保扎實學習
- **測試模式** — 右上角 🔧 按鈕，跳過關卡限制自由瀏覽
- **互動實作區** — 14 個 XML 構件可選擇，即時預覽完整提示詞
- **學習進度追蹤** — 側邊欄顯示進度百分比，localStorage 持久化
- **響應式設計** — 支援桌面與行動裝置
- **零依賴** — 單一 HTML 檔案，無需框架或建置流程

## 🚀 使用方式

### 直接開啟

雙擊 `index.html` 即可在瀏覽器中使用。

### 本地伺服器（推薦）

```bash
cd 專案目錄
python -m http.server 8080
```

開啟瀏覽器前往 `http://localhost:8080`

## 📁 檔案結構

```
├── index.html                           # 完整單檔應用（HTML + CSS + JS）
├── structured_prompt_teaching_guide.md   # 原始教案素材
├── .gitignore
└── README.md
```

## 📚 參考資料

- [Use XML tags — Anthropic Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
- [Claude Prompting Best Practices — Anthropic Platform](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

## 📄 授權

MIT License

---

Design by Ronghuei Peng with Claude's assistance.
