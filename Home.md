# Qt五子棋

這是一個基於Qt開發的五子棋程式，借鑑一些西洋棋程式的演算法，以容易理解的方式撰寫，程式碼分為以下6部分：**Algorithm**, **Core**, **Evaluation**, **Game**, **Search**, **Windows**。

## Algorithm

為了可讀性而放棄了**Bitboard**，運用**Multiple Pattern Matching**計算單行分數，選擇經典的**Aho–Corasick Algorithm**
，這裡直接使用開源實現。
> https://github.com/cjgdev/aho_corasick

此實現簡單易用，值得注意的是由於**trie**有成員變數是**unique_ptr**，因此沒有**Default Copy Constructor**跟**Default Copy
Assignment Operator**。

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

負責估計局面及著法的分數，透過字串匹配演算法實現。局面分數為橫15行；豎15行；對角線21行；反對角線21行的總和，每一行分數則為AC自動機匹配到的棋型分數總和，棋型分數表如下，'0'
代表空位，'1'代表我方棋子。每下一子就更新一次局面分數，只要更新該子對應的那4行就可以了，有些位置對角線或反對角線是沒有分數的，因為不能形成五子，計算分數是沒有意義的，另外如果悔棋只需要根據歷史紀錄復原分數即可。

```C++
const QHash<std::string, Score> shapeScoreTable = {
    {"00100", One},
    {"01010", Two}, {"00110", Two}, {"01100", Two},
    {"01110", Three}, {"010110", Three}, {"011010", Three},
    {"11110", Four}, {"01111", Four}, {"10111", Four}, {"11011", Four}, {"11101", Four},
    {"011110", OpenFours},
    {"11111", Five}
};
```

著法分數由上、下、左、右、左上、左下、右上、右下八個方向的棋型總和而來，每個方向延伸4個位置，即橫、豎、對角線、反對角線每一個方向各9(
4+1+4)個位置，同樣通過AC自動機匹配這9個位置所對應的棋型，著法分數還分為對於黑方與對於白方的分數，兩個分數之和表示該著法對雙方的價值。

在搜尋過程中會頻繁計算棋型分數且容易計算到同樣的棋型，為了減少重複計算而引入了**QCache**，必須設定一個足夠大的快取，棋型總數為
$$\sum_{i=9}^{15} 3^i$$
實際上會再扣除不可能達到的棋型，例如十個以上連續同色的棋型，並且某些棋型在對奕中也幾乎不可能出現，像是同一行出現兩個活四，因此不需要如此龐大的快取，這裡的設定為
$2^{23}$。

```C++
QCache<std::string, int> shapeScore = QCache<std::string, int>(1 << 23);
```

## Game

生成著法並透過**Evaluator**更新著法的分數，便於後續著法排序。在著法生成器中有一個重要參數**r**，用於限制範圍，一般來說**r**
至少要是2，也就是考慮落子位置附近2圈，在落子後將落子位置附近**r**
圈的點都加入著法生成器，同時更新落子位置八個方向的4個延伸位置的分數，每個著法存有黑方與白方橫、豎、對角線、反對角線四行的分數，最後將落子位置由著法生成器中移除，悔棋同樣根據歷史紀錄復原。

```C++
void MovesGenerator::move(const QPoint &point)
{
    history.push(moves);
    // 加入落子位置附近r圈的點
    for (int i = -3; i <= 3; ++i) {
        for (int j = -3; j <= 3; ++j) {
            if (const auto neighborhood = point + QPoint(i, j);
                Search::Engine::isLegal(neighborhood)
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
                if (const auto neighborhood = point + k * d[i] * QPoint{dx[j], dy[j]};
                    moves.contains(neighborhood)) {
                    auto &moveBlackScore = moves[neighborhood].first[j];
                    auto &moveWhiteScore = moves[neighborhood].second[j];
                    const auto [blackScore, whiteScore] = evaluator->evaluateMove(neighborhood, j);

                    moveBlackScore = blackScore;
                    moveWhiteScore = whiteScore;
                }
            }
        }
    }
    // 移除落子位置
    moves.remove(point);
}
```

