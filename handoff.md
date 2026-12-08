# 交接紀錄 (Handoff) - 2026-12-08

## 1. 今日完成事項
- 依據新版 `antigravity-workflow`（Antigravity 2 版）專案初始化標準，重新盤點並整理本專案管理架構：
  - 更新 [`AGENTS.md`](./AGENTS.md)：補齊「開發中記憶紀律（Memory Discipline）」、開工高頻教訓載入規則、學生個資代號規範及收工確認流程，並完整保留四年級專屬三階審查強制規範（v4.1+）。
  - 重構 [`handoff.md`](./handoff.md)：導入標準五大區塊（今日完成、即時決策紀錄、Lesson 行為教訓、版本控制狀態、下一步建議），並將過往開發歷程整理至下方歸檔區，同時提煉出關鍵架構決策與避坑教訓。
  - 檢查並補強 [`.gitignore`](./.gitignore)：補齊 `node_modules/`、`credentials.json`、`token.json` 等忽略規則，維持課習 PDF 原檔與本機憑證隔離。

## 2. 即時決策紀錄（Fact：結論＋原因＋檔案）
- [2026-12-08] **依 `antigravity-workflow` 規範重整專案骨架，採「盤點補缺口、保留既有審查規則」原則** — 避免覆蓋既有的四年級三階審查機制與歷史脈絡（相關檔案：`AGENTS.md`、`handoff.md`、`.gitignore`）
- [2026-12-07] **支援 Windows/macOS 雙平台 Google Drive 自動路徑檢索並重建全冊語料庫** — 達成國/數/社期中與期末覆蓋率 100%（相關檔案：`scripts/sync_curriculum_progress.py`）
- [2026-11-21] **建立三層教材自動補齊漏斗（本地目錄 → Google Drive → Ego Lite 電子書平台）** — 透過持久瀏覽器 Profile 保存出版社登入 Session，免除重複登入並避免硬編碼帳密（相關檔案：`scripts/ego_ebook_fetcher.py`、`config/ebook_sources.json`）
- [2026-11-21] **將官方生字表轉圖視覺校對後納入真理辭典** — 修正 PDF 直接抽字的 7 處字型錯碼，確保 `--stage final` 嚴格鎖定 87 個期末生字（相關檔案：`scripts/build_lexicon.py`、`references/g4_genuine_textbook_lexicon.json`）
- [2026-11-15] **依期中／期末階段嚴格切片隔離語料庫與生字表** — 防止期中試卷混入未來課次詞彙或超綱生字（相關檔案：`scripts/check_curriculum.py`、`scripts/sync_curriculum_progress.py`）
- [2026-10-04] **改採本機真實 PDF 語料逐字 Substring 比對與全文本實體驗證** — 杜絕 AI 憑印象產生的幻覺審查與選項、填空超綱問題（相關檔案：`scripts/check_curriculum.py`）

## 3. Lesson 行為教訓（觸發情境＋規則＋後果）
- [x1] **使用 Python 正則表達式處理中文分詞或題幹比對時**：禁止直接依賴 `\w` 切分詞彙，必須明確處理中文字符邊界與滑動視窗（否則會誤判中文導致語句切分失效與漏檢超綱詞）。
- [x1] **從出版社 PDF 抽取生字表或核心詞彙時**：不可單靠純文字抽取結果，必須轉圖進行視覺校對確認（否則 PDF 字型錯碼會污染真理辭典）。
- [x1] **進行跨大題出題或考卷審查時**：必須執行雙向跨大題洩題碰撞檢查（否則前大題考查注音/國字，後續題幹或選項會直接洩漏正字答案）。
- [x1] **執行 Git Stage 與 Commit 前**：嚴禁使用 `git add .` 並嚴禁提交任何 `115*/` 課習 PDF/ZIP 原檔與本機憑證（違反將導致出版社版權外洩或機密曝光）。

