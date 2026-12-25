# Hi, I'm Benson 👋

工業工程與管理背景，目前專注 **SQL 與資料庫程式開發（entry-level / junior）**，正在用 SQL Server 練習 Stored Procedure、交易處理與批次對帳。

我習慣用工業工程的思維看系統：規則有沒有寫對、成本和限制條件是什麼、出錯時怎麼處理。不管是基金結算、理賠條款還是補貨決策，我在意的都是系統能不能在真實的業務規則下穩定運作。

📍 台北

---

## 🔧 精選專案

| 專案 | 在做什麼 | 技術 |
|---|---|---|
| [**銀行理財每日結算系統**](https://github.com/benson122691-source/wealth-daily-settlement) | 用 Stored Procedure 處理基金申購、每日結算與批次紀錄。申購任何一步失敗就全部還原；結算後自動對帳並檢查淨值波動，例如淨值 13 誤打成 130 會被抓出來。22 項測試全部通過，資料皆為虛構。 | SQL Server、T-SQL、Stored Procedure、交易控制、視窗函數 |
| [**住院日額理賠自動審核**](https://github.com/benson122691-source/abap-claim-review) | 依南山人壽公開的住院日額健康保險樣本條款簡化，實作 6 條審核規則、給付計算與合併住院判斷，自動決定核准、人工覆核、補件或拒絕。18 個 ABAP Unit 單元測試涵蓋邊界值，並用 MySQL 的 CTE 與視窗函數做出相同的審核結果。 | MySQL（CTE、LAG、SUM OVER）、ABAP OO、ABAP Unit、open-abap |
| [**詐騙訊息多 Agent 查核系統**](https://github.com/benson122691-source/multi-agent)<br>🔗 [線上 Demo](https://multi-agent-cq5z.onrender.com) | 貼上可疑訊息或截圖，多個 AI agent 平行查核連結、話術、身分與相似案例，回傳風險等級與證據。用同一份測試集比較 V0～V4 五種架構；模型服務出錯時，依序重試、改用規則、降級成分類器，不讓查核中斷。 | LLM agents（Gemini / Claude）、FastAPI、scikit-learn、Docker、Render 部署、pytest |
| [**ReplenishAI：需求預測與補貨決策**](https://github.com/benson122691-source/replenish) | 預測 28 天銷量並轉成建議訂購量，以「持有成本＋缺貨成本」評估模型；在合成 M5 格式資料上，LightGBM 比移動平均基準降低約 20% 總成本。 | LightGBM、時間序列、庫存政策模擬、FastAPI、Docker |

### 其他專案

- [台股動能研究室](https://github.com/benson122691-source/tw-stock-momentum-ml)：Random Forest 篩選動能進場時機，含樣本外評估與扣成本回測
- [賣房還是出租？](https://github.com/benson122691-source/house)：新北市實價登錄資料的租金與售價迴歸模型
- [跨資產投資模擬器](https://github.com/benson122691-source/cross-asset-simulator)：台股 ETF、美股 ETF、比特幣與黃金的歷史回測
- [大學專題：不平衡資料分類](https://github.com/benson122691-source/university)：undersampling 方法比較

---

## 🧰 技術

- **資料庫**（學習與個人專案，持續練習中）：SQL Server（T-SQL）· Stored Procedure · 交易控制 · CTE / 視窗函數 · MySQL
- **語言**：SQL · Python · ABAP（入門）· HTML / CSS / JavaScript
- **資料與機器學習**：scikit-learn · LightGBM · XGBoost · pandas · NumPy
- **LLM / Agent**：多 agent 架構 · tool calling · 評測集設計
- **後端與部署**：FastAPI · Flask · Docker / docker compose · Render · pytest
