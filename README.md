## 劉晏禎 Liu Yen-Zhen

台股與台指選擇權量化研究。習慣先寫好假設與檢驗規則，再做回測、樣本外與穩健性檢驗；結果不好也照實記錄。

### 研究專案

| 專案 | 內容 | 結論 |
|---|---|---|
| [台灣高息 ETF 指數調整的反向效應](https://github.com/Liu-Yen-Zhen/taiwan-etf-event-study) | 0056／00713／00919 共 38 次成分股調整的事件研究、納入預測模型與策略可行性 | 新成分股生效後 20 日平均落後大盤 3.68%（t = −4.19）；提前買進策略扣成本後不可行 |
| [台股月營收驚喜策略研究](https://github.com/Liu-Yen-Zhen/tw-monthly-revenue-strategy) | 持續性營收驚喜因子，年度滾動驗證 | 2024–25 合併 Sharpe 0.84，但信賴區間跨 0、8 道上線門檻通過 1 道，未上線 |
| [Fixed Income Portfolio Monitor](https://github.com/Liu-Yen-Zhen/Fixed_Income_Portfolio_Monitor) | 以 ETF 建構的固定收益組合監控：存續期間、DV01、偏離警示與再平衡建議 | 一鍵產出 3 頁監控報告 |
| [BTC/USDT 趨勢策略研究](https://github.com/Liu-Yen-Zhen/BTCUSDT_EMA_ADX_Report_Miles) | EMA＋ADX 趨勢濾網、ATR 波動度目標 | 參數凍結後的樣本外檢驗 |

另有台指週選賣方策略、台指期轉倉與日內交易等研究，使用期交所逐筆資料，報告可於面試時提供。

### 工具

Python（pandas、NumPy、statsmodels、scikit-learn、XGBoost）、事件研究、bootstrap、排列檢定、SQL
