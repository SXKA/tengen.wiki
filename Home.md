# Qt五子棋

這是一個基於Qt開發的五子棋程式，借鑑了一些國際象棋程式的算法，以容易理解的方式撰寫，程式碼分為以下6部分：**Algorithm**, **Core**, **Evaluation**, **Game**, **Search**, **Windows**。

## Algorithm

為了可讀性而放棄了**bitboard**，運用**multiple pattern matching**計算單行分數，選擇經典的**Aho–Corasick algorithm**，這裡直接使用開源實現。
> https://github.com/cjgdev/aho_corasick

此實現簡單易用，值得注意的是由於**trie**有成員變數是**unique_ptr**，因此沒有**default copy constructor**跟**default copy assignment operator**。

## Core

共用的**enum**，例如：棋型分數、棋子顏色、勝負狀態。棋型分數如下，只要保證高分棋型遠大於低分棋型且足夠多的低分棋型能夠媲美高分棋型就可以。
```C++
enum Score {
    One = 20,
    Two = 120,
    Three = 720,
    Four = 720,
    OpenFours = 4320,
    Five = 50000,
    Max = 10000000,
    Min = -Max
};
```
## Evaluation

負責估計局面及著法的分數，透過字串匹配演算法實現。局面分數為橫15行；豎15行；對角線21行；反對角線21行的總和，每一行分數則為AC自動機匹配到的棋型分數總和，棋型分數表如下，'0'代表空位，'1'代表我方棋子。每下一子就更新一次局面分數，只要更新該子對應的那4行就可以了，有些位置對角線或反對角線是沒有分數的，因為不能形成五子，計算分數是沒有意義的，另外如果悔棋只需要根據歷史紀錄復原分數即可。
```C++
const QHash<std::string, Score> shapeScoreTable = {
    {"00100", One},
    {"01010", Two}, {"001100", Two},
    {"01110", Three}, {"010110", Three}, {"011010", Three},
    {"11110", Four}, {"01111", Four}, {"10111", Four}, {"11011", Four}, {"11101", Four},
    {"011110", OpenFours},
    {"11111", Five}
};
```
著法分數由上、下、左、右、左上、左下、右上、右下八個方向的棋型總和而來，每個方向延伸4個位置，即一個方向9個位置，同樣通過AC自動機匹配這9個位置所對應的棋型，著法分數還分為對於黑方與對於白方的分數，兩個分數之和表示該著法對雙方的價值。

在搜尋過程中會頻繁計算棋型分數且容易計算到同樣的棋型，為了減少重複計算而引入了**QCache**，必須設定一個足夠大的快取，棋型總數為
$$\sum_{i=9}^{15} 3^i$$
實際上會再扣除不可能達到的棋型，例如十個以上連續同色的棋型，並且某些棋型在對奕中也幾乎不可能出現，像是同一行出現兩個活四，因此不需要如此龐大的快取，這裡的設定為 $2^{23}$。
```C++
QCache<std::string, int> shapeScore = QCache<std::string, int>(1 << 23);
```
## Game

生成著法並透過**Evaluator**更新著法的分數，便於後續著法排序。在著法生成器中有一個重要參數**r**，用於限制範圍，一般來說**r**至少要是2以上，表示考慮落子位置附近2圈，在落子後將落子位置附近**r**圈的點都加入著法生成器，同時更新落子位置八個方向的4個延伸位置的分數，每個著法存有黑方與白方橫、豎、對角線、反對角線四行的分數，最後將落子位置由著法生成器中移除，悔棋同樣根據歷史紀錄復原。
```C++
void MovesGenerator::move(const QPoint &point)
{
    const int r = moves.empty() ? 1 : 3;

    history.push(moves);
    // 加入落子位置附近r圈的點
    for (int i = -r; i <= r; ++i) {
        for (int j = -r; j <= r; ++j) {
            if (const auto neighborhood = point + QPoint(i, j); Search::Engine::isLegal(neighborhood)
                    && (*board)[neighborhood.x()][neighborhood.y()] == Empty) {
                if (!moves.contains(neighborhood)) {
                    moves.insert(neighborhood, {{0, 0, 0, 0}, {0, 0, 0, 0}});
                }
            }
        }
    }

    constexpr std::array<int, 2> d = {-1, 1};
    constexpr std::array<int, 4> dx = {1, 0, 1, 1};
    constexpr std::array<int, 4> dy = {0, 1, 1, -1};
    // 更新八個方向的四個延伸位置的點的分數
    for (size_t i = 0; i < 2; ++i) {
        for (int j = 0; j < 4; ++j) {
            for (int k = 1; k <= 4; ++k) {
                if (const auto neighborhood = point + QPoint(d[i] * dx[j] * k, d[i] * dy[j] * k);
                        Search::Engine::isLegal(neighborhood) && (*board)[neighborhood.x()][neighborhood.y()] == Empty) {
                    if (moves.contains(neighborhood)) {
                        const auto [blackScore, whiteScore] = evaluator->evaluatePoint(neighborhood, j);

                        moves[neighborhood].first[j] = blackScore;
                        moves[neighborhood].second[j] = whiteScore;
                    }
                }
            }
        }
    }
    // 移除落子位置
    moves.remove(point);
}
```

## Search

包含最重要的搜尋演算法以及搜尋所需的同形表，涉及到除了Windows之外的所有程式。

## Windows

主介面與遊戲介面的實現，主要負責渲染畫面。使用非同步方式進行搜尋避免主執行緒blocking。
```C++
future = QtConcurrent::run([ &, this]() {
    const auto stone = static_cast<const Stone>(-playerStone);

    engine.move(engine.bestMove(stone), stone);

    last = engine.lastMove();
});
```
移動游標重新渲染提示框時，不使用update()或reprint()，這兩個函數會重新渲染整個畫面，重複且快速地移動游標將造成非常高的CPU占用率，正確用法如下。
```C++
repaint((last.y() + 1) * 40 - 21, (last.x() + 1) * 40 - 1, 42, 42);
update((move.y() + 1) * 40 - 21, (move.x() + 1) * 40 - 1, 42, 42);
```