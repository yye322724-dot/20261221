---
title: 程式設計與實習（一）：期末專案　教育電玩　作業筆記

---


# 程式設計與實習（一）：期末專案　教育電玩　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://yye322724-dot.github.io/20261220/
📦 **程式碼壓縮檔下載**：https://yye322724-dot.github.io/20261220/%E7%B9%B3%E4%BA%A4/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261220/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261220_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/yye322724-dot/20261220
:::


## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/19 18:24:47

:::success
```tex!
【角色】你是熟悉＿＿（p5.js／three.js）的教育遊戲設計師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 做一款和教學有關的電動玩具網頁：用 three.js 做 3D，或用 p5.js 圖片精靈做 2D，二選一。
2. 說清楚給幾歲（哪個年級）的學生、學什麼內容；遊戲裡要有問答或測驗等學習活動，題目至少 10 題，放在 data/questions.csv。
3. 至少 3 個遊戲場景（例如開場、關卡、結局），場景之間要有轉換。
4. 要有劇本：開場故事、角色、過程中的台詞或提示文字，以及成功和失敗兩種結局。
5. 要有計分或獎懲回饋：答對、答錯要有不同的畫面和音效。
6. 電腦和手機都能玩，放上 GitHub Pages。
7. 參考內容①：設計一個動畫，角色有玩家、提問者 1、提問者 2、提問者 3。
8. 參考內容②：每個提問者有兩個題目；玩家接近提問者時，從題庫抽題顯示並詢問玩家。
9. 參考內容③：設計一個提示角色，玩家不知道答案時可以請它出來，提出提示說明，幫助玩家解決問題。
10. 完成「專案報告書.md」：教學對象、教學內容與學習目標、設計理念、玩法、場景、劇本、素材來源、AI 協作歷程、測試與反思。
【目標】做一款教「＿＿（科目、單元）」的電動玩具，給＿＿歲（＿年級）學生玩，玩家要＿＿（玩法一句話）
【使用對象】＿＿歲的學生，在＿＿（課堂／家裡）用＿＿（電腦／平板／手機）玩，一局大約＿＿分鐘
【內容】場景：①＿＿（開場）②＿＿（關卡）③＿＿（結局）；角色：玩家＿＿、提問者 1～3（＿＿造型）、提示小幫手＿＿；題目在 data/questions.csv（題目, 選項A～D, 答案, 提示），每位提問者從題庫抽 2 題
【版面】全螢幕；分數放左上角；題目框在畫面＿＿；手機直立時＿＿
【互動】開場按「開始」進入＿＿；用＿＿移動；接近提問者時停下來，依序問 2 題；不知道答案時按「提示」，提示小幫手出現並說明＿＿；答對＿＿（畫面＋音效），答錯＿＿；＿＿題後進入結局：答對＿＿題以上是成功結局，否則是失敗結局，可以再玩一次
【限制】只用 lib/ 裡的＿＿（p5.min.js 或 three.module.js），不要用 CDN；圖片音效放 assets/、用相對路徑；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我打開網頁，應該看到開場故事和「開始」按鈕
2. 當我接近提問者 1，應該看到題目出現，答完第 1 題接著問第 2 題
3. 當我按「提示」，應該看到提示小幫手出現並說明這一題
4. 當我答對，應該看到＿＿並聽到＿＿
5. 當我玩完＿＿題，應該看到成功或失敗的結局
6. 當我用 F12 切換成手機模式，應該可以操作

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**data/questions.csv**
```csv
id,question,optionA,optionB,optionC,optionD,answer,hint,category
1,"ADDIE 模型早期雛形（ISD）可追溯至哪一年與哪個單位的委託？","1975年・美國國防部委託佛羅里達州立大學教育技術中心","1985年・教育部委託台灣師範大學","1965年・NASA 委託麻省理工學院","1995年・UNESCO 委託劍橋大學",A,"回想簡報中提到軍事訓練與規模化標準化的歷史起點",背景與起源
2,"簡報中引用 David Merrill 的哪一句話來提醒教學設計者？","Practice makes perfect","Information is not instruction","Form follows function","Learning by doing only",B,"這句話強調「有資料不代表已經完成教學設計」",核心理念
3,"簡報中 Albert Einstein 的名言主要強調什麼？","考試分數決定學習成效","背誦越多代表理解越深","學習是一種體驗過程否則只是訊息傳達","教材越長越好",C,"想想看為什麼我們的 3D 九宮格大富翁不能只放文字說明",核心理念
4,"在 ADDIE 的「分析（Analyze）」階段，不包含下列哪一項工作？","了解學習者需求與現有知識水平","確認學習內容的範圍和深度","選擇合適的呈現媒體","正式上線後蒐集期末總結問卷並改版",D,"總結性檢核與後續優化比較偏向最後一個字母 E",Analyze
5,"「設定學習目標與評量方式、規劃學習活動與學習路徑」屬於哪一個階段？","分析 Analyze","設計 Design","發展 Develop","實施 Implement",B,"這個階段像畫藍圖，決定要教什麼與怎麼測",Design
6,"在「發展（Develop）」階段，除了開發課程材料與工具外，還包含什麼？","只做行銷推廣","進行內容測試與調整、準備評估工具","完全不再修改教材","取消學習目標",B,"做完大耳狗與布丁狗模型後，放進遊戲測試並微調就屬於這一步",Develop
7,"在「實施（Implement）」階段，教學者或系統需要做什麼？","執行教學計畫、提供學習支持並監控進程","只負責寫程式註解","刪除舊版評量表","只做經費核銷",A,"把網頁部署給學生玩，並在過程中觀察卡關處",Implement
8,"「評鑑（Evaluate）」階段會檢核科技與策略是否能協助達成目標，並做什麼？","只給學生打等第就結束","進行改進並優化未來課程","跳過學習者需求分析","改用純文字講義",B,"E 不只是打分數，還要回頭讓下一輪更好",Evaluate
9,"下列哪一項屬於「評鑑（Evaluate）」的檢核重點？","學習者是否達成學習目標","只看伺服器頻寬費用","只看角色貼圖解析度","只看背景音樂長度",A,"先看人有沒有學會，再看方法與科技有沒有幫上忙",Evaluate
10,"教育科技系學生在規劃「選擇合適的呈現媒體」時，最適合在何時決定？","分析 Analyze 階段","實施 Implement 階段","結案歸檔階段","完全不用決定",A,"簡報的 A 階段明確列出要選擇合適的呈現媒體",Analyze
11,"關於 ADDIE 模型的定位，下列敘述何者最符合簡報內容？","只是單一軟體的操作手冊","只適用於軍事訓練不能用於學校","是教學設計模型與流程也是可套用的專案計畫設計流程","只能線性走一次不能回頭",C,"最後一頁提到它可以運用在各類型的專案計畫上",模型定位
12,"若你的九宮格大富翁出現「題目太難、玩家全錯」，依 ADDIE 精神最適合怎麼做？","關閉遊戲不再使用","回到分析與設計檢視起點與策略，並在發展/評鑑迭代修正","只把答對門檻改成 0 分","怪罪瀏覽器快取",B,"教學設計是循環迭代的，不是一次定生死",綜合應用
```
:::
:::info
**index.html**
```html=
<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#f3f5f8">
  <title>ADDIE 星光旅程｜教學設計大冒險</title>
  <style>
    /* 全域設定：讓遊戲畫面填滿瀏覽器，並使用容易閱讀的繁體中文字體。 */
    :root {
      color-scheme: light;
      font-family: "Noto Sans TC", "Microsoft JhengHei", system-ui, sans-serif;
      color: #263d4b;
      background: #f3f5f8;
      font-synthesis: none;
      text-rendering: optimizeLegibility;
      -webkit-font-smoothing: antialiased;
      --ink: #263d4b;
      --blue: #2874a5;
      --blue-dark: #1d5e86;
      --cream: #fffaf0;
      --pink: #f1a9ba;
      --shadow: 0 16px 48px rgba(40, 74, 94, .18);
    }

    /* 基礎版面：three.js 畫布在底層，HTML 介面疊在上層。 */
    * { box-sizing: border-box; }
    html, body { width: 100%; height: 100%; margin: 0; overflow: hidden; }
    body { min-width: 320px; }
    button { font: inherit; }
    #game {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 100svh;
      overflow: hidden;
      isolation: isolate;
      background: #f3f5f8;
    }
    #world {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      touch-action: none;
    }
    .hidden { display: none !important; }

    /* 共用按鈕：提供清楚的觸控大小與鍵盤焦點提示。 */
    .button {
      min-height: 44px;
      border: 0;
      border-radius: 14px;
      padding: 10px 16px;
      color: var(--ink);
      background: #fff;
      box-shadow: 0 5px 14px rgba(39, 72, 90, .14);
      font-weight: 800;
      cursor: pointer;
      transition: transform .16s ease, box-shadow .16s ease, background .16s ease;
    }
    .button:hover { transform: translateY(-2px); box-shadow: 0 8px 18px rgba(39, 72, 90, .2); }
    .button:active { transform: translateY(1px) scale(.98); }
    .button:focus-visible, #character-select:focus-visible {
      outline: 3px solid #ffca62;
      outline-offset: 3px;
    }
    .button-primary {
      color: #fff;
      background: linear-gradient(135deg, #388fc2, #286a9c);
    }
    .button-soft { background: rgba(255,255,255,.9); }

    /* 開場與結局：用卡片把故事、角色選擇和下一步放在一起。 */
    .screen {
      position: absolute;
      z-index: 5;
      inset: 0;
      display: grid;
      place-items: center;
      padding: 22px;
      overflow: auto;
      background: rgba(243,245,248,.58);
      backdrop-filter: blur(2px);
    }
    .story-card {
      width: min(590px, 100%);
      padding: clamp(22px, 4vw, 38px);
      border: 1px solid rgba(255,255,255,.86);
      border-radius: 28px;
      background: rgba(255, 251, 241, .95);
      box-shadow: var(--shadow);
      text-align: center;
    }
    .eyebrow {
      margin: 0 0 8px;
      color: #4386a8;
      font-size: .82rem;
      font-weight: 900;
      letter-spacing: .16em;
    }
    h1, h2, p { margin-top: 0; }
    .story-card h1 { margin-bottom: 10px; font-size: clamp(1.7rem, 5vw, 2.7rem); line-height: 1.15; }
    .story-copy { max-width: 45ch; margin: 0 auto 20px; color: #526573; line-height: 1.75; }
    .start-note { min-height: 1.4em; margin: 14px 0 0; color: #7a5a35; font-size: .9rem; }
    .character-select-row { display: grid; justify-items: center; gap: 8px; margin: 20px 0; font-weight: 850; }
    #character-select {
      width: min(280px, 100%);
      min-height: 48px;
      border: 1px solid #d5e0e6;
      border-radius: 12px;
      padding: 8px 12px;
      color: var(--ink);
      background: #fff;
      font: inherit;
    }

    /* 單人遊戲狀態列：星星、答對數、回合和位置固定在左上角。 */
    #hud {
      position: absolute;
      z-index: 3;
      inset: max(14px, env(safe-area-inset-top)) 16px auto;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      pointer-events: none;
    }
    .hud-card, .hud-actions { pointer-events: auto; }
    .hud-card {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      padding: 11px 16px;
      border: 1px solid rgba(255,255,255,.8);
      border-radius: 16px;
      background: rgba(255,250,240,.92);
      box-shadow: 0 8px 24px rgba(39,72,90,.13);
      font-weight: 850;
    }
    .hud-stat { white-space: nowrap; }
    .hud-stat small { display: block; color: #71818b; font-size: .68rem; font-weight: 700; }
    .hud-actions { display: flex; gap: 8px; }
    .hud-actions .button { min-height: 42px; padding: 8px 12px; }
    #rule-card {
      position: absolute;
      z-index: 3;
      top: max(78px, calc(env(safe-area-inset-top) + 76px));
      left: 16px;
      width: min(300px, calc(100vw - 32px));
      padding: 9px 12px;
      border: 1px solid rgba(255, 215, 120, .82);
      border-radius: 13px;
      color: #684c20;
      background: rgba(255, 247, 218, .96);
      box-shadow: 0 7px 20px rgba(103, 78, 35, .14);
      font-size: .82rem;
      font-weight: 800;
      line-height: 1.4;
      pointer-events: none;
    }
    #rule-card strong { color: #8d5c11; }
    #inventory-panel {
      position: absolute; z-index: 3; top: max(150px, calc(env(safe-area-inset-top) + 142px)); right: 16px;
      box-sizing: border-box; width: min(320px, calc(100vw - 32px)); max-width: calc(100vw - 32px);
      max-height: min(58svh, 520px); overflow-x: hidden; overflow-y: auto;
      overflow-wrap: anywhere; padding: 10px 12px; border-radius: 16px;
      background: rgba(255,250,240,.94); box-shadow: var(--shadow);
    }
    #inventory-title { margin: 0 0 7px; font-size: .82rem; font-weight: 900; }
    #inventory-list { display: grid; gap: 7px; }
    .inventory-card {
      display: grid;
      grid-template-columns: minmax(0, 1fr) auto;
      align-items: start;
      gap: 5px 8px;
      width: 100%;
      max-width: 100%;
      min-width: 0;
      box-sizing: border-box;
      border: 1px solid #dce5e9;
      border-radius: 11px;
      padding: 7px 8px;
      color: var(--ink);
      background: #fff;
      font: inherit;
      text-align: left;
      white-space: normal;
      overflow-wrap: anywhere;
    }
    button.inventory-card { cursor: pointer; }
    button.inventory-card:disabled { cursor: not-allowed; }
    button.inventory-card:not(:disabled):hover { border-color: #7bb6d3; background: #f0f9ff; }
    .inventory-card.has-items { border-color: #e0cc91; background: #fffdf6; }
    .inventory-card.is-empty { border-color: #e0e3e1; color: #75818a; background: #f1f2ef; filter: saturate(.48); opacity: .8; }
    .inventory-card:disabled:not(.is-empty) { cursor: not-allowed; }
    .inventory-heading { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 6px; min-width: 0; }
    .inventory-badge { flex: 0 0 auto; border-radius: 7px; padding: 3px 5px; background: #e7f2f7; color: #285d78; font-size: .7rem; font-weight: 900; white-space: nowrap; }
    .inventory-badge-hint { background: #fff2cc; color: #795b18; }
    .inventory-badge-eliminate { background: #fbe2db; color: #8c483a; }
    .inventory-badge-protection { background: #e2f1e7; color: #35684b; }
    .inventory-icon { flex: 0 0 auto; font-size: 1rem; line-height: 1.2; }
    .inventory-name { min-width: 0; font-size: .78rem; line-height: 1.25; overflow-wrap: anywhere; }
    .inventory-count { justify-self: end; align-self: start; color: #4e6470; font-size: .76rem; white-space: nowrap; }
    .inventory-usage { grid-column: 1 / -1; color: #536871; font-size: .7rem; line-height: 1.38; overflow-wrap: anywhere; }
    #inventory-note { margin: 7px 0 0; color: #66808d; font-size: .66rem; line-height: 1.4; overflow-wrap: anywhere; }
    #hint-button:disabled { opacity: .58; cursor: not-allowed; transform: none; }
    #dice-button {
      position: absolute;
      z-index: 3;
      left: 50%;
      right: auto;
      bottom: max(30px, calc(50% - 165px));
      min-width: 148px;
      min-height: 58px;
      color: #fff;
      background: linear-gradient(135deg, #f3a75c, #e47d4f);
      font-size: 1.05rem;
      box-shadow: 0 10px 25px rgba(156, 80, 46, .28);
      transform: translateX(-50%);
    }
    #dice-button:hover { transform: translate(-50%, -2px); }
    #dice-button:active { transform: translate(-50%, 1px) scale(.98); }
    #dice-button:disabled { opacity: .58; cursor: wait; transform: translateX(-50%); }

    /* 題目卡：把問題和選項放在畫面下方，不擋住棋盤的主要區域。 */
    #question-panel {
      position: absolute;
      z-index: 4;
      left: 50%;
      bottom: max(18px, env(safe-area-inset-bottom));
      width: min(680px, calc(100% - 340px));
      max-height: min(54vh, 500px);
      overflow: auto;
      padding: 18px 20px 16px;
      border: 1px solid rgba(255,255,255,.88);
      border-radius: 22px;
      background: rgba(255,251,242,.97);
      box-shadow: var(--shadow);
      transform: translateX(-50%);
    }
    .question-top { display: flex; justify-content: space-between; gap: 12px; color: #66808d; font-size: .82rem; font-weight: 800; }
    #question-text { margin: 9px 0 13px; font-size: clamp(1rem, 2.1vw, 1.22rem); line-height: 1.5; }
    #option-list { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    #challenge-area { display: grid; gap: 8px; }
    .challenge-row { display: grid; grid-template-columns: minmax(100px, 1fr) minmax(110px, 1fr); gap: 8px; align-items: center; }
    .challenge-row select { min-height: 40px; border: 1px solid #dce5e9; border-radius: 10px; padding: 6px 8px; color: var(--ink); background: #fff; font: inherit; }
    #challenge-submit { justify-self: start; }
    .option-button {
      min-height: 48px;
      padding: 9px 12px;
      border: 1px solid #dce5e9;
      border-radius: 12px;
      background: #fff;
      color: var(--ink);
      text-align: left;
      line-height: 1.4;
      cursor: pointer;
    }
    .option-button:hover:not(:disabled) { border-color: #7bb6d3; background: #f0f9ff; }
    .option-button:disabled { cursor: default; opacity: .85; }
    .option-button.is-correct { border-color: #5aae83; background: #e4f6e9; }
    .option-button.is-wrong { border-color: #db7a70; background: #fff0ed; }
    .question-footer { display: flex; align-items: center; gap: 10px; margin-top: 12px; }
    #hint-button { min-height: 38px; padding: 7px 12px; font-size: .9rem; }
    #hint-message { flex: 1; margin: 0; color: #8a6534; font-size: .88rem; line-height: 1.45; }
    #answer-feedback { min-height: 1.35em; margin: 9px 0 0; font-size: .92rem; font-weight: 800; line-height: 1.5; }

    /* 提示和狀態訊息：短暫顯示事件結果，並以動畫吸引玩家注意。 */
    #toast {
      position: absolute;
      z-index: 6;
      top: 88px;
      left: 50%;
      max-width: min(90vw, 530px);
      padding: 11px 18px;
      border-radius: 999px;
      color: #fff;
      background: rgba(36, 76, 97, .91);
      box-shadow: 0 8px 20px rgba(23,56,74,.2);
      text-align: center;
      font-weight: 800;
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, -8px);
      transition: .22s ease;
    }
    #toast.is-visible { opacity: 1; transform: translate(-50%, 0); }
    #event-notice {
      position: absolute;
      z-index: 4;
      top: 50%;
      left: 50%;
      width: min(390px, calc(100vw - 36px));
      padding: 17px 20px;
      border: 2px solid rgba(255, 223, 145, .95);
      border-radius: 20px;
      color: #33434c;
      background: rgba(255, 251, 239, .97);
      box-shadow: 0 14px 38px rgba(38, 57, 69, .25);
      text-align: center;
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, calc(-50% + 10px)) scale(.97);
      transition: opacity .2s ease, transform .2s ease;
    }
    #event-notice.is-visible { opacity: 1; transform: translate(-50%, -50%) scale(1); }
    #event-notice-title { margin: 0 0 6px; color: #9a5d19; font-size: 1.16rem; font-weight: 950; }
    #event-notice-text { margin: 0; font-size: .98rem; font-weight: 800; line-height: 1.5; }
    #score-float {
      position: absolute;
      z-index: 5;
      left: 50%;
      top: 50%;
      color: #267c52;
      font-size: clamp(1.2rem, 3vw, 1.7rem);
      font-weight: 950;
      line-height: 1;
      pointer-events: none;
      opacity: 0;
      text-shadow: 0 2px 6px rgba(255,255,255,.95), 0 4px 12px rgba(34,66,54,.22);
      transform: translate(-50%, 0) scale(.86);
    }
    #score-float.is-visible { animation: score-float-rise 1.2s ease-out forwards; }
    #score-float.score-float-loss { color: #b94e51; }
    #score-float.score-float-shield { color: #3e7291; font-size: clamp(.95rem, 2.4vw, 1.25rem); }
    @keyframes score-float-rise {
      12% { opacity: 1; transform: translate(-50%, -4px) scale(1); }
      100% { opacity: 0; transform: translate(-50%, -45px) scale(1.05); }
    }
    .pop { animation: pop .42s ease; }
    @keyframes pop { 45% { transform: scale(1.08); } }
    .result-icon { margin-bottom: 6px; font-size: 3rem; }
    #end-summary { margin: 12px auto 20px; color: #586a74; line-height: 1.7; }
    .award-card {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      width: min(430px, 100%);
      margin: 12px auto 17px;
      padding: 13px 15px;
      border: 4px double #c99435;
      border-radius: 14px;
      color: #6d4c17;
      background: linear-gradient(135deg, #fff8dc, #ffe9aa);
      box-shadow: 0 7px 18px rgba(143, 101, 28, .2);
      text-align: left;
    }
    .award-seal { flex: 0 0 auto; font-size: 2.45rem; line-height: 1; }
    .award-copy p { margin: 0; }
    .award-kicker { color: #96722f; font-size: .72rem; font-weight: 900; letter-spacing: .12em; }
    .award-recipient { margin: 2px 0 !important; color: #79500d; font-size: 1.15rem; font-weight: 950; }
    .award-caption { color: #775f35; font-size: .76rem; line-height: 1.35; }
    #game.is-sunset .screen {
      background: rgba(255,224,210,.24);
      backdrop-filter: blur(1px);
    }

    /* 小螢幕：把 HUD 收窄，題目卡改為底部全寬，骰子按鈕移到題目卡上方。 */
    @media (max-width: 720px) {
      #hud { inset-inline: 9px; gap: 6px; }
      .hud-card { display: grid; grid-template-columns: repeat(3, max-content); gap: 5px 8px; max-width: calc(100vw - 120px); padding: 8px; border-radius: 13px; font-size: .76rem; }
      .hud-stat small { font-size: .61rem; }
      .hud-actions { gap: 5px; }
      .hud-actions .button { width: 42px; min-width: 42px; padding: 7px; overflow: hidden; font-size: 0; }
      .hud-actions .button span { font-size: 1rem; }
      #question-panel {
        bottom: max(10px, env(safe-area-inset-bottom));
        width: calc(100% - 18px);
        max-height: min(60svh, 470px);
        padding: 13px;
        border-radius: 18px;
      }
      #inventory-panel {
        top: 112px; right: 9px; width: min(230px, calc(100vw - 18px));
        max-height: min(58svh, calc(100svh - 128px)); padding: 8px;
      }
      #rule-card {
        top: 91px;
        left: 9px;
        width: min(210px, calc(100vw - 250px));
        padding: 7px 9px;
        font-size: .72rem;
      }
      .inventory-card { gap: 4px; min-height: 54px; padding: 5px; }
      .inventory-badge { font-size: .62rem; }
      .inventory-icon { font-size: 1rem; }
      .inventory-name { font-size: .72rem; }
      .inventory-usage { font-size: .64rem; }
      #question-text { margin: 7px 0 10px; font-size: 1rem; }
      .option-button { min-height: 44px; padding: 8px; font-size: .88rem; }
      #dice-button { left: 50%; right: auto; bottom: calc(50% - 156px); min-width: 126px; min-height: 48px; }
      #toast { top: 76px; font-size: .88rem; }
    }
    @media (max-width: 420px) {
      .screen { padding: 12px; }
      .story-card { padding: 21px 17px; border-radius: 22px; }
      #rule-card {
        top: 84px;
        width: calc(100vw - 18px);
        font-size: .72rem;
      }
      #inventory-panel {
        top: 143px;
        max-height: min(58svh, calc(100svh - 159px));
      }
      #option-list { grid-template-columns: 1fr; gap: 6px; }
      #question-panel { max-height: min(64svh, 500px); }
      #dice-button { bottom: calc(50% - 143px); }
      .hud-card { gap: 6px; font-size: .73rem; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <!-- 主遊戲容器：3D 場景和所有操作介面都放在這個全螢幕區域。 -->
  <main id="game" aria-label="ADDIE 星光旅程遊戲">
    <canvas id="world" aria-label="可拖曳旋轉、滾輪縮放的 3D ADDIE 棋盤"></canvas>

    <!-- 開場場景：選擇單人角色後開始冒險。 -->
    <section id="start-screen" class="screen" aria-labelledby="game-title">
      <div class="story-card">
        <p class="eyebrow">EDTECH · LEARNING QUEST</p>
        <h1 id="game-title">ADDIE 星光旅程</h1>
        <p class="story-copy">
          教學設計星球的星光暗了下來！獨自走過 4×4 外圈棋盤，
          運用 ADDIE 完成問答與任務，收集星星找回讓課程變好的力量。
        </p>
        <div class="character-select-row">
          <label for="character-select">選擇你的角色</label>
          <select id="character-select" aria-label="選擇你的角色">
            <option value="cinnamoroll">大耳狗</option>
            <option value="pompom">布丁狗</option>
          </select>
        </div>
        <button id="start-button" class="button button-primary" disabled>開始冒險</button>
        <p id="start-note" class="start-note" role="status">答對問答可得 2 顆星；累積 15 顆星即可獲勝。</p>
      </div>
    </section>

    <!-- 單人 HUD：顯示星星、答對數、回合與目前位置。 -->
    <header id="hud" class="hidden">
      <div class="hud-card" aria-live="polite">
        <span class="hud-stat"><small>星星</small>⭐ <span id="score-value">0</span></span>
        <span class="hud-stat"><small>答對</small><span id="correct-value">0</span></span>
        <span class="hud-stat"><small>回合</small><span id="turn-value">0</span></span>
        <span class="hud-stat"><small>位置</small><span id="position-value">0</span></span>
      </div>
      <div class="hud-actions">
        <button id="camera-button" class="button button-soft" aria-label="重置鏡頭" title="重置鏡頭"><span aria-hidden="true">⟳</span> 重置鏡頭</button>
        <button id="restart-button" class="button button-soft" aria-label="重新開始" title="重新開始"><span aria-hidden="true">↻</span> 重新開始</button>
      </div>
    </header>
    <aside id="rule-card" class="hidden" aria-label="獲勝規則">
      集滿 <strong>15 顆星星</strong>，即可獲得「<strong>ADDIE 小達人</strong>」獎狀！
    </aside>
    <aside id="inventory-panel" class="hidden" aria-label="玩家道具欄">
      <p id="inventory-title">🎒 道具欄</p>
      <div id="inventory-list"></div>
      <p id="inventory-note">提示／消去卡需在適合的答題時機使用；保護卡遇到負面命運時會自動抵銷並消耗。</p>
    </aside>

    <!-- 擲骰控制：支援點擊按鈕，也能在非輸入欄位時按空白鍵。 -->
    <button id="dice-button" class="button hidden" aria-label="擲骰前進">🎲 擲骰前進 <small>(Space)</small></button>

    <!-- 問答場景：踩到問答格時出題，選項下方顯示提示和正誤解析。 -->
    <section id="question-panel" class="hidden" aria-labelledby="question-text">
      <div class="question-top">
        <span id="question-label">ADDIE 問答</span>
        <span id="question-count">題庫挑戰</span>
      </div>
      <h2 id="question-text">載入題目中……</h2>
      <div id="option-list"></div>
      <div id="challenge-area" class="hidden"></div>
      <div class="question-footer">
        <button id="hint-button" class="button button-soft">💡 提示</button>
        <p id="hint-message" role="status"></p>
      </div>
      <p id="answer-feedback" role="status" aria-live="polite"></p>
    </section>

    <!-- 即時事件：顯示骰子、機會格和得分回饋。 -->
    <div id="toast" role="status" aria-live="polite"></div>
    <aside id="event-notice" role="status" aria-live="assertive" aria-atomic="true">
      <p id="event-notice-title"></p>
      <p id="event-notice-text"></p>
    </aside>
    <div id="score-float" aria-hidden="true"></div>

    <!-- 結局場景：顯示單人星星成績與 ADDIE 小達人稱號。 -->
    <section id="end-screen" class="screen hidden" aria-labelledby="end-title">
      <div class="story-card">
        <p class="eyebrow">旅程完成</p>
        <div id="result-icon" class="result-icon" aria-hidden="true">✨</div>
        <h2 id="end-title">星光重新亮起！</h2>
        <div id="award-card" class="award-card hidden" aria-label="ADDIE 小達人獎狀">
          <div class="award-seal" aria-hidden="true">🏅</div>
          <div class="award-copy">
            <p class="award-kicker">榮譽獎狀</p>
            <p class="award-recipient">ADDIE 小達人</p>
            <p class="award-caption">集滿 15 顆星星・教學設計挑戰達成</p>
          </div>
        </div>
        <p id="end-summary"></p>
        <button id="play-again-button" class="button button-primary">再玩一次</button>
      </div>
    </section>
  </main>
  <!-- 使用專案內的 Three.js ES Module，不連接外部 CDN。 -->
  <script type="module" src="./main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
// 本檔以本機 three.js 建立 3D 棋盤，並負責題目、移動、計分、音效和響應式介面。
import * as THREE from "./lib/three.module.js";

// 遊戲資產都使用專案內的相對路徑，不呼叫 CDN 或外部服務。
const ASSET_ROOT = "./assets/範例素材/";
const MODEL_PATHS = {
  cinnamoroll: `${ASSET_ROOT}models/cinnamoroll.glb`,
  pompom: `${ASSET_ROOT}models/pompom.glb`,
};
const CINNAMOROLL_Y_OFFSET = 0; // 大耳狗模型正面以 +X 朝向畫面右方；只校正大耳狗。
const POMPOM_Y_OFFSET = 0; // 布丁狗初始朝向校正（可自行每次加減 Math.PI / 2 微調）
const PLAYER_SURFACE_Y = 0.235; // 棋格表面高度；playerRoot 原點仍固定在 y = 0。
const SOUND_PATHS = {
  correct: `${ASSET_ROOT}sounds/correct.wav`,
  wrong: `${ASSET_ROOT}sounds/wrong.wav`,
};
// ADDIE 單人題庫：情境題與唯一配對題都以四選一呈現，沿用同一套答題、提示與消去流程。
const QUESTION_BANK = [
  {
    id: "1",
    type: "matching",
    category: "ADDIE 階段",
    question: "請將 ADDIE 五個英文階段與正確的繁體中文名稱配對。",
    options: [
      "Analysis=分析、Design=設計、Development=發展、Implementation=實施、Evaluation=評鑑",
      "Analysis=設計、Design=分析、Development=發展、Implementation=實施、Evaluation=評鑑",
      "Analysis=分析、Design=設計、Development=實施、Implementation=發展、Evaluation=評鑑",
      "Analysis=分析、Design=設計、Development=發展、Implementation=評鑑、Evaluation=實施",
    ],
    answer: "A",
    hint: "前兩個字母分別是分析與設計，最後一個是評鑑。",
    explanation: "ADDIE 依序是 Analysis 分析、Design 設計、Development 發展、Implementation 實施、Evaluation 評鑑。",
  },
  {
    id: "2",
    type: "choice",
    category: "背景與起源",
    question: "ADDIE 早期雛形可追溯至 1975 年，最初是為哪一類情境開發的系統化設計方法？",
    options: [
      "美國國防部委託開發的軍事訓練",
      "大學通識線上測驗系統",
      "幼兒園繪本閱讀推廣",
      "社群短影音行銷企劃",
    ],
    answer: "A",
    hint: "思考當時需要規模化、標準化訓練的機構與情境。",
    explanation: "ADDIE 的早期 ISD 雛形與美國國防部委託的軍事訓練設計有關。",
  },
  {
    id: "3",
    type: "choice",
    category: "Analysis",
    question: "哪一個階段會了解學習者的需求、現有知識水平，並確認學習內容的範圍與深度？",
    options: [
      "Analysis（分析）",
      "Design（設計）",
      "Implementation（實施）",
      "Evaluation（評鑑）",
    ],
    answer: "A",
    hint: "先盤點學習者與學習需求，再規劃教學方案。",
    explanation: "Analysis 會分析學習者、需求、現有知識，以及內容範圍與深度。",
  },
  {
    id: "4",
    type: "scenario",
    category: "情境應用",
    question: "新學期要開一門 Python 入門課，老師先發問卷調查同學的程式經驗與期望目標，這屬於哪個階段？",
    options: [
      "分析（Analysis）",
      "設計（Design）",
      "發展（Development）",
      "實施（Implementation）",
    ],
    answer: "A",
    hint: "老師正在了解學習者的起點與需求。",
    explanation: "調查先備經驗與學習目標是需求分析工作，屬於 Analysis。",
  },
  {
    id: "5",
    type: "choice",
    category: "Design",
    question: "在 Design（設計）階段，最主要會完成以下哪項工作？",
    options: [
      "規劃學習活動、評量方式與教學策略",
      "正式把課程上架給全校學生使用",
      "發放滿意度問卷並統計成績",
      "採購教室投影機與伺服器",
    ],
    answer: "A",
    hint: "設計階段是在決定學習路徑、教學策略和如何評量。",
    explanation: "Design 會規劃目標、學習活動、評量方式與教學策略。",
  },
  {
    id: "6",
    type: "scenario",
    category: "情境應用",
    question: "助教正在撰寫單元教案、決定先講概念再做分組練習，並設計隨堂小考題目，這是在哪個階段？",
    options: [
      "設計（Design）",
      "發展（Development）",
      "實施（Implementation）",
      "評鑑（Evaluation）",
    ],
    answer: "A",
    hint: "安排活動順序與評量方式是在正式製作教材前的規劃工作。",
    explanation: "教案安排、學習活動順序與隨堂評量設計都屬於 Design。",
  },
  {
    id: "7",
    type: "choice",
    category: "Development",
    question: "Development（發展）階段的核心任務是什麼？",
    options: [
      "開發課程材料與工具、測試調整內容並備妥評估工具",
      "分析企業年度人力缺口",
      "統計結訓後三個月的績效成長",
      "召開期末行政檢討會議",
    ],
    answer: "A",
    hint: "這個階段會把設計藍圖做成教材，並進行測試與修正。",
    explanation: "Development 負責製作教材與工具、測試內容並依結果調整。",
  },
  {
    id: "8",
    type: "scenario",
    category: "情境應用",
    question: "教材團隊用軟體做出互動簡報與練習檔，接著找兩位同學試玩並修正錯字與按鈕位置，這屬於哪個階段？",
    options: [
      "發展（Development）",
      "分析（Analysis）",
      "實施（Implementation）",
      "評鑑（Evaluation）",
    ],
    answer: "A",
    hint: "教材已進入製作、試用與修改階段。",
    explanation: "製作互動教材並透過試用修正內容，是 Development 的工作。",
  },
  {
    id: "9",
    type: "choice",
    category: "Implementation",
    question: "Implementation（實施）階段包含下列哪一項做法？",
    options: [
      "執行教學計畫、提供學習支持並監控進程",
      "確認學習者背景與媒體偏好",
      "撰寫課程大綱與學習路徑",
      "決定下一學期是否停開該課程",
    ],
    answer: "A",
    hint: "這是課程實際上線或教學活動正在進行的階段。",
    explanation: "Implementation 會執行教學方案、支援學習者並留意課程進度。",
  },
  {
    id: "10",
    type: "scenario",
    category: "情境應用",
    question: "工作坊正式開課當天，講師帶領學員操作、在群組解答操作卡關，並依現場狀況調整休息時間，這屬於哪個階段？",
    options: [
      "實施（Implementation）",
      "分析（Analysis）",
      "設計（Design）",
      "評鑑（Evaluation）",
    ],
    answer: "A",
    hint: "講師正在執行課程並提供即時學習支持。",
    explanation: "帶領學員上課、解決操作問題與調整現場流程都屬於 Implementation。",
  },
  {
    id: "11",
    type: "choice",
    category: "Evaluation",
    question: "Evaluation（評鑑）階段主要檢核什麼？",
    options: [
      "是否達成學習目標、策略與科技是否有效，並優化未來課程",
      "教材檔案是否命名統一",
      "教室座位夠不夠容納全班",
      "動畫轉場秒數是否剛好一秒",
    ],
    answer: "A",
    hint: "評鑑不只看分數，也要判斷教學策略是否有效並找出改進方向。",
    explanation: "Evaluation 會檢視目標達成情形、教學策略與科技成效，並用結果改進課程。",
  },
  {
    id: "12",
    type: "scenario",
    category: "情境應用",
    question: "課程結束後，老師比對前後測成績並檢視回饋表，發現某單元影片太長，決定下學期拆成短片，這屬於哪個階段？",
    options: [
      "評鑑（Evaluation）",
      "分析（Analysis）",
      "設計（Design）",
      "發展（Development）",
    ],
    answer: "A",
    hint: "老師正在用學習結果與回饋判斷成效，並規劃下一輪改進。",
    explanation: "檢視前後測與回饋、依結果修正未來課程，是 Evaluation 的工作。",
  },
  {
    id: "13",
    type: "choice",
    category: "模型定位",
    question: "關於 ADDIE 模型的定位，下列哪一項描述最貼切？",
    options: [
      "是一種可套用於各類專案與教學設計的系統化流程",
      "只限用於實體教科書排版",
      "只能由單一教師獨立完成、不能協作",
      "一旦進入實施就完全不能再修改",
    ],
    answer: "A",
    hint: "ADDIE 是有助於規劃與改進工作的流程，不是單一軟體工具。",
    explanation: "ADDIE 是可依不同專案與教學需求套用、並能迭代修正的系統化設計流程。",
  },
  {
    id: "14",
    type: "choice",
    category: "核心理念",
    question: "在學習設計理念中，強調「資訊不等於教學」、「學習是一種體驗過程而非單純訊息傳達」，最能支持哪種作法？",
    options: [
      "搭配任務、互動與回饋讓學習者實際參與",
      "把整本講義貼上螢幕讓大家自己看",
      "只用單向朗讀完成整門課",
      "省略練習與評量直接結業",
    ],
    answer: "A",
    hint: "讓學習者透過操作、練習與回饋形成經驗，而非只接收資訊。",
    explanation: "任務、互動與回饋能讓學習者實際參與，符合體驗式學習的理念。",
  },
  {
    id: "15",
    type: "choice",
    category: "Analysis",
    question: "在分析階段確認「呈現媒體」時，最該優先考量什麼？",
    options: [
      "是否符合學習者特性、目標與內容深度",
      "哪種軟體介面顏色最流行",
      "能不能塞進最多特效",
      "是否完全不用做任何測試",
    ],
    answer: "A",
    hint: "媒體選擇要配合學習者、預期目標與內容，不是追求流行或特效。",
    explanation: "Analysis 階段需確認學習者與需求，並據此選擇適切的呈現媒體。",
  },
];

// 角色只允許使用這兩個既有模型代號。
/** @typedef {"cinnamoroll" | "pompom"} CharacterKind */

// 依選角回傳獨立的模型面向校正角度。
/** @param {CharacterKind} characterKey */
function getCharacterFacingOffset(characterKey) {
  if (characterKey === "cinnamoroll") return CINNAMOROLL_Y_OFFSET;
  if (characterKey === "pompom") return POMPOM_Y_OFFSET;
  throw new Error(`不支援的角色代號：${characterKey}`);
}

// 取得介面節點，後續事件只操作既有元素，不重複建立按鈕。
const ui = {
  game: document.querySelector("#game"),
  canvas: document.querySelector("#world"),
  startScreen: document.querySelector("#start-screen"),
  startButton: document.querySelector("#start-button"),
  startNote: document.querySelector("#start-note"),
  characterSelect: document.querySelector("#character-select"),
  hud: document.querySelector("#hud"),
  score: document.querySelector("#score-value"),
  correct: document.querySelector("#correct-value"),
  turn: document.querySelector("#turn-value"),
  position: document.querySelector("#position-value"),
  inventoryPanel: document.querySelector("#inventory-panel"),
  inventoryTitle: document.querySelector("#inventory-title"),
  inventoryList: document.querySelector("#inventory-list"),
  inventoryNote: document.querySelector("#inventory-note"),
  ruleCard: document.querySelector("#rule-card"),
  diceButton: document.querySelector("#dice-button"),
  cameraButton: document.querySelector("#camera-button"),
  restartButton: document.querySelector("#restart-button"),
  questionPanel: document.querySelector("#question-panel"),
  questionLabel: document.querySelector("#question-label"),
  questionCount: document.querySelector("#question-count"),
  questionText: document.querySelector("#question-text"),
  optionList: document.querySelector("#option-list"),
  challengeArea: document.querySelector("#challenge-area"),
  hintButton: document.querySelector("#hint-button"),
  hintMessage: document.querySelector("#hint-message"),
  answerFeedback: document.querySelector("#answer-feedback"),
  toast: document.querySelector("#toast"),
  eventNotice: document.querySelector("#event-notice"),
  eventNoticeTitle: document.querySelector("#event-notice-title"),
  eventNoticeText: document.querySelector("#event-notice-text"),
  scoreFloat: document.querySelector("#score-float"),
  endScreen: document.querySelector("#end-screen"),
  resultIcon: document.querySelector("#result-icon"),
  awardCard: document.querySelector("#award-card"),
  endTitle: document.querySelector("#end-title"),
  endSummary: document.querySelector("#end-summary"),
  playAgainButton: document.querySelector("#play-again-button"),
};

// 以單一狀態物件管理回合，讓重新開始時能完整清除上一局進度。
const state = {
  questions: [],
  scene: "start",
  players: [],
  currentPlayerIndex: 0,
  turnCount: 0,
  generation: 0,
  isMoving: false,
  answerOpen: false,
  challengeOpen: false,
  currentQuestion: null,
  answeredQuestionIds: new Set(),
  answerTimer: 0,
  toastTimer: 0,
  eventNoticeTimer: 0,
  scoreFloatTimer: 0,
  lapNoticeUntil: 0,
};

// 建立 Three.js 場景和相機，背景色由場景本身繪製，結局時才能平滑轉成夕陽色。
const renderer = new THREE.WebGLRenderer({
  canvas: ui.canvas,
  alpha: true,
  antialias: true,
  powerPreference: "high-performance",
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.75));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.12;

const scene = new THREE.Scene();
const DAY_BACKGROUND = new THREE.Color(0xf3f5f8);
const SUNSET_BACKGROUND = new THREE.Color(0xf6a37a);
const SUNSET_FOG_COLOR = new THREE.Color(0xe8a0a9);
const DAY_SUN_COLOR = new THREE.Color(0xfff3d9);
const SUNSET_SUN_COLOR = new THREE.Color(0xffc15e);
const DAY_HEMISPHERE_COLOR = new THREE.Color(0xeaf8ff);
const SUNSET_HEMISPHERE_COLOR = new THREE.Color(0xe59aaf);
const DAY_GROUND_COLOR = new THREE.Color(0x81966c);
const SUNSET_GROUND_COLOR = new THREE.Color(0x805878);
const DAY_SUN_POSITION = new THREE.Vector3(-5, 10, 7);
const SUNSET_SUN_POSITION = new THREE.Vector3(-7, 4, 4);
scene.background = DAY_BACKGROUND.clone();
scene.fog = new THREE.Fog(DAY_BACKGROUND, 24, 50);
const camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 0.1, 100);
const cameraTarget = new THREE.Vector3(0, 0.55, 0);
const defaultCamera = { theta: 0.05, phi: 0.86, radius: 20.5 };
const cameraOrbit = { ...defaultCamera };
let boardGroup;
let playerRoot;
let modelPivot;
let playerModelPrototypes = new Map();
let diceGroup;
let sunLight;
let hemisphereLight;
let fireworksGroup;
let fireworks = [];
let sunsetStartedAt = null;
let sceneryAnimations = [];
let lapEffects = [];
let lapEffectSequence = 0;
let activeTileAura;
let startTileSurfaceMaterial;
let startTileLight;
let startTileLightUntil = 0;
let walkAnimationId = 0;
let audioContext;
let startingGame = false;

// 外圈依順時針排列十二格；座標對應 4×4 棋盤最外圈，中央四格不屬於路線。
const route = [
  new THREE.Vector3(-4.05, 0, -4.05),
  new THREE.Vector3(-1.35, 0, -4.05),
  new THREE.Vector3(1.35, 0, -4.05),
  new THREE.Vector3(4.05, 0, -4.05),
  new THREE.Vector3(4.05, 0, -1.35),
  new THREE.Vector3(4.05, 0, 1.35),
  new THREE.Vector3(4.05, 0, 4.05),
  new THREE.Vector3(1.35, 0, 4.05),
  new THREE.Vector3(-1.35, 0, 4.05),
  new THREE.Vector3(-4.05, 0, 4.05),
  new THREE.Vector3(-4.05, 0, 1.35),
  new THREE.Vector3(-4.05, 0, -1.35),
];
const FACE_RIGHT_Y = 0; // 第 0 格基準角度朝世界座標 +X，即畫面右側。
const FACE_CAMERA_Y = -Math.PI / 2;
const FACE_LEFT_Y = Math.PI;
const FACE_BACK_Y = Math.PI / 2;
// 依路線區段分配四向朝向；索引 3、6、9、0 為四角，開發者工具會列出實際索引。
const ROUTE_FACE_YAWS = [
  FACE_RIGHT_Y, FACE_RIGHT_Y, FACE_RIGHT_Y,
  FACE_CAMERA_Y, FACE_CAMERA_Y, FACE_CAMERA_Y,
  FACE_LEFT_Y, FACE_LEFT_Y, FACE_LEFT_Y,
  FACE_BACK_Y, FACE_BACK_Y, FACE_BACK_Y,
];
const BOARD_TILES = [
  { index: 0, type: "start", emoji: "🏁", label: "起點", color: "#f7d8df" },
  { index: 1, type: "reward", emoji: "⭐", label: "獎勵", color: "#ffe8a6" },
  { index: 2, type: "question", emoji: "❓", label: "問答", color: "#cbe9fa" },
  { index: 3, type: "chance", emoji: "🎁", label: "機會", color: "#cdeed8" },
  { index: 4, type: "fate", emoji: "🎴", label: "命運", color: "#e7d8fb" },
  { index: 5, type: "question", emoji: "❓", label: "問答", color: "#cbe9fa" },
  { index: 6, type: "task", emoji: "🧩", label: "任務站", color: "#f7dfb4" },
  { index: 7, type: "fate", emoji: "🎴", label: "命運", color: "#e7d8fb" },
  { index: 8, type: "question", emoji: "❓", label: "問答", color: "#cbe9fa" },
  { index: 9, type: "chance", emoji: "🎁", label: "機會", color: "#cdeed8" },
  { index: 10, type: "task", emoji: "🧩", label: "任務站", color: "#f7dfb4" },
  { index: 11, type: "question", emoji: "❓", label: "問答", color: "#cbe9fa" },
];
const TILE_BY_INDEX = new Map(BOARD_TILES.map((tile) => [tile.index, tile]));
const WINNING_STARS = 15;
const LAP_EFFECT_DURATION = 1550;
const LAP_STAGES = [
  { name: "晴朗", warmth: 0.03, lightColor: 0xffe79a },
  { name: "微醺", warmth: 0.15, lightColor: 0xffc28d },
  { name: "晚霞", warmth: 0.34, lightColor: 0xf49aaa },
];
const ADDIE_STAGES = ["Analyze（分析）", "Design（設計）", "Develop（發展）", "Implement（實施）", "Evaluate（評鑑）"];
const ITEM_DEFINITIONS = {
  hint: {
    emoji: "💡",
    badge: "提示",
    label: "提示卡",
    purpose: "提供目前題目的提示。",
    usage: "用法：答題時點擊使用，顯示本題提示。",
    timing: "答題時可點擊使用",
  },
  eliminate: {
    emoji: "✂️",
    badge: "消去",
    label: "消去卡",
    purpose: "刪除一個錯誤選項。",
    usage: "用法：選擇／情境題作答時點擊使用，移除 1 個錯誤選項。",
    timing: "選擇題／情境題作答時可用",
  },
  protection: {
    emoji: "🛡️",
    badge: "保護",
    label: "保護卡",
    purpose: "抵銷一次負面命運事件。",
    usage: "用法：抽到扣星或倒退命運時自動抵銷一次。",
    timing: "抽到扣星或倒退時自動生效",
  },
};
const ITEM_ORDER = ["hint", "eliminate", "protection"];

// 共用材質與幾何工具，避免棋盤物件重複建立相同資源。
const materials = {
  grass: new THREE.MeshStandardMaterial({ color: 0x7db57a, roughness: 0.9 }),
  board: new THREE.MeshStandardMaterial({ color: 0xfff4dc, roughness: 0.82 }),
  blue: new THREE.MeshStandardMaterial({ color: 0x9bd5ed, roughness: 0.68 }),
  pink: new THREE.MeshStandardMaterial({ color: 0xf3b5c3, roughness: 0.68 }),
  yellow: new THREE.MeshStandardMaterial({ color: 0xf8d47a, roughness: 0.68 }),
  mint: new THREE.MeshStandardMaterial({ color: 0xb5dfc5, roughness: 0.68 }),
  dark: new THREE.MeshStandardMaterial({ color: 0x394b59, roughness: 0.62 }),
  white: new THREE.MeshStandardMaterial({ color: 0xfffcf4, roughness: 0.75 }),
};

// 為棋盤建立共用立體方塊。
function addBox(parent, size, position, material) {
  const geometry = new THREE.BoxGeometry(size[0], size[1], size[2]);
  const mesh = new THREE.Mesh(geometry, material);
  mesh.position.set(position[0], position[1], position[2]);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  parent.add(mesh);
  return mesh;
}

// 將格子底色、Emoji 與短字畫進 Canvas，貼圖直接成為棋格頂面。
function createTileTexture(tile) {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 512;
  const context = canvas.getContext("2d");
  if (!context) throw new Error("瀏覽器無法建立棋格貼圖用的 Canvas 2D context。");

  context.fillStyle = tile.color;
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.textAlign = "center";
  context.textBaseline = "middle";
  if (tile.type === "question") {
    context.fillStyle = "#e34f4f";
    context.font = "bold 190px system-ui, sans-serif";
    context.fillText("?", 256, 178);
  } else {
    context.font = "150px system-ui, 'Segoe UI Emoji', sans-serif";
    context.fillText(tile.emoji, 256, 186);
  }
  context.fillStyle = "#263d4b";
  context.font = "bold 62px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  context.fillText(tile.label, 256, 370);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy();
  return texture;
}

// 建立綠色圓盤、十二格路線、分層中央平台與不遮擋棋盤的外圍裝飾。
function buildBoard() {
  boardGroup = new THREE.Group();
  scene.add(boardGroup);
  hemisphereLight = new THREE.HemisphereLight(DAY_HEMISPHERE_COLOR, DAY_GROUND_COLOR, 2.1);
  scene.add(hemisphereLight);

  sunLight = new THREE.DirectionalLight(DAY_SUN_COLOR, 2.8);
  sunLight.position.copy(DAY_SUN_POSITION);
  scene.add(sunLight);

  const ground = new THREE.Mesh(new THREE.CircleGeometry(10.5, 64), materials.grass);
  ground.rotation.x = -Math.PI / 2;
  ground.position.y = -0.22;
  ground.receiveShadow = true;
  boardGroup.add(ground);

  const base = new THREE.Mesh(
    new THREE.BoxGeometry(11.45, 0.36, 11.45),
    new THREE.MeshStandardMaterial({ color: 0xcbd3d9, roughness: 0.82 }),
  );
  base.position.y = -0.08;
  base.receiveShadow = true;
  boardGroup.add(base);

  route.forEach((point, index) => {
    const tile = new THREE.Group();
    tile.position.set(point.x, 0, point.z);
    const tileData = TILE_BY_INDEX.get(index);
    const tileColor = new THREE.MeshStandardMaterial({
      color: new THREE.Color(tileData.color),
      roughness: 0.76,
    });
    addBox(tile, [2.56, 0.36, 2.56], [0, 0, 0], tileColor);
    const surfaceMaterial = new THREE.MeshStandardMaterial({
      map: createTileTexture(tileData),
      roughness: 0.76,
    });
    if (index === 0) startTileSurfaceMaterial = surfaceMaterial;
    const tileMesh = addBox(tile, [2.28, 0.055, 2.28], [0, 0.208, 0], surfaceMaterial);
    tileMesh.name = `tileMesh-${index}`;

    boardGroup.add(tile);
  });

  // 以薄光環柔和標示目前格位，並保持在棋格頂面上方避免閃爍。
  activeTileAura = new THREE.Mesh(
    new THREE.RingGeometry(0.94, 1.08, 48),
    new THREE.MeshBasicMaterial({
      color: 0xffd978,
      transparent: true,
      opacity: 0.32,
      depthWrite: false,
      toneMapped: false,
    }),
  );
  activeTileAura.rotation.x = -Math.PI / 2;
  activeTileAura.position.y = PLAYER_SURFACE_Y + 0.008;
  activeTileAura.renderOrder = 2;
  activeTileAura.visible = false;
  boardGroup.add(activeTileAura);

  // 起點的點光源平時關閉，完成一圈時才短暫照亮起點格。
  startTileLight = new THREE.PointLight(0xffe79a, 0, 4.8, 2);
  startTileLight.position.set(route[0].x, 1.05, route[0].z);
  boardGroup.add(startTileLight);

  // 中央四格合併為骰子、玩家資訊與回合操作使用的視覺控制區。
  const centerTile = new THREE.Group();
  addBox(centerTile, [5.28, 0.36, 5.28], [0, 0, 0], materials.blue);
  addBox(centerTile, [5.16, 0.06, 5.16], [0, 0.205, 0], new THREE.MeshStandardMaterial({
    color: 0x78b8d2,
    roughness: 0.68,
  }));
  addBox(centerTile, [5.02, 0.055, 5.02], [0, 0.208, 0], materials.board);
  boardGroup.add(centerTile);
  createDice();
  createEnvironmentDecorations();
  fireworksGroup = new THREE.Group();
  scene.add(fireworksGroup);
  console.info("4×4 外圈朝向索引：", {
    起點與上方向右: [0, 1, 2],
    右側往下: [3, 4, 5],
    下方往左: [6, 7, 8],
    左側往上: [9, 10, 11],
    轉角索引: [0, 3, 6, 9],
  });
  resetCamera();
}

// 在棋盤外圍草地放置低矮多邊形樹、灌木和小花，與路線保持距離。
function createEnvironmentDecorations() {
  sceneryAnimations = [];
  const trunkMaterial = new THREE.MeshStandardMaterial({ color: 0x9b6949, roughness: 0.9 });
  const foliageMaterials = [
    new THREE.MeshStandardMaterial({ color: 0x5ca879, roughness: 0.86 }),
    new THREE.MeshStandardMaterial({ color: 0x76bd8a, roughness: 0.86 }),
    new THREE.MeshStandardMaterial({ color: 0x92c981, roughness: 0.86 }),
  ];
  const bushMaterial = new THREE.MeshStandardMaterial({ color: 0x5d9f72, roughness: 0.9 });
  const stemMaterial = new THREE.MeshStandardMaterial({ color: 0x5b9c68, roughness: 0.9 });
  const flowerMaterials = [
    new THREE.MeshStandardMaterial({ color: 0xf2a6b7, roughness: 0.75 }),
    new THREE.MeshStandardMaterial({ color: 0xffd26d, roughness: 0.75 }),
    new THREE.MeshStandardMaterial({ color: 0xb69be8, roughness: 0.75 }),
    new THREE.MeshStandardMaterial({ color: 0xf7f1df, roughness: 0.75 }),
  ];
  const flowerCenterMaterial = new THREE.MeshStandardMaterial({ color: 0xffc857, roughness: 0.72 });

  const treePositions = [
    [-7.15, -6.8], [7.15, -6.8], [-7.15, 6.8], [7.15, 6.8],
  ];
  treePositions.forEach(([x, z], index) => {
    const root = new THREE.Group();
    root.position.set(x, -0.22, z);
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.16, 0.62, 5), trunkMaterial);
    trunk.position.y = 0.31;
    trunk.castShadow = true;
    root.add(trunk);

    const canopy = new THREE.Group();
    canopy.position.y = 0.48;
    [0.3, 0.68, 1.02].forEach((height, tier) => {
      const crown = new THREE.Mesh(
        new THREE.ConeGeometry(0.64 - tier * 0.12, 0.76 - tier * 0.08, 5),
        foliageMaterials[(index + tier) % foliageMaterials.length],
      );
      crown.position.y = height;
      crown.rotation.y = (index + tier) * 0.42;
      crown.castShadow = true;
      canopy.add(crown);
    });
    root.add(canopy);
    boardGroup.add(root);
    sceneryAnimations.push({ object: canopy, kind: "sway", phase: index * 1.73 + 0.35, amplitude: 0.04 });
  });

  const bushGeometry = new THREE.IcosahedronGeometry(0.34, 0);
  [[-8.35, -0.15], [8.35, 0.15], [0.15, -8.35], [-0.15, 8.35]].forEach(([x, z], index) => {
    const root = new THREE.Group();
    root.position.set(x, -0.18, z);
    [[-0.25, 0.18, 0], [0, 0.28, 0.05], [0.25, 0.18, 0]].forEach(([bx, by, bz], part) => {
      const bush = new THREE.Mesh(bushGeometry, part === 1 ? foliageMaterials[index % foliageMaterials.length] : bushMaterial);
      bush.position.set(bx, by, bz);
      bush.scale.set(1.05, 0.82, 0.9);
      bush.castShadow = true;
      root.add(bush);
    });
    boardGroup.add(root);
    sceneryAnimations.push({ object: root, kind: "breathe", phase: index * 1.1, amplitude: 0.035 });
  });

  const flowerGeometry = new THREE.IcosahedronGeometry(0.075, 0);
  const stemGeometry = new THREE.CylinderGeometry(0.018, 0.024, 0.24, 5);
  const flowerPositions = [
    [-6.25, -7.5], [6.25, -7.5], [-6.25, 7.5], [6.25, 7.5],
    [-8.45, -3.1], [8.45, 3.1],
  ];
  flowerPositions.forEach(([x, z], index) => {
    const root = new THREE.Group();
    root.position.set(x, -0.21, z);
    for (let bloom = 0; bloom < 3; bloom += 1) {
      const offsetX = (bloom - 1) * 0.22;
      const stem = new THREE.Mesh(stemGeometry, stemMaterial);
      stem.position.set(offsetX, 0.12, 0);
      root.add(stem);
      const head = new THREE.Mesh(flowerGeometry, flowerMaterials[(index + bloom) % flowerMaterials.length]);
      head.position.set(offsetX, 0.27 + (bloom % 2) * 0.045, 0);
      head.castShadow = true;
      root.add(head);
      const center = new THREE.Mesh(flowerGeometry, flowerCenterMaterial);
      center.scale.setScalar(0.52);
      center.position.copy(head.position);
      root.add(center);
    }
    boardGroup.add(root);
    sceneryAnimations.push({ object: root, kind: "breathe", phase: index * 1.17 + 0.6, amplitude: 0.025 });
  });
}

// 讓外圍樹冠輕輕搖曳，灌木和花叢微幅呼吸，不影響棋子移動。
function updateEnvironmentDecorations(now) {
  sceneryAnimations.forEach(({ object, kind, phase, amplitude }) => {
    const motion = Math.sin(now * 0.0017 + phase) * amplitude;
    if (kind === "sway") {
      object.rotation.z = motion;
      object.rotation.x = Math.sin(now * 0.0013 + phase * 0.7) * amplitude * 0.42;
    }
    else object.scale.setScalar(1 + motion);
  });
}

// 光環跟隨棋子目前所在格，並用低幅度脈動避免搶過棋盤內容。
function updateCurrentTileAura(now) {
  if (!activeTileAura) return;
  const player = getCurrentPlayer();
  if (!player?.root) {
    activeTileAura.visible = false;
    return;
  }
  activeTileAura.visible = true;
  activeTileAura.position.x = player.root.position.x;
  activeTileAura.position.z = player.root.position.z;
  const pulse = (Math.sin(now * 0.0025) + 1) * 0.5;
  const scale = 0.97 + pulse * 0.07;
  activeTileAura.scale.set(scale, scale, 1);
  activeTileAura.material.opacity = 0.23 + pulse * 0.15;
}

// 每次順時針跨過第 11 格回到第 0 格，都以小彩點和擴散光圈慶祝一圈完成。
function createLapCelebration() {
  const center = route[0];
  let seed = 173 * (++lapEffectSequence) + 529;
  const nextVisualRandom = () => {
    seed = (seed * 9301 + 49297) % 233280;
    return seed / 233280;
  };
  const ringMaterial = new THREE.MeshBasicMaterial({
    color: 0xffdf8a,
    transparent: true,
    opacity: 0.8,
    side: THREE.DoubleSide,
    depthWrite: false,
    toneMapped: false,
  });
  const ring = new THREE.Mesh(new THREE.RingGeometry(0.34, 0.43, 40), ringMaterial);
  ring.rotation.x = -Math.PI / 2;
  ring.position.set(center.x, PLAYER_SURFACE_Y + 0.025, center.z);
  ring.renderOrder = 3;
  boardGroup.add(ring);

  const palette = [0xffd166, 0xff7f9f, 0xb58cff, 0x78e0d1, 0xffffff];
  const count = 28;
  const origins = new Float32Array(count * 3);
  const velocities = new Float32Array(count * 3);
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  for (let index = 0; index < count; index += 1) {
    const offset = index * 3;
    const angle = nextVisualRandom() * Math.PI * 2;
    const speed = 0.65 + nextVisualRandom() * 0.95;
    origins[offset] = Math.cos(angle) * 0.12;
    origins[offset + 1] = nextVisualRandom() * 0.12;
    origins[offset + 2] = Math.sin(angle) * 0.12;
    velocities[offset] = Math.cos(angle) * speed;
    velocities[offset + 1] = 1.15 + nextVisualRandom() * 0.9;
    velocities[offset + 2] = Math.sin(angle) * speed;
    new THREE.Color(palette[index % palette.length]).toArray(colors, offset);
  }
  positions.set(origins);
  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const material = new THREE.PointsMaterial({
    size: 0.14,
    vertexColors: true,
    transparent: true,
    opacity: 0.95,
    sizeAttenuation: true,
    depthWrite: false,
  });
  const confetti = new THREE.Points(geometry, material);
  confetti.position.set(center.x, PLAYER_SURFACE_Y + 0.04, center.z);
  boardGroup.add(confetti);

  lapEffects.push({
    ring,
    confetti,
    origins,
    velocities,
    startAt: performance.now(),
  });
}

// 推進光圈和彩點，結束後釋放這次特效的幾何與材質。
function updateLapEffects(now) {
  for (let index = lapEffects.length - 1; index >= 0; index -= 1) {
    const effect = lapEffects[index];
    const elapsed = Math.max(0, (now - effect.startAt) / 1000);
    const progress = THREE.MathUtils.clamp(elapsed * 1000 / LAP_EFFECT_DURATION, 0, 1);
    const position = effect.confetti.geometry.attributes.position;
    for (let particle = 0; particle < effect.origins.length / 3; particle += 1) {
      const offset = particle * 3;
      position.array[offset] = effect.origins[offset] + effect.velocities[offset] * elapsed;
      position.array[offset + 1] = effect.origins[offset + 1]
        + effect.velocities[offset + 1] * elapsed
        - 1.25 * elapsed * elapsed;
      position.array[offset + 2] = effect.origins[offset + 2] + effect.velocities[offset + 2] * elapsed;
    }
    position.needsUpdate = true;
    effect.confetti.material.opacity = (1 - progress) * 0.95;
    effect.ring.scale.setScalar(0.55 + progress * 1.75);
    effect.ring.material.opacity = (1 - progress) * 0.8;
    if (progress < 1) continue;

    boardGroup.remove(effect.ring, effect.confetti);
    effect.ring.geometry.dispose();
    effect.ring.material.dispose();
    effect.confetti.geometry.dispose();
    effect.confetti.material.dispose();
    lapEffects.splice(index, 1);
  }
}

// 回到起點時讓格面與近旁點光源一起閃亮，之後自動柔和熄滅。
function updateStartTileLight(now) {
  if (!startTileSurfaceMaterial || !startTileLight) return;
  const remaining = startTileLightUntil - now;
  if (remaining <= 0) {
    startTileSurfaceMaterial.emissiveIntensity = 0;
    startTileLight.intensity = 0;
    return;
  }
  const player = getCurrentPlayer();
  const stageIndex = Math.min(Math.max((player?.lapsCompleted || 1) - 1, 0), LAP_STAGES.length - 1);
  const stage = LAP_STAGES[stageIndex];
  const fade = THREE.MathUtils.clamp(remaining / LAP_EFFECT_DURATION, 0, 1);
  const pulse = (Math.sin(now * 0.018) + 1) * 0.5;
  startTileSurfaceMaterial.emissive.setHex(stage.lightColor);
  startTileSurfaceMaterial.emissiveIntensity = fade * (0.08 + pulse * 0.2);
  startTileLight.color.setHex(stage.lightColor);
  startTileLight.intensity = fade * (0.45 + pulse * 0.75);
}

// 記錄圈數並為本圈選擇「晴朗、微醺、晚霞」的天空色溫階段。
function completeLap(player) {
  player.lapsCompleted += 1;
  celebrateStartArrival(player, true);
}

// 任何實際進入起點格都會亮燈與擴散；只有順時針繞滿一圈才提升圈數階段。
function celebrateStartArrival(player, completedLap) {
  startTileLightUntil = performance.now() + LAP_EFFECT_DURATION;
  createLapCelebration();
  const stageIndex = Math.min(Math.max(player.lapsCompleted - 1, 0), LAP_STAGES.length - 1);
  const stage = LAP_STAGES[stageIndex];
  state.lapNoticeUntil = performance.now() + 2100;
  const message = completedLap
    ? `🏁 第 ${player.lapsCompleted} 圈：${stage.name}！`
    : `🏁 回到起點・第 ${Math.max(1, player.lapsCompleted)} 圈：${stage.name}！`;
  showToast(message, 2500);
}

// 清理上一局未播完的回圈慶祝特效。
function clearLapEffects() {
  lapEffects.forEach(({ ring, confetti }) => {
    boardGroup.remove(ring, confetti);
    ring.geometry.dispose();
    ring.material.dispose();
    confetti.geometry.dispose();
    confetti.material.dispose();
  });
  lapEffects = [];
  lapEffectSequence = 0;
  startTileLightUntil = 0;
  if (startTileSurfaceMaterial) {
    startTileSurfaceMaterial.emissive.setHex(0x000000);
    startTileSurfaceMaterial.emissiveIntensity = 0;
  }
  if (startTileLight) startTileLight.intensity = 0;
}

// 用 Canvas 將 1～6 點畫在平面貼圖上，骰子表面不再放凸起的圓點網格。
function createDiceFaceTexture(value) {
  const canvas = document.createElement("canvas");
  canvas.width = 256;
  canvas.height = 256;
  const context = canvas.getContext("2d");
  if (!context) throw new Error("瀏覽器無法建立骰子貼圖用的 Canvas 2D context。");

  context.fillStyle = "#fffdf7";
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.strokeStyle = "#e7e2d8";
  context.lineWidth = 5;
  context.strokeRect(3, 3, canvas.width - 6, canvas.height - 6);

  const layouts = {
    1: [[0, 0]],
    2: [[-1, -1], [1, 1]],
    3: [[-1, -1], [0, 0], [1, 1]],
    4: [[-1, -1], [1, -1], [-1, 1], [1, 1]],
    5: [[-1, -1], [1, -1], [0, 0], [-1, 1], [1, 1]],
    6: [[-1, -1], [1, -1], [-1, 0], [1, 0], [-1, 1], [1, 1]],
  };
  context.fillStyle = "#263d4b";
  layouts[value].forEach(([x, y]) => {
    context.beginPath();
    context.arc(128 + x * 58, 128 + y * 58, 20, 0, Math.PI * 2);
    context.fill();
  });

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy();
  return texture;
}

// 在中央平台上建立六面都是平面 Canvas 點數貼圖的骰子。
function createDice() {
  diceGroup = new THREE.Group();
  diceGroup.position.set(0, 0.7, 0);
  diceGroup.visible = false;
  const valuesByFace = [3, 4, 1, 6, 2, 5];
  const faceMaterials = valuesByFace.map((value) => new THREE.MeshStandardMaterial({
    map: createDiceFaceTexture(value),
    roughness: 0.36,
    metalness: 0,
  }));
  const cube = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.9), faceMaterials);
  cube.castShadow = true;
  diceGroup.add(cube);
  boardGroup.add(diceGroup);
}

// 讓中央骰子翻滾、彈跳，最後把本次步數對應的點數面朝上停住。
function animateDiceRoll(value) {
  const generation = state.generation;
  const faceNormals = {
    1: new THREE.Vector3(0, 1, 0),
    2: new THREE.Vector3(0, 0, 1),
    3: new THREE.Vector3(1, 0, 0),
    4: new THREE.Vector3(-1, 0, 0),
    5: new THREE.Vector3(0, 0, -1),
    6: new THREE.Vector3(0, -1, 0),
  };
  const startQuaternion = diceGroup.quaternion.clone();
  const targetQuaternion = new THREE.Quaternion().setFromUnitVectors(
    faceNormals[value],
    new THREE.Vector3(0, 1, 0),
  );
  const quarterTurn = Math.floor(Math.random() * 4) * Math.PI / 2;
  targetQuaternion.premultiply(
    new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0, 1, 0), quarterTurn),
  );
  const spinAxis = new THREE.Vector3(1, 0.35, 0.8).normalize();
  const startTime = performance.now();
  const duration = 1450;
  const baseHeight = 0.7;
  diceGroup.visible = true;

  return new Promise((resolve) => {
    const frame = (now) => {
      if (generation !== state.generation) {
        resolve();
        return;
      }
      const progress = Math.min((now - startTime) / duration, 1);
      const eased = progress * progress * (3 - 2 * progress);
      diceGroup.quaternion.copy(startQuaternion).slerp(targetQuaternion, eased);
      diceGroup.quaternion.multiply(
        new THREE.Quaternion().setFromAxisAngle(spinAxis, Math.PI * 6 * eased),
      );
      diceGroup.position.y = baseHeight
        + Math.abs(Math.sin(progress * Math.PI * 4)) * 0.34 * (1 - progress)
        + Math.sin(progress * Math.PI) * 0.18;

      if (progress < 1) {
        requestAnimationFrame(frame);
      } else {
        diceGroup.quaternion.copy(targetQuaternion);
        diceGroup.position.y = baseHeight;
        resolve();
      }
    };
    requestAnimationFrame(frame);
  });
}

// 取得輪到的玩家，並讓既有單一玩家動畫函式指向該玩家的雙層模型群組。
function getCurrentPlayer() {
  return state.players[state.currentPlayerIndex] || null;
}

function setActivePlayer(player) {
  playerRoot = player?.root || null;
  modelPivot = player?.modelPivot || null;
}

// 單人棋子每次都停在外圈格中心，不加入額外偏移。
function getPlayerPositionForRoute(index) {
  return route[index].clone();
}

// 每位玩家都是獨立的 playerRoot → modelPivot；外層不旋轉，只移至格位中心。
function createPlayer(player) {
  const root = new THREE.Group();
  root.name = `playerRoot-${player.id}`;
  root.rotation.y = 0;
  player.modelPivot.name = `modelPivot-${player.id}`;
  player.modelPivot.position.set(0, PLAYER_SURFACE_Y, 0);
  const nextRouteIndex = (player.positionIndex + 1) % route.length;
  player.modelPivot.rotation.y = ROUTE_FACE_YAWS[player.positionIndex]
    + getCharacterFacingOffset(player.character);
  root.add(player.modelPivot);
  player.root = root;
  scene.add(root);
  root.position.copy(getPlayerPositionForRoute(player.positionIndex, player));
  console.log("玩家棋子結構確認：", {
    player: player.name,
    character: player.character,
    rootChildCount: root.children.length,
    rootChildren: root.children.map((child) => child.name || child.type),
    position: root.position.toArray(),
    rootRotationY: root.rotation.y,
    nextRouteIndex,
  });
}

// 清除整局玩家根節點，並在無人使用後釋放每種角色原型資源。
function clearPlayers() {
  state.players.forEach((player) => {
    if (player.root) {
      scene.remove(player.root);
      player.root.clear();
    }
  });
  const geometries = new Set();
  const playerMaterials = new Set();
  playerModelPrototypes.forEach((prototype) => {
    prototype.traverse((object) => {
      if (!object.isMesh) return;
      geometries.add(object.geometry);
      const objectMaterials = Array.isArray(object.material) ? object.material : [object.material];
      objectMaterials.forEach((material) => playerMaterials.add(material));
    });
  });
  playerModelPrototypes.forEach((prototype) => prototype.clear());
  geometries.forEach((geometry) => geometry.dispose());
  playerMaterials.forEach((material) => material.dispose());
  playerModelPrototypes = new Map();
  state.players = [];
  playerRoot = null;
  modelPivot = null;
}

// 載入後的幾何與材質在本局作為原型共用；重開時由 clearPlayers 統一釋放。
function getPlayerModelPrototype(character) {
  return playerModelPrototypes.get(character);
}

async function ensurePlayerModelPrototype(character) {
  if (playerModelPrototypes.has(character)) return;
  const prototype = await loadAndFitCharacter(character);
  playerModelPrototypes.set(character, prototype);
}

// 以 +X 作為路線基準，讓角色偏移常數可校正兩種模型各自的正面方向。
function getMovementYaw(fromPosition, toPosition) {
  const deltaX = toPosition.x - fromPosition.x;
  const deltaZ = toPosition.z - fromPosition.z;
  return Math.atan2(-deltaZ, deltaX);
}

// 讀取 glTF 二進位 GLB 的節點、基本 PBR 材質和網格，不修改原有 lib/ 模組。
async function loadLocalGlb(path) {
  const response = await fetch(path, { cache: "no-store" });
  if (!response.ok) throw new Error(`無法讀取角色模型（HTTP ${response.status}）：${path}`);
  const buffer = await response.arrayBuffer();
  const view = new DataView(buffer);
  if (view.getUint32(0, true) !== 0x46546c67) throw new Error(`模型不是有效的 GLB 檔案：${path}`);

  const jsonLength = view.getUint32(12, true);
  const gltf = JSON.parse(new TextDecoder().decode(new Uint8Array(buffer, 20, jsonLength)));
  const binStart = 20 + jsonLength + 8;
  const nodeList = gltf.nodes || [];
  const meshList = gltf.meshes || [];
  const accessorList = gltf.accessors || [];
  const viewList = gltf.bufferViews || [];
  const model = new THREE.Group();
  const materialList = (gltf.materials || []).map((item) => {
    const factor = item.pbrMetallicRoughness?.baseColorFactor || [0.88, 0.83, 0.68, 1];
    return new THREE.MeshStandardMaterial({
      color: new THREE.Color(factor[0], factor[1], factor[2]),
      metalness: item.pbrMetallicRoughness?.metallicFactor || 0,
      roughness: item.pbrMetallicRoughness?.roughnessFactor ?? 0.8,
      side: item.doubleSided ? THREE.DoubleSide : THREE.FrontSide,
    });
  });

  // 從 GLB 的 accessor 取得零複製資料視圖，避免再複製大型角色網格。
  function accessorView(accessorIndex, expectedType) {
    const accessor = accessorList[accessorIndex];
    const bufferView = viewList[accessor.bufferView];
    const componentBytes = accessor.componentType === 5126 || accessor.componentType === 5125 ? 4 : 2;
    const offset = binStart + (bufferView.byteOffset || 0) + (accessor.byteOffset || 0);
    if (accessor.componentType === 5126 && expectedType === "float") {
      return new Float32Array(buffer, offset, accessor.count * 3);
    }
    if (accessor.componentType === 5123) {
      return new Uint16Array(buffer, offset, accessor.count);
    }
    if (accessor.componentType === 5125) {
      return new Uint32Array(buffer, offset, accessor.count);
    }
    throw new Error(`模型包含未支援的資料型態：${accessor.componentType}（${componentBytes} bytes）`);
  }

  // 把 glTF 節點的 TRS 或矩陣轉成 Three.js 使用的世界矩陣。
  function nodeLocalMatrix(node) {
    if (node.matrix) return new THREE.Matrix4().fromArray(node.matrix);
    const position = new THREE.Vector3(...(node.translation || [0, 0, 0]));
    const quaternion = new THREE.Quaternion(...(node.rotation || [0, 0, 0, 1]));
    const scale = new THREE.Vector3(...(node.scale || [1, 1, 1]));
    return new THREE.Matrix4().compose(position, quaternion, scale);
  }

  // 逐層尋訪場景節點，把每個網格放入場景並保留它原本的相對位置。
  function visitNode(index, parentMatrix, visited) {
    if (visited.has(index)) return;
    visited.add(index);
    const node = nodeList[index];
    if (!node) return;
    const worldMatrix = parentMatrix.clone().multiply(nodeLocalMatrix(node));

    if (node.mesh !== undefined) {
      const mesh = meshList[node.mesh];
      for (const primitive of mesh.primitives || []) {
        if (primitive.mode !== undefined && primitive.mode !== 4) continue;
        const geometry = new THREE.BufferGeometry();
        geometry.setAttribute(
          "position",
          new THREE.BufferAttribute(accessorView(primitive.attributes.POSITION, "float"), 3),
        );
        if (primitive.attributes.NORMAL !== undefined) {
          geometry.setAttribute(
            "normal",
            new THREE.BufferAttribute(accessorView(primitive.attributes.NORMAL, "float"), 3),
          );
        } else {
          geometry.computeVertexNormals();
        }
        if (primitive.indices !== undefined) {
          geometry.setIndex(new THREE.BufferAttribute(accessorView(primitive.indices, "index"), 1));
        }
        geometry.computeBoundingSphere();

        const material = materialList[primitive.material] || new THREE.MeshStandardMaterial({ color: 0xf1df9d, roughness: 0.82 });
        const part = new THREE.Mesh(geometry, material);
        part.matrix.copy(worldMatrix);
        part.matrixAutoUpdate = false;
        part.frustumCulled = true;
        part.castShadow = true;
        part.receiveShadow = true;
        model.add(part);
      }
    }

    for (const child of node.children || []) visitNode(child, worldMatrix, visited);
  }

  const activeScene = gltf.scenes?.[gltf.scene || 0];
  const sceneRootNodes = activeScene?.nodes || nodeList
    .map((_, index) => index)
    .filter((index) => !nodeList.some((node) => (node.children || []).includes(index)));
  // 大耳狗檔含 Sketchfab 與分離角色根，優先取完整網格；新版布丁狗只有 Sketchfab 根時則使用它。
  const sketchfabRoot = sceneRootNodes.find((index) => nodeList[index]?.name === "Sketchfab_model");
  const standaloneCharacterRoot = sceneRootNodes.find((index) => nodeList[index]?.mesh !== undefined);
  const selectedRoots = standaloneCharacterRoot === undefined
    ? (sketchfabRoot === undefined ? sceneRootNodes : [sketchfabRoot])
    : [standaloneCharacterRoot];
  const visited = new Set();
  selectedRoots.forEach((index) => visitNode(index, new THREE.Matrix4(), visited));
  if (model.children.length === 0) throw new Error(`模型沒有可顯示的三角網格：${path}`);
  return model;
}

// 先用兩次 Box3 把原點不在腳底的 GLB 校正，再將它放入可獨立旋轉的 modelPivot。
async function loadAndFitCharacter(kind) {
  const modelPath = MODEL_PATHS[kind];
  if (!modelPath) throw new Error(`不支援的角色代號：${kind}`);

  const rawModel = await loadLocalGlb(modelPath);
  rawModel.updateMatrixWorld(true);
  const box = new THREE.Box3().setFromObject(rawModel);
  const size = new THREE.Vector3();
  const center = new THREE.Vector3();
  box.getSize(size);
  box.getCenter(center);
  if (!Number.isFinite(size.y) || size.y <= 0
    || !center.toArray().every(Number.isFinite)) {
    throw new Error("角色模型包圍盒無效，無法自動置中或縮放。");
  }
  const scale = 1.2 / size.y;
  rawModel.scale.setScalar(scale);
  rawModel.updateMatrixWorld(true);

  const scaledBox = new THREE.Box3().setFromObject(rawModel);
  const scaledCenter = new THREE.Vector3();
  scaledBox.getCenter(scaledCenter);
  rawModel.position.x -= scaledCenter.x;
  rawModel.position.z -= scaledCenter.z;
  rawModel.position.y -= scaledBox.min.y;
  rawModel.updateMatrixWorld(true);

  const modelPivot = new THREE.Group();
  modelPivot.name = "modelPivot";
  modelPivot.add(rawModel);
  return modelPivot;
}

// 建立相機球面座標，並在畫面尺寸改變時重新調整投影和繪圖解析度。
function updateCamera() {
  const sinPhi = Math.sin(cameraOrbit.phi);
  camera.position.set(
    cameraTarget.x + cameraOrbit.radius * sinPhi * Math.sin(cameraOrbit.theta),
    cameraTarget.y + cameraOrbit.radius * Math.cos(cameraOrbit.phi),
    cameraTarget.z + cameraOrbit.radius * sinPhi * Math.cos(cameraOrbit.theta),
  );
  camera.lookAt(cameraTarget);
}

function resetCamera() {
  Object.assign(cameraOrbit, defaultCamera);
  updateCamera();
}

// 將場景背景、霧和兩種光源平滑轉成溫暖的夕陽色調。
function updateSunset(now) {
  const progress = sunsetStartedAt === null
    ? 0
    : THREE.MathUtils.clamp((now - sunsetStartedAt) / 3200, 0, 1);
  const eased = progress * progress * (3 - 2 * progress);
  const player = state.scene === "playing" ? getCurrentPlayer() : null;
  const starWarmth = player
    ? THREE.MathUtils.clamp(player.stars / WINNING_STARS, 0, 1) * 0.12
    : 0;
  const lapStageIndex = Math.min(Math.max((player?.lapsCompleted || 0) - 1, 0), LAP_STAGES.length - 1);
  const lapWarmth = player?.lapsCompleted ? LAP_STAGES[lapStageIndex].warmth : 0;
  const warmth = Math.max(starWarmth, lapWarmth, eased);
  scene.background.copy(DAY_BACKGROUND).lerp(SUNSET_BACKGROUND, warmth);
  scene.fog.color.copy(DAY_BACKGROUND).lerp(SUNSET_FOG_COLOR, warmth);
  sunLight.color.copy(DAY_SUN_COLOR).lerp(SUNSET_SUN_COLOR, warmth);
  sunLight.position.lerpVectors(DAY_SUN_POSITION, SUNSET_SUN_POSITION, warmth);
  sunLight.intensity = THREE.MathUtils.lerp(2.8, 3.25, warmth);
  hemisphereLight.color.copy(DAY_HEMISPHERE_COLOR).lerp(SUNSET_HEMISPHERE_COLOR, warmth);
  hemisphereLight.groundColor.copy(DAY_GROUND_COLOR).lerp(SUNSET_GROUND_COLOR, warmth);
  hemisphereLight.intensity = THREE.MathUtils.lerp(2.1, 2.4, warmth);
}

// 釋放上一局煙火的幾何與材質，避免重玩時粒子重複堆積。
function clearFireworks() {
  fireworks.forEach((firework) => {
    fireworksGroup.remove(firework.points);
    firework.points.geometry.dispose();
    firework.points.material.dispose();
  });
  fireworks = [];
}

const FIREWORK_PALETTE = [0xffd166, 0xff7f9f, 0xb58cff, 0x78e0d1, 0xffa64d, 0xf8f4dc];

// 建立一波由平台升空、再以多色粒子向四周散開的 3D 煙火。
function createFireworkWave(x, z, delay, colorOffset, startAt) {
  const count = 144;
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  const velocities = new Float32Array(count * 3);
  const targetHeight = 6.5 + Math.random() * 1.2;

  for (let index = 0; index < count; index += 1) {
    const offset = index * 3;
    positions[offset] = x;
    positions[offset + 1] = 0.45;
    positions[offset + 2] = z;
    const particleColor = new THREE.Color(
      FIREWORK_PALETTE[(index + colorOffset) % FIREWORK_PALETTE.length],
    );
    colors[offset] = particleColor.r;
    colors[offset + 1] = particleColor.g;
    colors[offset + 2] = particleColor.b;

    const angle = Math.random() * Math.PI * 2;
    const vertical = Math.random() * 2 - 1;
    const horizontal = Math.sqrt(1 - vertical * vertical);
    const speed = 2.1 + Math.random() * 2.8;
    velocities[offset] = Math.cos(angle) * horizontal * speed;
    velocities[offset + 1] = vertical * speed;
    velocities[offset + 2] = Math.sin(angle) * horizontal * speed;
  }

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const material = new THREE.PointsMaterial({
    size: 0.25,
    sizeAttenuation: true,
    vertexColors: true,
    transparent: true,
    opacity: 1,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
    toneMapped: false,
  });
  const points = new THREE.Points(geometry, material);
  points.frustumCulled = false;
  points.visible = false;
  fireworksGroup.add(points);
  fireworks.push({
    points,
    positions,
    velocities,
    x,
    z,
    delay,
    startAt,
    targetHeight,
    launchDuration: 560,
    explosionDuration: 1900,
  });
}

// 更新每波煙火的升空、爆開和淡出粒子座標。
function updateFireworks(now) {
  for (let index = fireworks.length - 1; index >= 0; index -= 1) {
    const firework = fireworks[index];
    const elapsed = now - firework.startAt - firework.delay;
    if (elapsed < 0) continue;

    firework.points.visible = true;
    const positionAttribute = firework.points.geometry.getAttribute("position");
    if (elapsed < firework.launchDuration) {
      const progress = elapsed / firework.launchDuration;
      for (let particle = 0; particle < firework.positions.length / 3; particle += 1) {
        const offset = particle * 3;
        const trail = (particle % 12) / 11;
        firework.positions[offset] = firework.x;
        firework.positions[offset + 1] = 0.45
          + (firework.targetHeight - 0.45) * progress * (0.72 + trail * 0.28);
        firework.positions[offset + 2] = firework.z;
      }
      firework.points.material.opacity = 0.7 + progress * 0.3;
    } else {
      const age = (elapsed - firework.launchDuration) / 1000;
      const fade = THREE.MathUtils.clamp(1 - age * 1000 / firework.explosionDuration, 0, 1);
      for (let particle = 0; particle < firework.positions.length / 3; particle += 1) {
        const offset = particle * 3;
        firework.positions[offset] = firework.x + firework.velocities[offset] * age;
        firework.positions[offset + 1] = firework.targetHeight
          + firework.velocities[offset + 1] * age - 1.15 * age * age;
        firework.positions[offset + 2] = firework.z + firework.velocities[offset + 2] * age;
      }
      firework.points.material.opacity = fade;
      if (fade <= 0) {
        fireworksGroup.remove(firework.points);
        firework.points.geometry.dispose();
        firework.points.material.dispose();
        fireworks.splice(index, 1);
        continue;
      }
    }
    positionAttribute.needsUpdate = true;
    firework.points.geometry.computeBoundingSphere();
  }
}

// 以短間隔連續發射八波煙火，並讓每波都包含不同色彩的粒子。
function launchFireworks() {
  clearFireworks();
  const startAt = performance.now();
  const bursts = [
    { x: -3.1, z: -0.5, delay: 0, colorOffset: 0 },
    { x: 2.8, z: -2.0, delay: 260, colorOffset: 1 },
    { x: 0.1, z: 2.0, delay: 520, colorOffset: 2 },
    { x: 3.0, z: 1.4, delay: 780, colorOffset: 3 },
    { x: -2.5, z: 2.4, delay: 1040, colorOffset: 4 },
    { x: 1.7, z: -3.0, delay: 1300, colorOffset: 5 },
    { x: -1.0, z: 0.8, delay: 1560, colorOffset: 2 },
    { x: 3.2, z: -0.1, delay: 1820, colorOffset: 4 },
    { x: -3.0, z: -2.7, delay: 2080, colorOffset: 1 },
  ];
  bursts.forEach((burst) => createFireworkWave(
    burst.x,
    burst.z,
    burst.delay,
    burst.colorOffset,
    startAt,
  ));
}

// 重玩時恢復白天光色、清掉煙火，並移除結局的暖色介面狀態。
function resetSunsetAndFireworks() {
  sunsetStartedAt = null;
  state.lapNoticeUntil = 0;
  scene.background.copy(DAY_BACKGROUND);
  scene.fog.color.copy(DAY_BACKGROUND);
  sunLight.color.copy(DAY_SUN_COLOR);
  sunLight.position.copy(DAY_SUN_POSITION);
  sunLight.intensity = 2.8;
  hemisphereLight.color.copy(DAY_HEMISPHERE_COLOR);
  hemisphereLight.groundColor.copy(DAY_GROUND_COLOR);
  hemisphereLight.intensity = 2.1;
  clearLapEffects();
  clearFireworks();
  ui.game.classList.remove("is-sunset");
}

function resizeRenderer() {
  const width = window.innerWidth;
  const height = window.innerHeight;
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.75));
  renderer.setSize(width, height);
  camera.aspect = width / height;
  const aspect = width / height;
  camera.fov = aspect < 1.3
    ? THREE.MathUtils.lerp(68, 36, THREE.MathUtils.clamp((aspect - 0.45) / 0.85, 0, 1))
    : 36;
  camera.updateProjectionMatrix();
  updateCamera();
}

