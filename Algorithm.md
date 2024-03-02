# Algorithm
為了可讀性而放棄了bitboard，運用multiple pattern matching計算單行分數，選擇經典的Aho–Corasick algorithm，這裡直接使用開源實現。
> https://github.com/cjgdev/aho_corasick

此實現簡單易用，值得注意的是由於trie有unique_ptr，因此沒有default copy constructor跟default copy assignment operator。