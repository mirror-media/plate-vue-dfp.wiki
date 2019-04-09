

# Intro

通常要在網頁上透過 dfp 讀廣告，一般作法如下：

### 1、 import dfp lib

```
<script async='async' src='https://www.googletagservices.com/tag/js/gpt.js'></script>
```



### 2、定義廣告讀取方式

```javascript
window.googletag = window.googletag || {}
window.googletag.cmd = window.googletag.cmd || []
googletag.cmd.push(function() {
    googletag.pubads().enableSingleRequest()
    googletag.pubads().collapseEmptyDivs()
    googletag.enableServices()
});
```



### 3、定義廣告

```javascript
googletag.cmd.push(function() {
    const slot =
    	googletag.defineSlot(
            '/40175602/test_pc_np_ap_970x250_HD'
            , [970, 250]
            , 'div-gpt-ad-1493805526222-0').addService(googletag.pubads())
    slot.adid = 'div-gpt-ad-1493805526222-0'
});
```



### 4、秀出廣告

```javascript
googletag.cmd.push(function() { 
	googletag.display(window.adSLot[ '/40175602/test_pc_np_ap_970x250_HD' ].adid); 
});
```



以上是讀 DFP 廣告的一般作法，但因為我們網站擁有一百多個廣告版位，數量也持續在增加，因此必須模組化。


<br>

***

<br>


# Module

plate-vue-dfp 實作了兩個 components，分別是 `DfpProvider.vue` 與 `Dfp.vue`。



### DfpProvider.vue 

`DfpProvider.vue` 是作為所有廣告單元的外層 wrapper，主要功能如下：

1. 動態載入 dfp library
2. 定義廣告讀取方式與各項設定
3. 定義廣告（不包含 updated）
4. 秀出廣告（不包含 updated）

<br>
<br>

**動態載入 dfp library**

`DfpProvider.vue` 部分 partial codes 如下：

```javascript
{
	data () {
        return {
            dfpInstalled,
            dfpOptions,
            firstDfpRender
        }
	},
	methods: {
        loadDfp () {},
        initDfp () {},
        defineDfp () {},
	},
    mounted () {
        this.loadDfp().then(() => {
            if (this.dfpInstalled === true) {
              googletag.cmd.push(() => {
                googletag.destroySlots()
              })
            }
            if (!window.adSlots) {
              window.adSlots = {}
            }
            this.initDfp()
            this.defineDfp()
            googletag.cmd.push(() => {
              for (const slotPos in window.adSlots) {
                if (!window.adSlots[slotPos].displayFlag) {
                  if (this.dfpInstalled !== true) {
                    googletag.display(window.adSlots[slotPos].adId)
                  }
                  window.adSlots[slotPos].displayFlag = true
                }
              }
              for (const slotPos in window.adSlots) {
                if (!window.adSlots[slotPos].refreshFlag) {
                  if ((this.dfpInstalled === true &&
                      this.dfpOptions.disableInitialLoad !== true) ||
                      this.dfpOptions.disableInitialLoad === true) {
                    googletag.pubads().refresh([ window.adSlots[slotPos] ])
                  }
                  window.adSlots[slotPos].refreshFlag = true
                }
              }
              this.dfpInstalled = true
              window.dfpInstalled = true
            })
            this.firstDfpRender = true
      })
    }
}
```

其中，在 `mounted` 後才去執行 `loadDfp` 載入 dfp library (`googletagservices.com/tag/js/gpt.js`)。拿到 promise 然後分別執行 `initDfp` 與 `defineDfp`。其中 `initDfp`定義廣告讀取方式，讀取廣告的設定相當多，可以參考 dfp official doc（`https://developers.google.com/doubleclick-gpt/reference`）。而 `defineDfp` 會針對所有已經被包含在 `<DfpProvider></DfpProvider>`中的 `<Dfp />` 定義廣告。

廣告定義完之後， 會針對所有被定義過的廣告（稱為 ad-slot），將他們秀出：

```javascript
googletag.cmd.push(() => {
  for (const slotPos in window.adSlots) {
    if (!window.adSlots[slotPos].displayFlag) {
      if (this.dfpInstalled !== true) {
        googletag.display(window.adSlots[slotPos].adId)
      }
      window.adSlots[slotPos].displayFlag = true
    }
  }
  for (const slotPos in window.adSlots) {
    if (!window.adSlots[slotPos].refreshFlag) {
      if ((this.dfpInstalled === true &&
          this.dfpOptions.disableInitialLoad !== true) ||
          this.dfpOptions.disableInitialLoad === true) {
        googletag.pubads().refresh([ window.adSlots[slotPos] ])
      }
      window.adSlots[slotPos].refreshFlag = true
    }
  }
  this.dfpInstalled = true
  window.dfpInstalled = true
})
```

要將 ad-slot 秀出，主要是要為所有 ad-slot 執行 `googletag.display([ad-slot id])` ，然後再為所有 ad-slot 執行 `googletag.pubads().refresh([ad-slot])`。

比較值得注意的是，ad-slot 有分幾個種類（像是一般的 ad-slot，也有 out of page slot，但我不清楚有沒有其他種類的），而有一種是需要下 `googletag.pubads().refresh([ad-slot])` 這個指令才能把廣告 show 出來，而到底是哪一種 slot 才可以，就要再查一下了，總之，就算是不須執行 `googletag.pubads().refresh` 的 slot 執行了這個動作其實也不會怎麼樣，所以為了不在程式碼做太多判斷，簡化程式碼，統一全部都執行 `googletag.pubads().refresh`。