// 每一影格更新問答星星、夕陽和煙火，再繪製 Three.js 畫面。
function animate() {
  const now = performance.now();
  updateSunset(now);
  updateFireworks(now);
  updateLapEffects(now);
  updateStartTileLight(now);
  updateEnvironmentDecorations(now);
  updateCurrentTileAura(now);
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

// 自製簡單滑鼠／觸控鏡頭控制：拖曳旋轉、滾輪縮放，避免額外依賴 OrbitControls。
let dragPointer = null;
ui.canvas.addEventListener("pointerdown", (event) => {
  dragPointer = { id: event.pointerId, x: event.clientX, y: event.clientY };
  ui.canvas.setPointerCapture(event.pointerId);
});
ui.canvas.addEventListener("pointermove", (event) => {
  if (!dragPointer || dragPointer.id !== event.pointerId) return;
  const dx = event.clientX - dragPointer.x;
  const dy = event.clientY - dragPointer.y;
  dragPointer.x = event.clientX;
  dragPointer.y = event.clientY;
  cameraOrbit.theta -= dx * 0.006;
  cameraOrbit.phi = THREE.MathUtils.clamp(cameraOrbit.phi + dy * 0.0045, 0.48, 1.27);
  updateCamera();
});
ui.canvas.addEventListener("pointerup", (event) => {
  if (dragPointer?.id === event.pointerId) dragPointer = null;
});
ui.canvas.addEventListener("pointercancel", () => { dragPointer = null; });
ui.canvas.addEventListener("wheel", (event) => {
  event.preventDefault();
  cameraOrbit.radius = THREE.MathUtils.clamp(cameraOrbit.radius + event.deltaY * 0.008, 13, 30);
  updateCamera();
}, { passive: false });

// 解析 CSV 的逗號、雙引號和換行，確保題幹或選項含逗號也不會切錯欄位。
// 啟動時驗證內嵌題庫，避免缺題、重複 ID 或出現第二道階段配對題。
function loadQuestions() {
  const ids = new Set();
  const matchingCount = QUESTION_BANK.filter((question) => question.type === "matching").length;
  const invalid = QUESTION_BANK.some((question) => {
    const invalidQuestion = !question.id
      || ids.has(String(question.id))
      || !question.question
      || !["choice", "scenario", "matching"].includes(question.type)
      || !question.category
      || !Array.isArray(question.options)
      || question.options.length !== 4
      || question.options.some((option) => !option)
      || !["A", "B", "C", "D"].includes(question.answer)
      || !question.hint
      || !question.explanation
      || /根據簡報中/.test(question.question);
    ids.add(String(question.id));
    return invalidQuestion;
  });
  if (QUESTION_BANK.length !== 15 || matchingCount !== 1 || invalid) {
    throw new Error("ADDIE 題庫需包含 15 道有效題目、唯一配對題及完整提示與解析。");
  }
  state.questions = QUESTION_BANK.map((question) => ({
    ...question,
    options: [...question.options],
  }));
}

// 顯示短暫的擲骰、機會格或鼓勵文字，新的訊息會取代上一則。
function showToast(message, duration = 1800) {
  window.clearTimeout(state.toastTimer);
  ui.toast.textContent = message;
  ui.toast.classList.add("is-visible");
  state.toastTimer = window.setTimeout(() => ui.toast.classList.remove("is-visible"), duration);
}

// 重要獎勵／命運事件同時顯示提示卡與上方浮動提示，讓變動原因和數量都清楚可見。
function showEventNotice(title, message, duration = 2400) {
  window.clearTimeout(state.eventNoticeTimer);
  ui.eventNoticeTitle.textContent = title;
  ui.eventNoticeText.textContent = message;
  ui.eventNotice.classList.add("is-visible");
  showToast(`${title}：${message}`, duration);
  state.eventNoticeTimer = window.setTimeout(
    () => ui.eventNotice.classList.remove("is-visible"),
    duration,
  );
}

// 將星星變化短暫顯示在棋子上方，不遮住選項或整個棋盤。
function showScoreFloat(message, tone) {
  const player = getCurrentPlayer();
  if (player?.root) {
    player.root.updateMatrixWorld(true);
    camera.updateMatrixWorld(true);
    const anchor = player.root.position.clone();
    anchor.y += 1.55;
    anchor.project(camera);
    const screenX = (anchor.x * 0.5 + 0.5) * window.innerWidth;
    const screenY = (-anchor.y * 0.5 + 0.5) * window.innerHeight;
    ui.scoreFloat.style.left = `${Math.max(32, Math.min(window.innerWidth - 32, screenX))}px`;
    ui.scoreFloat.style.top = `${Math.max(48, Math.min(window.innerHeight - 64, screenY))}px`;
  }
  window.clearTimeout(state.scoreFloatTimer);
  ui.scoreFloat.className = `score-float score-float-${tone}`;
  ui.scoreFloat.textContent = message;
  void ui.scoreFloat.offsetWidth;
  ui.scoreFloat.classList.add("is-visible");
  state.scoreFloatTimer = window.setTimeout(
    () => ui.scoreFloat.classList.remove("is-visible"),
    1250,
  );
}

// 使用 WAV 音檔播放答題結果；瀏覽器封鎖音檔時改用 Web Audio 音調備援。
function playTone(kind) {
  try {
    const AudioContextClass = window.AudioContext || window.webkitAudioContext;
    if (!AudioContextClass) return;
    audioContext ||= new AudioContextClass();
    if (audioContext.state === "suspended") audioContext.resume();
    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();
    const now = audioContext.currentTime;
    oscillator.type = "sine";
    oscillator.frequency.setValueAtTime(kind === "dice" ? 350 : kind === "correct" ? 660 : 210, now);
    if (kind === "correct") oscillator.frequency.exponentialRampToValueAtTime(990, now + 0.16);
    if (kind === "wrong") oscillator.frequency.exponentialRampToValueAtTime(125, now + 0.2);
    gain.gain.setValueAtTime(0.0001, now);
    gain.gain.exponentialRampToValueAtTime(0.11, now + 0.025);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + (kind === "dice" ? 0.15 : 0.28));
    oscillator.connect(gain);
    gain.connect(audioContext.destination);
    oscillator.start(now);
    oscillator.stop(now + (kind === "dice" ? 0.16 : 0.3));
  } catch (error) {
    console.warn("Web Audio 備援音效無法播放：", error);
  }
}