## Search

包含最重要的搜尋演算法以及搜尋所需的同形表，涉及到除了**Windows**之外的所有程式。

### Transposition table

同形表需要將局面hash，並儲存該局面的分數，當搜尋到相同局面時直接回傳紀錄的分數。同形表與**PVS**和**Forward Pruning**
的交互作用下會導致搜尋的不穩定性，然而它能夠大幅提升搜尋速度，因此這樣的Trade-off是值得的。Hash方法採用**Zobrist hashing**
，產生一個亂數代表開始局面，並對黑、白兩方的所有建立亂數表，用於表示黑子、白子落子位置。

```C++
TranspositionTable::TranspositionTable(const size_t &size)
    : hashTable(QVarLengthArray<std::array<HashEntry, 8>>(size))
    , mask(size - 1)
    , checkSum(0)
    , generation(0)
{
    std::random_device device;
    std::default_random_engine engine(device());
    std::uniform_int_distribution<unsigned long long> distribution;
    // 建立雜湊表
    for (size_t i = 0; i <= mask; ++i) {
        hashTable[i].fill(HashEntry{0, HashEntry::Exact, {-1, -1}, 0, 0, MISS, Empty});
    }
    // 建立亂數表
    for (size_t i = 0; i < 15; ++i) {
        for (size_t j = 0; j < 15; ++j) {
            blackRandomTable[i][j] = distribution(engine);
            whiteRandomTable[i][j] = distribution(engine);
        }
    }
}
```

同形表替換策略採用**Aging**技術，優先替換相同局面的Entry，再替換過老的Entry。

```C++
void TranspositionTable::insert(const unsigned long long &hashKey,
                                const HashEntry::Type &type,
                                const QPoint &move,
                                const int &depth,
                                const int &score,
                                const Stone &stone)
{
    const auto index = hashKey & mask;
    auto &entries = hashTable[index];
    auto *replacement = &entries.front();

    for (auto &entry : entries) {
        if (entry.lock == hashKey && entry.stone == stone) {
            replacement = &entry;

            break;
        }

        if (entry.depth - (generation - entry.generation)
            < replacement->depth - (generation - replacement->generation)) {
            replacement = &entry;
        }
    }

    if (type != HashEntry::Exact && depth + 2 < replacement->depth) {
        return;
    }

    replacement->lock = hashKey;
    replacement->type = type;
    replacement->move = move == QPoint{-1, -1} ? replacement->move : move;
    replacement->generation = generation;
    replacement->depth = depth;
    replacement->score = score;
    replacement->stone = stone;
}
```

探測同形表時，需要entry深度大於等於搜尋深度才能使用，這是因為較淺的搜尋分數不可信，即使深度不足仍然可以提供著法，通過這樣的啟發能夠更快的搜尋到
**PV-Path**，另外當探測到相同局面時，更新該entry的generation，這是基於**Temporal locality**。

```C++
int TranspositionTable::probe(const unsigned long long &hashKey,
                              const int &alpha,
                              const int &beta,
                              const int &depth,
                              const Stone &stone,
                              QPoint &move)
{
    const auto index = hashKey & mask;
    auto &entries = hashTable[index];

    for (auto &[entryLock, entryType, entryMove, entryAge, entryDepth, entryScore, entryStone] :
         entries) {
        if (entryLock == hashKey && entryStone == stone) {
            move = entryMove;

            entryAge = generation;

            bool mate = false;
            int compensation = 0;

            if (entryScore >= Max - 225) {
                mate = true;
                compensation = 1;
            } else if (entryScore <= Min + 225) {
                mate = true;
                compensation = -1;
            }

            if (entryDepth >= depth || mate) {
                switch (entryType) {
                case HashEntry::Exact:
                    return entryScore + compensation;
                case HashEntry::LowerBound:
                    if (entryScore >= beta) {
                        return entryScore + compensation;
                    }

                    break;
                case HashEntry::UpperBound:
                    if (entryScore <= alpha) {
                        return entryScore + compensation;
                    }

                    break;
                }
            }
        }
    }

    return MISS;
}
```

