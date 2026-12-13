# RCC：虎科大益智遊戲社網站

國立虎尾科技大學益智遊戲社的社團網站，2015 年製作，放在 GitHub Pages：<https://panda0909.github.io/RCC/>

## 頁面

- `index.html`：首頁，包括社團介紹、社課時間與地點（2015 年當時的資訊）、社團活動、社團器材和聯絡方式。
- `games.html`：完整的社團桌遊清單。
- `clubInformation.html`：社團的成立目的和幹部成員。

## 桌遊資料

桌遊清單放在 `game.json`。每款遊戲有這些欄位：

| 欄位 | 內容 |
| --- | --- |
| `name` | 名稱 |
| `class` | 分類 |
| `people` | 人數 |
| `gametime` | 遊戲時間 |
| `cardsize` | 卡片尺寸 |
| `cardmount` | 卡片數量 |
| `sale` | 價格 |
| `img` | 圖片 |
| `commit` | 備註 |

頁面用 `js/myTools.js` 讀這份資料。程式裡寫的是當時學校伺服器上的網址，那台伺服器如果已經停用，器材頁就讀不到清單；要在 GitHub Pages 上顯示，得把網址改成相對路徑 `game.json`。

## 授權

版型是 [HTML5 UP](https://html5up.net) 的 Miniport，採用 CCA 3.0 授權，原始授權說明在 `README.txt` 和 `LICENSE.txt`。
