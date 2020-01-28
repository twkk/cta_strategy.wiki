**作者：魔元**

**目錄**

- [使用回測引擎](#使用回測引擎)
- [讀懂回測報告](#讀懂回測報告)
- [優化策略參數](#優化策略參數)
- [多進程優化](#多進程優化)

量化策略主要是從歷史數據統計或者發現規律然後應用於實盤交易。當然歷史不是簡單的重覆，這就要求策略需要根據市場調整和優化參數。通過回測歷史數據可以驗證策略的有效性，了解策略的歷史收益、最大回撤和回撤時長，對策略參數進行優化等等。CTA策略模塊的主要回測目標是驗證交易信號是否正確，倉位大小的問題在實盤中則由交易員來確定。

## 使用回測引擎

vnpy的回測引擎位於**vnpy/trader/app/ctaStrategy/ctaBacktesting.py**，此文件中主要包含以下幾個類：

- **BacktestingEngine**
    - 回測引擎類，主要功能是設置回測參數，初始化策略對象，運行回測並輸出結果。類接口和實盤引擎類(CtaEngine)保持一致，從而實現同一套策略代碼從回測到實盤。**用戶主要是調用本類的接口來回測策略**。

- **TradingResult**
    - 撮合好的交易結果類，由回測引擎計算回測結果時使用。類成員包含開倉價格，平倉價格，交易數量，成交金額，滑點成本，手續費成本及凈盈虧等。  

    這裏面有一點註意是交易數量的正負代表開倉方向。以股指IF為例，3000點時開1手多單，3010點平倉，這時就會生成一個TradingResult實例，交易數量為1。若3000點時開1手空單，3010點平倉，這時生成的TradingResult實例的交易數量為-1。  
    代碼如下：

        ```Python
        self.entryPrice = entryPrice    # 開倉價格
        self.exitPrice = exitPrice      # 平倉價格

        self.entryDt = entryDt          # 開倉時間datetime    
        self.exitDt = exitDt            # 平倉時間

        self.volume = volume    # 交易數量（+/-代表方向）

        self.turnover = (self.entryPrice+self.exitPrice)*size*abs(volume)   # 成交金額
        self.commission = self.turnover*rate                                # 手續費成本
        self.slippage = slippage*2*size*abs(volume)                         # 滑點成本
        self.pnl = ((self.exitPrice - self.entryPrice) * volume * size
                    - self.commission - self.slippage)                      # 凈盈虧
        ```

- **OptimizationSetting**
    - 參數優化設置類，主要是生成優化參數組合。每個參數組合都由回測引擎執行一遍，以得到不同參數組合的回測結果。優化參數回測時會使用此類。

### 回測引擎API介紹
由於用戶主要是調用本類的接口來回測策略，所以將對本類的接口做逐一介紹。一方面回測引擎類的接口跟實盤策略引擎保持一樣，這方面的接口主要是被策略調用； 另一方面回測引擎類也要提供回測相關的接口，所以將回測引擎類的接口從功能性分成這幾個方面介紹：
- **用戶回測策略接口**
    - 配置相關接口
        - setBacktestingMode
            - 設置回測模式，支持兩種模式，一種是Tick模式，另一種是K線模式
            -
                參數 | 類型 | 說明
                ---|---|---
                mode | string | 回測模式，支持兩種模式：BacktestingEngine.TICK_MODE和BacktestingEngine.BAR_MODE

                返回值：None

        - setStartDate
            - 設置回測開始日期
            -
                參數 | 類型 | 說明
                ---|--|---
                startDate |string | 回測開始日期
                initDays | int | 策略回測開始前需要準備多少日的數據。默認是10日。舉個例子，假設策略是日K線回測，數據庫裏的數據是日K線，如果策略裏需要5日均線，這裏此參數設為4。假設策略是1分鐘K線回測，數據庫裏的數據是1分鐘K線，如果策略裏需要5分鐘均線，這裏此參數則設為1。因為1日裏的1分鐘K線數據遠遠大於4，已經足夠滿足策略開始的準備數據了。

                返回值：None

        - setEndDate
            - 設置回測結束日期
            -
                參數 | 類型 | 說明
                ---|---|---
                endDate |string | 回測結束日期。默認是''。若使用默認參數，則是數據在數據庫裏的最近日期。

                返回值：None

        - setDatabase
            - 設置產品（合約）數據的數據庫名及表名，這樣回測引擎可以載入對應的數據。
            -
                參數 | 類型 | 說明
                ---|---|---
                dbName |string | 數據庫名
                symbol | string | 數據庫表名

                返回值：None

        - setSlippage
            - 設置每一手產品（合約）的滑點，單位是產品（合約）的價格
            -
                參數 | 類型 | 說明
                ---|---|---
                slippage |float | 滑點數值

                返回值：None
        - setRate
            - 設置傭金比例，交易手續費=成交金額X傭金比例
            -
                參數 | 類型 | 說明
                ---|---|---
                rate |float | 傭金比例

                返回值：None
        - setSize
            - 設置產品（合約）大小，單位為元。成交金額=合約價格(面值)X合約大小
            -
                參數 | 類型 | 說明
                ---|---|---
                size |float | 合約大小

                返回值：None

        - setPriceTick
            - 設置產品（合約）的最小價格變動，單位是產品（合約）的價格
            -
                參數 | 類型 | 說明
                ---|---|---
                priceTick |float | 最小價格變動

                返回值：None

    - 回測相關接口
        - initStrategy
            - 根據策略參數，實例化回測策略對象。
            -
                參數 | 類型 | 說明
                ---|---|---
                strategyClass | class | 策略類
                setting | dict | 策略參數配置，若使用策略的默認參數則為None

                返回值：None

        - runBacktesting
            - 運行回測。從數據庫裏載入數據，逐條推入策略做回測，同時模擬委托和成交，並保存回測過程的中間數據，以此可以計算回測結果並顯示。
            -
                參數：無

                返回值：None

        - calculateBacktestingResult
            - 逐條匹配交易，並計算回測結果。由於回測策略是假設初始資金為0，這樣交易後資金可能為負值。這裏跟實盤有區別，實盤需要保證金，回測時只考慮每筆交易的盈虧。
            -
                參數：無

                返回值：dict

                鍵值 | 值的類型 | 說明
                ---|---|---
                capital | float | 當前資金，單位是元
                maxCapital | float | 資金最高凈值，單位是元
                drawdown | float | 當前回撤，非正值，單位是元
                totalResult | int | 總成交次數
                totalTurnover | float | 總成交金額
                totalCommission | float | 總手續費
                totalSlippage | float | 所有交易產生的滑點費用，單位是元
                timeList | list | 每筆交易的時間序列，時間為交易出場時間
                pnlList | list | 每筆盈虧序列
                capitalList | list | 每筆交易後的資金序列
                drawdownList | list | 每筆交易後的回撤序列
                winningRate | float | 勝率(%)
                averageWinning | float | 盈利交易平均值，單位是元
                averageLosing | float | 虧損交易平均值，單位是元
                profitLossRatio | float | 盈虧比

        - showBacktestingResult
            - 計算回測結果，輸出回測報告，並顯示回測結果圖：資金子圖，回撤子圖，每筆交易盈虧子圖
            -
                參數：無

                返回值：None

        - calculateDailyResult
            - 按照逐日盯市的方式計算每日的交易盈虧和持倉盈虧，並匯總成最終按日統計的盈虧情況。
            -
                參數：無

                返回值：dict

        - showDailyResult
            - 顯示按照逐日盯市方式統計的回測結果和資金曲線，提供Sharpe Ratio的統計結果。
            -
                參數：無

                返回值：None

    - 優化參數相關接口
        - runOptimization
            - 運行普通模式的優化參數，也就是說python主進程循環回測每一個參數組合，並輸出每個參數組合的優化結果。普通模式下只能使用CPU的一個核。
            -
                參數 | 類型 | 說明
                ---|---|---
                strategyClass | class | 策略類
                optimizationSetting | class | OptimizationSetting對象，基於它生成優化參數組合，並獲取優化目標

                返回值：None

        - runParallelOptimization
            - 運行多進程模式的優化參數，也就是說並行運行多個進程（等於CPU的核個數）回測每一個參數組合，並輸出每個參數組合的優化結果。
            -
                參數 | 類型 | 說明
                ---|---|---
                strategyClass | class | 策略類
                optimizationSetting | class | OptimizationSetting對象，基於它生成優化參數組合，並獲取優化目標

                返回值：None

- **策略相關接口**
    - 由於策略既可以跑在回測引擎又可以跑在實盤引擎，所以這部分接口保持跟實盤引擎一致。這部分接口只做功能介紹，不做具體參數的介紹，因為對用戶回測策略來講，這是一個黑盒。根據交易相關和非交易相關，這部分接口可以分為兩類：
        - 交易相關接口
            - sendOrder
                - 模擬限價委托單，並把限價單保存在限價單字典和工作限價單字典中。工作限價單字典裏是需要撮合成交的委托。限價單字典裏則是所有委托。
            - cancelOrder
                - 模擬撤銷限價委托單，並從工作限價單字典中刪除。
            - sendStopOrder
                - 模擬本地停止單，並把停止單保存在停止單字典和工作停止單字典中。工作停止單字典裏是需要撮合成交的委托。停止單字典裏則是所有委托。
            - cancelStopOrder
                - 模擬撤銷停止委托單，並從工作停止單字典中刪除。

        - 非交易相關接口
            - insertData
                - 插入數據到數據庫，回測時直接pass
            - loadTick
                - 載入初始化列表中的數據，即策略回測開始前的準備數據
            - loadBar
                - 載入初始化列表中的數據，即策略回測開始前的準備數據
            - writeCtaLog
                - 記錄日志到日志列表
            - putStrategyEvent
                - 發送策略更新事件，回測中忽略
- **內部接口**
    - 這部分接口為回測引擎自己調用。後面在講接口使用的時候，會通過流程圖做細節介紹。這裏先逐一簡單做下介紹：
        - output
            - 輸出到控制台
        - newTick
            - 生成新的Tick，完成撮合交易並推送給策略
        - newBar
            - 生成新的Bar，完成撮合交易並推送給策略
        - crossLimitOrder
            - 基於最新數據撮合限價單
        - crossStopOrder
            - 基於最新數據撮合停止單

### 如何使用回測引擎API
本節結合代碼和流程圖講解如何使用回測引擎API。

#### 回測過程流程圖
下圖為基於策略特定參數的回測過程

![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%98.png?Expires=1518418533&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=KZ3YRWuiH2x3ME9hFB9zM%2FC1WPM%3D)


#### 回測過程詳解

1. 對用戶來講，首先要創建回測引擎實例
```Python
# 創建回測引擎
engine = BacktestingEngine()
```
2. 設置回測引擎的相關參數(回測模式，回測起始日期，數據庫)。歷史數據得預先存儲在MongoDB中，若沒有， 則可執行**vnpy/vn.trader/ctaAlgo/ctaHistroyData.py**裏的代碼，把回測數據插入到數據庫中， 如下
```Python
# 這裏將項目中包含的股指日內分鐘線csv導入MongoDB，作者電腦耗時大約3分鐘
import os
loadMcCsv(os.path.join(os.path.dirname(__file__), 'IF0000_1min.csv'), MINUTE_DB_NAME, 'IF0000')
```
如果數據已經在數據庫中，則運行下面的代碼設置回測引擎的相關參數
```Python
# 設置引擎的回測模式為K線
engine.setBacktestingMode(engine.BAR_MODE)

# 設置回測用的數據起始日期和結束日期
engine.setStartDate('20110101')
engine.setEndDate('20161231')

# 設置使用的歷史數據庫
engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
```
這裏**MINUTE_DB_NAME**是
```Python
MINUTE_DB_NAME = 'VnTrader_1Min_Db'
```
3. 設置產品（合約）相關參數(滑點，傭金，合約大小)。這裏回測的合約是股指，滑點設為股指1跳，股指一手每點價格為300元
```Python
# 設置產品相關參數
engine.setSlippage(0.2)     # 股指1跳
engine.setRate(0.3/10000)   # 萬0.3
engine.setSize(300)         # 股指合約大小    
```
4. 在回測引擎中傳入策略參數創建策略對象。這裏回測**vnpy/vn.trader/ctaAlgo/strategyAtrRsi.py**裏的AtrRsiStrategy策略，策略參數只設置了'atrLength'為11，其它則用策略默認參數。
```Python
# 在引擎中創建策略對象
d = {'atrLength': 11}
engine.initStrategy(AtrRsiStrategy, d)
```
策略的默認參數如下：
```Python
# 策略參數
atrLength = 22          # 計算ATR指標的窗口數   
atrMaLength = 10        # 計算ATR均線的窗口數
rsiLength = 5           # 計算RSI的窗口數
rsiEntry = 16           # RSI的開倉信號
trailingPercent = 0.8   # 百分比移動止損
initDays = 10           # 初始化數據所用的天數
fixedSize = 1           # 每次交易的數量
```
5. 跑回測
```Python
# 開始跑回測
engine.runBacktesting()
```
6. 顯示回測結果
```Python
# 顯示回測結果
# spyder或者ipython notebook中運行時，會彈出盈虧曲線圖
# 直接在cmd中回測則只會打印一些回測數值
engine.showBacktestingResult()
```
#### 回測過程中主要步驟的流程圖
下面是回測過程主要步驟的流程圖，這部分實現對用戶回測策略來講是黑盒，可以不關註。

##### 跑回測主要流程圖

![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%981.png?Expires=1518418555&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=7wPA6JY2O3qj36LybzI48bJqOnE%3D)

##### 顯示回測結果主要流程圖

![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%983.png?Expires=1518418586&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=TUtoveyK8BSqJJm2xqbhZgPZWhM%3D)

##### 計算回測結果主要流程圖
計算回測結果是采用貪婪算法將成交單按時間順序逐一做開平倉清算。下圖只是給出主要的邏輯步驟，具體細節參考代碼，即：
```Python
def calculateBacktestingResult(self):
    """
    計算回測結果
    """
    ...
```

![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/result.png?Expires=1518418653&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=yLN0clwBazpo2iSV%2FhjSjd4MYSc%3D)

## 讀懂回測報告
在IPython下運行AtrRsiStrategy策略的回測，示例中使用的是VS2013下的IPython環境。示例中的vnpy代碼位於**F:\vnpy**。讀者可自行調整為自己機器上的vnpy代碼所在目錄。
```Python
In [2]: import sys
   ...: sys.path.append('F:\\vnpy\\vn.trader')
   ...: sys.path.append('F:\\vnpy\\vn.trader\ctaAlgo')
   ...: from __future__ import division
   ...: from datetime import datetime, timedelta
   ...: from collections import OrderedDict
   ...: from itertools import product
   ...: import multiprocessing
   ...: import pymongo
   ...: from ctaBase import *
   ...: from ctaSetting import *
   ...: from vtConstant import *
   ...: from vtGateway import VtOrderData, VtTradeData
   ...: from vtFunction import loadMongoSetting
   ...: from ctaBacktesting import *
   ...: from strategyAtrRsi import *
   ...:

In [3]: # 創建回測引擎
   ...: engine = BacktestingEngine()
   ...:

In [4]: # 設置引擎的回測模式為K線
   ...: engine.setBacktestingMode(engine.BAR_MODE)
   ...:
   ...: # 設置回測用的數據起始日期和結束日期
   ...: engine.setStartDate('20110101')
   ...: engine.setEndDate('20161231')
   ...:
   ...: # 設置使用的歷史數據庫
   ...: engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
   ...:

In [5]: # 設置產品相關參數
   ...: engine.setSlippage(0.2)     # 股指1跳
   ...: engine.setRate(0.3/10000)   # 萬0.3
   ...: engine.setSize(300)         # 股指合約大小
   ...:

In [6]: # 在引擎中創建策略對象
   ...: d = {'atrLength': 11}
   ...: engine.initStrategy(AtrRsiStrategy, d)
   ...:

In [7]: # 開始跑回測
   ...: engine.runBacktesting()
   ...:
2017-02-08 19:01:03.243000	開始載入數據
2017-02-08 19:01:03.383000	載入完成，數據量：341851
2017-02-08 19:01:03.383000	開始回測
2017-02-08 19:01:03.396000	策略初始化完成
2017-02-08 19:01:03.396000	策略啟動完成
2017-02-08 19:01:03.396000	開始回放數據
2017-02-08 19:01:17.451000	數據回放結束

In [8]: # 顯示回測結果
   ...: engine.showBacktestingResult()
   ...:
2017-02-08 19:01:24.706000	計算回測結果
2017-02-08 19:01:24.790000	------------------------------
2017-02-08 19:01:24.790000	第一筆交易：	2011-01-11 13:19:00
2017-02-08 19:01:24.790000	最後一筆交易：	2016-04-01 13:17:00
2017-02-08 19:01:24.790000	總交易次數：	3,965.0
2017-02-08 19:01:24.790000	總盈虧：	695,298.02
2017-02-08 19:01:24.791000	最大回撤: 	-197,106.11
2017-02-08 19:01:24.791000	平均每筆盈利：	175.36
2017-02-08 19:01:24.791000	平均每筆滑點：	120.0
2017-02-08 19:01:24.791000	平均每筆傭金：	57.01
2017-02-08 19:01:24.791000	勝率		36.39%
2017-02-08 19:01:24.791000	盈利交易平均值	8,721.64
2017-02-08 19:01:24.791000	虧損交易平均值	-4,714.52
2017-02-08 19:01:24.791000	盈虧比：	1.85
```
![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%986.png?Expires=1518418748&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=iPJP3XC3LXZ%2FKDcysY1peNWqN2U%3D)

### 回測報告說明
首先先解釋一下回測報告裏的交易是什麽意思：
- 以股指IF為例，3000點時開1手多單，3010點平倉，這1手開平倉即為一筆交易。若3000點時開2手多單，3010點平1手，這1手開平倉即為一筆交易；接下來3020點再平1手，這1手開平倉為另一筆交易。  
- 交易時間為平倉時間

#### 計算回測結果字段說明
字段 | 說明
---|---
第一筆交易 | 第一筆交易的平倉時間
最後一筆交易 | 最後一筆交易的平倉時間
總交易次數 | 整個回測的總交易次數
總盈虧 | 整個回測的總盈虧，由於回測時初始資金為0，總盈虧其實就是當前資金
最大回撤 | 每次交易後的回撤 = 每筆交易後的資金 - 回測中最大資金。由於回撤為非正值，所以最大回撤為所有交易後的回撤絕對值最大的
平均每筆盈利 | 總盈虧/總交易次數
平均每筆滑點 | 總滑點成本/總交易次數
平均每筆傭金 | 總傭金成本/總交易次數
勝率 | 盈利交易次數/總交易次數*100(%)
盈利交易平均值 | 總盈利交易的盈利/總盈利交易次數
虧損交易平均值 | 總虧損交易的盈利/總虧損交易次數
盈虧比 | 盈利交易平均值/虧損交易平均值

#### 計算回測結果圖說明
圖裏的X軸沒有采用交易時間刻度，而是將每筆交易按時間順序從0開始標成0,1,2,3,4,...

子圖名 | 說明
---|---
capital | 每筆交易後的資金序列圖
DD | dropdown，每筆交易後的回撤序列圖
pnl | profit&loss，每筆交易的盈虧直方圖（概率分布圖）

## 優化策略參數
策略的參數優化是對指定的優化目標（比如勝率，總盈虧，盈虧比等），回測每個參數的網格組合，從而找到使優化目標最優的參數組合。比如AtrRsiStrategy策略，有七個參數：
```Python
# 策略參數
atrLength = 22          # 計算ATR指標的窗口數   
atrMaLength = 10        # 計算ATR均線的窗口數
rsiLength = 5           # 計算RSI的窗口數
rsiEntry = 16           # RSI的開倉信號
trailingPercent = 0.8   # 百分比移動止損
initDays = 10           # 初始化數據所用的天數
fixedSize = 1           # 每次交易的數量
```
這裏面'initDays'可以忽略。如果'atrLength'的取值範圍是12-20，步長2；'atrMa'的取值範圍是20-30，步長5。這樣對於'atrLength'有5個取值[12,14,16,18,20]，對於'atrMaLength'有3個取值[20,25,30]，總共有5X3, 15個參數組合需要回測。如果設置更多的參數和更小的步長，由於參數的組合數量是冪次方，可想而知需要回測的參數組合的數量相當大，這樣就要耗費大量的時間。
優化參數有兩種模式：
- 普通模式
    - Python主進程循環回測每一個參數組合，並輸出每個參數組合的運行結果。由於GIL，普通模式下只能使用CPU的一個核。
- 多進程模式
    - 並行運行多個進程（等於CPU的核個數）回測每一個參數組合，並輸出每個參數組合的運行結果。

本節主要講解普通模式的參數優化。下圖為普通模式的參數優化流程圖：

![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%984.png?Expires=1518418772&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=MVIu7JOxXapXdJqZ6tdroJ73r8w%3D)

下表為支持的優化目標鍵值:

鍵值 | 值的類型 | 說明
---|---|---
capital | float | 當前資金，單位是元
maxCapital | float | 資金最高凈值，單位是元
drawdown | float | 當前回撤，單位是元
totalResult | int | 總成交次數
totalTurnover | float | 總成交金額
totalCommission | float | 總手續費
totalSlippage | float | 所有交易產生的滑點費用，單位是元
winningRate | float | 勝率(%)
averageWinning | float | 盈利交易平均值，單位是元
averageLosing | float | 虧損交易平均值，單位是元
profitLossRatio | float | 盈虧比

### 參數優化主流程詳解
用戶只需關註參數優化主流程，這裏以AtrRsiStrategy策略為例，對每個步驟結合代碼做以下詳解：
1. 對用戶來講，首先要創建回測引擎實例
```Python
# 創建回測引擎
engine = BacktestingEngine()
```
2. 設置回測引擎的相關參數(回測模式，回測起始日期，數據庫)。
```Python
# 設置引擎的回測模式為K線
engine.setBacktestingMode(engine.BAR_MODE)

# 設置回測用的數據起始日期和結束日期
engine.setStartDate('20110101')
engine.setEndDate('20161231')

# 載入歷史數據到引擎中
engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
```
3. 設置產品（合約）相關參數(滑點，傭金，合約大小)。這裏回測的合約是股指，滑點設為股指1跳，股指一手每點價格為300元
```Python
# 設置產品相關參數
engine.setSlippage(0.2)     # 股指1跳
engine.setRate(0.3/10000)   # 萬0.3
engine.setSize(300)         # 股指合約大小    
```
4. 創建優化參數實例
```Python
# 創建優化參數設置實例
setting = OptimizationSetting()                 # 新建一個優化任務設置對象
```
5. 設置優化目標和參數
```Python
setting.setOptimizeTarget('capital')            # 設置優化排序的目標是策略凈盈利
setting.addParameter('atrLength', 12, 20, 2)    # 增加第一個優化參數atrLength，起始12，結束20，步進2
setting.addParameter('atrMaLength', 20, 30, 5)  # 增加第二個優化參數atrMaLength，起始20，結束30，步進5
setting.addParameter('rsiLength', 5)            # 增加一個固定數值的參數
```
6. 運行單進程優化
```Python
## 運行單進程優化函數，自動輸出結果
engine.runOptimization(AtrRsiStrategy, setting)        
```

### 示例在IPython下的運行結果
浮點數由於精度問題，可能會出現誤差。由於參數組合是無序字典，所以可能參數組合的回測順序跟筆者的不一樣。筆者電腦上，單進程優化耗時約3分40秒。
```Python
In [12]: import sys
   ....: sys.path.append('F:\\vnpy\\vn.trader')
   ....: sys.path.append('F:\\vnpy\\vn.trader\ctaAlgo')
   ....: from __future__ import division
   ....: from datetime import datetime, timedelta
   ....: from collections import OrderedDict
   ....: from itertools import product
   ....: import multiprocessing
   ....: import pymongo
   ....: from ctaBase import *
   ....: from ctaSetting import *
   ....: from vtConstant import *
   ....: from vtGateway import VtOrderData, VtTradeData
   ....: from vtFunction import loadMongoSetting
   ....: from ctaBacktesting import *
   ....: from strategyAtrRsi import *
   ....:

In [13]: # 創建回測引擎
   ....: engine = BacktestingEngine()
   ....:

In [14]: # 設置引擎的回測模式為K線
   ....: engine.setBacktestingMode(engine.BAR_MODE)
   ....:
   ....: # 設置回測用的數據起始日期和結束日期
   ....: engine.setStartDate('20110101')
   ....: engine.setEndDate('20161231')
   ....:
   ....: # 載入歷史數據到引擎中
   ....: engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
   ....:

In [15]: # 設置產品相關參數
   ....: engine.setSlippage(0.2)     # 股指1跳
   ....: engine.setRate(0.3/10000)   # 萬0.3
   ....: engine.setSize(300)         # 股指合約大小
   ....:

In [16]: # 創建優化參數設置實例
   ....: setting = OptimizationSetting()                 # 新建一個優化任務設置對象
   ....:

In [17]: setting.setOptimizeTarget('capital')            # 設置優化排序的目標是策略凈盈利
   ....: setting.addParameter('atrLength', 12, 20, 2)    # 增加第一個優化參數atrLength，起始12，結束20，步進2
   ....: setting.addParameter('atrMaLength', 20, 30, 5)  # 增加第二個優化參數atrMaLength，起始20，結束30，步進5
   ....: setting.addParameter('rsiLength', 5)            # 增加一個固定數值的參數
   ....:

In [18]: ## 運行單進程優化函數，自動輸出結果
   ....: engine.runOptimization(AtrRsiStrategy, setting)    
   ....:
2017-02-08 19:06:19.279000	------------------------------
2017-02-08 19:06:19.280000	setting: {'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 12}
2017-02-08 19:06:19.282000	開始載入數據
2017-02-08 19:06:21.034000	載入完成，數據量：341851
2017-02-08 19:06:21.034000	開始回測
2017-02-08 19:06:21.050000	策略初始化完成
2017-02-08 19:06:21.050000	策略啟動完成
2017-02-08 19:06:21.050000	開始回放數據
2017-02-08 19:06:35.728000	數據回放結束
2017-02-08 19:06:35.728000	計算回測結果
2017-02-08 19:06:35.923000	------------------------------
2017-02-08 19:06:35.924000	setting: {'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 12}
2017-02-08 19:06:35.925000	開始載入數據
2017-02-08 19:06:36.015000	載入完成，數據量：341851
2017-02-08 19:06:36.015000	開始回測
2017-02-08 19:06:36.030000	策略初始化完成
2017-02-08 19:06:36.030000	策略啟動完成
2017-02-08 19:06:36.030000	開始回放數據
2017-02-08 19:06:50.140000	數據回放結束
2017-02-08 19:06:50.140000	計算回測結果
...
2017-02-08 19:09:30.237000	------------------------------
2017-02-08 19:09:30.237000	setting: {'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 20}
2017-02-08 19:09:30.239000	開始載入數據
2017-02-08 19:09:30.330000	載入完成，數據量：341851
2017-02-08 19:09:30.330000	開始回測
2017-02-08 19:09:30.343000	策略初始化完成
2017-02-08 19:09:30.343000	策略啟動完成
2017-02-08 19:09:30.343000	開始回放數據
2017-02-08 19:09:44.499000	數據回放結束
2017-02-08 19:09:44.499000	計算回測結果
2017-02-08 19:09:44.696000	------------------------------
2017-02-08 19:09:44.696000	setting: {'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 20}
2017-02-08 19:09:44.697000	開始載入數據
2017-02-08 19:09:44.787000	載入完成，數據量：341851
2017-02-08 19:09:44.787000	開始回測
2017-02-08 19:09:44.801000	策略初始化完成
2017-02-08 19:09:44.801000	策略啟動完成
2017-02-08 19:09:44.801000	開始回放數據
2017-02-08 19:09:58.942000	數據回放結束
2017-02-08 19:09:58.942000	計算回測結果
2017-02-08 19:09:59.242000	------------------------------
2017-02-08 19:09:59.242000	優化結果：
2017-02-08 19:09:59.242000	["{'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 20}"]: 1127713.85011
2017-02-08 19:09:59.242000	["{'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 18}"]: 1030743.75807
2017-02-08 19:09:59.242000	["{'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 16}"]: 983294.726285
2017-02-08 19:09:59.242000	["{'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 18}"]: 975329.10312
2017-02-08 19:09:59.242000	["{'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 12}"]: 949746.520421
2017-02-08 19:09:59.242000	["{'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 12}"]: 914875.145592
2017-02-08 19:09:59.243000	["{'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 16}"]: 899113.140024
2017-02-08 19:09:59.243000	["{'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 14}"]: 896378.557181
2017-02-08 19:09:59.243000	["{'atrMaLength': 30, 'rsiLength': 5, 'atrLength': 14}"]: 893726.622984
2017-02-08 19:09:59.243000	["{'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 16}"]: 883947.771514
2017-02-08 19:09:59.243000	["{'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 14}"]: 873221.532605
2017-02-08 19:09:59.243000	["{'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 12}"]: 857260.355525
2017-02-08 19:09:59.243000	["{'atrMaLength': 20, 'rsiLength': 5, 'atrLength': 20}"]: 852615.557093
2017-02-08 19:09:59.243000	["{'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 20}"]: 790618.233326
2017-02-08 19:09:59.243000	["{'atrMaLength': 25, 'rsiLength': 5, 'atrLength': 18}"]: 726949.447939
```
優化結果的輸出格式是：參數組合：優化目標值

## 多進程優化
本節主要講解參數的優化的多進程模式。由於Python的GIL原因，多進程模式可以更好的利用CPU的多核，提高優化參數速度。由於vnpy已經提供RPC模塊，所以可以基於RPC模塊實現分布式參數優化。

**多進程參數優化主流程圖和優化函數流程圖**
![Markdown](http://vnpywiki.oss-cn-hangzhou.aliyuncs.com/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B_%E9%AD%94%E5%85%83/%E6%97%A0%E6%A0%87%E9%A2%985.png?Expires=1518418805&OSSAccessKeyId=TMP.AQHNYAYlyczJyLo6rmV8XN8N72xq5dqmrnmsFEObBkA2KTswgRnLQRzagMJcADAtAhRTkxjAYFFD0Nx5NlIoideFXhkKxAIVAJMyB58JP1lGz3JQ-tZGxuTxjjaw&Signature=J2v0heliia0g6KwwZlujlJUnBy8%3D)

### 多進程參數優化主流程詳解
用戶只需關註多進程參數優化主流程，這裏以AtrRsiStrategy策略為例，對每個步驟結合代碼做以下詳解。跟普通模式的參數優化的區別是最後調用多進程優化接口。筆者電腦上，示例中AtrRsiStrategy策略多進程回測的耗時約為52秒。
1. 對用戶來講，首先要創建回測引擎實例
```Python
# 創建回測引擎
engine = BacktestingEngine()
```
2. 設置回測引擎的相關參數(回測模式，回測起始日期，數據庫)。
```Python
# 設置引擎的回測模式為K線
engine.setBacktestingMode(engine.BAR_MODE)

# 設置回測用的數據起始日期和結束日期
engine.setStartDate('20110101')
engine.setEndDate('20161231')

# 載入歷史數據到引擎中
engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
```
3. 設置產品（合約）相關參數(滑點，傭金，合約大小)。這裏回測的合約是股指，滑點設為股指1跳，股指一手每點價格為300元
```Python
# 設置產品相關參數
engine.setSlippage(0.2)     # 股指1跳
engine.setRate(0.3/10000)   # 萬0.3
engine.setSize(300)         # 股指合約大小    
```
4. 創建優化參數實例
```Python
# 創建優化參數設置實例
setting = OptimizationSetting()                 # 新建一個優化任務設置對象
```
5. 設置優化目標和參數
```Python
setting.setOptimizeTarget('capital')            # 設置優化排序的目標是策略凈盈利
setting.addParameter('atrLength', 12, 20, 2)    # 增加第一個優化參數atrLength，起始12，結束20，步進2
setting.addParameter('atrMaLength', 20, 30, 5)  # 增加第二個優化參數atrMaLength，起始20，結束30，步進5
setting.addParameter('rsiLength', 5)            # 增加一個固定數值的參數
```
6. 運行多進程優化
```Python
## 運行多進程優化函數，自動輸出結果
engine.runParallelOptimization(AtrRsiStrategy, setting)        
```
