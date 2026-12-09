---
tags: vTaiwan
---
# 20261209 小松

時間 Time ：19:00 - 20:00
地點 Location ：線上 Online
參與者 Participants: Peter, Bestian, Tim, Soth
![](https://g0v.hackmd.io/_uploads/Hynxa2LeQe.png)

https://www.vtaiwan.tw/jitsi 
(請用Google登入以參與視訊並啟用轉錄功能)

自我介紹：

- Peter: 實習律師, 要去東京參加研討會, 很高 興在機場也能參加
- Bestian: vTaiwan工程開發, 休息, 自學家長
- Tim: 我是 TFC 擔任 IT 工程師，對 網站開發、區塊鏈 感興趣
- Soth說: 在藥商擔任行政業務, 在車上


::: success
## 專案儀表板：目前 vTaiwan 社群在進行的事情 
以下是 vTaiwan 目前正在進行的幾個不同的專案！如果有興趣，可以在取得共筆編輯權限後+1，或者是
1. [vTaiwan議題小聚](/GUe0KXMsQBC-6KTIUPBVnA)
    - 適合對審議、公共討論有興趣的人加入
    - 活動咖的最愛
    - 如果有公民團體與組織想要合作也可以看過來！
    - 目前也在進行 [AI 用於數位公民參與經驗](/nJUYukWFSWuEsG-XQalHcA) 的收集！

2. [TAIDE 審議工作者使用AI最佳實踐手冊，共筆協作中！](https://g0v.hackmd.io/Kdc3j28WQJenKxwARu5e6A)
    - 訪問審議對話引導師和公民科技開發者
    - 舉辦座談會
    - 製作手冊
4. [vTaiwan 網站改版，完工！](/Q3_hgovyRHusEq8-3nomPQ)
    - 目標是打造新的 vTaiwan 網站
    - 結合 blog、媒體資源、活動發佈、視訊轉錄與記錄等功能
    - [vTaiwan 網站更新後的治理機制](/HxWF11d4Tz-AfHb3yjwQKg)也在建立中
    - 讓不會寫程式的人也可以加入貢獻者！
5. [vTaiwan 主視覺更新](/UqGh6pAUTwuNFr1RE21Rtw)
    - 目前已經設計完成！
    - 已發佈到新的網站，會在社群媒體上完成更新！
6. [Civic Talk 測試](/AOQfOmJmS-mcgr2LR4dLQA) 
    - 目前正在研發一個新的線上公共議題審議平台 
    - [FAQ](https://civic.vtaiwan.tw/faq)共筆協作中
7. [Frankly 測試](/HVEdPVQqQHqVwvFECg7sRg)
    - 目前正在測試一個新的線上審議分組視訊會議平台
8. [vTawian Github Project專案儀表板](https://github.com/orgs/g0v/projects/2)
9. 如果想要提案怎麼辦？
    - 目前的 vTaiwan 很歡迎與數位工具相關的公共討論！
- 如果想要成為協作者或者是貢獻者，我們正在努力讓說明更清楚，介面更友善！
- Q: 對用 AI vibe coding 的人想貢獻怎麼做？
    - 歡迎，vibe coding 建議可以從前端開始入手。
    - 建議步驟：
        - 開一個分支(branch)，在上面寫新進度
        - 進度好了發 Pull Request 回主線
    - 和 AI 講「幫我開分支解決 issue 72」，做好後，請 AI 幫忙發 PR 
    - 負責維護的工程師朋友會幫忙檢查
:::


## 自我介紹


## 小小的分享


### 與 Dignity in Difference 交流
- [Interview w/ Dignity in Difference](/RTDQajuxSpS_f3VQYNfFmQ)
- 今天他們可能會上線來討論

### TWNIC 社群計畫
- 成功拿到 TWNIC 200,000 元新台幣的補助
- 預算缺口會與諾曼自由基金會爭取
- 接下來可以來討論相關的工作事項。

[TAIDE 審議工作者使用AI最佳實踐手冊，共筆協作中！](https://g0v.hackmd.io/Kdc3j28WQJenKxwARu5e6A)


## 工程確認

### 確認Civic Talk原始站，能夠順利重導向到新站

相關PR: https://github.com/v-taiwan/civic-talk/pull/11

> 因為原始站是Peter用v-taiwan GitHub帳號部署的，我沒有該帳號的權限，要麻煩Peter使用v-taiwan GitHub帳號登入，進行以下操作(可透過Claude code或其他AI代理來施工)：
> - [ ] merge pr 11
> - [ ] pull到近端
> - [ ] 重新deploy一個版本
> - [ ] 實測原始站可以自動重導向到新站
> [name=Bestian]

原始站: https://civic-talk.pages.dev/
新站: https://civic.vtaiwan.tw


### Civic Talk的下一步

Civic Talk 建立第六個流程環節：「倡議行動」，發想共筆中：https://g0v.hackmd.io/WmOPHN7sRRGlSQO_DdJ2tQ

> 我這週六預計會和Terry視訊討論這部份的工程規劃 [name=Bestian]


## Co-working小任務(延續上週)

### Civic Talk FAQ優化：

FAQ頁: https://civic.vtaiwan.tw/faq

> (patch 1已收錄)
> [name=Bestian]

#### Q: 什麼是廣聽？它和一般討論有何不同？
A: 簡單來說：**「廣聽」(Broad Listening)，就是把「廣播」(Broacasting)的方向反過來**——不是讓一個極端觀點的人對一百萬人說話，而是讓一百萬人彼此聽見，像兩三個人對話一樣 [^1][^3]。

具體例子是 Polis：面對 Uber 議題，數千人看法很分歧，最後先收斂成四種立場，再搭橋成兩種，最後形成可通過成為政策的「罕見共識」 [^1][^3]。它的方法不是消滅差異，而是在差異之間找橋、找共識。

再往大一點說，廣聽也是一種普及權利：讓社群能形成連貫決策、容納多元性；如果只有下載、沒有上傳，就像有寬頻卻只能收電視，四年投一張票，太不對稱 [^4]。所以廣聽要像廣播一樣普及，才讓「聽」和「說」對稱 [^4]。

廣聽的真實案例，可參考[vTaiwan](https://www.vtaiwan.tw)的歷史議題：[UberX 自用車載客議題綜整報告](https://www.vtaiwan.tw/uber-x-report)

Civic Talk就是一個人人可以使用的廣聽平台。

[^1]: [2025-07-22 《日經亞洲評論》專訪 — 唐鳳](https://archive.tw/2025-07-22-%E3%80%8A%E6%97%A5%E7%B6%93%E4%BA%9E%E6%B4%B2%E8%A9%95%E8%AB%96%E3%80%8B%E5%B0%88%E8%A8%AA#s63863591)
[^3]: [2025-07-22 Interview with Nikkei Asia — Audrey Tang](https://archive.tw/2025-07-22-interview-with-nikkei-asia#s622250)
[^4]: [2026-03-25 落合陽一對談 — 唐鳳](https://archive.tw/2026-03-25-%E8%90%BD%E5%90%88%E9%99%BD%E4%B8%80%E5%B0%8D%E8%AB%87#s638885)



#### Q: 平台上遇到不同意的意見，怎麼回應？可以留言回覆嗎？
A: Civic Talk和Polis等廣聽平台相同，沒有回覆按鈕，也就降低了留言洗版和假帳號帶風向的危險。每個意見是獨立的，不需要回覆其他人，您可以投下「不同意」票，並另外寫下您自己的意見。

#### Q: 全文複製憲法、法律條文，提交為審議素材，會不會有侵權問題？
A: [《著作權法》](https://law.moj.gov.tw/LawClass/LawAll.aspx?PCode=J0070017)第 9 條第 1 項第 1 款明定「憲法、法律、命令或公文」不得為著作權之標的。因此您可以放心的複製法律全文，不用擔心侵權問題。

#### Q: 如何在平台上發表自己的公民意見？
A: 有些人可能會覺得，在公共議題論壇上，要發表完整、周到的意見有點困難，Civic Talk平台引入「AI幫幫忙」功能，參與者可以一鍵複製議題專屬的「`OPINION.md`」提示詞到剪貼簿，貼給自己慣用的 AI ，就可以讓 AI 透過問答、對話的方式，引導你從零星的想法、梳理自己完整的公民意見。AI 是一個幫忙整理的輔助角色，不會代替你的立場。

#### Q: 如果要搭配線上或實體的審議活動，要怎麼做？
A: Civic Talk的議題簡介支援Markdown格式，你可以放上活動的說明網頁超連結和報名表單的超連結。建立議題時，也可以搭配活動日期，選擇設定討論截止日期。當討論截止後，該議題就不能再變更說明、提出新的公民意見、投票或改投，當意見書和票數達到門檻，平台會建立意見綜整報告，也會完整保留意見、投票的紀錄。


> (patch 2 待共筆協作)
> [name=Bestian]
> 
#### Q: 在Civic Talk平台中，如何操作如「AI幫幫忙」等站外流程？
A: 要操作「AI幫幫忙」等站外流程，手機或平板上可安裝chatGPT, Claude等App，在App和Civic Talk網頁之間切換。參考以下說明：

- [在 iPhone 上打開的 App 之間切換](https://support.apple.com/zh-tw/guide/iphone/iph1a1f981ad/ios)
- [尋找、開啟及關閉 Android 裝置上的應用程式](https://support.google.com/android/answer/9079646?hl=zh-Hant)

電腦可使用瀏覽器的「分頁」功能，多開一個分頁，用來和你的慣用AI對話。參考以下說明：

- [Firefox分頁瀏覽](https://support.mozilla.org/zh-TW/kb/Firefox%20%E5%88%86%E9%A0%81%E7%80%8F%E8%A6%BD)
- [管理Chrome分頁](https://support.google.com/chrome/answer/2391819?hl=zh-Hant&co=GENIE.Platform%3DDesktop#zippy=%2C%E9%96%8B%E5%95%9F%E6%96%B0%E5%88%86%E9%A0%81)


#### Q: 