# Hi, I'm Benson 👋

工業工程與管理背景，持續進修 AI 與軟體開發，目標是 **AI 工程師（entry-level / junior）**。

我擅長把工業工程的思維（成本、限制條件、決策品質）放進 AI 專案：模型好不好，不只看誤差，也看它幫決策省了多少錢、在真實限制下能不能用。

📍 台北

---

## 🔧 精選專案

| 專案 | 在做什麼 | 技術 |
|---|---|---|
| [**詐騙訊息多 Agent 查核系統**](https://github.com/benson122691-source/multi-agent) | 貼上可疑訊息或截圖，多個 AI agent 平行查核連結、話術、身分與相似案例，回傳風險等級與證據。用同一份測試集比較 V0～V4 五種架構，用數據回答「多 agent 值不值得」。 | LLM agents（Gemini / Claude）、FastAPI、scikit-learn、Docker、pytest、隔離抓取沙箱 |
| [**ReplenishAI — 需求預測與補貨決策**](https://github.com/benson122691-source/replenish) | 預測 28 天銷量並轉成建議訂購量，以「持有成本＋缺貨成本」評估模型；在合成 M5 格式資料上，LightGBM 比移動平均基準降低約 20% 總成本。 | LightGBM、時間序列、庫存政策模擬、FastAPI、Docker |
| [**台股動能研究室**](https://github.com/benson122691-source/tw-stock-momentum-ml) | 研究 Random Forest 能否篩選較好的動能進場時機，含樣本外評估、扣成本回測與特徵重要度。 | scikit-learn、yfinance、Flask、HTML/JS |
| [**賣房還是出租？**](https://github.com/benson122691-source/house) | 用新北市實價登錄開放資料訓練租金與售價迴歸模型，再做 10 年租售資產情境比較。 | pandas、Ridge / Random Forest、爬蟲 |
| [**跨資產投資模擬器**](https://github.com/benson122691-source/cross-asset-simulator) | 比較台股 ETF、美股 ETF、比特幣與黃金的歷史回測與報酬情境估算。 | Flask、pandas、scikit-learn |
| [**大學專題：不平衡資料分類**](https://github.com/benson122691-source/university) | Dry Bean / Credit Card 資料集的 undersampling 方法比較。 | KNN、Random Forest、SVM、XGBoost |

---

## 🧰 技術

- **語言**：Python · SQL · HTML / CSS / JavaScript
- **機器學習**：scikit-learn · LightGBM · XGBoost · pandas · NumPy
- **LLM / Agent**：多 agent 架構 · tool calling · 評測集設計 · prompt injection 防護
- **後端與部署**：FastAPI · Flask · Docker / docker compose · MySQL（PyMySQL）· pytest
