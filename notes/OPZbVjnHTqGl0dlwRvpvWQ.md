---
tags: vTaiwan
---

# vTaiwan 工程季報｜2026 秋季工程摘要

> 這一季，我們特別想邀請第一次使用 [Civic Talk](https://civic.vtaiwan.tw) 的朋友，找一個自己關心的議題，試著讀完別人的意見、投票、用「AI幫幫忙」發表意見，再看看大家的看法是怎麼被整理的。哪一步讓你停下來想「接下來要按哪裡」？這正是我們想知道的事。對錯
>
> 歡迎**先期使用者、UI/UX 設計師與前端工程師**一起來試、一起改！

> 本期為 [Iteration 2（秋季）](https://github.com/orgs/g0v/projects/2/views/8?filterQuery=iteration%3A%22Iteration+2%22+-status%3A%22In+Progress%22%2CBacklog)，期間為 **2026/09/23–12/15**。第 5 節展望 [Iteration 3（冬季）](https://github.com/orgs/g0v/projects/2/views/3?filterQuery=iteration%3A%22Iteration+3%22+-status%3ABacklog)，期間為 **2026/12/16–2027/03/09**。
>
> 2026/12/18 查閱 g0v／vTaiwan Project #2 的 [Previous iteration](https://github.com/orgs/g0v/projects/2/views/8) 與 [Current iteration](https://github.com/orgs/g0v/projects/2/views/3)。卡片數按看板歸屬統計。正文另追蹤相關 PR、實測紀錄，以及冬季看板中已於秋季結案的項目。日期採臺灣時間。
> [name=GPT-Astra 6.3 協助整理，Bestian細修]]

## 本季主線｜從逐則投票，到能對照原文的議題手冊

兩群人對一項提案看法不同，有沒有哪一句話，雙方都願意點頭？讀到綜整報告裡的這句話，能不能回頭看看，原來發言的人是怎麼說的？

這個秋季，Civic Talk 把**逐則投票、意見綜整與議題手冊**接了起來。公民可以用手機一則一則讀、逐一表態。帶領實體討論的朋友也能把議題背景和綜整結果印出來，讓與會者掃描 QR Code，回到原文接著談。

秋季看板共 **22 張卡片**，全數列在 Done。Civic Talk 占 11 張、vTaiwan 主站 8 張、事實查核 API 2 張、查核核心 1 張。其中包含 21 個 Issue 和 1 個 PR，像是多人轉錄的問題回報與修正，就各占了一張卡。

## 1. 一次讀一則意見，投完再看大家怎麼想

手機上選了「公民」，可以做些什麼？我們在[角色說明](https://github.com/g0v/civic-talk-hono/issues/250)補上「投票」，也[調整了歡迎畫面](https://github.com/g0v/civic-talk-hono/pull/253)，盡量讓「開始探索」一打開就看得到。進入議題後，可以左右滑動，先讀[議題概覽、共識、爭點與立場地圖](https://github.com/g0v/civic-talk-hono/pull/132)。

9 月 23 日，[公民意見投票上線](https://github.com/g0v/civic-talk-hono/issues/107#issuecomment-5788404213)。到了 11 月，參考 [Shuyang 的設計稿](https://github.com/g0v/civic-talk-hono/issues/173#issuecomment-6846685818)，我們把還沒投過的意見隨機排序，[每次顯示一則](https://github.com/g0v/civic-talk-hono/pull/228)。登入後可以選「同意」、「不同意」或「略過」，投完再看分布。想找回某段發言、改投或撤票，仍可切回列表。想做進一步分析，也可以登入後[匯出 CSV](https://github.com/g0v/civic-talk-hono/pull/110)，帶到 [Sensemaker](https://github.com/g0v/sensemaker-frontend/pull/75) 使用。

### 綜整圖上的一個點，代表什麼？

11 月加入的[公民意見綜整](https://github.com/g0v/civic-talk-hono/pull/234)，參考了 [Pocket Polis](https://github.com/mashbean/pocket-polis/) 的做法。系統先依投票情形分群，符合條件後，再由 AI 根據公開意見和群組統計撰寫摘要。**色塊代表投票傾向相近的群組，小點代表該群傾向同意的一則公開意見。** 讀者可以點回原文，個別參與者的投票紀錄不會畫在圖上。要呈現跨群報告，還須有兩個各至少三人的群組，並符合引用的證據門檻。

[議題 19 的一次除錯](https://github.com/g0v/civic-talk-hono/pull/244)，讓我們重新思考怎麼解讀這張圖。當時已有四位參與者達到投票門檻，卻分不出兩個有明顯差異的群組，舊版因此沒有產生報告。修正後，畫面會以一個色塊呈現「整體投票傾向」。**即使圖上只有一群，也不能推論大家都同意。**

我們也用[一組繁中模擬資料](https://github.com/g0v/civic-talk-hono/issues/236#issuecomment-7532055250)測試摘要。8 位模擬參與者對 7 則意見投了 56 張票，報告引用的 7 則意見都能點回原文。這次特別檢查 AI 有沒有把「兩項條件缺一不可」寫成「兩項擇一」。這組測試通過了，其他語言和議題仍需要更多人幫忙檢查。

## 2. 志願者怎麼把分散的素材整理成討論基礎？

開議題常常要寫好幾次。現在可以把標題、簡介和標籤[暫存在同一個瀏覽器](https://github.com/g0v/civic-talk-hono/pull/243)，回來繼續寫，發布前再確認一次。簡介也能用 [Markdown 加上來源連結](https://github.com/g0v/civic-talk-hono/pull/241)。如果要配合一場審議活動，還可以[設定討論截止日](https://github.com/g0v/civic-talk-hono/pull/256)。截止當天仍可參與，隔天起保留內容供閱讀，停止新增意見和投票。議題是否結案，另外處理。

找資料時，志願者可以從素材庫[複製收集素材的提示詞](https://github.com/g0v/civic-talk-hono/pull/249)，交給自己慣用的 AI，從法規、政府文件、民間團體聲明、新聞及研究等不同來源著手。送出前要確認授權，並填齊[來源名稱、網址與內容](https://github.com/g0v/civic-talk-hono/pull/254)，讓下一位接手的夥伴找得到出處。為配合查核服務，單份素材正文[上限一萬字](https://github.com/g0v/civic-talk-hono/pull/273)。

討論前要整理各方資料，討論開始後要整理公民的回應。兩個名稱相近的功能，處理的是不同問題。

| 功能 | 整理什麼 | 進度 |
| --- | --- | --- |
| 志願者的「素材一鍵彙整」 | 從背景資料整理共識、爭點、立場地圖與議題說明 | [開發中](https://github.com/g0v/civic-talk-hono/issues/166)。草稿只供校對，正式站仍可用自己的 AI 工具協作。 |
| 公民的「意見綜整」 | 從公開發言和投票看各群關切及交集 | [已開放](https://github.com/g0v/civic-talk-hono/issues/236)。至少四人各自達到投票門檻才分析，跨群報告另有[人數與證據要求](https://github.com/g0v/civic-talk-hono#readme)。 |

秋季的[一鍵彙整實驗](https://github.com/g0v/civic-talk-hono/pull/215)用三個真實議題試跑，其中一個只產出部分結果。遇到這種情況，系統會保留可用的內容，標出缺漏，附上人工校對指南。志願者可以回到原文，檢查一段話的前提、例外，或是少數人的關切有沒有被漏掉。

## 3. 從紙本手冊到線上逐字稿，讓人接得上討論

要把線上議題帶進實體會議，志願者可在「行動」裡選[「印製議題手冊」](https://github.com/g0v/civic-talk-hono/pull/269)。等議題說明、共識、爭點和立場地圖備齊，就能印成 A4 或另存 PDF。有現成的意見綜整報告，也能一併收錄。封面的 QR Code 連回議題，每一處「查看意見」旁也有專屬的 QR Code，直接連到那一則發言。

反過來，怎麼讓沒跟到線上會議的人，也讀得懂當時的對話？先前幾個人同時開啟紫色麥克風，有人會讀不到後續逐字稿。音檔處理快慢不同，也可能讓回答排在問題前面。

江左津把[逐字稿時間改為每段錄音開始的時刻](https://github.com/g0v/vTaiwan-hono/pull/154)，並讓會議室[列出正在轉錄的所有人，修正斷線後的同步問題](https://github.com/g0v/vTaiwan-hono/pull/159)。每位與會者仍自行決定是否開啟紫麥，寬螢幕上的[設定入口也改成齒輪](https://github.com/g0v/vTaiwan-hono/issues/166)。12 月 2 日例會[實測確認多人轉錄正常](https://github.com/g0v/vTaiwan-hono/issues/158#issuecomment-7365516987)，歡迎讀讀[當天的逐字稿](https://www.vtaiwan.tw/transcription_detail/20261202)。

過去的紀錄也有人接手整理。Terry 提出的 [47 件逐字稿校對 PR](https://github.com/g0v/vTaiwan-meetings/issues/12#issuecomment-6508615164)，經 AI 初校、人工二校，已全數合併。[會議紀錄庫](https://github.com/g0v/vTaiwan-meetings#readme)也分別標明逐字稿採 CC BY-SA 4.0、AI 大綱採 CC0 1.0、程式碼採 MIT。

## 4. 公開協作紀錄，讓其他社群也能使用查核工具

[主站](https://www.vtaiwan.tw/)目前由 [vTaiwan-hono](https://github.com/g0v/vTaiwan-hono) 維護，[舊儲存庫](https://github.com/g0v/vue.vTaiwan-neo#readme)保留開發歷史。為了讓海外社群也能試用，[主站](https://github.com/g0v/vTaiwan-hono/pull/161)和 [Civic Talk](https://github.com/g0v/civic-talk-hono/pull/242) 在 11 月一起加入德文。12 月，[Civic Talk 加入法文](https://github.com/g0v/civic-talk-hono/pull/259)，方便與法國 Agora Citizen 團隊交流。現在有繁中、英、日、德、法五種介面，歡迎熟悉這些語言的朋友協助校對。

公開貢獻的方式也更清楚了。主站在徵得本人同意後，[增列設計與前端夥伴](https://github.com/g0v/vTaiwan-hono/issues/147#issuecomment-7364059165)、[將 Terry 列為核心成員](https://github.com/g0v/vTaiwan-hono/pull/157)，並為[已同意的夥伴加上 GitHub 連結](https://github.com/g0v/vTaiwan-hono/pull/163)。Civic Talk 的[貢獻者軌跡](https://github.com/g0v/civic-talk-hono/issues/229)則能回顧公開的議題、素材、說明及發言，投票和檢舉紀錄不列入。主站也在[隱私政策](https://github.com/g0v/vTaiwan-hono/pull/152)載明帳號註冊日期會公開。

### 想在自己的服務裡加入事實查核？

在 Civic Talk 提交素材前，平台會透過 [Cloudflare Service Binding](https://github.com/g0v/civic-talk-hono#readme) 連到內部的查核核心。[事實查核網站](https://check.vtaiwan.tw/)則保留有用量限制的[免費試用入口](https://github.com/g0v/fact-check-api/pull/36)。開發者可以透過 [x402 逐次付費串接](https://github.com/g0v/fact-check-api/pull/38)，也可以依[自架說明](https://github.com/g0v/fact-check-api/issues/41)，從 [API 的 README](https://github.com/g0v/fact-check-api#readme) 找到[查核核心](https://github.com/g0v/fact-check-core)。核心程式本季補上了 [MIT 授權](https://github.com/g0v/fact-check-core/pull/12)。另外，Civic Talk 在[徵詢貢獻者後](https://github.com/g0v/civic-talk-hono/issues/126#issuecomment-6106333244)，自 10 月 11 日起，整體軟體改採 AGPL-3.0-only，過去已用 MIT 發布的版本仍保留原授權。

查核結果也要讀得準。[使用指南](https://github.com/g0v/fact-check-api/pull/44)提醒開發者，查無可用證據而由 AI 依常識推估時，信心值最高為 0.5。要看系統是否判為「證據不足、無法判定」，請看 `verdict` 是否為 `insufficient_evidence`，再從 `feedback` 了解理由。

## 5. 冬季展望｜Iteration 3 想先陪新手走一遍

[冬季看板](https://github.com/orgs/g0v/projects/2/views/3?filterQuery=iteration%3A%22Iteration+3%22+-status%3ABacklog)在 12 月 18 日共有 **23 張卡，6 張待辦、0 張進行中、17 張列在 Done**。六張待辦都在 Civic Talk，主要有兩個方向。

### 第一回使用，哪一步最容易卡住？

唯一列為 P0 的工作是[使用者測試](https://github.com/g0v/civic-talk-hono/issues/216)。[Thompson 和 Bestian](https://github.com/g0v/civic-talk-hono/issues/216#issuecomment-7769938780)決定先從一對一開始。可以約一位第一次使用的朋友，選個爭議較小、容易理解的議題，陪他操作約半小時。看看他在哪裡猶豫，聽聽他以為按下去會發生什麼，再來調整設計。

[新手導覽](https://github.com/g0v/civic-talk-hono/issues/264)已有[中文](https://civic.vtaiwan.tw/tutorials/Civic_Talk_Tutorial_zh_TW)和[英文](https://civic.vtaiwan.tw/tutorials/Civic_Talk_Tutorial_en)簡報，管理員勾選示範議題的[第一階段程式](https://github.com/g0v/civic-talk-hono/pull/277)也已合併。接下來要分別引導公民和志願者操作，並在參與真實議題前，提醒哪些操作會留下紀錄。[常見問答・動態圖解](https://civic.vtaiwan.tw/faq-illustrated)已經上線，[精簡文字與補充視覺引導](https://github.com/g0v/civic-talk-hono/issues/265)仍歡迎認領。

### AI 提出草稿以後，誰來校對，怎麼呈現？

[素材一鍵彙整](https://github.com/g0v/civic-talk-hono/issues/166)仍需整合及驗收。[人工校對介面](https://github.com/g0v/civic-talk-hono/issues/211)規劃把修訂另存，保留 AI 原稿供比對，這張卡目前標為受阻。[新版議題排版](https://github.com/g0v/civic-talk-hono/issues/221)則要讓讀者看懂共識、爭點和不同立場，也要照顧舊議題，以及還沒有對應語言版本的讀者。

### 冬季頭兩天，有哪些進展？

12 月 16 日，Civic Talk 合併兩項改動。有人反映在首頁看完預覽，以為已經進入議題，卻找不到發言入口。新版在主動點開預覽後，[閒置五秒便進入議題，也可關閉自動進入](https://github.com/g0v/civic-talk-hono/pull/281)。想回報問題的朋友，可以[留在站內匿名回報，或開啟預填的 GitHub Issue](https://github.com/g0v/civic-talk-hono/pull/280)。選擇 GitHub 的人，確認送出後才會公開。12 月 17 日，[主站法文介面與會議轉錄選項](https://github.com/g0v/vTaiwan-hono/pull/172)也已合併，法語實際會議的辨識效果仍待測試。

> **怎麼讀這 17 張 Done？** 其中 13 張在秋季就已完成結案，包含意見綜整、議題手冊與多人轉錄等。另有 1 張[管理 API 驗收卡](https://github.com/g0v/civic-talk-hono/issues/201#issuecomment-7640356495)以 `not planned` 關閉，改在相關工程進行時一併測試。冬季開始後完成結案的是上面 3 張。看板狀態、程式合併、正式部署與實際驗收分開看，才能知道還需要哪些協助。

## 後續值得追蹤的銜接點

1. **從預覽到發言**　第一次來的人看完議題卡，找得到發言的地方嗎？五秒後自動進入，對還在閱讀的人會不會太快？
2. **從摘要回到原文**　請持不同立場的朋友各選一段綜整，對照引用的發言，看看哪些話雙方都認同，又有哪些前提或保留意見被漏掉了。

## 專案甘特圖

[查看工程時程、進度與里程碑](https://github.com/orgs/g0v/projects/2/views/4)

## 團隊貢獻與認領現況

- [查看夥伴已完成及已認領的工作](https://github.com/orgs/g0v/projects/2/views/2)
- [認識 vTaiwan 貢獻者](https://www.vtaiwan.tw/contributors)

## 待認領事項

[待認領看板](https://github.com/orgs/g0v/projects/2/views/7)會用 `good first issue` 標示適合新手的工作。想在冬季加入，可以從[常見問答的圖文改良](https://github.com/g0v/civic-talk-hono/issues/265)開始。挑一題試讀，指出哪一句看不懂，或畫一張你覺得更清楚的示意圖，就能幫上忙。

## 給有興趣參與的朋友

- **先期使用者**　到 [Civic Talk](https://civic.vtaiwan.tw/) 選一題，用手機讀背景、投票或發表意見。也歡迎先看[平台介紹](https://civic.vtaiwan.tw/about)。
- **UI/UX 設計師**　歡迎參與[一對一測試](https://github.com/g0v/civic-talk-hono/issues/216)，或畫一張新手導覽的線框圖（Wireframe），用 [GitHub Issue](https://github.com/g0v/civic-talk-hono/issues/) 討論就可以，不必會寫 CSS。
- **前端工程師**　歡迎協助[新手導覽](https://github.com/g0v/civic-talk-hono/issues/264)與[議題說明排版](https://github.com/g0v/civic-talk-hono/issues/221)。[Civic Talk](https://github.com/g0v/civic-talk-hono/pull/276) 和[主站](https://github.com/g0v/vTaiwan-hono/pull/169)近期都按頁面整理了元件。動手前可以先在工作卡留言，和夥伴確認分工。

歡迎加入 g0v Slack 的 `#vtaiwan` 頻道，或私訊 `bestian`。錯誤回報與功能建議也可以直接到 [Civic Talk Issues](https://github.com/g0v/civic-talk-hono/issues) 提出。

## 致謝

謝謝 [Shuyang Lin](https://github.com/shuyanglin) 設計手機介面與逐則投票流程、[Thompson Lin](https://github.com/ThompsonLin) 規劃使用者測試、[Tim](https://github.com/techgeek12124) 提出新手導覽的構想。也謝謝 [Tofus Wang](https://github.com/Tofuswang) 提供 vTaiwan 主站的[視覺設計](https://github.com/Tofuswang/vtaiwan-design-system)，以及 [Peter Cui](https://github.com/Jia-wei-cui) 的 [Civic Talk 雛型](https://github.com/v-taiwan/civic-talk)。

謝謝 [Bestian](https://github.com/bestian) 和 [Terry Lin](https://github.com/Link1515) 接力開發與維護，謝謝[江左津](https://github.com/jiangzuojin226-sys)協作多人轉錄、[動態圖解](https://github.com/g0v/civic-talk-hono/pull/267)與新手簡報，[Sunny](https://github.com/AdaaWu) 改善說明卡的[文字選取](https://github.com/g0v/civic-talk-hono/pull/192)與[複製](https://github.com/g0v/civic-talk-hono/pull/193)，[Lynn](https://github.com/clhuang224) 修正[手機回報視窗](https://github.com/g0v/civic-talk-hono/pull/157)，以及 [@hyinorbit-code](https://github.com/hyinorbit-code) 補上查核結果的判讀說明與 [x402 串接範例](https://github.com/g0v/fact-check-api/pull/48)。

也謝謝在例會開啟紫麥、回頭校對逐字稿，或願意說出「我在這裡找不到下一步」的每一位朋友。

---

> 貢獻者來自各方，若有疏漏，歡迎直接在共筆補上自己的名字、GitHub 帳號和協作項目。謝謝！
