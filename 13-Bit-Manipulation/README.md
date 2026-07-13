# 13 - Bit Manipulation

## Mục tiêu
Chủ đề này giúp bạn nắm được một kỹ thuật rất quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cách thao tác với bit trong C++
- Nhận diện các bài XOR, AND, OR, shift, mask
- Thành thạo pattern kiểm tra bit, bật/tắt bit, đếm bit
- Giải các bài unique number, subset bằng bitmask, binary tricks
- Viết code C++ gọn, tối ưu và tránh lỗi precedence

---

## 1. Lý thuyết cốt lõi

### 1.1. Bit là gì?
Mọi số nguyên trong máy tính đều được biểu diễn dưới dạng nhị phân.

Ví dụ:
- `5 = 101`
- `6 = 110`
- `5 ^ 6 = 011 = 3`

Các toán tử bitwise trong C++:
- `&` : AND
- `|` : OR
- `^` : XOR
- `~` : NOT
- `<<` : left shift
- `>>` : right shift

---

### 1.2. Ý nghĩa các phép toán quan trọng

#### AND `&`
Bit chỉ là `1` khi cả hai bit đều là `1`.

```text
1 & 1 = 1
1 & 0 = 0
0 & 0 = 0
```

#### OR `|`
Bit là `1` nếu ít nhất một bit là `1`.

#### XOR `^`
Bit là `1` nếu hai bit khác nhau.

```text
1 ^ 1 = 0
1 ^ 0 = 1
0 ^ 0 = 0
```

XOR có các tính chất rất hay:
- `a ^ a = 0`
- `a ^ 0 = a`
- giao hoán, kết hợp

#### Shift
- `x << k` tương đương nhân `2^k`
- `x >> k` tương đương chia `2^k` với số không âm

---

### 1.3. Khi nào nên nghĩ đến Bit Manipulation?
Hãy nghĩ đến bit khi đề bài có các dấu hiệu:

- Làm việc với nhị phân
- Cần tối ưu trạng thái nhỏ
- Có từ khóa:
  - XOR
  - power of two
  - single number
  - subset
  - bitmask
  - parity
- Cần kiểm tra/chỉnh sửa một flag
- Có số lượng phần tử nhỏ nhưng cần xét mọi tập con

---

## 2. Pattern cực kỳ quan trọng

### 2.1. Kiểm tra bit thứ i
```cpp
bool isSet = (x >> i) & 1;
```

Hoặc:
```cpp
bool isSet = x & (1 << i);
```

---

### 2.2. Bật / tắt / đảo bit
```cpp
x |= (1 << i);   // bật bit i
x &= ~(1 << i);  // tắt bit i
x ^= (1 << i);   // đảo bit i
```

---

### 2.3. Xóa bit 1 thấp nhất
```cpp
x &= (x - 1);
```

Pattern này rất nổi tiếng:
- mỗi lần xóa một bit 1 thấp nhất
- dùng để đếm số bit 1

---

### 2.4. Lấy bit 1 thấp nhất
```cpp
int lowbit = x & (-x);
```

---

### 2.5. Duyệt mọi subset bằng bitmask
Nếu có `n` phần tử, mọi subset có thể biểu diễn bằng mask từ `0` đến `(1 << n) - 1`.

```cpp
for (int mask = 0; mask < (1 << n); mask++) {
    for (int i = 0; i < n; i++) {
        if (mask & (1 << i)) {
            // phần tử i được chọn
        }
    }
}
```

---

## 3. Ý tưởng tư duy quan trọng

### 3.1. XOR là vũ khí cực mạnh
Rất nhiều bài bit nổi tiếng dùng XOR vì:
- cặp giống nhau tự triệt tiêu
- chỉ giữ lại phần tử khác biệt

Ví dụ:
- Single Number
- Find the Difference
- Missing Number kiểu đặc biệt

---

### 3.2. Bitmask là cách nén trạng thái
Nếu `n` nhỏ, ta có thể dùng một số nguyên để biểu diễn tập phần tử đang chọn.

Ví dụ:
- subset
- visited state
- DP bitmask
- graph TSP-like problems

---

### 3.3. Không phải bài bit nào cũng cần "mánh"
Nhiều bài bit thực chất chỉ cần:
- hiểu biểu diễn nhị phân
- áp dụng phép toán cơ bản đúng chỗ

---

## 4. Template C++ thường dùng

