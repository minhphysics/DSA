# 10 - Dynamic Programming

## Mục tiêu
Chủ đề này giúp bạn nắm được một trong những kỹ thuật khó nhưng cực kỳ quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu bản chất của **Dynamic Programming (DP)**
- Nhận diện bài có **overlapping subproblems** và **optimal substructure**
- Thành thạo top-down memoization và bottom-up tabulation
- Giải các nhóm bài 1D DP, 2D DP, knapsack, subsequence, interval DP
- Viết code C++ rõ ràng, tránh nhầm state và transition

---

## 1. Lý thuyết cốt lõi

### 1.1. Dynamic Programming là gì?
Dynamic Programming là kỹ thuật giải bài toán bằng cách:
- chia bài toán thành các bài toán con
- lưu kết quả bài toán con để không tính lại nhiều lần

DP thường dùng khi bài toán có:
- **Overlapping Subproblems**: bài toán con bị lặp lại
- **Optimal Substructure**: lời giải tối ưu của bài toán lớn xây từ lời giải tối ưu của bài toán con

---

### 1.2. Hai cách triển khai chính

#### Top-down (Memoization)
- Viết recursion như brute force
- Thêm memo để cache kết quả

#### Bottom-up (Tabulation)
- Xây dần lời giải từ bài toán nhỏ nhất
- Không cần recursion

---

### 1.3. Khi nào nên nghĩ đến DP?
Hãy nghĩ đến DP khi đề bài có các dấu hiệu:

- Tìm **max / min / count / number of ways**
- Có nhiều lựa chọn ở mỗi bước
- Brute force recursion bị lặp trạng thái
- Bài toán liên quan đến:
  - subsequence
  - partition
  - path
  - robbery
  - stock
  - palindrome
  - edit distance

---

## 2. Tư duy nền tảng của DP

### 2.1. State là gì?
State là biến mô tả bài toán con.

Ví dụ:
- `dp[i]`: đáp án tốt nhất đến vị trí `i`
- `dp[i][j]`: đáp án trên đoạn từ `i` đến `j`
- `dp[i][w]`: đáp án khi xét `i` phần tử với capacity `w`

---

### 2.2. Transition là gì?
Transition là công thức nối từ state hiện tại đến state khác.

Ví dụ:
```text
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
```

---

### 2.3. Base Case là gì?
Base case là trạng thái nhỏ nhất / đơn giản nhất đã biết đáp án.

Ví dụ:
- `dp[0] = ...`
- `dp[1] = ...`

---

### 2.4. Câu hỏi mentor quan trọng nhất
Khi làm DP, hãy luôn tự hỏi:

1. **State của mình là gì?**
2. **Chuyển trạng thái như thế nào?**
3. **Base case là gì?**
4. **Đáp án nằm ở đâu?**

---

## 3. Pattern cực kỳ quan trọng

### 3.1. 1D DP
Thường dùng khi đáp án tại vị trí `i` phụ thuộc vài vị trí trước đó.

Ví dụ:
- Climbing Stairs
- House Robber
- Min Cost Climbing Stairs

```cpp
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
```

---

### 3.2. 2D DP
Dùng khi state cần 2 chiều:
- vị trí trong 2 chuỗi
- subarray `[i...j]`
- số lượng item và capacity

---

### 3.3. Knapsack Pattern
Rất quan trọng trong:
- subset sum
- partition equal subset sum
- target sum
- coin change

---

### 3.4. DP trên chuỗi
Hay gặp trong:
- longest common subsequence
- edit distance
- palindrome substring/subsequence

---

### 3.5. Decision DP
Tại mỗi bước có lựa chọn:
- lấy hay không lấy
- đi trái hay đi phải
- cắt hay không cắt

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. DP không phải là "học thuộc công thức"
DP là quá trình mô hình hóa bài toán.

Bạn phải học cách:
- phát hiện state
- viết recurrence
- tối ưu bộ nhớ nếu cần

---

### 4.2. Bắt đầu từ brute force recursion
Cách học DP tốt nhất:
1. Viết recursion brute force
2. Nhận ra trạng thái bị lặp
3. Thêm memo
4. Nếu cần, chuyển sang bottom-up

---

### 4.3. Đừng nhảy vào code quá sớm
Trước khi code, hãy viết ra:
- state
- transition
- base case
- thứ tự điền bảng

---

## 5. Template C++ thường dùng

### 5.1. Top-down memoization
```cpp
class Solution {
public:
    vector<int> memo;

    int solve(int i, vector<int>& nums) {
        if (i >= nums.size()) return 0;
        if (memo[i] != -1) return memo[i];

        return memo[i] = max(
            solve(i + 1, nums),
            nums[i] + solve(i + 2, nums)
        );
    }
};
```

