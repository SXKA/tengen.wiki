[線上對弈](https://tengen-bice.vercel.app/) · [下載引擎](https://github.com/SXKA/tengen/releases/latest) · [繁體中文 README](https://github.com/SXKA/tengen/blob/master/README.zh-TW.md) · [English](https://github.com/SXKA/tengen#readme)

Tengen 是以 Rust 撰寫的五子棋與連珠引擎。它把每個空點沿四個方向分類，結合攻防棋型評估局勢，再用搜尋選擇下一手。網頁和原生版共用同一套核心。

## 從這裡開始

| 想做的事 | 導覽 |
| --- | --- |
| 下第一盤、回看棋譜，或讓兩個引擎對弈 | [對弈與觀戰](https://github.com/SXKA/tengen/wiki/Playing) |
| 分辨五種規則、測試 Piskvork 協定 | [規則與協定](https://github.com/SXKA/tengen/wiki/Protocol) |
| 了解引擎如何辨認禁手、估值和防守 | [引擎設計](https://github.com/SXKA/tengen/wiki/Engine) |
| 重現棋力測試、判讀 SPRT 和對戰得分 | [驗證指南](https://github.com/SXKA/tengen/wiki/Testing) |
| 查閱採用與未採用的改動、歷史數據 | [實驗紀錄](https://github.com/SXKA/tengen/wiki/Experiments) |

## 程式碼地圖

| 目錄 | 內容 |
| --- | --- |
| `crates/engine` | 棋盤、棋型表、估值、著法生成、搜尋、同形表 |
| `crates/piskvork` | `pbrain-tengen`，Gomocup（Piskvork）協定介面 |
| `crates/arena` | `tengen-arena` 對戰與 SPRT 檢定、`tengen-tune` 自我對弈與估值調參、`tengen-spsa` 搜尋參數調參 |
| `crates/wasm` | 編譯成 WebAssembly 的版本，提供純 C ABI 給網頁呼叫 |
| `web` | React 網頁，引擎跑在 Web Worker 裡 |

Tengen 的前身是以 Qt 和 C++ 開發的 Qt-Gomoku。Rust 版採用獨立實作的傳統搜尋，內建估值與著法排序表由 [Rapfi](https://github.com/dhbloo/rapfi) 的傳統模型轉換。網站提供的其他引擎各自有獨立的[來源與授權](https://github.com/SXKA/tengen/tree/master/web/public/engines)。
