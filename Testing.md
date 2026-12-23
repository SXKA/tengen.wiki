# 驗證指南

[實驗紀錄](https://github.com/SXKA/tengen/wiki/Experiments) · [平行 SPRT](https://github.com/SXKA/tengen/actions/workflows/sprt-wide.yml) · [對戰 Rapfi](https://github.com/SXKA/tengen/actions/workflows/versus.yml)

## 先確定要回答的問題

| 問題 | 適合的驗證 |
| --- | --- |
| 落子、禁手與終局判定正確嗎？ | 工作區測試，另與 [GomocupJudge](https://github.com/Gomocup/GomocupJudge) 比對 |
| 純加速是否改變搜尋？ | 固定單緒與搜尋深度，比對著法、分數與節點數。交錯測速以降低環境偏差 |
| 候選比當時的主線強嗎？ | 相同條件、換色配對的 SPRT |
| 固定版本對外部引擎的表現如何？ | 預先指定局數，完成後報告得分率與信賴區間 |

## 重現候選測試

先保留兩個版本的完整 SHA。一次只改一個假設，針對特定規則的修改用該規則測試。跨規則修改另查其他規則有無退步。從兩份獨立工作目錄建置，避免第二次建置覆蓋第一份執行檔。

```sh
cargo test --workspace --release
cargo build --release -p tengen-piskvork -p tengen-arena
target/release/pbrain-tengen bench
target/release/tengen-arena --new path/to/new/pbrain-tengen --base path/to/old/pbrain-tengen \
  --games 4000 --turn-ms 100 --sprt 0,5
```

本機指令用於重現測試。正式驗證使用 [SPRT (parallel)](https://github.com/SXKA/tengen/blob/master/.github/workflows/sprt-wide.yml)，固定基準提交、雙方執行緒數、種子與偶數局數上限。常用設定為 15×15、自由規則、Balanced 開局、每手 100 ms、單緒。測試雙緒時把 `engine_threads` 設為 `2`，本機對應 `--engine-threads 2`。

### 讀懂裁決

同一開局交換先後。勝得 1 分、和得 ½ 分、敗得 0 分。兩局平均後只有 0、¼、½、¾、1 五種得分，依序計數就是 pentanomial。例如一勝一敗和兩和都落在中間一類。

每批最多 400 對（800 局），最後一批可較短。必須等同批所有分片完成，核對候選與基準、分片範圍、逐局結果、五類配對計數及錯誤判負，再讀累積的對數概似比（LLR）。後續因已裁決而跳過的批次不計。

| 0 與 +5 Elo，兩類錯誤率各 5% | 判讀 |
| --- | --- |
| LLR ≥ ln(19) ≈ 2.944 | 接受 H1。另核對 PR 的 CI、候選提交及基準 |
| LLR ≤ −ln(19) ≈ −2.944 | 接受 H0 |
| 到達上限仍介於兩界之間 | 未定論 |
| 缺片、錯誤判負或計數不符 | 資料無效，先查執行原因 |

工作流程綠燈只表示流程成功。判斷棋力要看最後一個完整批次的 **verdict**。序貫測試可能提早停止，不能把不同改動停下時的 Elo 直接相加。

<details>
<summary>如何重算 LLR</summary>

令 $N$ 為配對數，$\bar{x}$ 和 $\sigma^2$ 為配對得分的平均與變異數，$s_i = 1/(1+10^{-E_i/400})$ 為假設 $E_i$ 對應的期望得分。

$$\mathrm{LLR} = N \cdot \frac{(s_1-s_0)(2\bar{x}-s_0-s_1)}{2\sigma^2}$$

[實作](https://github.com/SXKA/tengen/blob/master/crates/arena/src/sprt.rs)在五類計數各加 0.001 再計算，避免極小樣本產生零變異。

</details>

## 與 Rapfi classical 對戰

選 `players=tengen`、`opponents=classical`，留空 `tengen_turn_ms` 以維持相同時限。保留 Tengen、Rapfi 和模型的提交，以及開局庫、種子、局數、雙方記憶體、執行緒和時限。每手時限與整局時限是兩個欄位，`match_ms=0` 表示沒有整局時限。

1. 核對四片都已完成，逐局核對開局、先後手、合法性、終局與耗時。分開記錄超過每手預算的著法與裁判實際判負的對局。
2. 報告原始勝和敗。若有異常，移除含該局的整對，再列出保留局數與得分率 `(勝 + 和 / 2) / 局數`。
3. 同一開局可能重複出現。用相同開局盤面分群，計算雙側 95% 區間。對每一群加總各對得分與總平均的差，記為 $u_g$。共有 $G$ 群和 $N$ 對時，平均得分的變異估計為 $G\sum_g u_g^2 / ((G-1)N^2)$，取 $G-1$ 自由度的 t 臨界值。
4. 比較同一版本的 Balanced 與 Gomocup，各測每手 100 ms、1 秒和 3 秒。每組清理後至少 1,000 局，六組各自的 95% 下界均高於 50% 才算穩定。不同版本與不同組別分開判讀。

## 調參工具

[自我對弈與擬合](https://github.com/SXKA/tengen/blob/master/.github/workflows/tune.yml)可產生新的估值和排序表。[SPSA](https://github.com/SXKA/tengen/blob/master/.github/workflows/spsa-wide.yml)則以成對擾動搜尋參數來估計改進方向。兩者產出的候選都要另做棋力驗證。