<br>
<br>

### mounted 之後呢？

再複習一下，我們有說過，在 `DfpProvider.vue`  mounted 時會先 load dfp lib（`loadDfp`），接著定義廣告讀取方式（`initDfp`），再來為所有`已經`被包含在 `<DfpProvider></DfpProvider>` 中的 `<Dfp />`定義廣告單元（`defineDfp`），但若是在 `DfpProvider.vue` mounted 執行結束後才有 `Dfp.vue` 被加入，這些會因此沒有被定義廣告。為了解決這個問題，在這個情況下，我們讓 `Dfp.vue` 自行為自己定義廣告：

**Dfp.vue**

```javascript
{
	methods: {
        defineDfp ()
	},
    mounted () {
    	if (window
    		&& window[ 'googletag' ]
    		&& window[ 'googletag' ][ 'apiReady' ]
    		&& this.currConfig.firstDfpRender) {
            this.defineDfp()
        }
    }
}
```

不過在 `Dfp.vue` 自行定義是必須 under 在 `props.currConfig.firstDfpRender = true` 這個條件下。其中`props.currConfig.firstDfpRender = true` 表示 `DfpProvider.vue` 已經 mounted 過了：

**DfpProvider.vue**

```javascript
{
    mounted () {
        this.loadDfp().then(() => {
            .
            .
            .
            this.firstDfpRender = true
      })
    }
}
```

<br>
<br>

### 換頁

plate-vue 有一個需求就是若是有網頁換頁的時候，廣告要重新讀取，而在 vueJs 中換頁有兩種：

- 第一種是不同 route 底下的換頁，這種情況下，vue-router 的 beforeRouteEnter 會被觸發，所有 components 都會被重新 mount，意思就是 `DfpProvider.vue` 會執行 `mounted ()`，廣告會重新被讀取，有達到我們的目標。

- 第二種是同樣 route 底下的換頁，這種情況下，vue-router 的 beforeRouteUpdate 會被觸發，但沒變動的 component 不會被重新 mount，例如 `DfpProvider.vue` 就不會，也不會再 run 一次 `mounted ()`。而此時必須先把上一頁的已經定義呼叫的廣告（ad-slot）撤銷，所以必須做下面這個 watcher：

  **DfpProvider.vue**

  ```javascript
  {
      watch: {
          currPath: function () {
          	if (this.isClient()
          		&& window
  	        	&& window[ 'googletag' ]
  	        	&& window[ 'googletag' ][ 'apiReady' ]) {
  	          googletag.destroySlots()
      	    }
          	this.sessionId = uuidv4()
          }
      }
  }
  ```

  若是有換頁，則執行 `googletag.destroySlots()` 撤銷上一頁的廣告。同時會有兩個情況：因為換頁所以會有新的 `Dfp.vue` 被 mounted（此時的 `props.currConfig.firstDfpRender = true`，所以被新 mount 的 `Dfp.vue` 會自行定義廣告）；另外一個情況就是沒變動的 `Dfp.vue` 必須再重新定義廣告，所以在 `Dfp.vue` 要設下面這個 watcher：

  **Dfp.vue**

  ```javascript
  {
      watch: {
        currPath: function () {
          if (this.isClient()
          	&& window
          	&& window[ 'googletag' ]
          	&& window[ 'googletag' ][ 'apiReady' ]) {
            this.defineDfp()
          }
        }
      }
  }
  ```

  若是有換頁，則重新定義廣告。



### afterEachAdLoaded

Dfp 本身有一個 hook，被拿來在 plate-vue 大量使用，那就是 `slotRenderEnded`，這個 hook 會在每一個廣告被定義、呼叫並繪製之後執行。這個 hook 被觸發之後可以執行自行定義的 `afterEachAdLoaded ()`，但可怕的是，這個自行定義的 `afterEachAdLoaded` 沒有任何 dfp function 可以去撤銷，會造成不同 route 間換頁時，上一頁定義廣告讀取方式時定義的 `afterEachAdLoaded` 因為沒有被撤銷而被執行，為了解決這個問題，每一頁的 `DfpProvider.vue` 都必須要有自己的 `sessionId`：

**DfpProvider.vue**

```javascript
{
    data () {
        return {
            sessionId: uuidv4()
        }
    },
    watch: {
        currPath: function () {
			...
        	this.sessionId = uuidv4()
        }
    }
}
```

同時，在定義 `afterEachAdLoaded` 時不可使用箭頭函數，以免造成 scope issue 如下：

```javascript
afterEachAdLoaded: function (event) {
    const dfpCurrAd = document.querySelector(`#${event.slot.getSlotElementId()}`)
    const position = dfpCurrAd.getAttribute('pos')

    /**
    * Because 
    *	googletag
    *	.pubads()
    *	.addEventListener('slotRenderEnded', afterEachAdLoaded) can't be removed.
    * We have check if current page gets changed with checking by sessionId 
    * to prevent from runnig this outdated callback.
    */
    const elSessionId = dfpCurrAd.getAttribute('sessionId')
    debug('this.sessionId', this.sessionId, elSessionId)
    if (elSessionId !== this.sessionId) { return }
}
```

其中若 ad-slot 中的 sessionId 與 afterEachAdLoaded 被定義時的 sessionId 不一樣，則直接跳出不執行。

<br>

***

<br>

# Usage

請直接參考 plate-vue 中的使用方式



