# 11 - Backtracking

## Mục tiêu
Chủ đề này giúp bạn nắm được một kỹ thuật cực kỳ quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu bản chất của **Backtracking**
- Nhận diện các bài generate toàn bộ khả năng hợp lệ
- Thành thạo pattern chọn → đệ quy → hoàn tác
- Giải các nhóm bài subset, permutation, combination, partition, board search
- Viết code C++ rõ ràng, tránh duplicate và sai trạng thái

---

## 1. Lý thuyết cốt lõi

### 1.1. Backtracking là gì?
Backtracking là kỹ thuật thử tất cả các khả năng theo kiểu DFS, nhưng:
- chọn một quyết định
- đi sâu tiếp
- nếu không hợp lệ hoặc xử lý xong thì quay lui

Công thức tư duy cơ bản:

```text
Chọn một phương án
→ đi đệ quy
→ hoàn tác lựa chọn
→ thử phương án khác
```

---

### 1.2. Khi nào nên nghĩ đến Backtracking?
Hãy nghĩ đến backtracking khi đề bài có các dấu hiệu:

- Cần liệt kê / sinh ra tất cả đáp án
- Có từ khóa:
  - all combinations
  - all permutations
  - subsets
  - partition
  - path
  - search
- Mỗi bước có nhiều lựa chọn
- Cần kiểm tra ràng buộc hợp lệ trong quá trình xây lời giải
- Không thể dùng greedy hoặc DP đơn giản

---

### 1.3. Cấu trúc điển hình
Một lời giải backtracking thường gồm:
- `path` hoặc cấu trúc đang xây
- điều kiện dừng
- vòng lặp qua các lựa chọn
- thêm lựa chọn
- recursive call
- xóa lựa chọn vừa thêm

```cpp
void backtrack(...) {
    if (đạt trạng thái hoàn chỉnh) {
        lưu đáp án;
        return;
    }

    for (mỗi lựa chọn hợp lệ) {
        chọn;
        backtrack(...);
        hoàn tác;
    }
}
```

---

## 2. Các pattern cực kỳ quan trọng

### 2.1. Subsets
Mỗi phần tử có 2 lựa chọn:
- lấy
- không lấy

Ví dụ:
- Subsets
- Combination Sum kiểu đơn giản

---

### 2.2. Permutations
Ở mỗi bước:
- chọn một phần tử chưa dùng
- thêm vào path
- đánh dấu used

Ví dụ:
- Permutations
- N-Queens (một dạng chọn vị trí theo từng hàng)

---

### 2.3. Combinations
Khác permutations ở chỗ:
- không quan tâm thứ tự
- thường dùng biến `start` để tránh lặp lại

Ví dụ:
- Combinations
- Combination Sum
- Letter Combinations

---

### 2.4. Constraint Search
Tại mỗi bước phải kiểm tra hợp lệ:
- Sudoku Solver
- N-Queens
- Word Search

---

## 3. Ý tưởng tư duy quan trọng

### 3.1. Backtracking khác DFS thường ở đâu?
Backtracking là một dạng DFS, nhưng nhấn mạnh:
- thử lựa chọn
- quay lui để thử lựa chọn khác

Điểm quan trọng là **state phải được hoàn tác đúng**.

---

### 3.2. Khi nào cần `start`?
Dùng `start` khi:
- không muốn dùng lại các phần tử trước đó
- thứ tự không quan trọng
- cần tránh duplicate theo chỉ số

Ví dụ:
- combinations
- subsets

---

### 3.3. Khi nào cần `used[]`?
Dùng `used[]` khi:
- mỗi phần tử chỉ được dùng một lần trong một cấu hình
- thứ tự quan trọng

Ví dụ:
- permutations

---

### 3.4. Pruning là gì?
Pruning = cắt tỉa nhánh không cần thiết.

Ví dụ:
- tổng hiện tại đã vượt target
- vị trí hiện tại đã xung đột
- ký tự không khớp board