### Principal Variation Search

一種基於**Alpha-Beta Pruning**的搜尋演算法，其假設第一個著法為**PV-Node**，因此該演算法需要**Move ordering**
，這裡按照著法生成器給出的著法分數排序，該演算法對第二個之後的著法進行 **Null Window Search (Zero Window Search)** 驗證是否為
**PV-Node**，當該著法是**PV-Node**時，重新進行完整的搜尋，在經過**Move ordering**後，一般來說**PV-node**
不會是很後面的著法，只有在勢均力敵的情況下才有可能發生，基於棋型的**Evaluation**
在雙方皆沒有優勢棋型時就是這樣的情形，然而類似圍棋的外勢，或許某一方已經占據極大優勢，這種處境就會導致搜尋演算法錯誤判斷局勢且搜尋效率較低，但設計出一個
**Evaluation**能夠正確地評估這種情況是非常困難的，因此有些引擎會採用**NNUE**作為**Evaluation**。

#### PVS Pseudocode

```C++
int pvs(alpha, beta, depth) {
    if (depth <= 0) {
        return evaluate(); // 這裡可以是Quiescence Search，一般來說會進行VCF搜尋，但會花費更多時間
    }

    moves = generate();
    first move = moves.front();

    doMove(first move);
    // 完整的搜尋
    score = -pvs(-beta, -alpha, depth - 1);

    undoMove();

    if (score > alpha) {
        alpha = score;
    }

    for (move : Remaining moves)  {
        doMove(move);
        // NWS (ZWS)
        score = -pvs(-alpha - 1, -alpha, depth - 1); 

        undoMove(move);
        // 確認是否為PV-Node
        if (score > alpha && score < beta) {
            doMove(move);
            // 重新進行完整的搜尋
            score = -pvs(-beta, -alpha, depth - 1);

            undoMove();
        }

        if (score >= beta) {
            return score; // Fail-Soft Beta-Cutoff.
        }

        if (score > alpha) {
            alpha = score;
        }
   }

   return score;
}
```

那麼為什麼 **NWS (ZWS)** 能加速搜尋呢？這是因為在**Negamax+Alpha-Beta Pruning**中的 $\beta-Cutoff$， $\beta$
代表當前的上界，是我方當前最高的分數，換個角度想也是敵方至少能夠得到的分數，這代表對方有一條著法路線的分數是
$\beta$，當搜尋到的分數大於 $\beta$ 時，表示這個著法路線對我方太有利，對方可以選擇前面提到的著法路線，放棄這條對我方有利的著法路線，透過
$\beta-Cutoff$ 可以剪去不需要的分枝，減少搜尋計算量，而 **NWS (ZWS)** 使用零窗口進行搜尋，能夠增加導致 $\beta-Cutoff$
的機率，進而加速搜尋。

如果能夠預先知道分數是否也能夠直接使用**NWS**呢？答案是不行的，**Branch and Bound**
的bound必須建立在有已知解的前提下，因此就算已知無禁手規則下黑方必勝，使用勝利分數進行**NWS**只會讓所有路線都產生
$\beta-Cutoff$，並沒辦法得到**PV-Path**。

### Forward Pruning

不像**Alpha-Beta Pruning**是安全的，**Forward Pruning**是有風險的，幸運的是有一些方法可以使風險降低，大多數的**Forward
Pruning**是利用前面提到的 $\beta-Cutoff$，這類剪枝一般只用在**Cut-Node**，常見的**Forward Pruning**有**Null Move Pruning
**, **Multi-Cut**, **Reverse Futility Pruning**。

