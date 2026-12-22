# 深夜店長 AI 發文助手｜接手筆記

## 1. 專案定位與檔案結構
- 深夜店家 AI 發文助手；內建新北中和「川魚堂 藥膳火鍋」示範資料，支援多店家設定與 `localStorage` 持久化。
- `index.html`：Vite HTML 入口；掛載 `#root` 並載入 `/src/main.jsx`。
- `src/main.jsx`：建立 React root、載入 `App.jsx` 與 `style.css`。
- `src/App.jsx`：介面、店家資料管理、模式 A/B 生成、本地生成、Gemini API、結果渲染。
- `src/style.css`：暖金深色主題、雙欄及響應式介面樣式。
- `presets.js`：`STORE_PRESETS` 店家範例、快速帶入素材、`POST_ANGLES`。
- `package.json`／`pnpm-lock.yaml`／`pnpm-workspace.yaml`：pnpm 專案與相依套件。
- `vite.config.js`：Vite 設定，啟用 React 與 Tailwind Vite 插件；`dist/` 為 build 產物。
- 執行：`pnpm dev`；驗證／部署建置：`pnpm build`（輸出 `dist/`）；預覽：`pnpm preview`。
- 部署目標（依需求提供）：GitHub → Cloudflare Pages，網址 `midnight-store-assistant.pages.dev`。倉庫目前未見 Cloudflare 專用設定；線上部署狀態需另行確認。

## 2. 絕對不可改壞的核心規格（Guardrails）
- 模式 A `PLATFORM_TABS` 固定五項：`IG 貼文`、`FB 貼文`、`Threads 串文`、`LINE 官方帳號推播`、`Reels 腳本`。
- A 模式右上計數依 `PLATFORM_TABS.length` 顯示 `5 CARDS`；Tabs 一次只呈現選中平台內容。`visualSuggestion` 獨立常駐於下方，不計數。
- 模式 B 使用 `REPLY_CARDS` 三張回覆卡；不要與 A 模式平台數混用。
- `presets.js` 川魚堂前兩個範例固定為「好評 1｜無牛油麻辣湯可喝」與「好評 2｜吃完身上沒中藥味」；保留原始真實示範文字。
- 不在範例或生成文案中加入 `【...】` 系統警語；不可重複硬塞每日限熬資訊或生硬店貓設定。
- 本地免 Key 模式需依五平台角色完整組裝文案；切角、輸入主題與店家欄位應影響內容，勿把 Gemini 指令文字顯示給使用者。
- 模式 B 本地分類：只依詢問關鍵字判斷私訊（不以字數判斷）；其次識別負評關鍵字，其餘一律當好評。私訊不得假造即時空位；好評需自然感謝。不可附加店家資料清單。
- Gemini 只在使用者設定 API Key 並啟用真實 AI 模式時使用；`GEMINI_SYSTEM_PROMPT` 約束輸出欄位、平台格式與模式 B 私訊／公開評論規則。勿將 API Key 寫入原始碼。
- 公開貼文地址、營業時間、訂位與點餐資訊由目前選定店家資料組裝；不得刪改原始資料內容。

## 3. 目前開發進度快照（Current Status）
- 已實作：兩種生成模式；五平台 Tabs＋獨立視覺建議；三種模式 B 回覆；本地免 Key 與 Gemini API 流程。
- 已實作：川魚堂示範資料、快速範例、店家新增／編輯、AI JSON 提示詞複製與貼回解析、多店家資料及記憶持久化。
- 已實作：季節貼文、切角、動態配圖建議、生成後捲動、緊湊雙欄版面與響應式樣式。
- 模式 B 最近修正：不再以 35 字以下當私訊；詢問詞優先、負評詞次之、其餘視為好評；生成按鈕文案為「✨ 生成 3 種評論／私訊回覆」。
- 最近已在免 Key 瀏覽器測試短好評與「現在有位置嗎？」；好評回覆感謝並提及店家，訂位回覆詢問人數／抵達時間並附電話。
- `pnpm build` 最近一次已成功；專案目前沒有 `test` script。
- Git 快照（2026-12-22）：分支 `main`，`HEAD` 為 `4b101bf`（`Initial commit`），與 `origin/main` 同提交；`presets.js`、`src/App.jsx`、`src/style.css` 有未提交修改。
- 尚未確認／完成：本次沒有執行 `git push`；Cloudflare Pages 是否部署到目標網址未驗證。先保留既有工作樹修改，勿覆蓋或重置。

## 4. 新模型接手指令（Handoff Prompt）
請先閱讀根目錄的 `CLAUDE.md` 並確認目前進度。
先檢查 Git 工作樹與相關程式碼，再依需求做最小修改；不要覆蓋未提交內容。
完成後執行 `pnpm build`，回報測試結果與尚未驗證的部署狀態。
