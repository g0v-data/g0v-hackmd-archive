---
tags: vtaiwan
---
# vTaiwan 網站改版，啟動！

## 緣起：
- 目前的 vtaiwan 網站在功能上其實已經不符合目前社群的發展方向，與 [name=tofus] 討論後，希望重新建立新的網站。[name=peter]
- 目前預計從網站的願景與相關的功能開始思考，逐步形成新的網站架構與功能。[name=peter]
## 網站現狀
- 2025前的網站是用 vue 寫的，是由 au 跟其他夥伴寫的。
- 2025由 tofus, joey 和 bestian 更新過一個版本。
- 2026由 betian, terry 重構，並實 作 tofus 的主視覺更新, 即是目前線上的穩定版本。

https://www.vtaiwan.tw


## 目前成果
- 

## 願景思考區：
:::info
這邊思考的是，這個新的網站可以達到的目標。
:::
- 同時也可以來討論 vTaiwan 成為[新型態公民仲裁機制](https://chatgpt.com/share/67d4643b-db98-800a-9052-567db4ebd249)的可能性 [name=tofus]
- 用[數位工具來處理衝突](https://apps.apple.com/tw/app/%E8%A8%98%E6%86%B6%E6%A8%B9-%E6%83%85%E4%BE%B6%E5%95%8F%E9%A1%8C-%E6%83%85%E4%BE%B6%E9%81%8A%E6%88%B2-dday/id1550789824) [name=tofus]
- 我想要趁現在調一下 vTaiwan 的論述，覺得數位治理不是只有政府相關的議題而已  [name=tofus]
    - 校園、家庭之類的數位治理也可以納進來討論
    - 也比較貼合民眾的日常
    - 我有一些案例可以用
- vTaiwan可以考慮讓大家都可以很簡單開始討論，讓這樣的機制更scalable，我覺得如果有足夠的動能可以做到，會很理想！[name=josh]
- 但是要變成是一個仲裁機制，會是一個跟vTaiwan機制跟根本價值差異比較大的改變。畢竟vTaiwan的理想是提供透明的討論機制，讓參與者透過提案和工具分析意見，尋求最大公約數，而不是裁決勝負。如果社群想往這個方向發展，可能目的先不要設成仲裁，而是想辦法讓大家看見共識？ [name=josh]
### 3/19 小松討論
- 有些願景可以放在不同的工具來進行。
- 不是所有的願景都要一步到位 [name=chewei]
## 功能許願池：
:::info
這邊思考的是，這個新的網站上希望放的功能，作為之後設計網站的參考。
:::
- 一鍵跳轉到大共筆，同時讓大共筆更容易讓新手 on board [name=peter]
- 社群網站連結 [name=peter]
- 可以 update 活動資訊 [name=peter]
    - 要看 update 的機制，看是要透過程式碼來更新，還是利用後端的資料庫來處理。[name=tofus ]
- 過往專案與活動紀錄，可以做成互動式的網頁 [name=peter]
- vTaiwan的特別之處是在於透過polis式的投票去找尋共識，bridging system的重點是不強調reply別人的comment，而是慢慢地把大家同意的點推到前面，這個環節現在沒辦法順暢全部接起來。如果可以有個投票的介面，像是viewpoints.xyz這個很簡單的[類polis投票平台](github.com/Goodheart-Labs/viewpoints.xyz)，會對於vTaiwan的討論很有幫助
- 也可以參考這個digifinland芬蘭的[Polis Visual Guidlines](https://github.com/polis-digifinland/df-participation/blob/main/docs/Polis%20Visual%20Guidelines%20v1.0.pdf)
    - 可以先做視覺化呈現各方意見與共識，再將仲裁功能加上去。 [name=T]
### 3/19 小松討論
- 覺得可以看看 tofus 這一個月想做什麼，可以先推一個，大家討論出來的願景可以之後慢慢推進 [name=yuting]
    - 我的目標：將網站翻新成串接成各種功能都可以的狀態 [name=tofus]
    - landing page 的概念，目前的問題感覺是大家沒有後端權限，無法更新。因此
    - 可以把之前的一些資料庫或內容連結過去 [name=chewei]
- 提案：平行期：先架設一個新的，
    - 可以用 google site 做一個
- 費用部分可能要留五年的費用 [name=chewei]
    - 伺服器
    - 網域
    - 如何支付與如何轉移
- 可以用一些收集表單：收集大家對於 landing page 的新想法
    - 媒體或研究者對於 landing page 的角度
    - 另外，目前的英文版本是分開的[info page](https://info.vtaiwan.tw/)
    - 募集圈外人的意見 [name=yuting]
        - 主要受眾：目的型的使用者
        - 除了瀏覽型的使用者，其他使用者有什麼需求
        - 為什麼會來訪網站
        - 在哪裡知道 vtaiwan 
- 綜合大家的願景和使用者的需求後整理網站的資訊架構 [name=yuting]

## 目前確定的結論
- 做一個 landing page 連結其他的功能
- 中英文結合，而不是放在不同的網頁上
- 懂程式與不懂程式的人都能夠更新
- 上面可以放活動資訊、相關的專案連結、更多想要達成的願景（如上面）
- 需要放的資訊
    - 想要了解 vTaiwan 的人需要知道的
        - vTaiwan 基本介紹
            - vTaiwan 的歷史
            - 大事記：可以把現在已經 Archive 的議題變成時間軸之類的 [name=joey]
            - vTaiwan 的程序有何特殊之處？
        - 如何參與
        - vTaiwan FAQ 
        - 共筆連結
    - 專案進度
        - 每週小松
        - 議題小聚
            - 最近在處理的議題
            - 議題小聚的活動資訊
        - 其他專案的共筆連結
            - 專案案例資料表 airtable

## 待辦事項：
- 於小松徵集大家的願景與功能 
- 希望利用一次大松來說明這件事。
    - 3/29 的大松 https://g0v-jothon.kktix.cc/events/g0v-hackath66n
    - 可以擴充一下提案共筆，拿來投[資金池](https://g0v.hackmd.io/@jothon/20250329-bonus)
        - slides 

## 4/16 小松討論
### 網站管理
- 在一個固定資料夾新增資料，然後 pull request 
- 回到 github 的管理模式
    - 各自更新，由有權限的管理者 pull request 
    - 好處是可以轉讓權限，交接上比較方便
- 可以開一個資料夾讓大家寫文章 / 更新活動資訊
- 把共筆串 github

### 網站上會出現的文章
- 每週共筆
    - 放在會議
- 議題小聚紀錄文章
    - 放在部落格
- 參加活動紀錄文章
    - 放在部落格
- Insight 文章
    - 放在部落格
- 其他參與者的提案與結果
    - 放在專案列表
    
### MCP 應用
- 可能可以做的自動化應用
    - [範例](https://github.com/yuna0x0/hackmd-mcp)

### Action-list
- 訂閱更新


## 2026最新進展

- 前後端已完全整合，並解決2025版本的資安漏洞。
- 新網站案已部署上線

專案網址: https://github.com/g0v/vTaiwan-hono
網站: https://www.vtaiwan.tw
