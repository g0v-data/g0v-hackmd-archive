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



## 轉錄逐字稿與AI大綱

> 轉錄逐字稿與AI大綱同步備份於GitHub的[vTaiwan-meetings專案](https://github.com/g0v/vTaiwan-meetings)

### 逐字稿詳情

https://www.vtaiwan.tw/transcription_detail/20261209

### AI大綱

**會議重點整理（2026‑12‑10 19:06‑20:09）**  

---

## 1. 參與者簡介
| 姓名 | 身分／角色 | 三個關鍵字 |
|------|-----------|------------|
| **Peter (崔家瑋)** | 實習律師、vTaiwan 坑主、TWNIC 社群計畫協調者 | 實習律師、機場、研討會 |
| **Bestian** | vTaiwan 工程開發負責人 | 工程開發、休息、自學家長 |
| **Tim** | TFC（事實查核中心）IT 工程師 | 網站開發、區塊鏈 |
| **Soth** | 藥商行政業務 | （未提供） |

---

## 2. Peter（崔家瑋）工作進度與規劃
| 事項 | 內容 | 待解決問題 / 下一步 |
|------|------|----------------------|
| **TWNIC 社群計畫** | - 已取得約 **20 萬** 元補助，仍缺 **30‑40 萬** 元。<br>- 正在與 **諾曼自由基金會（Norman Freedom Foundation）** 協商，爭取後續資金與德國漢堡差旅費。 | 1. 等基金會 1 月確定資金後，完成申請。<br>2. 整理並敲定 **訪談對象**、**計畫規模與內容**。 |
| **每週固定工作會** | 週三晚上的 vTaiwan 小松（討論會）作為專案固定時段。 | 持續利用小松討論訪談設計、文獻回顧、工具需求等。 |
| **訪談與文獻回顧** | - 擬定 **審議工作者**、**工具開發者** 訪談大綱。<br>- 需先建立「初步的訪談與接觸名單」以及文獻回顧清單。 | 1. 快速完成名單與大綱，交給團隊審核。<br>2. 用本次資源（補助）先行測試問題設計。 |
| **外部合作** | - **熱吵民主協會**（合作夥伴）將一起參與 vTaiwan 小松討論。<br>- 與 **Dignity & Difference**（斯里蘭卡 NGO）討論 **Polis** 在尼泊爾的使用案例，探索合作可能。 | 等待對方回覆合作方式與需求，已寄送相關會議資訊。 |
| **行程** | 明天前往日本參加研討會。 | 無（行前報告完畢）。 |

---

## 3. Bestian（工程開發）工作進度與規劃
| 事項 | 內容 | 待辦/決策 |
|------|------|-----------|
| **Civic Talk 原始站轉址** | - PR 已完成，目標把舊站自動導向新站 `civic.vtaiwan.tw`。<br>- Peter 下機後會合併 (merge)。 | 完成 merge 後部署，確保舊網址自動跳轉。 |
| **Civic Talk 功能新增** | 1. **第六環節 – 「倡議行動」**：把網路討論結果延伸成具體提案、遊說、智庫等行動。<br>2. 建立 **實務指南**（如何從討論 → 行動）。 | - 先在 HackMD 共筆收集需求與草稿。<br>- 與熱吵協會討論指南內容。 |
| **FAQ 與 Tutorial 改版** | - 已上傳 **patch 1**（FAQ 基礎內容）至官方頁面。<br>- 正在規劃 **patch 2**：共筆協作平台，收集新問題與答案。<br>- 討論 **Tutorial** 形式：<br> • 暗色 UI + 按鈕亮起指引<br> • GIF 動畫或截圖步驟說明<br> • Checklist/任務清單 | 1. 開 **ticket** 需求「建立 Tutorial」。<br>2. 決定視覺呈現方式（GIF vs. UI/UX 改版）。<br>3. 針對長輩使用者加入 **語音輸入**、**多頁簽操作**說明。 |
| **視訊會議成本優化** | - 目前使用 **Jitsi as a Service**，月費約 **99 USD**（近 3000 TWD），成本偏高。<br>- 發現 **Cloudflare Meet**（原生）可降低至 **約 10%** 成本（300 TWD）。 | 1. 與 Terry 討論 Cloudflare Meet 可行性。<br>2. 已向唐鳳請教，待回覆。<br>3. 若可行，開發 **低成本視訊＋自動轉錄模板**，供其他社群快速部署。 |
| **Milestone 與 Issue 管理** | - 說明 **線性 Milestone**（MVP → 完整功能）與 **無期限 Milestone**（改良、維護）。<br>- 目前的 **興利功能** 包含 FAQ、Tutorial；**改良與優化** 放在次要 Milestone。 | 持續在 GitHub 上追蹤、關閉已完成的 Issue（如 Mobile‑First UI 改善）。 |
| **其他工具** | - 參考 **Join 平台** FAQ 表現：使用視覺化截圖＋箭頭說明，提高新手友善度。 | 考慮將相同方式加入 Civic Talk FAQ。 |

---

## 4. 其他合作與資訊分享
| 合作夥伴 | 內容 | 狀態 |
|----------|------|------|
| **諾曼自由基金會** | 資金來源、德國漢堡差旅贊助 | 等 1 月確定後執行 |
| **熱吵民主協會** | 週三小松討論、可能的訪談對象（如 Claire） | 已邀請，等待行程確認 |
| **Dignity & Difference** (斯里蘭卡 NGO) | 2025 年尼泊爾政府倒台後的 **Polis** 案例，探討合作 | 已發送會議資訊，等待回覆 |
| **Join 平台** | FAQ 設計範例（視覺化） | 作為參考，計畫搬移至 Civic Talk |

---

## 5. 行動項目（Action Items）

| 負責人 | 任務 | 截止時間 / 里程碑 |
|--------|------|-------------------|
| **Peter** | 1. 完成 **訪談與接觸名單**、文獻回顧清單。<br>2. 與 **諾曼基金會** 確認最終資金與德國行程（1 月）。 | 1月初前完成草案，待批准後執行 |
| **Bestian** | 1. 合併 **Civic Talk 轉址 PR**。<br>2. 在 HackMD 開 **FAQ patch 2**、**倡議行動草案**，邀請團隊共筆。<br>3. 建立 **Tutorial** 需求票，決定呈現方式（GIF/暗色 UI）。<br>4. 與 Terry、唐鳳確定 **Cloudflare Meet** 可行性；若可行，啟動低成本視訊模板開發。 | 1. 轉址 PR：本次會後完成。<br>2. FAQ/倡議行動：本週內開 ticket。<br>3. Tutorial：本週末前提交需求。<br>4. Cloudflare Meet：2‑3 週內得到回覆。 |
| **Tim** | 提供 **Civic Talk** 與 **Join 平台** 之技術需求說明，協助整合「倡議行動」流程。 | 下次會議前完成需求彙整 |
| **Soth** | 撰寫 **長輩使用者** 介面說明（語音輸入、視覺化 GIF），並放入 FAQ。 | 本週內提供草稿 |
| **Claire**（預計訪談對象） | 若能參與，提供 **Civic Talk** 真實使用經驗，作為訪談資料。 | 待確認行程（本月中） |
| **全體** | 週三 vTaiwan 小松會議：檢視訪談大綱、文獻回顧進度、FAQ/Tutorial 初稿。 | 每週三 20:00（台北） |

---

## 6. 風險與待解決問題
1. **資金缺口**：20 萬補助已拿到，仍需 30‑40 萬；依賴諾曼基金會最終決定。  
2. **訪談對象確認**：Claire 及其他審議工作者是否有足夠時間參與。  
3. **視訊服務成本**：若 Cloudflare Meet 無法穩定支援錄製/轉錄功能，仍需使用 Jitsi 付費方案。  
4. **UI/UX 變動**：Civic Talk 介面持續調整，會影響 FAQ 截圖/動畫的維護成本。  

---

### 結語
- 本次會議主要聚焦於 **資金爭取、訪談規劃、技術優化** 三大方向。  
- **Peter** 主要負責外部合作與資金、訪談布局；**Bestian** 主導平台技術、FAQ/Tutorial 與成本優化。

&gt; **行動要點**：  
&gt; 1. 請Peter協助，立即合併轉址 PR，避免舊網址流量流失。  
&gt; 2. 在 HackMD 建立 **FAQ/倡議行動** 共筆，讓全員參與。  
&gt; 3. 開立 **Tutorial** Issue，決定使用 GIF 或暗色 UI 高亮指引。  
&gt; 4. 持續追蹤資金與合作回覆，確保 1 月前有明確預算。  

---  