## 4. 目前版本控制狀態
- 分支：`main`（追蹤 `origin/main`，基於 `44673bb`）
- 狀態：已完成重整並與遠端同步推送。

## 5. 下一步建議事項
1. 確認本機 macOS 環境的 Obsidian 專案駕駛艙實際路徑（目前 `AGENTS.md` 仍記錄舊路徑 `D:\opencode\我的筆記\g4-curriculum\專案工作流程.md`），若已遷移請更新路徑並同步本次進度。
2. 依據教師需求，批次補充數學（南一）、國語（翰林）、社會（康軒）之期末段考題庫與各單元學習單，並擴充四年級迷思概念誘答題型至 [`docs/review-protocol.md`](./docs/review-protocol.md)。

---

## 6. 歷史里程碑歸檔（截至 2026-12-07）

### 專案狀態
- **目前進度**：
  - **跨平台 Google Drive 期末課習同步與全冊語料庫建置完成**：
    - 更新 [`scripts/sync_curriculum_progress.py`](./scripts/sync_curriculum_progress.py)，支援 Windows 端 Google Drive (`G:\我的雲端硬碟\115四上期末教材` / `115四上教材`) 與 macOS 雙平台自動路徑檢索。
    - 完成全套期末課本與習作 PDF 同步至本機隔離目錄（國語 L07～L12 及生字表 16 份、數學 Ch06～Ch10 14 份、社會 1-1～4-3 42 份），並重建 `.cache/textbook_corpus.json`（累計 135 份真實教材 PDF、238,515 字完整語料，國/數/社期中與期末覆蓋率皆達 100%）。
  - **完成四上期末全科課習 PDF 官網實測下載、對稱資料夾建置與 L07～L12 官方生字真理辭典補齊 (v4.4)**：
    - 透過 Ego Lite 直接從三家出版社官方備課網站下載四上期末全部課本與習作 PDF（共 41 份：翰林國語課本 10 份＋習作 9 份、南一數學課本 6 份＋習作 6 份、康軒社會課本 5 份＋習作 5 份），比照期中考結構建立對稱本地資料夾（`115四上期末國語課習/`、`115四上期末數學課習/`、`115四上期末社會課習/`，已由 `.gitignore` 嚴格隔離版權原檔）。
    - 從官方 `20-115國小國語4上課本-生字表.pdf` 轉圖逐字視覺校對（修正 7 處 PDF 字型錯碼），補齊 L07～L12 共 **87 個正式期末生字**、核心詞彙與句型至 [`scripts/build_lexicon.py`](./scripts/build_lexicon.py)，並重新產出 [`references/g4_genuine_textbook_lexicon.json`](./references/g4_genuine_textbook_lexicon.json) 與 [`references/g4_genuine_textbook_lexicon.md`](./references/g4_genuine_textbook_lexicon.md)。
    - 更新 [`scripts/check_curriculum.py`](./scripts/check_curriculum.py) 納入三個期末資料夾路徑，並升級 `get_stage_characters()` 使 `--stage final` 嚴格鎖定 87 個期末生字表；同步優化 [`config/ebook_sources.json`](./config/ebook_sources.json) 康軒直達連結（`field=so`）。
    - 於 Ego Lite 設定頁（`chrome://settings/content/automaticDownloads`）將三大出版社與全臺教育網域（`[*.]hle.com.tw`、`[*.]nani.com.tw`、`[*.]oneclass.com.tw`、`[*.]knsh.com.tw`、`[*.]edu.tw`）加入自動下載許可清單，達成批次下載多個 PDF 預設一律允許、免再詢問。
  - **完成 Ego Lite 自動進度教科書抓取與免重複登入機制 (v4.3)**：
    - 建立電子書與備課下載入口設定檔 [`config/ebook_sources.json`](./config/ebook_sources.json)（不含任何帳密，支援 `*.local.json` 本機覆蓋並由 `.gitignore` 隔離），直達三家出版社真正下載課本／習作 PDF 之備課資源頁面（翰林行動大師 3 教材資源、南一 NaniBox 3.0、康軒數位高手教學資源）。
    - 開發 [`scripts/ego_ebook_fetcher.py`](./scripts/ego_ebook_fetcher.py)：透過 Ego Lite (`ego-browser nodejs`) 持久瀏覽器 Profile 保存登入 Session，達成登入一次即免重複登入；支援自動進度 PDF 抓取、`--download-url` 通用受保護檔案下載、`--check-auth` 登入狀態驗證與 `--ingest-downloads` Downloads 自動歸檔解壓。
    - 升級 [`scripts/sync_curriculum_progress.py`](./scripts/sync_curriculum_progress.py) 與 [`scripts/check_curriculum.py`](./scripts/check_curriculum.py) 加入 `--fetch-ebook` 參數，形成三層自動補齊漏斗（本地目錄 → Google Drive → Ego Lite 電子書平台）。
    - 已實測完成三科（翰林國語、南一數學、康軒社會）一次性登入並驗證重開分頁仍維持免重複登入 Session，同步更新 [`AGENTS.md`](./AGENTS.md) 與全域技能 `g4-curriculum-review`。
  - **鎖定第二次定期評量（期末考）考核單元**：
    - 數學科（南一版四上）：第 6～10 單元（分數、數量關係、整數四則、小數、長度公里）。
    - 社會科（康軒版四上）：第 3～4 單元（家鄉的傳統信仰與老街、家鄉的作息節慶與節日）。
    - 完成本機端對應 PDF 語料（南一數單元卷與總複習卷、康軒社期末考卷）檢驗與出處對齊，隨時可進行命題或審查。
  - **衍生建置國小一年級（翰林版數學）專屬審查專案 (`g1-curriculum`)**：
    - 完成 RDQ 需求訪談與規格確認：[`rdq/RDQ-spec-g1-math-curriculum-review-20261115.md`](./rdq/RDQ-spec-g1-math-curriculum-review-20261115.md)（`status: confirmed`）。
    - 於 `/Users/tunyuan/anti/g1-curriculum` 完成獨立專案初始化與 Step 1 骨架建置（含 `AGENTS.md`、`docs/review-protocol.md` 翰林小一數學全學年 18 單元與 `M1-*` 迷思代碼庫、預留課習 PDF 掛載孔）；後續將於 `g1-curriculum` 推進 Step 2～Step 4。
  - **完成考卷防呆與深度邏輯審查升級 (v4.2)**：
    - **生字表升級為階段一紅線一票否決**：在 [`scripts/check_curriculum.py`](./scripts/check_curriculum.py) 新增 `verify_tier1_vocab_table()` 與 `filter_corpus_by_stage()`，支援 `【】` / `（）` 格式並依期中/期末嚴格切片隔離語料庫與生字表（期中絕不混用未來課次）。
    - **題幹字級超綱攔截 & 教學重點檢核**：針對所有試題大題題幹逐字比對本階段課習語料庫，精準攔截未教過字詞（如「陰霾」的「霾」）；並自動核對「改錯字」等大題是否符合本階段習作教學重點。修正 [`scripts/sync_curriculum_progress.py`](./scripts/sync_curriculum_progress.py) 期末真實課名（L07~L12）。
    - **全卷雙向跨大題洩題碰撞 + 大題邏輯連續性檢核**：升級 `verify_tier3_leakage()` 涵蓋單字、改錯正字、選詞答案雙向碰撞；新增 `verify_tier3_logic_sequence()` 檢核大題編排是否符合「字詞 → 句型 → 選擇 → 閱讀寫作」遞進順序。
  - **完成進度適應調整與 Scrapling 爬蟲審查管線升級 (v4.1)**：
    - **1. 進度感知與自動教材擴展 (Progress-Adaptive Review)**：
      - 開發 [`scripts/sync_curriculum_progress.py`](./scripts/sync_curriculum_progress.py)，根據當前日期（11月中旬自動識別為期末階段）動態切換期中/期末進度範圍。
      - 本地缺少期末課習時，自動掃描 Google Drive（`我的雲端硬碟/115四上教材/`）及本地下載目錄，自動解壓縮同步期末教材（國語 L7~L12、數學 Ch6~Ch10、社會 3-1~4-3），並自動擴充更新真實課本文本語料庫。
      - 審查引擎升級進度對齊檢驗（Progress Alignment），比對教材單元與當前學期進度是否相符，給予精確進度提醒或警告。
    - **2. Scrapling 高效抗阻斷爬蟲與結構化解析整合**：
      - 閱讀並深入分析 `https://github.com/D4Vinci/Scrapling.git`，安裝全域技能 [`scrapling`](file:///Users/tunyuan/.gemini/config/skills/scrapling)。
      - 開發 [`scripts/scrape_educational_resources.py`](./scripts/scrape_educational_resources.py)，整合 `Fetcher` 與 `StealthyFetcher` 高效抓取全國中小學題庫網與教育資源網，自動清洗導覽列與版面雜訊轉為標準 Markdown，並一鍵無縫送入三階漏斗審查。
    - **3. 全域機制與規範文件同步升級**：
      - 更新專案 [`AGENTS.md`](./AGENTS.md)、[`docs/review-protocol.md`](./docs/review-protocol.md) 及全域技能 [`g4-curriculum-review`](file:///Users/tunyuan/.gemini/config/skills/g4-curriculum-review/SKILL.md)。
  - 完成全域技能 `g4-curriculum-review` 建置並納入 `antigravity-lazy-packs` 清單。
  - 完成 RDQ 3 輪訪談並產出 Confirmed 需求規格卡：[`rdq/RDQ-spec-curriculum-review-20261004.md`](./rdq/RDQ-spec-curriculum-review-20261004.md)。
  - 建立專案三階審查規範與迷思代碼庫：[`docs/review-protocol.md`](./docs/review-protocol.md)。
  - 開發自動化三階檢核與同型態輸出腳本：[`scripts/check_curriculum.py`](./scripts/check_curriculum.py)。
  - 建立集中輸出目錄 `reviewed/`，並實測產出國語學習單與社會科試題之審查報告與優化版。
  - 配置 `.gitignore` 隔離大型教材與壓縮檔（如 `115四上數課習/`、`115四上國課習/`、`115社會課習/`）。
  - **完成全域教材審查強制機制部署**：
    - 建立全域規則檔 [`~/.gemini/config/rules/curriculum-review-protocol.md`](file:///Users/tunyuan/.gemini/config/rules/curriculum-review-protocol.md)。
    - 升級全域技能 [`g4-curriculum-review`](file:///Users/tunyuan/.gemini/config/skills/g4-curriculum-review/SKILL.md) 與 [`antigravity-lazy-packs`](file:///Users/tunyuan/.gemini/config/skills/antigravity-lazy-packs/SKILL.md) 索引，規範未來所有專案生成考卷、學習單、簡報或教材時，皆須符合三階審查後再輸出。
    - 更新 [`antigravity-workflow`](file:///Users/tunyuan/.gemini/config/skills/antigravity-workflow/SKILL.md) 範本，未來新專案初始化自動自帶教材審查規範。
  - **完成真實 PDF 字串精確比對引擎升級 (v2.1 Anti-Hallucination)**：
    - 升級 [`scripts/check_curriculum.py`](./scripts/check_curriculum.py)，直接讀取本機真實課習 PDF 語料進行精確 Substring 比對，杜絕概略印象的幻覺審查。
    - 在各級規則（`AGENTS.md`、`docs/review-protocol.md`、全域規則）明訂「嚴禁幻覺審查守則」。
    - 重新優化《作文句型學習單：快樂的家庭活動》，使引導好詞 100% 來自翰林四上課習真實生詞（大顯身手、大飽口福、煙霧瀰漫、彷彿等），通過實體語料庫 20/20 全數命中驗證。
  - **鎖定第二次定期評量（期末考）考核單元**：
    - 數學科（南一版四上）：第 6～10 單元（分數、數量關係、整數四則、小數、長度公里）。
    - 社會科（康軒版四上）：第 3～4 單元（家鄉的傳統信仰與老街、家鄉的作息節慶與節日）。
    - 完成本機端對應 PDF 語料（南一數單元卷與總複習卷、康軒社期末考卷）檢驗與出處對齊，隨時可進行命題或審查。
  - **實施期中評量試卷 v4.0 審查檢測**：
    - 運用三階段深層比對引擎完成對 115 四上期中試卷初稿之體檢，精準診斷出「選擇題課外成語（多采多姿/垂涎三尺）」、「第六課超綱太空詞彙（毅力號/測量氣溫）」、「非生字表列字充當考點（中/正/國/小）」以及「跨大題洩題碰撞（第1大題考鷹/翔，後續題幹直接洩漏解答）」等問題，已備齊修正方針與待改清單。
  - **升級教材審查機制至 v4.0（三階段逐字逐句深層檢驗版）**：
    - **階段一（必須符合・一票否決門檻）**：落實題幹、選項（A/B/C/D、①②③④）、填空括號【】、「」逐字逐句比對本機課習 PDF。精準過濾「過去教過詞彙」、「排版分析誤判」與「字形字音幻覺/類似音類似字」。未達標直接打回重置。
    - **階段二（大部分符合・教學重點謹慎使用）**：檢驗生字考點（如第一大題寫國字注音）必須 100% 來自當冊正式課本生字表（認讀/習寫生字欄）；課文中出現但非生字表列者發出嚴格教學重點違規警告。
    - **階段三（盡力符合・邏輯適配與零洩題）**：增加跨題型邏輯與零洩題自我碰撞檢測（例如第一大題考【鷹】、【翔】，後續選擇題、改錯題嚴禁出現正字洩漏答案；考點不重複）。
    - **全域規則與 chezmoi 同步**：同步更新 AGENTS.md、全域規則 curriculum-review-protocol.md、全域技能 g4-curriculum-review 與 OpenCode 技能至 v4.0。
  - **升級四年級教材審查引擎至 v3.0（全文深度實體驗證與合法教科書真理辭典）**：
    - **問題根因修復**：先前引擎僅比對好詞庫欄位，忽略選擇題選項 `(A)(B)(C)(D)`、填空括號 `【】` 與題幹重點，且無各單元標準生字生詞字典，導致生成時常混入看似合理但未學的生詞（如「珍珠、見狀、巡視」）。
    - **全文本實體驗證**：重寫 `scripts/check_curriculum.py` 為 v3.0，深度掃描選擇題選項（全半形括號/選項符號）、填空題與好詞庫；若出現未學詞彙，系統精準標記題號與行號，列出超綱清單並**直接一票否決打回重置**。
    - **建立各科目真理辭典庫**：建立 `scripts/build_lexicon.py`，提煉出南一數、翰林國、康軒社之核心術語、課本生字、重點生詞與句型，產出 [`references/g4_genuine_textbook_lexicon.md`](./references/g4_genuine_textbook_lexicon.md) 與 `.json`，出題前作為嚴格約束真理。
    - **修正分詞滑動視窗與 Unicode \w 陷阱**：修復 Python regex `\w` 誤判中文導致語句切分失效之問題，確保自然文本與專有名詞精準匹配。
    - **全域規則與 chezmoi 同步**：同步更新至全域規則 `curriculum-review-protocol.md`、全域技能 `g4-curriculum-review` 與 OpenCode 技能，並推送到遠端儲存庫。
