這是個基於Qt開發的五子棋程式，借鑑許多國際象棋程式的算法，以容易理解的方式撰寫，程式碼分為以下6部分

#### [Algorithm](https://github.com/SXKA/Qt-Gomoku/wiki/Algorithm)

字串匹配演算法，用於計算分數。

#### Core

共用的enum，例如：棋型分數、棋子顏色、勝負狀態。

#### Evaluation

負責估計局面及著法的分數，透過字串匹配演算法實現。

#### Game

生成著法並透過Evaluator更新著法的分數，便於後續著法排序。

#### Search

包含最重要的搜尋演算法以及搜尋所需的同形表，涉及到除了Windows之外的所有程式。

#### Windows

主介面與遊戲介面的實現，主要負責渲染畫面。