### 5.2. Bottom-up 1D DP
```cpp
vector<int> dp(n + 1, 0);
dp[0] = ...;
dp[1] = ...;

for (int i = 2; i <= n; i++) {
    dp[i] = ...;
}
```

### 5.3. Bottom-up 2D DP
```cpp
vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
        dp[i][j] = ...;
    }
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Chọn state sai
Nếu state không đủ mô tả bài toán con, transition sẽ sai hoặc thiếu thông tin.

---

### 6.2. Base case thiếu hoặc sai
Chỉ cần sai base case, toàn bộ DP sai theo.

---

### 6.3. Nhầm giữa subsequence và substring
- **Substring**: liên tiếp
- **Subsequence**: không cần liên tiếp

Đây là chỗ rất nhiều bài DP đánh lừa người học.

---

### 6.4. Dùng DP khi greedy mới đúng
Không phải bài tối ưu nào cũng là DP.
Một số bài phù hợp greedy hơn.

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Climbing Stairs
**LeetCode 70** - Easy
Link: https://leetcode.com/problems/climbing-stairs/

#### Đề bài
Có `n` bậc thang, mỗi lần đi 1 hoặc 2 bậc. Hỏi có bao nhiêu cách đi đến đỉnh.

#### Ý tưởng
Để đến bậc `i`, ta có thể:
- đi từ `i - 1`
- hoặc từ `i - 2`

Nên:
```text
dp[i] = dp[i - 1] + dp[i - 2]
```

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)` hoặc `O(1)` tối ưu

#### Code C++
```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 2) return n;

        vector<int> dp(n + 1, 0);
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        return dp[n];
    }
};
```

#### Hint
- Muốn đến bậc hiện tại thì trước đó ở đâu?
- Đây là Fibonacci biến thể

---

### Ví dụ 2: House Robber
**LeetCode 198** - Medium
Link: https://leetcode.com/problems/house-robber/

#### Đề bài
Mỗi nhà có một lượng tiền, không được trộm hai nhà liền kề. Tìm số tiền lớn nhất có thể trộm.

#### Ý tưởng
Tại nhà `i`, có 2 lựa chọn:
- không rob nhà `i` → `dp[i - 1]`
- rob nhà `i` → `dp[i - 2] + nums[i]`