Pruning tốt giúp giảm thời gian rất nhiều.

---

## 4. Template C++ thường dùng

### 4.1. Subsets / Combinations
```cpp
vector<vector<int>> ans;
vector<int> path;

void backtrack(vector<int>& nums, int start) {
    ans.push_back(path);

    for (int i = start; i < nums.size(); i++) {
        path.push_back(nums[i]);
        backtrack(nums, i + 1);
        path.pop_back();
    }
}
```

### 4.2. Permutations
```cpp
vector<vector<int>> ans;
vector<int> path;
vector<bool> used;

void backtrack(vector<int>& nums) {
    if (path.size() == nums.size()) {
        ans.push_back(path);
        return;
    }

    for (int i = 0; i < nums.size(); i++) {
        if (used[i]) continue;

        used[i] = true;
        path.push_back(nums[i]);

        backtrack(nums);

        path.pop_back();
        used[i] = false;
    }
}
```

### 4.3. Board Search
```cpp
bool dfs(vector<vector<char>>& board, int r, int c, string& word, int idx) {
    if (idx == word.size()) return true;

    if (r < 0 || c < 0 || r >= board.size() || c >= board[0].size()) return false;
    if (board[r][c] != word[idx]) return false;

    char temp = board[r][c];
    board[r][c] = '#';

    bool found = dfs(board, r + 1, c, word, idx + 1) ||
                 dfs(board, r - 1, c, word, idx + 1) ||
                 dfs(board, r, c + 1, word, idx + 1) ||
                 dfs(board, r, c - 1, word, idx + 1);

    board[r][c] = temp;
    return found;
}
```

---

## 5. Sai lầm thường gặp

### 5.1. Quên hoàn tác trạng thái
Ví dụ:
- push vào path nhưng quên pop
- mark used mà quên unmark
- sửa board mà quên restore

Đây là lỗi backtracking kinh điển.

---

### 5.2. Duplicate results
Nếu input có phần tử trùng, rất dễ sinh ra kết quả trùng.

Phải cẩn thận:
- sort trước
- skip duplicate đúng điều kiện

---

### 5.3. Điều kiện dừng không đúng
Nếu base case sai:
- có thể thiếu đáp án
- hoặc sinh thừa đáp án
- hoặc recursion vô hạn

---

### 5.4. Không pruning
Một số bài brute force đầy đủ sẽ TLE nếu không cắt nhánh hợp lý.

---

## 6. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Subsets
**LeetCode 78** - Medium
Link: https://leetcode.com/problems/subsets/

#### Đề bài
Cho mảng `nums`, trả về tất cả tập con.

#### Ý tưởng
Tại mỗi vị trí:
- chọn phần tử đó
- hoặc bỏ qua

Có thể triển khai bằng backtracking với `start`.

