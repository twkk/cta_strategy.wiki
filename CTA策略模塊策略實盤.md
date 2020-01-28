**作者：震震男**

**目錄**

- [策略文件目錄](#策略文件目錄)
- [實盤配置文件](#實盤配置文件)
- [使用監控組件](#使用監控組件)
- [實盤運維細節](#實盤運維細節)


本章以策略AtrRsiStrategy為例，介紹VnTrader下策略文件的放置目錄、參數配置以及實盤交易中的註意事項，策略文件位於項目目錄下`vnpy\trader\app\ctaStrategy\strategy\strategyAtrRsi.py`。

## 策略文件目錄

v1.7版本以後的VnTrader的CTA策略模塊，已經支持加載當前運行時目錄下的策略文件，註意策略文件必須以strategy開頭（如strategyAtrRsi.py），同時文件中的策略類名稱中必須包含Strategy（如AtrRsiStrategy）。

## 實盤配置文件

對於同一個策略類，可以通過設定不同的參數和交易品種來創建不同的實例，用戶可以在`examples\VnTrader\CTA_setting`中配置實例。

每個實例的配置項有：
* `name`：實例名字，不能重覆
* `className`: 策略類名，這裏使用上一步驟中取的AtrRsiStrategy
* `vtSymbol`：實例交易的品種
* 策略中定義的參數，沒有在這裏給出的參數將使用策略裏賦予的默認值。

一個示範的配置如下，這裏定義了 AtrRsiStrategy策略的兩個實例，一個交易rb，另一個交易MA，並且設置了幾個參數。

```javascript
[
    {
        "name": "double ema",
        "className": "DoubleEmaDemo",
        "vtSymbol": "IF1602"
    },

    {
        "name": "AtrRsi-rb",
        "className": "AtrRsi",
        "vtSymbol": "rb1705"
    },

    {
        "name": "AtrRsi-MA",
        "className": "AtrRsi",
        "vtSymbol": "MA705",
        "atrLength": 13,
        "atrMaLength": 5,
        "rsiLength": 100
    }
]
```

## 使用監控組件

![CTA策略界面](https://ooo.0o0.ooo/2017/03/14/58c7e08aa5bf2.jpg)

打開VnTrader，連接交易接口後，點擊菜單欄的 ```功能->CTA策略```可以打開如上圖所示的CTA策略模塊的實盤交易管理界面，其中各區域作用如下：

1. 點擊```加載策略```按鈕，策略引擎會讀取```CTA_setting.json```中的策略配置，生成具體的策略實例（下面稱為“策略”），並顯示在管理界面上；

2. 點擊```初始化```按鈕會調用策略的```onInit```函數，並完成策略開始交易前的初始化操作，此時策略可以計算參數指標等，但是無法發出委托；

3. 點擊```啟動```按鈕會調用策略的```onStart```函數，正式啟動策略的交易功能，此時策略基於收到的行情、成交、委托等數據進行相應的邏輯判斷，並發出委托；

4. 點擊```停止```按鈕會調用策略的```onStop```函數，撤銷當前策略已發出的所有未成交委托，並停止策略的交易功能，恢覆到無法發出委托的狀態；

5. 如果加載了多個策略，窗口最上方的```全部初始化```、```全部啟動```和```全部停止```可以一次性對所有的策略執行相應的操作，省去多次點擊。

6. 顯示策略參數、狀態，以及策略中指定輸出的中間變量值，以監控策略運行。

7. Log 輸出窗口，策略可調用 ```writeCtaLog()``` 函數在這裏輸出。


## 實盤運維細節

一些實盤運行中可能遇到的問題和需要註意的細節。

### ImportError: No module named talib

該錯誤是由於示例策略中使用的 Ta-Lib 沒有安裝，請按[教程說明](http://www.vnpy.org/talib-tutorial.html)安裝。

### 策略初始化時載入歷史數據

以 AtrRsiStrategy 為例，在初始化時，需要過去10天的歷史數據：

```python
# 載入歷史數據，並采用回放計算的方式初始化策略數值
initData = self.loadBar(self.initDays)
```

此時會從數據庫裏讀取```vtSymbol```所設定的品種的數據，比如策略正在交易rb1705 合約，數據庫中需要有名為rb1705的 Collection才能讀入數據。如果希望從自定義的Collection（例如名為rb000的主力連續數據）讀取歷史行情，需要自行調用 ```self.ctaEngine.loadBar()```函數。
