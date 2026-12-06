# 2026 九合一縣市長預測 ｜ Taiwan 2026 Mayoral Election Forecast

以透明、可重現的機率模型，量化台灣 2026 地方選舉 22 縣市長選戰的不確定性，並以開票結果完整檢驗。
*A transparent, reproducible probabilistic model of all 22 mayoral races in Taiwan's 2026 local elections — validated against the official results.*

**[▶ Live Demo · 線上展示](https://slowhawkfly.github.io/taiwan-2026-election-forecast/)**

## 選後成績 ｜ Track Record

以 11/17 封關版（第 7 期）對照 11/28 開票結果：

| 指標 | 結果 |
|---|---|
| 勝負猜中 | **17／22**（模型期望猜中 17.9 席） |
| 席次 | 預測 綠 11：藍白 11，實際 綠 10：藍白 11（藍 10＋白 1） |
| 綠營兩黨占比平均誤差 | 4.2 個百分點（整體偏綠 1.8） |
| 投票率平均誤差 | 2.9 個百分點 |
| Brier 分數 | 0.099（亂猜為 0.25） |

**勝率校準**：模型評為「穩」的 8 縣市全部猜中，「傾向」8 中 7（模型預測 83%），「微幅」3 中 2（預測 68%）。猜錯的 5 縣市（台北、新北、台中、基隆、雲林）全是勝率 76% 以下的競爭縣市，其中評為「拉鋸」的 3 席全數猜錯。七期預測中有四期猜中 18 席，詳見網頁「選後對照」分頁。

Using the final pre-blackout issue (Nov 17) against the Nov 28 results: **17 of 22 races called correctly** (the model expected 17.9), a mean absolute error of 4.2 points on the two-party share (1.8-point lean toward the DPP), a turnout error of 2.9 points, and a Brier score of 0.099 (versus 0.25 for coin-flipping). All 8 races rated *Safe* were correct, 7 of 8 rated *Likely* (forecast 83%), and 2 of 3 rated *Lean* (forecast 68%). All five misses — Taipei, New Taipei, Taichung, Keelung and Yunlin — were competitive races with win probabilities of 76% or less.

### 民調機構檢討 ｜ Pollster Review

以 10/1 之後的 59 份縣市長民調（31 個機構）的原始支持度對照開票。誤差為綠營兩黨占比與開票的差距（百分點），偏差為正代表比開票偏綠；多數機構只有 1～3 份，排名僅供參考。

| 分類 | 機構（份數，選對／誤差／偏差） |
|---|---|
| 最準 | 艾普羅（3 份，3/3／0.9／+0.1）、ETtoday（7 份，7/7／1.6／−0.6）、TVBS 非封關（2 份，2/2／1.2／+0.6）、台灣研究學會（1 份，1/1／1.4／−1.4） |
| 明顯偏綠 | 台灣韜略策進學會（AI 電話訪問，+13.9）、新台灣國策智庫（+12.4）、大地（陣營委託，+9.3）、鋒燦（+7.2）、大地民意（+6.5）、震傳媒（+6.4）、聯合報（+6.1） |
| 明顯偏藍 | 精確調查（網路自填，−13.3）、關鍵調查（−12.7）、佛光（國民黨黨團委託，−8.8）、世新（國民黨黨團委託，−8.5） |
| 戴立安（信民協會） | 原始支持度偏綠 9.3、5 份選對 2 份；但其推估得票率平均誤差僅 2.6，台中、桃園幾乎完全命中 |

**檢討**
- **今年民調整體偏綠**：模型採計的 35 份平均偏綠 4.6 個百分點；依規則未採計的 6 份平均偏差僅 0.2。
- **D 級判斷有對有錯**：陣營委託、網路自填、AI 模擬等方法面的排除全部正確（偏差 8～13）；但因立場或結果不合預期而排除的台北 ETtoday、中時艾普羅與新北台灣研究學會，事後看是當地最準的民調。以第 7 期資料重算，不排除這些民調即可多猜中台北、席次預測等於開票結果。
- **機構偏差修正多半偏小**：例如新台灣國策智庫只修正 3 個百分點、實際偏綠 12.4；少數修正方向相反（鉅聞天下）或修過頭（皮爾森內參原始數字已幾乎命中）。
- **之後改進**：機構分級與偏差修正改以歷史準確度估算，排除民調依方法而非結果，戴立安改用 B 級並只採推估得票率。

Scoring the raw toplines of 59 polls from 31 pollsters released after October 1 against the official results: the most accurate were Apollo Survey (3 polls, mean error 0.9 points), ETtoday (7 polls, all called correctly, 1.6) and TVBS's regular polls (1.2). The largest pro-DPP leans came from an AI-dialed poll (+13.9), the New Taiwan Think Tank (+12.4) and a campaign-commissioned poll (+9.3); the largest pro-KMT leans came from an opt-in online survey (−13.3) and two KMT caucus-commissioned polls (about −8.5). Polls the model counted leaned 4.6 points toward the DPP on average. Exclusions based on methodology (campaign sponsors, opt-in online panels, AI simulation) were all vindicated, while exclusions based on a pollster's perceived lean removed some of the most accurate data — a lesson to grade pollsters by historical accuracy and to exclude on method, never on results.

---

## 專案簡介

本專案自 2026 年 10 月 23 日至 11 月 17 日民調封關前，共發布 7 期預測，涵蓋全台 22 個直轄市與縣市首長選舉。每個縣市皆提供預估投票率、各陣營得票數、得票率、催票率與勝率，並以「穩、傾向、微幅、拉鋸」四級標示選情。每期發布後即凍結，完整保留預測隨時間的演變；選後再與開票結果逐一比較。

模型核心不是預言單一結果，而是回答一個更誠實的問題：**在現有資訊下，每種結果發生的機率有多高？**

### 方法論

- **結構基本盤**：融合 2022 縣市長（40%）、2024 總統（30%）與 2024 區域立委（30%）選舉結果，第三勢力選票依明確假設在陣營間轉移。
- **民調整合**：時間衰減（半衰期 14 天）、樣本數加權、機構分級（A／B／C／D），並修正機構偏差與委託方偏差；來源不明或不可信的民調列為 D 級，只公開、不採計。
- **環境與個別調整**：區域風向（設有上限）、現任優勢、施政滿意度、輿論與黨內派系因素；無民調縣市以施政滿意度作為替代指標。
- **年齡結構投票率模型**：結合中選會年齡別投票率、內政部年齡別人口與民調年齡交叉表，拆解「年齡結構效果」與「基本盤動員效果」，評估投票率高低對藍綠的影響。
- **蒙地卡羅模擬**：每期 20,000 次模擬，含全國共同誤差與全國投票率不確定性，輸出各縣市勝率與完整的席次機率分布。

### 互動式儀表板

- 22 縣市預測總表、縣市明細與候選人得票區間
- 地理方格地圖與人口泡泡地圖（一縣市一圓，圓面積等於人口）
- 席次機率分布與過半機率
- 情境模擬器：調整全國風向與投票率，即時觀察各縣市翻盤門檻
- 2022 實際結果對照與候選人效應分析
- 選後對照：勝負猜中、得票率與投票率誤差、勝率校準、各期準確度
- 歷次預測走勢、民調資料庫（附等級與來源連結）、CSV 匯出

## Overview

From October 23 to November 17, 2026 — the eve of the statutory poll blackout — this project published seven weekly forecast issues covering all 22 mayoral and magistrate races in Taiwan. Each race reports projected turnout, vote counts, vote shares, share of the electorate and win probability, with a four-tier rating: Safe, Likely, Lean and Toss-up. Every issue is frozen on publication, preserving a complete record of how the forecast evolved, and every issue has been scored against the official results.

The model does not attempt to call a single outcome. It answers a more honest question: **given everything we know, how likely is each outcome?**

### Methodology

- **Structural baseline** — a weighted blend of the 2022 local (40%), 2024 presidential (30%) and 2024 legislative (30%) results, with explicit vote-transfer assumptions for third parties.
- **Poll aggregation** — recency decay (14-day half-life), sample-size weighting, pollster grades (A/B/C/D), house-effect and sponsor-bias correction. Polls without a verifiable source or credible methodology are graded D: published, but excluded from the model.
- **Environment and race-level adjustments** — capped regional swing, incumbency, approval ratings, public sentiment and intra-party factionalism; approval ratings serve as a proxy indicator where no polls exist.
- **Age-structured turnout model** — combining official turnout-by-age statistics, age-specific population data and poll crosstabs to separate the age-composition effect from partisan mobilization when turnout shifts.
- **Monte Carlo simulation** — 20,000 runs per issue with a shared national error term and national turnout uncertainty, yielding race-level win probabilities and a full seat-count distribution.

### Interactive Dashboard

- Forecast table for all 22 races, race detail pages and candidate vote-share intervals
- Geographic tile map and population-weighted bubble map (one circle per county, area proportional to population)
- Seat-count distribution and majority probabilities
- Scenario simulator: adjust national swing and turnout to see each race's tipping point in real time
- Comparison with 2022 results and candidate-effect analysis
- Post-election scorecard: race calls, vote-share and turnout errors, probability calibration and issue-by-issue accuracy
- Forecast history, a graded poll database with source links, and CSV export

---

## 檔案結構

| 路徑 | 內容 |
|---|---|
| `index.html` | 獨立靜態網頁，讀取 `data/` 的 JSON，可直接用 GitHub Pages 瀏覽 |
| `data/weeks.json` | 各期發布日、期數、距投票日天數、全國風向、摘要 |
| `data/counties.json` | 每期每縣市一列：人口、選舉人數估計、投票率、藍白營／綠營得票、勝率、選情、模型拆解、備註 |
| `data/candidates.json` | 每期每位候選人一列：得票數、得票率與 80% 區間、催票率、勝率 |
| `data/polls.json` | 每期採計與未採計的民調、機構權重、偏差修正、來源連結 |
| `data/actual.json` | 11/28 開票結果：投票率、當選人、各陣營得票率 |
| `data/postmortem.json` | 選後檢討：換規則重算的結果、各民調機構準確度、投票率與藍綠誤差的關係 |
| `model/model.py` | 預測模型（`python3 model.py 2026-10-23 out.json`） |
| `model/inputs.py` | 模型輸入：歷屆選舉基準、候選人、民調、個別調整、備註 |
| `model/pop_2026_09.json` | 縣市人口（內政部戶政司 2026 年 9 月底戶口統計速報） |
| `dashboard/claude-dashboard.html` | claude.ai 儀表板版本的頁面原始碼（需在 claude.ai 儀表板中執行） |

## 名詞

- **得票率**：得票數 ÷ 有效票數
- **催票率**：得票數 ÷ 選舉人數
- **陣營**：藍白營含國民黨、民眾黨，以及兩黨正式推薦或支持的無黨籍；席次另拆藍營與白營（白營：張啓楷、高虹安）。其他無黨籍列為「其他」。
- **選情分級**：依領先者勝率，穩（90% 以上）、傾向（75%–90%）、微幅（60%–75%）、拉鋸（60% 以下）

## 預測方法

1. **結構基本盤**：2022 縣市長 40%、2024 總統 30%、2024 區域立委 30%。民眾黨選票以 75% 轉給藍白、25% 計入綠營；台北 2022 不把黃珊珊算入藍白；嘉義市 2022（延後重選）不列入。
2. **民調整合**：採計近 12 週民調（無近期民調的縣市回溯 32 週），半衰期 14 天，乘樣本數平方根。機構權重：戴立安（信民協會、其在職期間的美麗島電子報）×1.5、震傳媒／山水 ×1.2、其他 ×0.7；TVBS 只採封關民調；台北市的 ETtoday 民調不採計；查不到原始來源或內容明顯不可信的民調列為 D 級，只列出、不採計。未表態依該民調已表態比例分配，並修正機構偏差（判斷值，需驗證）。
3. **混合**：民調充足的縣市民調占 80%、較少 60%、幾乎沒有 30%。
4. **環境修正**：風向由「民調減結構盤」推得，上限北北基桃與五都 ±7.5、其餘 ±5；近 12 週無民調的縣市改用外溢 +2.5。現任 +1.5；滿意度、輿論（含兩黨內部評估）各 ±1.5 以內；黨內分裂個別評估（新竹縣 +3，依結構盤權重換算：結構盤 40% 時 +3、20% 時 +1.5）。
5. **不確定性**：蒙地卡羅模擬 20,000 次，含全國共同誤差與縣市誤差；同一次模擬的各縣市結果加總為席次機率分布（第 5 期起）。
6. **投票率**：以 2022 投票率為基準，加全國動員與競爭程度調整。
   - 投票率變動的影響用年齡結構模型：內政部年齡別人口、中選會年齡投票率（2022 縣市長、2024 總統）、戴立安縣市民調的年齡交叉表與投票意願（基本盤動員效果減半計）。全國投票率 ±3 個百分點的不確定性放進模擬。
7. **無民調縣市**：苗栗、南投、嘉義縣、屏東、連江以《遠見》2026 縣市長施政滿意度與連任支持度作為替代指標（滿意度類調整）。

網頁另有「情境模擬」（席次機率分布、全國風向與投票率情境）與「對照分析」（2022 實際結果對照、候選人效應）分頁，總表可下載 CSV。

完整說明與修正紀錄見網頁「預測方法」分頁。

## 資料來源

- 歷屆選舉：中選會（經 VoteTW、政大選舉研究中心彙整）
- 民調：維基百科「2026年中華民國直轄市長及縣市長選舉民意調查」與各媒體報導，每筆民調附來源連結
- 人口：內政部戶政司戶口統計速報
- 縣市長滿意度：《遠見》2026 縣市長施政滿意度調查（無民調縣市的替代指標）
- 年齡別人口：內政部戶政司開放資料 ODRP014（2026 年 9 月）
- 年齡投票率：中選會委託研究（2024 總統及立委選舉、2022 地方選舉投票統計分析）
- 開票結果：中選會公告（經維基百科彙整）

## 開啟 GitHub Pages

Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，儲存後約一分鐘即可瀏覽。

## 注意

- 本專案為模型推估，不代表任何政黨或候選人立場，僅供參考。
- 依《公職人員選舉罷免法》第 53 條，投票日前十日（2026/11/18 起）至投票截止前不發布、引述民調資料；本專案最後一期預測於 11/17 發布。
- *An independent model-based projection, not affiliated with any party or candidate. In compliance with Article 53 of the Civil Servants Election and Recall Act, no poll data was published during the ten-day pre-election blackout.*
