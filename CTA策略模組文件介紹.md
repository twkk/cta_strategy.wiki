**作者：fxsome**

**目錄**
- [數據定義ctaBase.py](#數據定義ctaBase.py)
- [策略模板ctaTemplate.py](#策略模板ctaTemplate.py)
- [回測引擎ctaBacktesting.py](#回測引擎ctaBacktesting.py)
- [實盤引擎ctaEngine.py](#實盤引擎ctaEngine.py)
- [實盤配置CTA_setting.json](#實盤配置CTA_setting.json)


## 數據定義ctaBase.py

本文件中包含了CTA模塊中用到的一些基礎設置、類和常量等。

其中的類StopOrder對應的委托類型為本地停止單，可以視作一種條件觸發單：

- 當前分鐘線收盤價格為100，希望在接下來當價格突破102時買入
- 發出一個102買入的StopOrder，該訂單僅存在於本地引擎中，實時監控最新的價格
- 當引擎收到第一個價格超過102的Tick時，會立即發出市價委托（或者可立即成交的限價委托）買入
- 回測引擎采用特殊撮合模式來模擬實盤中StopOrder的效果，實現回測中的K線內成交


## 策略模板ctaTemplate.py

本文件中包含了CTA模塊中用來開發策略的模板，目前包括兩個類：

- CtaTemplate（普通策略模板）
- TargetPosTemplate（目標倉位模板）

CtaTemplate是最基礎的模板，其中暴露給用戶使用的函數可以分為以下類型：

- 構造函數
 - \__init__函數：參數包括引擎對象（回測or實盤）和參數配置字典
- 回調函數
  - onInit：策略初始化時被調用，通常在這裏加載歷史數據回放（調用onTick或者onBar）來初始化策略狀態
  - onStart：策略啟動時被調用
  - onStop：策略停止時被調用，通常會撤銷掉全部活動委托
  - onTick：收到Tick推送時調用，對於非Tick級策略會在這裏合成K線後調用onBar
  - onBar：回測收到新的K線時調用，實盤由onTick來調用，通常在這裏寫策略主邏輯
  - onOrder：收到委托回報時調用，用戶可以緩存委托狀態數據便於後續使用
  - onStopOrder：收到本地停止單狀態變化時調用
  - onTrade：收到成交時調用
- 交易函數
  - buy：買入開倉，返回委托號vtOrderID，下同
  - sell：賣出平倉
  - short：賣出開倉
  - cover：買入平倉
  - cancelOrder：撤銷委托，傳入的參數是需撤的委托號vtOrderID
- 其他函數
  - getEngineType：獲取引擎類型，用於判斷當前是回測還是實盤
  - writeCtaLog：發出CTA日志事件，會顯示在CTA策略模塊的監控界面上
  - putEvent：發出策略更新事件，通知CTA策略模塊的監控界面更新策略的狀態數據
  - loadTick：從歷史行情數據庫中加載Tick數據
  - loadBar：從歷史行情數據庫中加載K線數據
  - insertTick：記錄Tick數據到數據庫中
  - insertBar：記錄K線數據到數據庫中（通常只有在策略基於非標準K線時才用）

TargetPosTemplate基於CtaTemplate實現，增加了一個setTargetPos函數，用戶只需在交易信號出現後指定目標倉位，具體的掛撤單操作會由策略自動執行。

## 回測引擎ctaBacktesting.py

本文件中包含的是CTA模塊的回測引擎，回測引擎的API和實盤引擎一致，實現回測和實盤只需一套代碼，並包含多進程優化功能。簡單來說，回測引擎通過回放數據庫中的歷史數據，並使用和實盤時相同的API來進行回測交易，在設定的歷史數據回放完畢之後，將展示詳細的回測報告，包括盈虧曲線圖，以及勝率、盈虧比、總盈利等等信息。由於回測過程使用了和實盤一致的API，所以用於回測的策略代碼，可以直接上實盤，這極大的提高了開發效率。

本文件含有以下類：
- BacktestingEngine（回測引擎類，整個回測過程由本類實現）
- OptimizationSetting（優化參數類，優化時的參數配置由本類實現）
- TradingResult（交易結果類，用於保存每一筆成交的詳細信息）

BacktestingEngine回測引擎暴露給用戶的函數主要分為以下類型：
- 構造函數
  - \__init__函數：創建對象時自動調用，用戶無需關註
- 配置函數
  - def setBacktestingMode：設置回測模式：K線模式BAR_MODE和Tick模式TICK_MODE，需要有對應的數據
  - def setDatabase：設置加載歷史數據所用的數據庫和集合名，參數dbName為數據庫名稱，symbol為品種代碼
  - def setStartDate：用於設置回測的啟動日期和初始化策略時所需的數據天數
  - def setEndDate：設置回測的結束日期，若不設置則回測的結束日期會使用當前時間
  - def setSlippage：設置滑點，註意是具體的價格點數，如0.4點
  - def setRate：設置手續費，註意是成交金額的比例，如萬0.3（0.3/10000）
  - def setSize：設置合約大小，如股指IF是300
  - def setPriceTick：設置合約的最小價格變動，如股指IF是0.2點
  - def setCapita：設置初始資金，只用於計算Sharpe Ratio，對策略開倉與否無影響
- 回測函數
  - def initStrategy：初始化策略對象，傳入的參數是策略類以及參數配置字典
  - def runBacktesting：運行回測，根據之前的配置加載歷史數據回放，並將所有成交記錄保存下來
  - def showDailyResult：基於逐日的方式統計成交結果，並顯示相關圖表
  - def showBacktestingResult：基於FIFO的原則配對買賣交易統計成交結果，並顯示相關圖表
- 優化函數
  - def runOptimization：優化策略的參數，傳入參數為策略類和優化參數配置
  - def runParallelOptimization：采用多進程的方式並行優化參數，根據CPU核心數量成倍提高優化速度


## 實盤引擎ctaEngine.py

本文件中包含的是CTA策略模塊的實盤策略引擎，由VnTrader加載管理，用戶無需直接調用。


## 實盤配置CTA_setting.json

本文件是CTA策略模塊的實盤配置文件，用戶可以通過這個文件來配置需要運行的策略以及具體參數，文件內容類似：

```
[
    {
        "name": "double ema",
        "className": "EmaDemoStrategy",
        "vtSymbol": "IF1706"
    },

    {
        "name": "atr rsi",
        "className": "AtrRsiStrategy",
        "vtSymbol": "IC1706"
    },

    {
        "name": "king keltner",
        "className": "KkStrategy",
        "vtSymbol": "IH1706"
    }
]
```

其中"double ema"為策略實例名，可以修改為任意喜歡的名字，註意不同策略不能重覆。"DoubleEmaDemo"是策略類的名字，必須填寫正確否則會找不到策略類。"IF1706"是該策略要交易的合約代碼，註意對於國內不同的期貨交易所，英文字母部分的大小寫是不同的。
