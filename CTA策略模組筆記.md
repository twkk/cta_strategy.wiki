**作者：KK(TW)**

**目錄**

- [AtrRsi](#AtrRsi)
- [啟動停止](#啟動停止)
- [工作流程](#工作流程)
- [處理函數](#處理函數)
- [使用細節](#使用細節)

## AtrRsi

            ATR數值上穿其移動平均線，說明行情短期內波動增大
            即處於趨勢的概率緊張，適合CTA開倉
            if self.atrValue > self.atrMa:
            使用RSI指標的趨勢行情時，會在超買超賣區鈍化特徵，作為開倉信號


### 結構組成

事件引擎(EventEngine)主要由以下幾部分組成：

* 事件隊列```__queue```
* 事件處理線程```__thread```
* 事件處理函數字典／通用事件處理函數列表```__handlers```/```__generalHandlers```
* 定時器```__timer```
* 引擎開關```__active```

### 事件隊列

事件隊列（```__queue```）是一個隊列（```Queue```）對象。通過事件引擎的```put(event)```方法，用戶可向事件隊列中傳入事件（```Event```）對象，事件引擎開始運行後會通過不斷嘗試從隊列中取出事件對象、從事件處理函數字典中尋找對應該事件類型的一個或多個事件處理函數並依次調用之。引擎調用監聽對應事件類型的事件處理函數的過程，就是引擎被事件“驅動”的過程。

### 事件處理線程

事件處理線程（```__thread```）是一個線程（```Thread```）對象，該線程中運行的是```___run()```函數，即對事件隊列的輪詢以及事件處理函數的調用都運行在該線程中。將事件處理放到一個單獨的線程中是必要的，最重要的原因是當創建事件引擎並調用```start()```函數將之啟動的時候，函數可以即時返回而保持事件引擎的連續運行，不會因為事件引擎的運行而阻塞。

### 事件處理函數字典和通用事件處理函數

事件處理函數字典（```__handlers```）是一個字典（```dict```），用於存儲事件類型和事件處理函數的監聽關系。事件處理函數字典的 Key 一般是事先定義好的常量，用來表示單一的事件類型，字典的 Value 是列表（```list```），用來存儲處理對應事件類型的處理函數（即一個事件類型可以被多個事件處理函數監聽）。用戶可以通過```register(type_, handler)```和```unregister(type_, handler)```兩個函數向事件處理字典中對應事件類型的函數列表中添加或移除事件處理函數，即註冊或註銷事件處理函數。有關事件類和事件處理函數將會在後文詳細說明。  

通用事件處理函數列表（```__generalHandlers```）是一個列表（```list```），用於存儲一系列監聽所有事件的函數。用戶可以通過```registerGeneralHandler(handler)```和```unregisterGeneralHandler(handler)```兩個函數註冊或註銷通用事件處理函數。

### 定時器

定時器（```__timer```）是一個運行在單獨線程中的函數（```__runTimer()```），在定時器開關（```__timerActive```）打開後，該函數會定期（間隔```__timerSleep```秒）向事件隊列中插入一個類型為```EVENT_TIMER```的事件。用戶通過註冊對應該事件類型的事件處理函數，可以實現函數的定期運行。如VnTrader便是通過註冊了監聽```EVENT_TIMER```的事件處理函數實現了對持倉和賬戶信息的定期查詢和實時更新。

### 引擎開關

引擎開關（```__active```）是一個布爾型（```bool```）變量，只有當該變量值為```True```的時候事件引擎才會開始輪詢，用戶通過引擎的```start()```和```stop()```函數修改該變量的值實現控制事件引擎的啟動和終止。

## 啟動停止

事件引擎提供了```start()```函數用以啟動引擎。當初始化事件引擎對象後，調用```start()```函數會將事件引擎的開關（```__activate```）和定時器開關（```__timerActivate```）賦值為```True```，並啟動事件處理線程和定時器線程，事件引擎開始輪詢請求事件隊列。```start()```函數的實現如下：

```python
def start(self):
    """引擎啟動"""
    # 將引擎設為啟動
    self.__active = True

    # 啟動事件處理線程
    self.__thread.start()

    # 啟動定時器，定時器事件間隔默認設定為1秒
    self.__timerActive = True
    self.__timer.start()

```

事件引擎提供了```stop()```函數用以終止引擎運行，調用```stop()```函數會將事件引擎的開關（```__activate```）和定時器開關（```__timerActivate```）賦值為```False```，該函數將阻塞直至計時器線程和事件處理線程運行結束（大部分情況為等待當前正在運行的事件處理函數運行結束）。```stop()```函數的實現如下：

```python
def stop(self):
    """停止引擎"""
	# 將引擎設為停止
	self.__active = False

	# 停止計時器
	self.__timerActive = False
	self.__timer.join()

	# 等待事件處理線程退出
	self.__thread.join()

```

## 工作流程

### 初始化
事件驅擎對象被創建時會調用```__init__()```構造函數，創建事件隊列（```__queue```）、事件處理線程（```__thread```）、事件處理函數字典（```__handlers```）、定時器（```__timer```）、引擎開關（```__active```）等變量。構造函數的實現如下：

```python
def __init__(self):
    """初始化事件引擎"""
    # 事件隊列
    self.__queue = Queue()

    # 事件引擎開關
    self.__active = False

    # 事件處理線程
    self.__thread = Thread(target = self.__run)

    # 計時器，用於觸發計時器事件
    self.__timer = Thread(target = self.__runTimer)
    self.__timerActive = False                      # 計時器工作狀態
    self.__timerSleep = 1                           # 計時器觸發間隔（默認1秒）        

    # 這裏的__handlers是一個字典，用來保存對應的事件調用關系
    # 其中每個鍵對應的值是一個列表，列表中保存了對該事件進行監聽的函數功能
    self.__handlers = defaultdict(list)
```

### 註冊事件處理函數和通用事件處理函數

調用```register(type_, handler)```函數，向事件引擎註冊事件處理函數的監聽（將事件處理函數插入事件處理函數字典）。兩個參數分別為監聽的事件類型和事件處理函數，事件處理函數的定義方法會在後文詳細說明。按順序依次註冊監聽同一個事件類型的事件處理函數在被觸發時將會按照同樣的順序被調用。

該函數的實現如下：

```python
def register(self, type_, handler):
    """註冊事件處理函數監聽"""
    # 嘗試獲取該事件類型對應的處理函數列表，若無defaultDict會自動創建新的list
    handlerList = self.__handlers[type_]

    # 若要註冊的處理器不在該事件的處理器列表中，則註冊該事件
    if handler not in handlerList:
        handlerList.append(handler)
```

與之相對的還有```unregister(self, type_, handler)```函數，用於註銷事件處理函數的監聽，傳入的參數相同。該函數的實現如下：

```python
def unregister(self, type_, handler):
    """註銷事件處理函數監聽"""
    # 嘗試獲取該事件類型對應的處理函數列表，若無則忽略該次註銷請求   
    handlerList = self.__handlers[type_]

    # 如果該函數存在於列表中，則移除
    if handler in handlerList:
        handlerList.remove(handler)

    # 如果函數列表為空，則從引擎中移除該事件類型
    if not handlerList:
        del self.__handlers[type_]  
```

調用```registerGeneralHandler(handler)```函數，向事件引擎註冊通用事件處理函數，任何一種類型的事件都會出發通用事件處理函數的調用，若有多個通用事件處理函數，它們將按註冊順序依次執行。同理，亦可調用```unregisterGeneralHandler(self, handler)```函數將通用事件處理函數註銷（從列表中移除）。以上兩個函數的實現如下：

```python
def registerGeneralHandler(self, handler):
    """註冊通用事件處理函數監聽"""
    if handler not in self.__generalHandlers:
        self.__generalHandlers.append(handler)

def unregisterGeneralHandler(self, handler):
    """註銷通用事件處理函數監聽"""
    if handler in self.__generalHandlers:
        self.__generalHandlers.remove(handler)
```


### 啟動事件處理線程

調用```start()```函數後，事件處理線程開始運行，在事件處理線程中工作的函數為```__run()```。當事件引擎開關（```__active```）為```True```時，引擎嘗試從事件隊列中讀取事件，讀取事件的超時時間默認為1秒（可根據需要修改），超過超時時間後若無法讀取到事件，則進入下一次循環再次嘗試；若讀取到事件，則調用```__process(event)```函數處理事件。```__run()```函數的實現如下：

```python
def __run(self):
    """引擎運行"""
    while self.__active == True:
        try:
            event = self.__queue.get(block = True, timeout = 1)  # 獲取事件的阻塞時間設為1秒
            self.__process(event)
        except Empty:
            pass
```

### 事件觸發

調用```put(event)```函數向事件隊列插入事件，等待被事件處理線程處理，該函數的實現如下：

```python
def put(self, event):
    """向事件隊列中存入事件"""
    self.__queue.put(event)
```

插入事件隊列的事件會被事件處理引擎讀取到並調用```__process(event)```函數處理，該函數會讀取事件的事件類型（```type_```）並嘗試在事件處理函數字典中尋找監聽該事件類型的事件處理函數，若存在對應的事件處理函數則依次調用以處理該事件。若存在通用事件處理函數，則會在非通用處理函數觸發後被依次觸發。```__process(event)```函數的實現如下：

```python
def __process(self, event):
    """處理事件"""
    # 檢查是否存在對該事件進行監聽的處理函數
    if event.type_ in self.__handlers:
        # 若存在，則按順序將事件傳遞給處理函數執行
        [handler(event) for handler in self.__handlers[event.type_]]

        # 以上語句為Python列表解析方式的寫法，對應的常規循環寫法為：
        #for handler in self.__handlers[event.type_]:
            #handler(event)   
```

### 終止運行

調用```stop()```函數以終止事件引擎運行。

## 處理函數

### 事件類

事件類（```Event```）的對象通過```put(event)```函數存入事件隊列，等待被傳入事件處理函數。```Event```類的對象至少有一個成員變量```type_```用以標識事件類型，事件引擎將通過該參數尋找對應的事件處理函數。用戶可選擇傳入```dict_```參數用以存儲將被事件處理函數處理的數據。事件類的實現如下：

```python
class Event:
    """事件對象"""

    #----------------------------------------------------------------------
    def __init__(self, type_=None):
        """Constructor"""
        self.type_ = type_      # 事件類型
        self.dict_ = {}         # 字典用於保存具體的事件數據
```

### 事件處理函數

事件處理函數應為傳入一個參數的函數，這個參數是事件（```Event```）類的對象。事件處理函數可以讀取```Event```對象的```dict_```參數中的數據加以處理。一個最簡單的打印日志的事件處理函數的例子如下：

```python
def onLog(event):
    """打印日志"""
    print event.dict_['log']
```

## 定時事件

定時器是一個獨立於事件處理線程之外的線程，運行在該線程中的函數為```__runTimer()```，當定時器開關```__timerAcive```為```True```時，該函數會每隔一段時間（```__timerSleep```默認為1秒，可按需修改）向事件隊列中存入一個事件類型為```EVENT_TIMER```的事件對象。該事件會觸發所有監聽該類型事件的事件處理函數運行。用戶只要調用```register(type_, handler)```函數註冊事件處理函數監聽該事件類型，就能夠實現該函數的定期運行。```__runTimer```函數的實現如下:

```python
def __runTimer(self):
    """運行在計時器線程中的循環函數"""
    while self.__timerActive:
        # 創建計時器事件
        event = Event(type_=EVENT_TIMER)

        # 向隊列中存入計時器事件
        self.put(event)    

        # 等待
        sleep(self.__timerSleep)
```

## 使用細節

此處簡單寫幾點作者在使用事件引擎時發現的需要註意的細節，供讀者參考：

* 調用事件引擎的```start()```函數時，函數會立即返回，但當調用```stop()```函數時，函數有可能會發生阻塞，會等到當前的事件處理函數運行終止及定時器線程休眠結束；
* 用戶在使用事件引擎時應考慮事件處理函數拋出異常的問題，若事件處理函數拋出異常而未被處理，可能會導致事件處理線程停止運行而無法處理後續的事件；
* 在事件處理引擎連續運行的過程中，可能無法通過鍵盤終止程序的運行，需要用戶自行處理程序強制退出的情況；
* EventEngine類使用了PyQt中的QTimer來實現定時器功能，由PyQt應用主線程中的Qt事件循環來定時觸發（無需新開單獨的線程），適合在帶有圖形界面的應用程序中使用（如examples/VnTrader）；
* EventEngine2類則是使用了一個單獨的線程來實現定時器功能，適合在無圖形界面的應用程序中使用（如examples/CtaTrading）。