#### Độ phức tạp
- Time: `O(n * 2^n)`
- Space: `O(n)` recursion + path

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> ans;
    vector<int> path;

    void backtrack(vector<int>& nums, int start) {
        ans.push_back(path);

        for (int i = start; i < nums.size(); i++) {
            path.push_back(nums[i]);
            backtrack(nums, i + 1);
            path.pop_back();
        }
    }

    vector<vector<int>> subsets(vector<int>& nums) {
        backtrack(nums, 0);
        return ans;
    }
};
```

#### Hint
- Mỗi trạng thái hiện tại cũng là một tập con hợp lệ
- Dùng `start` để không quay lại phần tử cũ

---

### Ví dụ 2: Permutations
**LeetCode 46** - Medium
Link: https://leetcode.com/problems/permutations/

#### Đề bài
Trả về mọi hoán vị của mảng `nums`.

#### Ý tưởng
Ở mỗi bước:
- chọn một phần tử chưa dùng
- thêm vào path
- đánh dấu used

#### Độ phức tạp
- Time: `O(n * n!)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> ans;
    vector<int> path;
    vector<bool> used;

    void backtrack(vector<int>& nums) {
        if (path.size() == nums.size()) {
            ans.push_back(path);
            return;
        }

        for (int i = 0; i < nums.size(); i++) {
            if (used[i]) continue;

            used[i] = true;
            path.push_back(nums[i]);

            backtrack(nums);

            path.pop_back();
            used[i] = false;
        }
    }

    vector<vector<int>> permute(vector<int>& nums) {
        used.assign(nums.size(), false);
        backtrack(nums);
        return ans;
    }
};
```

#### Hint
- Khác subsets ở chỗ thứ tự có ý nghĩa
- Cần biết phần tử nào đã dùng

---

### Ví dụ 3: Combination Sum
**LeetCode 39** - Medium
Link: https://leetcode.com/problems/combination-sum/

#### Đề bài
Tìm tất cả tổ hợp có tổng bằng `target`, mỗi số có thể dùng nhiều lần.

#### Ý tưởng
- Dùng `start` để tránh sinh duplicate theo thứ tự
- Có thể chọn lại chính phần tử hiện tại
- Nếu tổng vượt target thì dừng nhánh

#### Độ phức tạp
Phụ thuộc số lượng lời giải, thường là exponential.

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> ans;
    vector<int> path;

    void backtrack(vector<int>& candidates, int target, int start) {
        if (target == 0) {
            ans.push_back(path);
            return;
        }
        if (target < 0) return;

        for (int i = start; i < candidates.size(); i++) {
            path.push_back(candidates[i]);
            backtrack(candidates, target - candidates[i], i);
            path.pop_back();
        }
    }

    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        backtrack(candidates, target, 0);
        return ans;
    }
};
```

#### Hint
- Vì được dùng lại phần tử nên recursive call vẫn truyền `i`
- Nếu target âm thì nhánh đó không còn hợp lệ

---

## 7. Bài tập luyện tập theo mức độ

---

### Mức Medium

#### 1. LeetCode 78 - Subsets
Link: https://leetcode.com/problems/subsets/

**Hint:**
- Dùng `start`
- Mỗi path hiện tại là một đáp án

---

#### 2. LeetCode 46 - Permutations
Link: https://leetcode.com/problems/permutations/

**Hint:**
- Dùng `used[]`
- Khi path đủ dài thì lưu đáp án

---

#### 3. LeetCode 39 - Combination Sum
Link: https://leetcode.com/problems/combination-sum/

**Hint:**
- Có thể dùng lại phần tử hiện tại
- Cắt nhánh khi target < 0

---

#### 4. LeetCode 77 - Combinations
Link: https://leetcode.com/problems/combinations/

**Hint:**
- Chọn `k` phần tử từ `1..n`
- Dùng `start` để tránh lặp thứ tự

---

#### 5. LeetCode 17 - Letter Combinations of a Phone Number
Link: https://leetcode.com/problems/letter-combinations-of-a-phone-number/

**Hint:**
- Mỗi chữ số tương ứng nhiều ký tự
- Mỗi bước chọn một ký tự rồi đi tiếp

---

### Mức Medium / Hard

#### 6. LeetCode 90 - Subsets II
Link: https://leetcode.com/problems/subsets-ii/

**Hint:**
- Có phần tử trùng
- Sort trước và skip duplicate đúng cách

---

#### 7. LeetCode 40 - Combination Sum II
Link: https://leetcode.com/problems/combination-sum-ii/

**Hint:**
- Mỗi phần tử chỉ dùng một lần
- Sort + skip duplicate

---

#### 8. LeetCode 131 - Palindrome Partitioning
Link: https://leetcode.com/problems/palindrome-partitioning/

**Hint:**
- Mỗi bước chọn một prefix palindrome
- Sau đó backtrack cho phần còn lại

---

#### 9. LeetCode 51 - N-Queens
Link: https://leetcode.com/problems/n-queens/

**Hint:**
- Mỗi hàng chỉ đặt một quân hậu
- Kiểm tra cột và 2 đường chéo

---

#### 10. LeetCode 79 - Word Search
Link: https://leetcode.com/problems/word-search/