Nên:
```text
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
```

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)` hoặc `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int rob(vector<int>& nums) {
        int n = nums.size();
        if (n == 1) return nums[0];

        vector<int> dp(n, 0);
        dp[0] = nums[0];
        dp[1] = max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
        }

        return dp[n - 1];
    }
};
```

#### Hint
- Ở mỗi vị trí chỉ có 2 quyết định: lấy hay bỏ
- Nếu lấy thì phải bỏ nhà ngay trước đó

---

### Ví dụ 3: Longest Common Subsequence
**LeetCode 1143** - Medium
Link: https://leetcode.com/problems/longest-common-subsequence/

#### Đề bài
Cho 2 chuỗi, tìm độ dài subsequence chung dài nhất.

#### Ý tưởng
Gọi `dp[i][j]` là LCS của:
- `text1[0...i-1]`
- `text2[0...j-1]`

Nếu ký tự cuối giống nhau:
```text
dp[i][j] = dp[i - 1][j - 1] + 1
```

Nếu khác:
```text
dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
```

#### Độ phức tạp
- Time: `O(n * m)`
- Space: `O(n * m)`

#### Code C++
```cpp
class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        int n = text1.size(), m = text2.size();
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (text1[i - 1] == text2[j - 1]) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        return dp[n][m];
    }
};
```

#### Hint
- So sánh ký tự cuối cùng của hai prefix
- Nếu không match thì thử bỏ một bên

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Easy / Medium

#### 1. LeetCode 70 - Climbing Stairs
Link: https://leetcode.com/problems/climbing-stairs/

**Hint:**
- `dp[i]` phụ thuộc `dp[i - 1]` và `dp[i - 2]`

---

#### 2. LeetCode 746 - Min Cost Climbing Stairs
Link: https://leetcode.com/problems/min-cost-climbing-stairs/

**Hint:**
- Muốn đến bậc `i`, có thể từ `i - 1` hoặc `i - 2`

---

#### 3. LeetCode 198 - House Robber
Link: https://leetcode.com/problems/house-robber/

**Hint:**
- Lấy hoặc không lấy nhà hiện tại

---

#### 4. LeetCode 213 - House Robber II
Link: https://leetcode.com/problems/house-robber-ii/

**Hint:**
- Nhà đầu và cuối kề nhau
- Tách thành 2 bài House Robber thường

---

#### 5. LeetCode 300 - Longest Increasing Subsequence
Link: https://leetcode.com/problems/longest-increasing-subsequence/

**Hint:**
- DP cổ điển: `dp[i] = LIS kết thúc tại i`

---

### Mức Medium

#### 6. LeetCode 1143 - Longest Common Subsequence
Link: https://leetcode.com/problems/longest-common-subsequence/

**Hint:**
- Nếu ký tự hiện tại bằng nhau, lấy chéo + 1
- Nếu không, lấy max của bỏ trái hoặc bỏ phải

---

#### 7. LeetCode 322 - Coin Change
Link: https://leetcode.com/problems/coin-change/

**Hint:**
- `dp[x]` = số coin ít nhất để tạo ra tổng `x`

---

#### 8. LeetCode 416 - Partition Equal Subset Sum
Link: https://leetcode.com/problems/partition-equal-subset-sum/

**Hint:**
- Quy về subset sum bằng `total / 2`

---

#### 9. LeetCode 62 - Unique Paths
Link: https://leetcode.com/problems/unique-paths/

**Hint:**
- Đến ô `(i, j)` chỉ có thể từ trên hoặc trái

---

#### 10. LeetCode 5 - Longest Palindromic Substring
Link: https://leetcode.com/problems/longest-palindromic-substring/

**Hint:**
- Có thể giải bằng DP hoặc expand around center
- Nếu dùng DP: `dp[i][j]` cho biết `s[i..j]` có palindrome không

---

### Mức Medium / Hard

#### 11. LeetCode 518 - Coin Change II
Link: https://leetcode.com/problems/coin-change-ii/

**Hint:**
- Đếm số cách, không phải số coin ít nhất
- Chú ý thứ tự vòng lặp

---

#### 12. LeetCode 139 - Word Break
Link: https://leetcode.com/problems/word-break/

**Hint:**
- `dp[i]` cho biết prefix đầu dài `i` có tách được không

---

#### 13. LeetCode 72 - Edit Distance
Link: https://leetcode.com/problems/edit-distance/

**Hint:**
- 3 thao tác: insert, delete, replace
- `dp[i][j]` là edit distance của 2 prefix

---

#### 14. LeetCode 97 - Interleaving String
Link: https://leetcode.com/problems/interleaving-string/

**Hint:**
- 2D DP trên số ký tự đã dùng từ `s1` và `s2`

---

#### 15. LeetCode 312 - Burst Balloons
Link: https://leetcode.com/problems/burst-balloons/

**Hint:**
- Interval DP
- Nghĩ theo "quả bóng cuối cùng bị nổ trong đoạn"

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Space Optimization
Nếu state chỉ phụ thuộc vài dòng/cột trước:
- có thể tối ưu từ `O(n)` xuống `O(1)`
- hoặc `O(n*m)` xuống `O(m)`

---

### 9.2. Knapsack
Pattern rất lớn và quan trọng:
- 0/1 Knapsack
- Unbounded Knapsack
- Subset Sum
- Partition
- Coin Change

---

### 9.3. DP trên chuỗi
Rất hay gặp:
- LCS
- Edit Distance
- Palindrome
- Word Break

---

### 9.4. Interval DP
Dùng khi bài toán nằm trên một đoạn `[i..j]`.

Ví dụ:
- Burst Balloons
- Matrix Chain Multiplication
- Palindrome partitioning kiểu nâng cao

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Xác định state, transition, base case
- [ ] Chuyển từ brute force recursion sang memoization
- [ ] Viết bottom-up 1D và 2D DP
- [ ] Nhận ra knapsack / subsequence / string DP
- [ ] Phân biệt đếm số cách và tối ưu giá trị
- [ ] Tối ưu bộ nhớ khi cần

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 70. Climbing Stairs
2. 746. Min Cost Climbing Stairs
3. 198. House Robber
4. 213. House Robber II
5. 62. Unique Paths
6. 300. Longest Increasing Subsequence
7. 1143. Longest Common Subsequence
8. 322. Coin Change
9. 416. Partition Equal Subset Sum
10. 139. Word Break
11. 5. Longest Palindromic Substring
12. 72. Edit Distance
13. 97. Interleaving String
14. 518. Coin Change II
15. 312. Burst Balloons

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài DP, hãy tự hỏi:

- State nhỏ nhất để mô tả bài toán con là gì?
- Mình có những lựa chọn nào ở state hiện tại?
- Transition viết ra sao?
- Base case là gì?
- Đáp án nằm ở state nào?

Sau khi giải xong, hãy tự viết lại:

- Nếu không dùng memo thì bị lặp ở đâu?
- Vì sao recurrence là đúng?
- Có tối ưu bộ nhớ được không?

---

## 13. Nhiệm vụ tiếp theo
Sau Dynamic Programming, bạn nên học tiếp:

- Backtracking
- Greedy
- Bit Manipulation

Vì nhiều bài nâng cao sẽ kết hợp:
- DP + Graph
- DP + Binary Search
- DP + Greedy
- DP + Trie / Bitmask

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