### 4.1. Đếm bit 1
```cpp
int countBits(int x) {
    int cnt = 0;
    while (x) {
        x &= (x - 1);
        cnt++;
    }
    return cnt;
}
```

### 4.2. Kiểm tra power of two
```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

### 4.3. Duyệt subset bằng bitmask
```cpp
vector<vector<int>> subsets;
for (int mask = 0; mask < (1 << nums.size()); mask++) {
    vector<int> subset;
    for (int i = 0; i < nums.size(); i++) {
        if (mask & (1 << i)) {
            subset.push_back(nums[i]);
        }
    }
    subsets.push_back(subset);
}
```

---

## 5. Sai lầm thường gặp

### 5.1. Quên ưu tiên toán tử
Ví dụ:
```cpp
if (x & 1 == 0)   // sai ý nghĩa do precedence
```

Nên viết:
```cpp
if ((x & 1) == 0)
```

---

### 5.2. Dùng `1 << i` với `i` quá lớn
Nếu `i` lớn, có thể gây overflow với `int`.
Khi cần, dùng:
```cpp
1LL << i
```

---

### 5.3. Nhầm signed và unsigned
Bit operation với số âm đôi khi gây khó hiểu.
Trong LeetCode thường nên cẩn thận khi shift số âm.

---

### 5.4. Dùng bit khi giải pháp thường đơn giản hơn
Không phải bài nào có số nhị phân cũng phải dùng trick phức tạp.

---

## 6. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Single Number
**LeetCode 136** - Easy
Link: https://leetcode.com/problems/single-number/

#### Đề bài
Mỗi phần tử xuất hiện 2 lần, chỉ có 1 phần tử xuất hiện 1 lần. Tìm phần tử đó.

#### Ý tưởng
Dùng XOR:
- cặp giống nhau triệt tiêu
- còn lại phần tử duy nhất

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int ans = 0;
        for (int x : nums) ans ^= x;
        return ans;
    }
};
```

#### Hint
- `a ^ a = 0`
- XOR toàn bộ mảng

---

### Ví dụ 2: Number of 1 Bits
**LeetCode 191** - Easy
Link: https://leetcode.com/problems/number-of-1-bits/

#### Đề bài
Đếm số bit `1` trong biểu diễn nhị phân của số nguyên không âm.

#### Ý tưởng
Mỗi lần dùng:
```text
n &= (n - 1)
```
sẽ xóa đi bit 1 thấp nhất.

#### Độ phức tạp
- Time: `O(number of set bits)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int hammingWeight(uint32_t n) {
        int count = 0;
        while (n) {
            n &= (n - 1);
            count++;
        }
        return count;
    }
};
```

#### Hint
- Đừng nhất thiết duyệt đủ 32 bit
- Có trick xóa bit 1 thấp nhất

---

### Ví dụ 3: Counting Bits
**LeetCode 338** - Easy
Link: https://leetcode.com/problems/counting-bits/

#### Đề bài
Với mỗi số từ `0` đến `n`, tính số bit 1 của nó.