**Hint:**
- DFS trên board
- Đánh dấu ô đã dùng rồi restore lại

---

### Mức Hard

#### 11. LeetCode 37 - Sudoku Solver
Link: https://leetcode.com/problems/sudoku-solver/

**Hint:**
- Thử điền từng ô trống
- Kiểm tra row, col, box hợp lệ trước khi đi sâu

---

#### 12. LeetCode 93 - Restore IP Addresses
Link: https://leetcode.com/problems/restore-ip-addresses/

**Hint:**
- Chia chuỗi thành 4 phần
- Mỗi phần phải hợp lệ từ 0 đến 255

---

#### 13. LeetCode 126 - Word Ladder II
Link: https://leetcode.com/problems/word-ladder-ii/

**Hint:**
- Cần kết hợp BFS + backtracking
- BFS để tìm shortest structure, backtrack để dựng path

---

#### 14. LeetCode 282 - Expression Add Operators
Link: https://leetcode.com/problems/expression-add-operators/

**Hint:**
- Backtracking sinh biểu thức
- Phải lưu giá trị hiện tại và toán hạng trước đó để xử lý `*`

---

#### 15. LeetCode 212 - Word Search II
Link: https://leetcode.com/problems/word-search-ii/

**Hint:**
- Backtracking + Trie
- Trie giúp cắt nhánh rất mạnh

---

## 8. Pattern nâng cao cần nhớ

### 8.1. Sort + Skip Duplicate
Khi input có duplicate:
- sort trước
- trong vòng lặp, nếu `nums[i] == nums[i - 1]` và chưa dùng theo đúng pattern thì skip

---

### 8.2. Backtracking trên board
Rất hay dùng:
- đánh dấu đã dùng
- DFS 4 hướng / 8 hướng
- hoàn tác sau khi quay lui

---

### 8.3. Backtracking + Pruning
Muốn tối ưu:
- dừng sớm nếu chắc chắn nhánh không thể ra đáp án
- kiểm tra constraint càng sớm càng tốt

---

### 8.4. Backtracking + Trie
Dùng khi:
- cần tìm nhiều từ
- search trên board/string với shared prefix

---

## 9. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Viết pattern chọn → recurse → undo thành thạo
- [ ] Phân biệt subset / permutation / combination
- [ ] Dùng `start` và `used[]` đúng lúc
- [ ] Xử lý duplicate bằng sort + skip
- [ ] Làm các bài board search và constraint search
- [ ] Biết cách pruning để tránh TLE

---

## 10. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 78. Subsets
2. 46. Permutations
3. 77. Combinations
4. 17. Letter Combinations of a Phone Number
5. 39. Combination Sum
6. 90. Subsets II
7. 40. Combination Sum II
8. 131. Palindrome Partitioning
9. 79. Word Search
10. 51. N-Queens
11. 93. Restore IP Addresses
12. 37. Sudoku Solver
13. 212. Word Search II
14. 282. Expression Add Operators
15. 126. Word Ladder II

---

## 11. Gợi ý học như một mentor DSA

Khi gặp bài Backtracking, hãy tự hỏi:

- Mình đang xây cái gì? `path` là gì?
- Khi nào thì path trở thành đáp án hoàn chỉnh?
- Ở state hiện tại có những lựa chọn nào?
- Có cần `start`, `used[]`, hay sửa trực tiếp board không?
- Có thể pruning ở đâu?

Sau khi giải xong, hãy tự viết lại:

- State hiện tại gồm những gì?
- Thao tác undo là gì?
- Vì sao không bị thiếu hoặc trùng đáp án?

---

## 12. Nhiệm vụ tiếp theo
Sau Backtracking, bạn nên học tiếp:

- Trie
- Greedy
- Bit Manipulation

Vì nhiều bài nâng cao sẽ kết hợp:
- Backtracking + Trie
- Backtracking + Graph
- Backtracking + DP
- Backtracking + Constraint Propagation

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
