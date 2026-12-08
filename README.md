## Step1

- 答えを見ずに考えて、5分考えてわからなかったら答えを見る
- 答えを見て理解したら答えを隠して書く
- また5分迷ったら答えを見る
- 見たら全て消してやりなおす
- 答えを送信して正解になればStep1は完了

## Step2

- Step1のコードを読みやすくなるようにできるだけ整える
- 過去に同じ問題を解いた人のコードを読む
- これで動くようになればStep2はOK

## Step3

- 他の回答方法はないかを検討、検索をする

## Step4

- レビューを踏まえて整形する。その後、10分以内にエラーを出さずに書く

## standalone

各問題フォルダ内の `standalone/` は、**検証専用** の場所です。  
ルート直下の `step1.py` / `step2.py` などは練習・提出用のコードとして書き、`standalone/` ではそれを import して動作確認や計測だけを行います。

### フォルダ構成（例）

```
9_Palindrome_Number/
├── step1.py      # 解答
├── step2.py
├── memo.md       # 考察・実行結果のメモ
└── standalone/
    ├── bench.py  # 検証用の共通関数（実行時間計測など）
    └── step.py   # import して実行するだけ
```

## dsa

[新・明解Pythonで学ぶアルゴリズムとデータ構造 第２版](https://www.bohyoh.com/Books/NewMeikaiPythonAlgorithm_2nd/index.html) を読みながら、実際にコーディングするためのフォルダ。

## 解く問題

※ LeetCode Premium の問題は無料の代替問題に差し替えています。

### フェーズ1：基本データ構造・配列・HashMap・Stack・LinkedList

- [x] 1. Two Sum（配列・HashMap / Arai60）
- [x] 217. Contains Duplicate（配列・Set / 基礎追加）
- [ ] 242. Valid Anagram（HashMap・文字頻度 / Arai60関連）
- [ ] 49. Group Anagrams（HashMap / Arai60）
- [ ] 387. First Unique Character in a String（HashMap / Arai60）
- [ ] 349. Intersection of Two Arrays（HashMap・Set / Arai60）
- [ ] 929. Unique Email Addresses（文字列・Set / Arai60）
- [ ] 283. Move Zeroes（配列・2ポインタ / Arai60）
- [ ] 88. Merge Sorted Array（配列・2ポインタ / 基礎追加）
- [ ] 560. Subarray Sum Equals K（累積和＋HashMap / Arai60）
- [ ] 20. Valid Parentheses（Stack / Arai60）
- [ ] 155. Min Stack（Stack / 基礎追加）
- [ ] 206. Reverse Linked List（LinkedList / Arai60）
- [ ] 876. Middle of the Linked List（LinkedList・Fast/Slow / 基礎追加）
- [ ] 141. Linked List Cycle（LinkedList / Arai60）
- [ ] 142. Linked List Cycle II（LinkedList / Arai60）
- [ ] 83. Remove Duplicates from Sorted List（LinkedList / Arai60）
- [ ] 82. Remove Duplicates from Sorted List II（LinkedList / Arai60）
- [ ] 2. Add Two Numbers（LinkedList / Arai60）

### フェーズ2：二分探索・スライディングウィンドウ・再帰・Heap

- [ ] 704. Binary Search（Binary Search / 基礎追加）
- [ ] 35. Search Insert Position（Binary Search / Arai60）
- [ ] 153. Find Minimum in Rotated Sorted Array（Binary Search / Arai60）
- [ ] 33. Search in Rotated Sorted Array（Binary Search / Arai60）
- [ ] 1011. Capacity To Ship Packages Within D Days（Binary Search / Arai60）
- [ ] 3. Longest Substring Without Repeating Characters（Sliding Window / Arai60）
- [ ] 209. Minimum Size Subarray Sum（Sliding Window / Arai60）
- [ ] 50. Pow(x, n)（Recursion / Arai60）
- [ ] 779. K-th Symbol in Grammar（Recursion / Arai60）
- [ ] 703. Kth Largest Element in a Stream（Heap / Arai60）
- [ ] 347. Top K Frequent Elements（Heap / Arai60）
- [ ] 373. Find K Pairs with Smallest Sums（Heap / Arai60）

### フェーズ3：木構造（Tree / BT / BST）とグラフ（BFS / DFS）

- [ ] 226. Invert Binary Tree（Tree / 基礎追加）
- [ ] 104. Maximum Depth of Binary Tree（Tree / Arai60）
- [ ] 111. Minimum Depth of Binary Tree（Tree / Arai60）
- [ ] 617. Merge Two Binary Trees（Tree / Arai60）
- [ ] 108. Convert Sorted Array to Binary Search Tree（BST / Arai60）
- [ ] 112. Path Sum（Tree / Arai60）
- [ ] 102. Binary Tree Level Order Traversal（Tree・BFS / Arai60）
- [ ] 103. Binary Tree Zigzag Level Order Traversal（Tree・BFS / Arai60）
- [ ] 98. Validate Binary Search Tree（BST / Arai60）
- [ ] 450. Delete Node in a BST（Recursion・BST / Arai60）
- [ ] 105. Construct Binary Tree from Preorder and Inorder Traversal（Tree / Arai60）
- [ ] 200. Number of Islands（Graph・BFS/DFS / Arai60）
- [ ] 695. Max Area of Island（Graph・BFS/DFS / Arai60）
- [ ] 547. Number of Provinces（Graph・DFS/Union-Find / 323の代替）
- [ ] 127. Word Ladder（Graph・BFS / Arai60）

### フェーズ4：DP・バックトラッキング・Interval・応用

- [ ] 70. Climbing Stairs（DP入門 / 基礎追加）
- [ ] 198. House Robber（DP / Arai60）
- [ ] 213. House Robber II（DP / Arai60）
- [ ] 53. Maximum Subarray（DP / Arai60）
- [ ] 121. Best Time to Buy and Sell Stock（DP / Arai60）
- [ ] 122. Best Time to Buy and Sell Stock II（DP / Arai60）
- [ ] 62. Unique Paths（DP / Arai60）
- [ ] 63. Unique Paths II（DP / Arai60）
- [ ] 300. Longest Increasing Subsequence（DP / Arai60）
- [ ] 139. Word Break（DP / Arai60）
- [ ] 322. Coin Change（DP / Arai60）
- [ ] 46. Permutations（Backtracking / Arai60）
- [ ] 78. Subsets（Backtracking / Arai60）
- [ ] 39. Combination Sum（Backtracking / Arai60）
- [ ] 22. Generate Parentheses（Backtracking / Arai60）
- [ ] 56. Merge Intervals（Interval / 252の代替）
- [ ] 435. Non-overlapping Intervals（Interval / 253の代替）
- [ ] 392. Is Subsequence（文字列・2ポインタ / Arai60）
- [ ] 31. Next Permutation（配列・実装 / Arai60）
- [ ] 8. String to Integer (atoi)（文字列・境界条件 / Arai60）
- [ ] 6. Zigzag Conversion（文字列・パターン / Arai60）
