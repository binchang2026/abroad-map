# 出國避雷地圖 每日營運

- 網站：https://binchang2026.github.io/abroad-map/（首頁 index.html、追蹤頁 track.html）
- repo：binchang2026/abroad-map；狀態：ops/state.json
- 共同主軸：持續幫要出國的人研究，讓他們少踩雷（旅遊、打工、遠端工作都適用）
- 結構：雷＝國家×身分×階段（出發前／入境／生活／長住）；每顆雷寫 誰會踩、雷是什麼、後果、怎麼避、來源、查核日、狀態（已查官方／待查證／經驗整理）

## 每趟順序
1. 讀 ops/state.json。channel 還是空的：用內建瀏覽器開 youtube.com/channel_switcher，看頻道清單有沒有「出國避雷地圖」；有就讀出頻道 ID 寫進 channel、M1 標 done，接著做 K8（頭像、橫幅、簡介、連結、第一支影片都在 repo 的 brand/ 資料夾）。沒有就跳過 YouTube 相關的站，不要自己建立頻道。
2. 照順位做最多 3 項（K1→K7），卡住跳過、記原因
3. 每天的站：補 1 顆雷或 1 條查證、更新規定變動、（有頻道後）做 1 則 Shorts
4. 自檢：事實都有來源；公開頁用一般人聽得懂的話；不寫建議性的法律或稅務意見
5. 複盤，寫回 state.json，回報 12 行以內

## 留給本人
建立頻道或帳號、密碼與驗證、送出社群貼文（未授權前）、付款、刪除

## 頻道資料
- 名稱：出國避雷地圖；代稱：@twabroadmap
- 簡介：出國前先看。幫要去日本遠端工作、數位遊牧、打工度假的台灣人整理常見的雷，每條規定附官方來源與查核日。30 秒檢查你該走哪條路 → https://binchang2026.github.io/abroad-map/
- 第一支影片標題：去日本遠端工作，6 個月就得走？數位遊牧簽證 3 個雷；說明欄第一行官網、第二行 https://binchang2026.github.io/abroad-map/track.html#s-lei-4

## 影片 A／B 範本
- ops/video_ab.html：同一份範本，網址尾巴 #A（護照蓋章）、#B（90 格日曆）；改 S 陣列就能換題。用 Playwright 逐格呼叫 window.setT(t)，30fps。
- B 支用 Studio「安排時間」排當天稍晚，同一趟就能做完；上傳後照樣進編輯器加音樂。
