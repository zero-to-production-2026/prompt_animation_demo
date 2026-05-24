# 自包含 HTML5 動態視覺解說檔 Prompt 模板

## 1. 在這裡貼上你的內容

請將你的主題、故事、教學內容、產品、流程、概念、資料或任何想轉成動畫解說的資訊貼在下方。

```text
[place information here]
```

---

## 2. 專案簡介

請製作一個單一、自包含的 HTML5 動態視覺解說檔，標題為：

> 「[在此填入標題]」

主題是：

> [在此填入主題 / 對象 / 概念]

主要目標是解說：

> [在此填入這支動畫要讓觀眾理解的核心內容]

目標觀眾是：

> [在此填入目標受眾，例如：一般大眾、學生、客戶、內部團隊、初學者、專業人士]

整體語氣應該是：

> [在此填入風格，例如：電影感、溫暖、童趣、高級感、教育性、詩意、未來感、戲劇化、冷靜專業]

最終體驗應該像：

- 動畫短片
- 互動故事書
- motion graphics 動態解說影片
- 電影感視覺導覽

不應該像：

- 一般網站
- 簡報
- 卡片網格
- landing page
- dashboard

---

## 3. 輸出格式要求

最後只輸出一個完整 HTML 檔，並放在單一 fenced code block 中。

HTML 檔必須可以直接在本機雙擊開啟執行。

不要在 code block 前後加入任何解釋、說明或額外文字。

---

## 4. 技術限制

- 只能輸出一個完整 HTML 檔
- HTML、CSS、JavaScript 必須全部 inline
- 可使用 Google Fonts
- 不可使用外部圖片
- 不可使用 SVG
- 不可使用音訊
- 不可使用影片
- 不可使用 canvas
- 不可使用 WebGL
- 不可使用框架或函式庫
- 所有視覺必須使用以下方式製作：
  - HTML 元素
  - CSS shapes
  - CSS gradients
  - 文字
  - CSS animation
  - CSS 3D transforms
- JavaScript 只負責：
  - 時間軸播放
  - 場景切換
  - 字幕
  - 底部控制列
  - 進度條
  - 鍵盤操作
  - 手機滑動操作
  - timed reveal 顯示邏輯

---

## 5. 必須使用時間軸場景引擎

HTML 檔內必須包含以下 JavaScript 場景引擎結構：

```javascript
const scenes = [
  { start: 0, end: 12, html: `...` },
  ...
];

const subs = [
  { s: 0, e: 4, t: "..." },
  ...
];
```

時間軸必須控制：

- 目前啟用場景
- 字幕內容
- timed reveals
- 進度條
- 場景章節點
- 場景轉場

---

## 6. 總長與場景結構

總長：

> [在此填入總秒數，例如：90 秒]

場景數量：

> [在此填入場景數量，例如：7 個場景]

請使用以下結構：

1. `[開始秒數–結束秒數]` — `[場景 1 標題]`：`[場景 1 目的]`
2. `[開始秒數–結束秒數]` — `[場景 2 標題]`：`[場景 2 目的]`
3. `[開始秒數–結束秒數]` — `[場景 3 標題]`：`[場景 3 目的]`
4. `[開始秒數–結束秒數]` — `[場景 4 標題]`：`[場景 4 目的]`
5. `[開始秒數–結束秒數]` — `[場景 5 標題]`：`[場景 5 目的]`
6. `[開始秒數–結束秒數]` — `[場景 6 標題]`：`[場景 6 目的]`
7. `[開始秒數–結束秒數]` — `[場景 7 標題]`：`[場景 7 目的]`

如果貼上的內容需要不同數量的場景，可以自行增減，但必須保留同樣的時間軸場景引擎。

---

## 7. 每個場景的必要元素

每個場景都必須包含：

- `.subtitle`
- `.title`
- `.title` 內至少包含一個 `.hl`
- `.note`
- 一個獨特的 3D 或 motion graphics 視覺構圖
- 3–5 個帶有 `data-at` 屬性的 timed reveal 元素
- 繁體中文字幕
- 與該場景內容相符的視覺隱喻
- 不可重複使用同一種場景模板

場景 HTML 結構可參考：

```html
<section class="scene scene-[number]">
  <div class="subtitle">[短場景標籤]</div>
  <h1 class="title">[包含 <span class="hl">重點標示</span> 的標題]</h1>
  <p class="note">[輔助說明文字]</p>

  <div class="visual-system">
    <!-- 只能使用 CSS 與 HTML 元素製作視覺 -->
  </div>

  <div class="reveal" data-at="1.5">[定時出現資訊 1]</div>
  <div class="reveal" data-at="3.5">[定時出現資訊 2]</div>
  <div class="reveal" data-at="6">[定時出現資訊 3]</div>
</section>
```

