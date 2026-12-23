# 規則與協定

[網頁操作](https://github.com/SXKA/tengen/wiki/Playing) · [原生引擎下載](https://github.com/SXKA/tengen/releases/latest) · [協定實作](https://github.com/SXKA/tengen/tree/master/crates/piskvork)

原生引擎支援 5×5 到 20×20。若要檢查管理程式與引擎能否通訊，可先在專案根目錄執行下列命令。

```sh
cargo build --release -p tengen-piskvork
printf 'START 15\nABOUT\nEND\n' | target/release/pbrain-tengen
```

引擎應先回覆 `OK`，再印出名稱、版本與作者。實際下棋時，協定座標從左上角 `0,0` 起算。15 路棋盤的 `7,7` 對應網站上的 h8。

## 規則

| `INFO rule` | 規則 | 勝利條件 |
| --- | --- | --- |
| 0 | 自由 | 五子或以上連線 |
| 1 | 標準 | 剛好五子，長連不算 |
| 4 | 連珠 | 黑棋剛好五子，且不能下長連、四四、三三，白棋五子以上 |
| 8 | 自由 Caro | 六子以上，或兩端沒有都被棋子擋住的五子 |
| 9 | Caro（Gomocup） | 剛好五子，且兩端沒有都被棋子擋住，棋盤邊緣不算擋 |

規則數字加 2 是連續對局：裁判在 `BOARD` 裡標成 3 的子（已成五或禁手的子）不屬於任何一方，記在 `walls`，對雙方都是阻擋。這幾種規則的定義以 [Gomocup 裁判程式](https://github.com/Gomocup/GomocupJudge) 為準，CI 會在數千個隨機局面上逐點比對勝利點與禁手點。

連珠若輪到黑方而剩餘空點全是禁手，對戰工具會先判黑負，並保留整局棋譜。詳見 [#201](https://github.com/SXKA/tengen/pull/201)。

## Piskvork 協定

`pbrain-tengen` 支援 `START`、`BEGIN`、`TURN`、`BOARD`（含連續對局的第 3 種子）、`INFO`（含 `rule`）、`TAKEBACK`、`RESTART`、`ABOUT`、`END`、`SWAP2BOARD`，以及 Yixin 擴充的 `YXSTOP` 與 `INFO thread_num`。每完成一層搜尋就輸出 `MESSAGE`，內容包含深度、分數、節點數與預想手順。

`SWAP2BOARD`：沒有子時，從天元附近的一組標準開局裡挑短搜尋認為最均勢的三子，有三或五顆子時，搜尋白棋這一手，白棋有利就下這一手，否則回 `SWAP` 改執黑。

讀取指令的執行緒與搜尋分開：搜尋時收到 `END` 或 `YXSTOP` 會立即停止，其他指令排隊等搜尋結束再處理。