#### Null Move Pruning

非常有效的一種**Forward Pruning**，讓對手多走一步，並進行較淺的搜尋，如果搜尋到的分數仍然大於 $\beta$
則表示這條路線對於我方來說具有壓倒性優勢，對手同樣地會避開這條路線，因此繼續搜尋這條路線沒有意義，直接 $\beta-Cutoff$
即可，注意不能連續使用**Null Move Pruning**。

**Null Move Pruning**不能在以下兩種局面使用

1. 我方正被將軍，套用在五子棋就是我方目前沒有直接勝利的著法且對方已有連四棋型。
2. 迫移局面(Zugzwang)，五子棋不會有這種局面，因為五子棋走棋肯定是比不走棋好的。

這個方法似乎很完美，然而進行更淺的搜尋會更容易受**Horizon effect**影響，因此搜尋過程中必須適當地延伸搜尋深度。

##### Null Move Pruning Pseudocode

```C++
// R: Null Move Pruning Depth Reduction, 一般是2或3，也有Adaptive Null Move Pruning這樣的做法。

if (nodeType == CutNode && !inCheck && nullOk) {
    doNullMove(); // 交換落子方

    score = -pvs(-beta, -beta + 1, depth - R - 1); // 實作中需傳遞nodeType

    undoNullMove(); // 復原

    if (score >= beta) {
        return beta;
    }
}
```

#### Multi-Cut

對當前節點的前M個著法進行較淺的搜尋，如果有C個的著法的搜尋分數大於 $\beta$，則 $\beta-Cutoff$，只要參數設定適當，這會是一個很有效的剪枝方法。

##### Multi-Cut Pseudocode

```C++
/*
MC_C: Multi-Cut number of cutoffs.
MC_M: Multi-Cut number of moves.
MC_R: Multi-Cut depth reduction.
*/
if (nodeType == CutNode && depth > MC_R && moves.size() >= MC_M) {
    c = 0;

    for (m = 0; m < MC_M; ++m) {
        doMove(moves[m]);

        score = -pvs(-beta, -alpha, depth - MC_R - 1); // 實作中需傳遞nodeType

        undoMove();

        if (score >= beta) {
            if (++c >= MC_C) {
                return beta;
            }
        }
    }
}
```

#### Enhanced Forward Pruning

前面提到的**Forward Pruning**都是在**Cut-Node**使用，這個方法對**PVS**做出一些修改，使得**Forward Pruning**也可以在*
*All-Node**使用。詳細可參閱原始論文。

### Extensions

對於對手已經有連四棋型且我方沒有直接勝利的著法時，需要延伸這個路線的搜尋，這是必要的，否則搜尋引擎的棋力會相當弱，原因是前面提到的
**Horizon effect**。這個延伸方法並不能保證最終局面是quiescence，因為我方還有可能**VCT**或**VCF**，對方還有可能**VCT**
，前者最糟就是錯過本來能贏的機會，這還能接受，然而後者就是最不希望出現的情況，想要解決後者必須進行**VCT**搜尋，但**VCT**
搜尋相當耗時。

## Windows

主介面與遊戲介面的實現，主要負責渲染畫面。使用非同步方式進行搜尋避免主執行緒blocking。

```C++
future = QtConcurrent::run([this]() {
    const auto stone = static_cast<const Stone>(-playerStone);

    engine.move(engine.bestMove(stone), stone);

    last = engine.lastMove();
});
```

移動游標重新渲染提示框時，不使用update()或reprint()，這兩個函數會重新渲染整個畫面，重複且快速地移動游標將造成非常高的CPU占用率，正確用法如下。

```C++
repaint(int x, int y, int w, int h);
update(int x, int y, int w, int h);
```

## Additional information

**Rapfi** (https://github.com/dhbloo/rapfi) 是一個非常強大的開源引擎，有興趣的話可以從中學習。