function playAnswerSound(kind) {
  const audio = new Audio(SOUND_PATHS[kind]);
  audio.volume = 0.55;
  audio.play().catch(() => playTone(kind));
}

// 只從尚未作答的題目抽題；題庫耗盡後回傳 null，不會重複洗牌出題。
function drawQuestion() {
  const available = state.questions.filter(
    (question) => !state.answeredQuestionIds.has(String(question.id)),
  );
  if (!available.length) return null;
  return available[Math.floor(Math.random() * available.length)];
}

// 保留題庫原始答案，同時打散每次作答的選項順序，避免固定答案位置形成猜題線索。
function createQuestionAttempt(question) {
  const letters = ["A", "B", "C", "D"];
  const correctOption = question.options[letters.indexOf(question.answer)];
  const options = [...question.options];
  for (let index = options.length - 1; index > 0; index -= 1) {
    const swapIndex = Math.floor(Math.random() * (index + 1));
    [options[index], options[swapIndex]] = [options[swapIndex], options[index]];
  }
  return {
    ...question,
    options,
    answer: letters[options.indexOf(correctOption)],
  };
}

function getQuestionOption(question, letter) {
  return question.options[["A", "B", "C", "D"].indexOf(letter)] || "";
}

// 選擇、情境與唯一配對題都透過相同的單選介面作答，不會隨機變換題型。
function renderQuestion() {
  const player = getCurrentPlayer();
  const bankQuestion = drawQuestion();
  if (!bankQuestion) {
    showToast("題庫已完成，這格直接放行，請繼續前進。", 2200);
    return false;
  }
  const question = createQuestionAttempt(bankQuestion);
  state.currentQuestion = question;
  state.answerOpen = true;
  state.challengeOpen = false;
  const typeLabel = question.type === "matching"
    ? "配對題"
    : question.type === "scenario"
      ? "情境題"
      : "選擇題";
  ui.questionLabel.textContent = question.type === "matching" ? "ADDIE 階段配對" : "ADDIE 問答";
  ui.questionCount.textContent = `${typeLabel} · ${question.category} · 答對 +2 顆星`;
  ui.questionText.textContent = question.question;
  ui.hintMessage.textContent = "";
  ui.answerFeedback.textContent = "";
  ui.optionList.replaceChildren();
  ui.optionList.classList.remove("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.hintButton.classList.remove("hidden");

  ["A", "B", "C", "D"].forEach((letter) => {
    const option = document.createElement("button");
    option.type = "button";
    option.className = "option-button";
    option.dataset.answer = letter;
    option.textContent = `${letter}. ${getQuestionOption(question, letter)}`;
    option.addEventListener("click", () => answerQuestion(letter, option));
    ui.optionList.append(option);
  });

  ui.hintButton.disabled = player.hintCount <= 0;
  ui.questionPanel.classList.remove("hidden");
  ui.diceButton.classList.add("hidden");
  updateHud();
  return true;
}

// 保留原本提示按鈕，每位玩家有自己的提示次數；道具卡可另外提供額外提示。
function showHint() {
  const player = getCurrentPlayer();
  if (!state.answerOpen || !state.currentQuestion || !player) return;
  if (player.hintCount <= 0) {
    ui.hintMessage.textContent = "提示次數已用完，可以使用道具欄中的提示卡。";
    return;
  }
  player.hintCount -= 1;
  updateHud();
  ui.hintMessage.textContent = `提示小幫手：${state.currentQuestion.hint}`;
  ui.hintMessage.classList.remove("pop");
  void ui.hintMessage.offsetWidth;
  ui.hintMessage.classList.add("pop");
  ui.hintButton.disabled = player.hintCount <= 0;
}

// 題目答對增加兩顆星，答題後顯示正解與題目線索/簡要說明。
function answerQuestion(letter, selectedButton) {
  const player = getCurrentPlayer();
  if (!state.answerOpen || !state.currentQuestion || !player) return;
  state.answerOpen = false;
  const question = state.currentQuestion;
  const isCorrect = letter === question.answer;
  const correctAnswer = getQuestionOption(question, question.answer);
  const correctOption = ui.optionList.querySelector(`[data-answer="${question.answer}"]`);
  ui.optionList.querySelectorAll("button").forEach((button) => { button.disabled = true; });
  correctOption?.classList.add("is-correct");

  if (isCorrect) {
    player.correctCount += 1;
    player.stars += 2;
    showScoreFloat("+2 ⭐", "gain");
    selectedButton.classList.add("is-correct");
    ui.answerFeedback.textContent =
      `答對！+2 顆星。正解：${correctAnswer}。解析：${question.explanation}`;
    ui.answerFeedback.style.color = "#287a4a";
    playAnswerSound("correct");
    showToast(`✨ ${player.name} 答對，獲得 2 顆星！`);
  } else {
    selectedButton.classList.add("is-wrong");
    ui.answerFeedback.textContent =
      `答錯了。正解：${correctAnswer}。解析：${question.explanation}`;
    ui.answerFeedback.style.color = "#a34f45";
    playAnswerSound("wrong");
    showToast("💭 看看正解與說明，再帶著線索繼續前進。");
  }

  state.answeredQuestionIds.add(String(question.id));
  updateHud();
  if (isCorrect && checkStarVictory(player)) return;
  state.answerTimer = window.setTimeout(closeQuestion, 1700);
}

// 判斷道具能否在目前狀態使用，並把不可用原因留在卡片上讓玩家辨識。
function canUseInventoryItem(itemType, player) {
  if (!player || state.scene !== "playing") return false;
  if (state.isMoving && !state.answerOpen && !state.challengeOpen) return false;
  if (itemType === "hint") {
    return Boolean(state.currentQuestion && (state.answerOpen || state.challengeOpen));
  }
  if (itemType === "eliminate") {
    return Boolean(
      state.answerOpen
      && state.currentQuestion
      && ui.optionList.querySelector(".option-button[data-answer]:not([disabled])"),
    );
  }
  return false;
}

// 更新星星、答對數、回合、位置和每張帶有用途說明的道具卡。
function updateHud() {
  const player = getCurrentPlayer();
  if (!player) return;
  ui.score.textContent = String(player.stars);
  ui.correct.textContent = String(player.correctCount);
  ui.turn.textContent = String(state.turnCount);
  ui.position.textContent = `${player.positionIndex + 1} / ${route.length}`;
  updateCurrentTileAura(performance.now());

  ui.inventoryTitle.textContent = "🎒 道具欄";
  ui.inventoryList.replaceChildren();
  ITEM_ORDER.forEach((itemType) => {
    const item = ITEM_DEFINITIONS[itemType];
    const count = player.inventory.filter((ownedItem) => ownedItem === itemType).length;
    const isActionCard = itemType !== "protection";
    const card = document.createElement(isActionCard ? "button" : "div");
    card.className = `inventory-card inventory-card-${itemType} ${count > 0 ? "has-items" : "is-empty"}`;
    if (isActionCard) {
      card.type = "button";
      card.dataset.itemType = itemType;
      card.disabled = count === 0 || !canUseInventoryItem(itemType, player);
      card.title = count === 0
        ? "尚未持有此道具。"
        : card.disabled
          ? item.timing
          : `點擊使用：${item.usage}`;
    } else {
      card.title = count > 0 ? item.usage : "尚未持有此道具。";
    }

    const badge = document.createElement("span");
    badge.className = `inventory-badge inventory-badge-${itemType}`;
    badge.textContent = `【${item.badge}】`;
    const icon = document.createElement("span");
    icon.className = "inventory-icon";
    icon.setAttribute("aria-hidden", "true");
    icon.textContent = item.emoji;
    const name = document.createElement("strong");
    name.className = "inventory-name";
    name.textContent = item.label;
    const heading = document.createElement("span");
    heading.className = "inventory-heading";
    heading.append(badge, icon, name);
    const quantity = document.createElement("strong");
    quantity.className = "inventory-count";
    quantity.textContent = `x${count}`;
    card.append(heading, quantity);

    if (count > 0) {
      const usage = document.createElement("small");
      usage.className = "inventory-usage";
      usage.textContent = item.usage;
      card.append(usage);
    }
    card.setAttribute(
      "aria-label",
      `【${item.badge}】${item.label} x${count}${count > 0 ? `。${item.usage}` : "。尚未持有，獲得後會顯示用法。"}`,
    );
    if (isActionCard) card.addEventListener("click", () => useItem(itemType));
    ui.inventoryList.append(card);
  });
  ui.inventoryNote.textContent =
    "提示／消去卡在適用時機點擊；保護卡遇負面命運時自動抵銷。";
  ui.hintButton.disabled = !state.answerOpen || player.hintCount <= 0;
}

// 任務站或問答格顯示排序/配對互動，依挑戰來源發放對應星星。
function openTaskChallenge(mode, reward = 3) {
  state.answerOpen = false;
  state.challengeOpen = true;
  state.pendingChallenge = { mode, reward };
  ui.questionLabel.textContent = state.currentQuestion ? "ADDIE 問答" : "ADDIE 任務站";
  ui.questionCount.textContent = state.currentQuestion
    ? "題庫配對題 · 答對 +2 顆星"
    : "完成任務可得 3 顆星";
  ui.questionText.textContent = mode === "order"
    ? "請將 ADDIE 五個階段依正確流程排序。"
    : "請配對 ADDIE 英文階段與繁體中文名稱。";
  ui.optionList.replaceChildren();
  ui.optionList.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.challengeArea.classList.remove("hidden");
  ui.hintButton.classList.add("hidden");
  ui.hintMessage.textContent = "";
  ui.answerFeedback.textContent = "";

  if (mode === "order") {
    ADDIE_STAGES.forEach((stage, index) => {
      const row = document.createElement("label");
      row.className = "challenge-row";
      const text = document.createElement("span");
      text.textContent = stage;
      const select = document.createElement("select");
      select.dataset.orderIndex = String(index);
      select.setAttribute("aria-label", `${stage}的排序位置`);
      select.append(new Option("選擇順序", ""));
      for (let value = 1; value <= ADDIE_STAGES.length; value += 1) {
        select.append(new Option(`第 ${value} 階段`, String(value)));
      }
      row.append(text, select);
      ui.challengeArea.append(row);
    });
  } else {
    const chineseTerms = ["分析", "設計", "發展", "實施", "評鑑"];
    ["Analyze", "Design", "Develop", "Implement", "Evaluate"].forEach((term, index) => {
      const row = document.createElement("label");
      row.className = "challenge-row";
      const text = document.createElement("span");
      text.textContent = term;
      const select = document.createElement("select");
      select.dataset.matchIndex = String(index);
      select.setAttribute("aria-label", `${term}的中文配對`);
      select.append(new Option("選擇中文", ""));
      chineseTerms.forEach((chinese) => select.append(new Option(chinese, chinese)));
      row.append(text, select);
      ui.challengeArea.append(row);
    });
  }

  const submit = document.createElement("button");
  submit.id = "challenge-submit";
  submit.type = "button";
  submit.className = "button button-primary";
  submit.textContent = "確認答案";
  submit.addEventListener("click", submitTaskChallenge);
  ui.challengeArea.append(submit);
  ui.questionPanel.classList.remove("hidden");
  ui.diceButton.classList.add("hidden");
  updateHud();
}

// 驗證排序或配對答案；達到星星門檻時立即進入夕陽煙火結局。
function submitTaskChallenge() {
  const challenge = state.pendingChallenge;
  const player = getCurrentPlayer();
  if (!state.challengeOpen || !challenge || !player) return;
  const isCorrect = challenge.mode === "order"
    ? [...ui.challengeArea.querySelectorAll("[data-order-index]")]
      .every((select, index) => Number(select.value) === index + 1)
    : [...ui.challengeArea.querySelectorAll("[data-match-index]")]
      .every((select, index) => select.value === ["分析", "設計", "發展", "實施", "評鑑"][index]);

  if (!isCorrect) {
    ui.answerFeedback.textContent = challenge.mode === "order"
      ? "再檢查一次流程：Analyze → Design → Develop → Implement → Evaluate。"
      : "配對有誤，請記得 A 分析、D 設計、D 發展、I 實施、E 評鑑。";
    ui.answerFeedback.style.color = "#a34f45";
    playAnswerSound("wrong");
    ui.challengeArea.querySelectorAll("select").forEach((select) => { select.value = ""; });
    return;
  }

  state.challengeOpen = false;
  player.stars += challenge.reward;
  showScoreFloat(`+${challenge.reward} ⭐`, "gain");
  ui.answerFeedback.textContent = `挑戰完成！+${challenge.reward} 顆星，做得很好！`;
  ui.answerFeedback.style.color = "#287a4a";
  playAnswerSound("correct");
  updateHud();
  if (checkStarVictory(player)) return;
  state.answerTimer = window.setTimeout(closeChallenge, 1700);
}

function closeChallenge() {
  state.answerTimer = 0;
  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.hintButton.classList.remove("hidden");
  state.challengeOpen = false;
  state.pendingChallenge = null;
  if (state.currentQuestion) {
    state.answeredQuestionIds.add(String(state.currentQuestion.id));
    state.currentQuestion = null;
  }
  finishCurrentTurn();
}

// 提示卡和消去卡在答題期間手動使用；保護卡只會在負面命運時自動消耗。
function useItem(itemType) {
  const player = getCurrentPlayer();
  if (!player || state.scene !== "playing") return;
  const itemIndex = player.inventory.indexOf(itemType);
  if (itemIndex < 0) return;

  if (itemType === "protection") {
    showToast("保護卡會在抽到扣星或倒退時自動生效。");
    return;
  }
  if (!canUseInventoryItem(itemType, player)) {
    showToast(itemType === "hint"
      ? "提示卡要在題目出現時使用。"
      : "消去卡只能在選擇題或情境題作答時使用。");
    return;
  }

  if (itemType === "hint") {
    player.inventory.splice(itemIndex, 1);
    ui.hintMessage.textContent = `提示卡：${state.currentQuestion.hint}`;
  } else if (itemType === "eliminate") {
    const wrongOptions = [...ui.optionList.querySelectorAll(".option-button")]
      .filter((button) => button.dataset.answer !== state.currentQuestion.answer);
    if (!wrongOptions.length) {
      showToast("目前沒有可消去的錯誤選項。");
      return;
    }
    wrongOptions[Math.floor(Math.random() * wrongOptions.length)].remove();
    player.inventory.splice(itemIndex, 1);
    ui.hintMessage.textContent = "消去卡已移除一個錯誤選項。";
  }
  updateHud();
}

function checkStarVictory(player) {
  if (player.stars < WINNING_STARS) return false;
  player.title = "ADDIE 小達人";
  finishGame(player);
  return true;
}

const FATE_EVENTS = [
  { type: "stars", value: 1, negative: false, text: "命運眷顧：獲得 1 顆星！" },
  { type: "stars", value: 2, negative: false, text: "好運降臨：獲得 2 顆星！" },
  { type: "move", value: 1, negative: false, text: "順風前進：前進 1 格！" },
  { type: "move", value: 2, negative: false, text: "一路順風：前進 2 格！" },
  { type: "move", value: -1, negative: true, text: "踩到泥濘：倒退 1 格。" },
  { type: "move", value: -2, negative: true, text: "迷路了：倒退 2 格。" },
  { type: "stars", value: -1, negative: true, text: "星星滑走了：失去 1 顆星。" },
];

// 命運卡只執行星星或位移；倒退不觸發落點格，前進只處理最終落點。
async function resolveFate(player, allowChain) {
  const event = FATE_EVENTS[Math.floor(Math.random() * FATE_EVENTS.length)];
  const protectionIndex = player.inventory.indexOf("protection");
  if (event.negative && protectionIndex >= 0) {
    player.inventory.splice(protectionIndex, 1);
    updateHud();
    const protectionMessage = event.type === "stars"
      ? "本次扣除星星已取消，保護卡已消耗。"
      : `本次負面事件已取消：${event.text}（保護卡已消耗）。`;
    showEventNotice("保護卡抵銷！", protectionMessage);
    showScoreFloat("保護卡已抵銷", "shield");
    return false;
  }
  if (event.type === "stars") {
    player.stars = Math.max(0, player.stars + event.value);
    updateHud();
    if (event.value > 0) {
      showEventNotice("獲得星星", `命運卡：+${event.value} 顆星星`);
      showScoreFloat(`+${event.value} ⭐`, "gain");
    } else {
      showEventNotice("扣除星星", `命運卡：-${Math.abs(event.value)} 顆星星（星星最低為 0）`);
      showScoreFloat(`-${Math.abs(event.value)} ⭐`, "loss");
    }
    if (event.value > 0 && checkStarVictory(player)) return true;
  } else if (event.type === "move") {
    showToast(`🎴 ${event.text}`, 1800);
    for (let step = 0; step < Math.abs(event.value); step += 1) {
      await movePlayerOneStep(player, Math.sign(event.value));
    }
    if (event.value < 0) {
      showToast(`已退回第 ${player.positionIndex + 1} 格，請再擲骰。`, 2200);
      return true;
    }
    if (allowChain && state.scene === "playing") return handleCurrentTile(player, false);
  }
  return false;
}

// 最終落點觸發獎勵、問答、任務、機會或命運事件。
async function handleCurrentTile(player, allowChain = true) {
  const tile = TILE_BY_INDEX.get(player.positionIndex);
  if (tile.type === "question") return renderQuestion();
  if (tile.type === "reward") {
    player.stars += 2;
    updateHud();
    showEventNotice("獎勵格", "加兩顆星星（+2 ⭐）");
    showScoreFloat("+2 ⭐", "gain");
    return checkStarVictory(player);
  }
  if (tile.type === "chance") {
    const itemTypes = Object.keys(ITEM_DEFINITIONS);
    const itemType = itemTypes[Math.floor(Math.random() * itemTypes.length)];
    player.inventory.push(itemType);
    updateHud();
    showToast(`🎁 機會卡：獲得${ITEM_DEFINITIONS[itemType].label}，已放入道具欄！`, 2200);
    return false;
  }
  if (tile.type === "fate") return resolveFate(player, allowChain);
  if (tile.type === "task") {
    openTaskChallenge(Math.random() < 0.5 ? "order" : "matching");
    return true;
  }
  return false;
}

// 玩家棋子逐格平滑跳動與轉向；每人的 root/pivot 都是獨立的。
function animatePlayerTo(player, target, destinationIndex, duration = 390) {
  const generation = state.generation;
  return new Promise((resolve) => {
    const start = player.root.position.clone();
    const moveYaw = ROUTE_FACE_YAWS[destinationIndex] ?? getMovementYaw(start, target);
    const targetYaw = moveYaw + getCharacterFacingOffset(player.character);
    const startYaw = player.modelPivot.rotation.y;
    const yawDelta = Math.atan2(
      Math.sin(targetYaw - startYaw),
      Math.cos(targetYaw - startYaw),
    );

    const begin = performance.now();
    const moveFrame = (now) => {
      if (generation !== state.generation) {
        resolve();
        return;
      }
      const progress = Math.min((now - begin) / duration, 1);
      const eased = progress * progress * (3 - 2 * progress);
      player.root.position.lerpVectors(start, target, eased);
      player.root.position.y = Math.sin(progress * Math.PI) * 0.16;
      player.modelPivot.rotation.y = startYaw + yawDelta * eased;
      if (progress < 1) {
        walkAnimationId = requestAnimationFrame(moveFrame);
      } else {
        player.root.position.copy(target);
        player.modelPivot.rotation.y = targetYaw;
        resolve();
      }
    };
    walkAnimationId = requestAnimationFrame(moveFrame);
  });
}

// 平滑前進或後退一格，棋子停在格子的正中心。
async function movePlayerOneStep(player, direction = 1) {
  const previousIndex = player.positionIndex;
  player.positionIndex = (player.positionIndex + direction + route.length) % route.length;
  if (previousIndex !== 0 && player.positionIndex === 0) {
    if (direction > 0 && previousIndex === route.length - 1) completeLap(player);
    else celebrateStartArrival(player, false);
  }
  await animatePlayerTo(
    player,
    getPlayerPositionForRoute(player.positionIndex, player),
    player.positionIndex,
  );
  updateHud();
}

// 每次移動或互動完成後開始下一個單人回合，不插入額外擲骰。
function finishCurrentTurn() {
  if (state.scene !== "playing" || state.answerOpen || state.challengeOpen) return;
  state.turnCount += 1;
  updateHud();
  ui.diceButton.classList.remove("hidden");
  ui.diceButton.disabled = false;
  if (!ui.eventNotice.classList.contains("is-visible") && performance.now() >= state.lapNoticeUntil) {
    showToast(`第 ${state.turnCount} 回合，請擲骰！`);
  }
}

// 答題後關閉題目卡，並開始下一個單人回合。
function closeQuestion() {
  state.answerTimer = 0;
  ui.questionPanel.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.hintButton.classList.remove("hidden");
  state.currentQuestion = null;
  finishCurrentTurn();
}

// 先播放中央立體骰子的擲骰動畫，動畫停定後才讓角色沿外圈移動。
async function rollDice() {
  const player = getCurrentPlayer();
  if (state.scene !== "playing" || state.isMoving || state.answerOpen || state.challengeOpen || !player) return;
  const generation = state.generation;
  setActivePlayer(player);
  state.isMoving = true;
  ui.diceButton.disabled = true;
  const steps = 1 + Math.floor(Math.random() * 3);
  playTone("dice");
  showToast("🎲 中央骰子正在翻滾……");
  await animateDiceRoll(steps);
  if (generation !== state.generation) return;
  showToast(`🎲 骰子停在 ${steps} 點，${player.name} 開始移動！`);

  for (let step = 0; step < steps; step += 1) {
    await movePlayerOneStep(player);
    if (generation !== state.generation || state.scene !== "playing") break;
    if (step < steps - 1) await new Promise((resolve) => window.setTimeout(resolve, 110));
  }
  if (generation !== state.generation) return;
  if (state.scene === "playing") await handleCurrentTile(player, true);
  state.isMoving = false;
  if (state.scene === "playing" && !state.answerOpen && !state.challengeOpen) finishCurrentTurn();
}

// 達到十五顆星時立即顯示稱號與加強煙火結局。
function finishGame(player) {
  if (state.scene === "end") return;
  state.scene = "end";
  state.isMoving = false;
  state.answerOpen = false;
  state.challengeOpen = false;
  player.title = "ADDIE 小達人";
  ui.hud.classList.add("hidden");
  ui.inventoryPanel.classList.add("hidden");
  ui.ruleCard.classList.add("hidden");
  ui.diceButton.classList.add("hidden");
  ui.questionPanel.classList.add("hidden");
  ui.resultIcon.textContent = "🏆";
  ui.endTitle.textContent = "你是 ADDIE 小達人！";
  ui.endSummary.textContent =
    `你獲得 ${player.stars} 顆星、答對 ${player.correctCount} 題，並獲得「ADDIE 小達人」稱號。`;
  ui.awardCard.classList.remove("hidden");
  ui.game.classList.add("is-sunset");
  ui.endScreen.classList.remove("hidden");
  sunsetStartedAt = performance.now();
  launchFireworks();
}

// 單人模式只根據選擇的角色載入一個 GLB 模型。
async function startGame() {
  if (startingGame) return;
  const character = ui.characterSelect.value;
  startingGame = true;
  window.clearTimeout(state.answerTimer);
  state.answerTimer = 0;
  window.clearTimeout(state.scoreFloatTimer);
  ui.scoreFloat.classList.remove("is-visible");
  const previousScene = state.scene;
  state.generation += 1;
  const generation = state.generation;
  state.scene = "loading";
  console.log("本局單人角色設定:", {
    name: "玩家",
    character,
    modelPath: MODEL_PATHS[character],
  });
  clearPlayers();
  ui.startButton.disabled = true;
  ui.playAgainButton.disabled = true;
  ui.restartButton.disabled = true;
  ui.diceButton.disabled = true;
  ui.characterSelect.disabled = true;
  ui.startNote.textContent = "正在載入本局使用的 GLB 角色模型，請稍候……";
  diceGroup.visible = false;
  diceGroup.position.y = 0.7;
  diceGroup.quaternion.identity();

  try {
    await ensurePlayerModelPrototype(character);
  } catch (error) {
    console.error("載入玩家角色模型失敗：", error);
    if (generation !== state.generation) return;
    clearPlayers();
    state.scene = previousScene;
    state.isMoving = false;
    startingGame = false;
    ui.startButton.disabled = false;
    ui.playAgainButton.disabled = false;
    ui.restartButton.disabled = false;
    ui.characterSelect.disabled = false;
    ui.diceButton.disabled = state.answerOpen;
    const message = `角色模型載入失敗，請確認本機 GLB 檔案與網頁伺服器：${error.message}`;
    if (previousScene === "end") {
      ui.endSummary.textContent += ` ${message}`;
    } else {
      state.scene = "start";
      ui.startScreen.classList.remove("hidden");
      ui.hud.classList.add("hidden");
      ui.inventoryPanel.classList.add("hidden");
      ui.diceButton.classList.add("hidden");
      ui.startNote.textContent = message;
    }
    return;
  }

  if (generation !== state.generation) return;
  state.scene = "playing";
  state.players = [{
    id: "player",
    name: "玩家",
    character,
    positionIndex: 0,
    stars: 0,
    correctCount: 0,
    lapsCompleted: 0,
    inventory: [],
    hintCount: 1,
    title: "",
    root: null,
    modelPivot: getPlayerModelPrototype(character).clone(true),
  }];
  state.currentPlayerIndex = 0;
  state.turnCount = 1;
  state.answeredQuestionIds = new Set();
  state.pendingChallenge = null;
  state.players.forEach(createPlayer);
  setActivePlayer(getCurrentPlayer());
  state.isMoving = false;
  state.answerOpen = false;
  state.challengeOpen = false;
  state.currentQuestion = null;
  resetSunsetAndFireworks();
  updateHud();
  ui.startScreen.classList.add("hidden");
  ui.endScreen.classList.add("hidden");
  ui.eventNotice.classList.remove("is-visible");
  window.clearTimeout(state.eventNoticeTimer);
  ui.questionPanel.classList.add("hidden");
  ui.hud.classList.remove("hidden");
  ui.inventoryPanel.classList.remove("hidden");
  ui.ruleCard.classList.remove("hidden");
  ui.awardCard.classList.add("hidden");
  ui.diceButton.classList.remove("hidden");
  ui.diceButton.disabled = false;
  ui.startButton.disabled = false;
  ui.playAgainButton.disabled = false;
  ui.restartButton.disabled = false;
  ui.characterSelect.disabled = false;
  startingGame = false;
  showToast("冒險開始，擲骰前進吧！");
}

// 建立棋盤後載入 CSV，只有題庫成功驗證才允許開始，錯誤文字會留在開場畫面。
async function initialize() {
  buildBoard();
  animate();
  window.addEventListener("resize", resizeRenderer);
  resizeRenderer();

  try {
    await loadQuestions();
    ui.startButton.disabled = false;
    ui.startNote.textContent = `題庫已就緒：${state.questions.length} 題；每題只會出現一次。`;
  } catch (error) {
    console.error("初始化題庫失敗：", error);
    ui.startButton.disabled = true;
    ui.startNote.textContent = `無法開始：${error.message} 請使用 Live Server 或其他本機網頁伺服器開啟。`;
  }
}

// 將單人選角、鍵盤、提示、道具、擲骰和重新開始接到操作介面。
ui.startButton.addEventListener("click", () => {
  if (!ui.startButton.disabled) startGame();
});
ui.diceButton.addEventListener("click", rollDice);
ui.hintButton.addEventListener("click", showHint);
ui.cameraButton.addEventListener("click", resetCamera);
ui.restartButton.addEventListener("click", startGame);
ui.playAgainButton.addEventListener("click", startGame);
window.addEventListener("keydown", (event) => {
  if (event.code !== "Space" || state.scene !== "playing") return;
  const tagName = document.activeElement?.tagName;
  if (tagName === "BUTTON" || tagName === "INPUT" || tagName === "TEXTAREA" || tagName === "SELECT") return;
  event.preventDefault();
  rollDice();
});

// 啟動遊戲；初始化失敗時保留可辨識的錯誤訊息，不用空白畫面掩蓋問題。
initialize().catch((error) => {
  console.error("遊戲初始化失敗：", error);
  ui.startButton.disabled = true;
  ui.startNote.textContent = `遊戲初始化失敗：${error.message}`;
});
```
:::
::::

![貼圖_1]()

---

![alt text](image.png)
## 作業檢核清單

> 完成 8 / 15 項（打包時間：2026/12/20 11:28:58）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（1 / 1）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [ ] GitHub 網址　*自行勾選*
- [ ] 完整的程式碼壓縮檔　*自行勾選*
- [ ] HackMD 網址（遊戲功能介紹、操作過程、問 AI 過程）　*自行勾選*
- [ ] md 壓縮檔　*自行勾選*
- [ ] 專案報告書.md 每一節都寫完（含劇本和至少 3 個場景）　*自行勾選*
- [x] 題庫至少 10 題　*自行勾選*
- [x] 答對、答錯有不同畫面和音效　*自行勾選*
- [ ] 有成功和失敗兩種結局　*自行勾選*
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 素材來源都寫進報告書　*自行勾選*
- [x] 至少 2 位試玩者的回饋寫進報告書　*自行勾選*
