# CPBL 棒球分析系統

**[開啟線上展示](https://cpbl-project-app-3wjuebfp5rcgktcxrgdgvz.streamlit.app/)**

以 Streamlit 製作的中華職棒數據分析平台。從球隊攻守比較、球員雷達圖，到自選先發與打線的勝率模擬，把中職數據做成可以動手探索的介面。

> Python 課程期末小組專題｜此倉庫為 Streamlit 展示版

<!-- readme-screenshots:start -->
## 畫面預覽

使用倉庫歷史資料執行的實際畫面。

**數據儀表板**

<a href="docs/screenshots/cpbl-dashboard.png"><img src="docs/screenshots/cpbl-dashboard.png" alt="數據儀表板" width="900"></a>

| 球員卡牌 | 像素球場 |
| :---: | :---: |
| <a href="docs/screenshots/cpbl-cards.png"><img src="docs/screenshots/cpbl-cards.png" alt="球員卡牌" width="430"></a> | <a href="docs/screenshots/cpbl-field.png"><img src="docs/screenshots/cpbl-field.png" alt="像素球場" width="430"></a> |

<!-- readme-screenshots:end -->

## 可以玩什麼？

| 功能 | 你可以試試看 |
| --- | --- |
| 數據儀表板 | 按年度或球隊篩選，比較打線 OPS（上壘率＋長打率）、投手 ERA（防禦率），也能查看打擊排行與投手雷達圖。 |
| 未來賽事預測 | 選主客隊、球場與先發投手，兩隊各排 9 名打者。除了主隊勝率，也能展開看打擊貢獻、先發投手 FIP 和球場因子如何影響結果。 |
| 深度數據論壇 | 用散點圖比較打擊率與 OPS，或從 wSB（盜壘得分貢獻）觀察盜壘表現；成功率高不一定代表累積貢獻大。 |
| AI 球探問答 | 透過 Gemini 與檔案搜尋回答棒球問題。需設定金鑰及可用的知識庫，詳見下方說明。 |
| 球員卡牌 | 用數據與雷達圖查看江坤宇、林立、陳冠宇、陳傑憲四位球員，搭配球評閱讀。 |
| 像素棒球場 | 點選場上的守備位置或打者，查看角色立繪與台詞。 |

## 從打線到勝率

賽事預測使用倉庫內的模型與歷史資料。介面將打線的預估 **wRAA**（相對聯盟平均的打擊得分貢獻）、兩隊先發投手的 **FIP**（側重投手較能掌控的事件），及球場因子整理成模型輸入，並顯示主場修正前後的結果。想比較兩套陣容時，可以只替換一位打者或一名先發，再跑一次，觀察變化從哪裡來。

## 在本機執行

需要 Python 3 與 pip。在專案根目錄執行：

```bash
git clone https://github.com/ChewyChloe/cpbl-project-streamlit.git
cd cpbl-project-streamlit
python -m pip install -r requirements.txt
python -m streamlit run home.py
```

用瀏覽器開啟終端機顯示的本機網址，從側欄進入各功能。**儀表板、球員卡牌及像素棒球場不需要 Gemini 金鑰**；媒體與外部球員照片仍需連網。

### AI 球探問答（選用）

本機可新增 `.streamlit/secrets.toml`；部署至 Streamlit Community Cloud 時，請在部署設定的 **Secrets** 填寫。以下是格式示意，請勿把實際金鑰提交到 GitHub。

```toml
GEMINI_API_KEY = "填入你的金鑰"
```

AI 頁使用 Gemini File Search。現有程式會從舊版倉庫的 `AI_RAG/` 初始化知識庫；舊庫設為私人後，只設定新金鑰不足以完成首次匯入。已初始化的 File Search store 是否可用，取決於金鑰所屬的 Google 專案及既有檔案。不使用 AI 頁可略過這段設定。

## 專案結構

```text
cpbl-project-streamlit/
├── home.py                 # Streamlit 入口
├── pages/                  # 各功能頁與開發團隊介紹
├── shared/                 # 共用介面樣式
├── assets/game/            # 球場背景與角色圖片
├── baseball_data.csv       # 歷史球員資料
├── player_commentary.json  # 球員卡牌球評
├── *.pkl                   # 預測模型、分類器與標準化資料
└── requirements.txt       # Python 套件
```

**主要工具：** Streamlit（介面）、pandas（資料處理）、Plotly（互動圖表）、scikit-learn／CatBoost／XGBoost／LightGBM（模型相關套件）、Pillow（球場圖像合成）、Gemini（選用 AI 問答）。

## 資料與使用限制

- 使用倉庫內收錄的歷史數據，不是即時戰況。模型輸出供課堂展示與比較陣容情境，不代表實際勝負。
- 球員卡牌與球場互動所需資料和素材已放在本倉庫，不需讀取舊版；這不包含 AI 問答的知識庫來源。
- 這是課程作品，非中華職棒官方服務。