#### Ý tưởng DP + bit:
```text
bits[i] = bits[i >> 1] + (i & 1)
```

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<int> countBits(int n) {
        vector<int> dp(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            dp[i] = dp[i >> 1] + (i & 1);
        }
        return dp;
    }
};
```

#### Hint
- Bỏ bit cuối cùng bằng `i >> 1`
- Bit cuối là `i & 1`

---

## 7. Bài tập luyện tập theo mức độ

---

### Mức Easy / Medium

#### 1. LeetCode 136 - Single Number
Link: https://leetcode.com/problems/single-number/

**Hint:**
- XOR toàn bộ mảng

---

#### 2. LeetCode 191 - Number of 1 Bits
Link: https://leetcode.com/problems/number-of-1-bits/

**Hint:**
- Dùng `n &= (n - 1)`

---

#### 3. LeetCode 338 - Counting Bits
Link: https://leetcode.com/problems/counting-bits/

**Hint:**
- `dp[i] = dp[i >> 1] + (i & 1)`

---

#### 4. LeetCode 231 - Power of Two
Link: https://leetcode.com/problems/power-of-two/

**Hint:**
- Số là power of two nếu chỉ có đúng 1 bit 1

---

#### 5. LeetCode 268 - Missing Number
Link: https://leetcode.com/problems/missing-number/

**Hint:**
- Có thể dùng XOR hoặc công thức tổng

---

### Mức Medium

#### 6. LeetCode 137 - Single Number II
Link: https://leetcode.com/problems/single-number-ii/

**Hint:**
- Các số khác xuất hiện 3 lần
- Xét từng bit độc lập theo modulo 3

---

#### 7. LeetCode 201 - Bitwise AND of Numbers Range
Link: https://leetcode.com/problems/bitwise-and-of-numbers-range/

**Hint:**
- Tìm prefix nhị phân chung của `left` và `right`

---

#### 8. LeetCode 78 - Subsets
Link: https://leetcode.com/problems/subsets/

**Hint:**
- Có thể giải bằng backtracking hoặc bitmask

---

#### 9. LeetCode 318 - Maximum Product of Word Lengths
Link: https://leetcode.com/problems/maximum-product-of-word-lengths/

**Hint:**
- Dùng bitmask 26 bit để biểu diễn ký tự xuất hiện trong từ

---

#### 10. LeetCode 1318 - Minimum Flips to Make a OR b Equal to c
Link: https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/

**Hint:**
- Xét từng bit độc lập

---

### Mức Medium / Hard

#### 11. LeetCode 260 - Single Number III
Link: https://leetcode.com/problems/single-number-iii/

**Hint:**
- XOR toàn bộ để tìm bit khác nhau giữa 2 số cần tìm
- Chia mảng thành 2 nhóm theo bit đó

---

#### 12. LeetCode 421 - Maximum XOR of Two Numbers in an Array
Link: https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/

**Hint:**
- Có thể dùng binary trie
- Hoặc greedy với prefix set

---

#### 13. LeetCode 89 - Gray Code
Link: https://leetcode.com/problems/gray-code/

**Hint:**
- Công thức kinh điển: `i ^ (i >> 1)`

---

#### 14. LeetCode 1239 - Maximum Length of a Concatenated String with Unique Characters
Link: https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/

**Hint:**
- Mỗi string có thể nén thành bitmask
- Kết hợp backtracking/bitmask

---

#### 15. LeetCode 847 - Shortest Path Visiting All Nodes
Link: https://leetcode.com/problems/shortest-path-visiting-all-nodes/

**Hint:**
- BFS + bitmask state
- State là `(node, visitedMask)`

---

## 8. Pattern nâng cao cần nhớ

### 8.1. XOR cancellation
Rất hay cho các bài:
- single number
- missing / difference
- parity

---

### 8.2. Bitmask state compression
Dùng khi số phần tử nhỏ:
- subset enumeration
- visited states
- DP bitmask

---

### 8.3. Binary Trie
Pattern mạnh cho:
- maximum XOR
- prefix bit queries

---

## 9. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Thao tác bật/tắt/kiểm tra bit
- [ ] Hiểu và dùng XOR thành thạo
- [ ] Đếm bit 1 hiệu quả
- [ ] Dùng bitmask để duyệt subset
- [ ] Nhận ra khi nào state có thể nén bằng bitmask
- [ ] Tránh lỗi precedence và overflow khi shift

---

## 10. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 136. Single Number
2. 191. Number of 1 Bits
3. 231. Power of Two
4. 338. Counting Bits
5. 268. Missing Number
6. 201. Bitwise AND of Numbers Range
7. 137. Single Number II
8. 78. Subsets
9. 318. Maximum Product of Word Lengths
10. 1318. Minimum Flips to Make a OR b Equal to c
11. 260. Single Number III
12. 89. Gray Code
13. 421. Maximum XOR of Two Numbers in an Array
14. 1239. Maximum Length of a Concatenated String with Unique Characters
15. 847. Shortest Path Visiting All Nodes

---

## 11. Gợi ý học như một mentor DSA

Khi gặp bài Bit Manipulation, hãy tự hỏi:

- Mỗi bit có thể được xét độc lập không?
- XOR có giúp triệt tiêu thông tin dư không?
- Có thể nén trạng thái thành bitmask không?
- Có đang cần một flag boolean cho nhiều phần tử nhỏ không?
- Bài này nên dùng trick bit hay chỉ cần hiểu binary representation?

Sau khi giải xong, hãy tự viết lại:

- Toán tử bit nào là cốt lõi của lời giải?
- Vì sao bitmask giúp tối ưu?
- Có rủi ro precedence / overflow nào không?

---

## 12. Nhiệm vụ tiếp theo
Sau Bit Manipulation, bạn nên học tiếp:

- Greedy
- Intervals
- Dynamic Programming nâng cao

Vì nhiều bài nâng cao sẽ kết hợp:
- Bitmask + DP
- Bit + Trie
- Bit + Graph BFS state compression

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