---

## 8. 視覺方向

請製作具有電影感的 motion graphics，並使用：

- 水平滑動轉場
- 淡入淡出轉場
- 3D 景深
- parallax 分層視差
- sceneFlash radial flash
- ambient floating particles
- 大型模糊漂浮背景形狀
- CSS 3D transforms
- timed reveal animation
- 與內容相關的動態象徵物件
- 每個場景都要有不同的視覺構圖

每個場景可以採用不同的視覺系統，例如：

- 環繞運行的概念粒子
- 漂浮的時間軸層板
- 旋轉資訊環
- 多層景深立體場景
- 象徵性的機器或生態系統
- 抽象情緒地景
- 動態字體序列
- 比較隧道
- 轉化過程
- 地圖式旅程
- 因果鏈
- 擴張中的知識宇宙

不可讓所有場景看起來像同一個版型。

---

## 9. Ambient Layer 要求

請加入一個持續存在的背景氛圍層，包含：

- 18 個 floating particles
- 2 個大型模糊漂浮背景形狀
- 微妙緩慢的動態
- 類似 parallax 的深度感
- 不使用圖片或 SVG

此 ambient layer 必須位於所有場景後方。

---

## 10. 底部控制列要求

建立固定在底部的控制列。

高度必須為：

```css
height: 44px;
```

控制列必須包含：

- 上一個場景按鈕
- 播放按鈕
- 停止按鈕
- 下一個場景按鈕
- 單行字幕顯示區
- 目前時間 / 總時間
- 3px 進度條
- 每個場景的章節點

進度條必須支援點擊 seek。

---

## 11. 互動要求

HTML 必須支援：

- 播放 / 停止
- 上一個場景 / 下一個場景
- Space 鍵播放或停止
- 左方向鍵切換到上一個場景
- 右方向鍵切換到下一個場景
- 點擊進度條跳轉時間
- 手機左右滑動切換場景

---

## 12. 字幕要求

請使用繁體中文字幕。

字幕應該：

- 精簡
- 符合場景時間
- 支撐視覺敘事
- 顯示在底部控制列中
- 定義在 `subs` 陣列內

範例：

```javascript
const subs = [
  { s: 0, e: 4, t: "這是一段引導觀眾進入主題的字幕。" },
  { s: 4, e: 8, t: "第二段字幕解釋第一個關鍵概念。" },
  { s: 8, e: 12, t: "第三段字幕推進到下一個場景。" }
];
```

---

## 13. 色彩系統

只能使用以下 CSS variables 作為顏色來源：

```css
:root {
  --bg:#F9F7F7;
  --bg2:#EEF1F7;
  --card:#fff;
  --teal:#3F72AF;
  --teal-soft:rgba(63,114,175,0.08);
  --coral:#E07A5F;
  --coral-soft:rgba(224,122,95,0.08);
  --navy:#112D4E;
  --text:#112D4E;
  --muted:rgba(17,45,78,0.7);
  --border:rgba(17,45,78,0.08);
  --shadow:0 2px 20px rgba(17,45,78,0.06);
}
```

不可新增其他顏色。

---

## 14. 字體系統

請使用以下字體變數：

```css
:root {
  --font-heading:'Chiron GoRound TC','Instrument Serif',sans-serif;
  --font-body:'Chiron GoRound TC',sans-serif;
  --font-mono:'DM Mono',monospace;
}
```

可以在 `<head>` 中 inline 匯入 Google Fonts。

---

## 15. 動態與無障礙設計

必須加入：

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
}
```

同時確保：

- 文字對比清楚
- 控制按鈕可用鍵盤操作
- 按鈕具有清楚標籤
- 字幕區始終可見
- 內容不只依賴動態才能被理解

---

## 16. 內容轉譯指示

請將貼上的內容轉化為一支結構完整的動畫解說短片。

請先辨識：

- 核心主題
- 主要段落或階段
- 情緒弧線
- 關鍵術語
- 因果關係
- 比較關係
- 常見誤解
- 需要提醒的風險或限制
- 最終觀眾應該記住的重點

然後將這些內容映射到各個場景。

每個場景都應回答一個明確問題：

1. 現在發生什麼？
2. 為什麼這很重要？
3. 觀眾應該注意什麼？
4. 哪一種視覺隱喻最適合解釋它？
5. 觀眾最後應該記住什麼？

---

## 17. 最終輸出指令

閱讀並整理貼上的內容後，請只輸出最終 HTML 檔。

最終回答必須是一個單一 fenced code block，內含完整 HTML。

不要在 HTML code block 外加入任何評論、解釋、前言、後記或 markdown 文字。
