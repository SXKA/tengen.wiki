# 對弈與觀戰

[開啟棋盤](https://tengen-bice.vercel.app/) · [五種規則](https://github.com/SXKA/tengen/wiki/Protocol) · [驗證指南](https://github.com/SXKA/tengen/wiki/Testing)

## 下第一盤

選「對弈」，在「對局設定」選擇執黑或執白、難度、規則和棋盤大小。第一次玩可用 15 路自由規則，執黑先下天元（h8）。改變執色、規則或棋盤大小會另開新局。

| 操作 | 方法 |
| --- | --- |
| 滑鼠落子 | 左鍵點交叉點 |
| 觸控落子 | 第一次點選位置，再點同一點確認。點別處可改選 |
| 鍵盤落子 | 用 Tab 將焦點移到棋盤，用方向鍵選點，再按 Enter 或空白鍵 |
| 看建議 | 輪到你時按「提示」。把滑鼠移到預想手順可看後續變化 |
| 看棋型 | 開啟「衝四點」。連珠輪到黑方時，× 表示禁手 |

## 回看與悔棋

> 回看和版本資訊隨 [#205](https://github.com/SXKA/tengen/pull/205) 提供。

在輪到你、對局結束或觀戰暫停後，點選棋譜的任一手。回看時只顯示那一手以前和當手的棋子，棋盤暫停接受落子，也會隱藏最新局面的勝率、威脅與預想手順。

把焦點留在棋譜，按 **←** 或 **→** 前後移動一手，**Home** 回到空盤，**End** 回到最後一手。觸控裝置可用棋譜旁的四個按鈕。按「回到對局」保留整份棋譜。若要換一手走法，回到對局後再按「悔棋」。

## 觀戰

先選黑白引擎和各自的每手時限，再按開始。想比較傳統估值，可選 Tengen 和 Rapfi classical，雙方都設為一秒。暫停會等當手下完。回看後需再按繼續才會恢復對弈。

| 引擎 | 自由、標準、連珠 | 兩種 Caro | 裝置條件 |
| --- | --- | --- | --- |
| Tengen | 支援 | 支援 | 可退回單執行緒 |
| Rapfi、Rapfi classical | 支援 | 不支援 | 使用相同的程式版本 |
| SlowRenju | 支援 | 不支援 | 需要共享記憶體，iPhone、iPad 不提供 |
| Pela | 支援 | 支援 | 單執行緒 |

網頁版提供 15 路和 20 路。個別對局的勝率條來自引擎估值，不能用來判斷兩款引擎的整體強弱。正式比較請用[換色配對測試](https://github.com/SXKA/tengen/wiki/Testing)。

## 核對版本

頁尾「引擎版本」列出本次建置的來源提交，點短碼就能查看對應原始碼。Tengen 隨網站建置，原生下載檔則跟隨 Release。另三款引擎的版本記在 [Rapfi](https://github.com/SXKA/tengen/blob/master/web/public/engines/rapfi/NOTICE.md) 和 [Classic](https://github.com/SXKA/tengen/blob/master/web/public/engines/classic/NOTICE.md) 的來源說明。

```sh
cd web
npm ci
npm run engines:check
npm run wasm
npm run dev
```

版本檢查會連線查詢上游預設分支。若提交不同，先檢閱差異，再用對應的 WASM 工作流程更新程式與來源說明。只修改版本字串無法更新實際引擎。

## 網頁實作

`wasm` crate 把引擎包成純 C ABI 的 WebAssembly 模組，不依賴 wasm-bindgen。網頁透過兩個匯入函式提供時間（`tg_now`）與接收搜尋進度（`tg_info`），其餘都是 `tg_play`、`tg_think` 這類以整數溝通的函式。

開新局時可以選規則，連珠輪到黑棋時，禁手點會標 ×，也不能下。

模組在 Web Worker 裡執行，搜尋時不會卡住畫面。WebAssembly 的搜尋無法從外部中斷，所以在引擎思考時開新局，是直接終止並重建 Worker。

### 多執行緒

WebAssembly 的 `std::thread::spawn` 無法使用，所以多執行緒版本由網頁自己開執行緒：

1. 以 `+atomics` 重新編譯標準函式庫（`-Zbuild-std`），並讓模組匯入一塊共享記憶體（`--import-memory --shared-memory`）。
2. 主 Worker 建立共享記憶體並實例化模組，再為每個輔助執行緒向引擎要一塊堆疊與一塊執行緒區域儲存（TLS）的記憶體。
3. 每個輔助 Worker 用同一個模組與同一塊記憶體建立自己的實例，先把 `__stack_pointer` 指到自己的堆疊、呼叫 `__wasm_init_tls`，然後呼叫 `tg_helper`，從此在引擎裡等待工作。
4. 每次搜尋時，主執行緒把局面放進共享的工作槽並喚醒輔助執行緒，搜尋結束後等它們全部離開才回傳。之後就和原生版本的 Lazy SMP 一樣共用同形表。

`SharedArrayBuffer` 只在跨來源隔離（COOP/COEP 標頭）的頁面可用，不支援時會改用單執行緒版本。

Tengen 在可使用共享記憶體的裝置上最多開八個執行緒。iPhone 和 iPad 固定用單執行緒。自架時可先在瀏覽器主控台確認 `crossOriginIsolated`，並對照 [Vercel 回應標頭](https://github.com/SXKA/tengen/blob/master/web/vercel.json)。
