# 03 - Sliding Window

## Mục tiêu
Tổng hợp lý thuyết, ví dụ và bài tập LeetCode cho chủ đề Sliding Window.

## Nội dung# 03 - Sliding Window

## Mục tiêu
Chủ đề này giúp bạn làm quen với một kỹ thuật cực kỳ quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Xử lý các bài toán trên **subarray** / **substring**
- Tối ưu từ brute force `O(n^2)` xuống `O(n)`
- Duy trì một cửa sổ liên tiếp thỏa điều kiện
- Kết hợp với hash map, hash set, frequency array
- Nhận diện các bài longest / shortest / count thỏa ràng buộc

---

## 1. Lý thuyết cốt lõi

### 1.1. Sliding Window là gì?
Sliding Window là kỹ thuật dùng hai con trỏ `left` và `right` để biểu diễn một đoạn liên tiếp `[left...right]`.

Ta sẽ:
- mở rộng cửa sổ bằng cách tăng `right`
- thu hẹp cửa sổ bằng cách tăng `left`
- luôn duy trì một điều kiện nào đó trên cửa sổ

Kỹ thuật này đặc biệt mạnh khi đề bài liên quan đến:
- chuỗi con liên tiếp
- mảng con liên tiếp
- đoạn ngắn nhất / dài nhất thỏa điều kiện

---

### 1.2. Khi nào nên nghĩ đến Sliding Window?
Hãy nghĩ đến Sliding Window khi đề bài có các dấu hiệu:

- Có từ khóa **subarray**, **substring**, **contiguous**
- Cần tìm đoạn dài nhất / ngắn nhất
- Cần đếm số đoạn thỏa điều kiện
- Điều kiện có thể được cập nhật khi thêm/bớt 1 phần tử
- Bài toán có tính chất “cửa sổ đang xét”

---

### 1.3. Phân biệt với Two Pointers
- **Two Pointers**: hai con trỏ không nhất thiết duy trì một cửa sổ hợp lệ
- **Sliding Window**: luôn có ý tưởng giữ một đoạn liên tiếp và cập nhật trạng thái của đoạn đó

Ví dụ:
- Two Pointers: tìm cặp trong mảng sort
- Sliding Window: tìm substring dài nhất không lặp ký tự

---

## 2. Các pattern phổ biến

### 2.1. Fixed-size window
Cửa sổ có kích thước cố định `k`.

Ví dụ:
- maximum average subarray
- tổng lớn nhất của mọi đoạn dài `k`

```cpp 03-Sliding-Window/README.md
int windowSum = 0;
for (int i = 0; i < k; i++) windowSum += nums[i];

int ans = windowSum;
for (int right = k; right < nums.size(); right++) {
    windowSum += nums[right];
    windowSum -= nums[right - k];
    ans = max(ans, windowSum);
}
```

---

### 2.2. Variable-size window
Cửa sổ co giãn theo điều kiện.

Ví dụ:
- longest substring without repeating characters
- minimum size subarray sum
- longest repeating character replacement

```cpp 03-Sliding-Window/README.md
int left = 0;
for (int right = 0; right < s.size(); right++) {
    // thêm s[right] vào window

    while (window không hợp lệ) {
        // loại s[left] khỏi window
        left++;
    }

    // cập nhật đáp án
}
```

---

### 2.3. Window + frequency map
Rất hay dùng với string/array khi cần:
- đếm số lần xuất hiện
- kiểm tra ký tự trùng
- so khớp anagram
- cover đủ tập ký tự

---

## 3. Ý tưởng tư duy quan trọng

### 3.1. Tại sao Sliding Window tối ưu?
Brute force thường duyệt mọi đoạn `[i...j]`, dẫn đến `O(n^2)` hoặc tệ hơn.

Sliding Window tối ưu bằng cách:
- mỗi phần tử được thêm vào cửa sổ nhiều nhất 1 lần
- mỗi phần tử bị loại khỏi cửa sổ nhiều nhất 1 lần

Vì vậy tổng số lần di chuyển của `left` và `right` thường chỉ là `O(n)`.

---

### 3.2. Khi nào dùng được?
Sliding Window dùng tốt khi:
- điều kiện của cửa sổ có thể cập nhật incrementally
- thêm 1 phần tử / bớt 1 phần tử có thể update trạng thái nhanh

Ví dụ:
- tổng cửa sổ
- frequency count
- số ký tự distinct
- số phần tử vi phạm điều kiện

---

### 3.3. Khi nào khó dùng?
Sliding Window không phù hợp nếu:
- điều kiện không thể update nhanh khi bỏ phần tử bên trái
- bài toán không yêu cầu đoạn liên tiếp
- cần xét mọi subsequence thay vì substring/subarray

---

## 4. Template C++ thường dùng

### 4.1. Fixed-size window
```cpp 03-Sliding-Window/README.md
int windowSum = 0;
for (int i = 0; i < k; i++) windowSum += nums[i];

int ans = windowSum;
for (int right = k; right < nums.size(); right++) {
    windowSum += nums[right];
    windowSum -= nums[right - k];
    ans = max(ans, windowSum);
}
```

### 4.2. Variable-size window
```cpp 03-Sliding-Window/README.md
int left = 0, ans = 0;
unordered_map<char, int> freq;

for (int right = 0; right < s.size(); right++) {
    freq[s[right]]++;

    while (/* window invalid */) {
        freq[s[left]]--;
        left++;
    }

    ans = max(ans, right - left + 1);
}
```

### 4.3. Đếm số distinct trong window
```cpp 03-Sliding-Window/README.md
unordered_map<int, int> freq;
int distinct = 0;

for (int right = 0; right < nums.size(); right++) {
    if (freq[nums[right]] == 0) distinct++;
    freq[nums[right]]++;

    while (...) {
        freq[nums[left]]--;
        if (freq[nums[left]] == 0) distinct--;
        left++;
    }
}
```

---

## 5. Sai lầm thường gặp

### 5.1. Không xác định rõ điều kiện “window hợp lệ”
Trước khi code, phải trả lời rõ:
- Điều kiện nào khiến cửa sổ hợp lệ?
- Khi nào cần tăng `left`?
- Khi nào cập nhật đáp án?

---

### 5.2. Cập nhật đáp án sai thời điểm
Có bài:
- chỉ cập nhật khi window hợp lệ
- có bài lại cập nhật sau khi đã thu hẹp xong

Sai vị trí cập nhật `ans` là lỗi rất phổ biến.

---

### 5.3. Quên giảm tần suất khi thu hẹp cửa sổ
Nếu bạn tăng `right` có update map/set, thì khi tăng `left` cũng phải gỡ ảnh hưởng tương ứng.

---

### 5.4. Nhầm giữa “ít nhất” và “nhiều nhất”
Ví dụ:
- “at most K distinct”
- “at least K”
- “exactly K”

Đây là ba dạng rất khác nhau về logic.

---

## 6. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Best Time to Buy and Sell Stock
**LeetCode 121** - Easy  
Link: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

#### Đề bài
Cho mảng `prices`, tìm lợi nhuận lớn nhất từ một lần mua và một lần bán.

#### Ý tưởng
Giữ giá nhỏ nhất đã thấy trước đó, và tại mỗi ngày tính:
- lợi nhuận nếu bán hôm nay
- cập nhật đáp án lớn nhất

Có thể coi như một dạng quét cửa sổ tối ưu.

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp 03-Sliding-Window/README.md
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int minPrice = INT_MAX;
        int ans = 0;

        for (int price : prices) {
            minPrice = min(minPrice, price);
            ans = max(ans, price - minPrice);
        }

        return ans;
    }
};
```

#### Hint
- Mỗi ngày đóng vai trò là ngày bán
- Bạn chỉ cần biết giá mua nhỏ nhất trước đó

---

### Ví dụ 2: Longest Substring Without Repeating Characters
**LeetCode 3** - Medium  
Link: https://leetcode.com/problems/longest-substring-without-repeating-characters/

#### Đề bài
Tìm độ dài của chuỗi con dài nhất không chứa ký tự lặp.

#### Ý tưởng
Dùng cửa sổ `[left...right]` và hash map/set:
- mở rộng `right`
- nếu ký tự bị lặp, tăng `left` đến khi hợp lệ
- cập nhật độ dài lớn nhất

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(k)` với `k` là số ký tự khác nhau

#### Code C++
```cpp 03-Sliding-Window/README.md
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_map<char, int> freq;
        int left = 0, ans = 0;

        for (int right = 0; right < s.size(); right++) {
            freq[s[right]]++;

            while (freq[s[right]] > 1) {
                freq[s[left]]--;
                left++;
            }

            ans = max(ans, right - left + 1);
        }

        return ans;
    }
};
```

#### Hint
- Window hợp lệ khi mọi ký tự xuất hiện nhiều nhất 1 lần
- Nếu bị lặp, thu hẹp từ trái

---

### Ví dụ 3: Minimum Size Subarray Sum
**LeetCode 209** - Medium  
Link: https://leetcode.com/problems/minimum-size-subarray-sum/

#### Đề bài
Tìm độ dài nhỏ nhất của một subarray có tổng lớn hơn hoặc bằng `target`.

#### Ý tưởng
- Mở rộng `right` để tăng tổng
- Khi tổng đã đủ lớn, cố gắng thu hẹp từ trái để tìm đoạn ngắn hơn

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp 03-Sliding-Window/README.md
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int left = 0;
        int sum = 0;
        int ans = INT_MAX;

        for (int right = 0; right < nums.size(); right++) {
            sum += nums[right];

            while (sum >= target) {
                ans = min(ans, right - left + 1);
                sum -= nums[left];
                left++;
            }
        }

        return ans == INT_MAX ? 0 : ans;
    }
};
```

#### Hint
- Khi tổng chưa đủ → mở rộng
- Khi tổng đủ rồi → thu hẹp để tối ưu đáp án

---

## 7. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 121 - Best Time to Buy and Sell Stock
Link: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

**Hint:**
- Theo dõi giá nhỏ nhất trước đó
- Mỗi phần tử là một ngày bán tiềm năng

---

#### 2. LeetCode 643 - Maximum Average Subarray I
Link: https://leetcode.com/problems/maximum-average-subarray-i/

**Hint:**
- Fixed-size window độ dài `k`
- Cập nhật tổng bằng cách thêm phải, bớt trái

---

#### 3. LeetCode 1456 - Maximum Number of Vowels in a Substring of Given Length
Link: https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/

**Hint:**
- Fixed-size window
- Theo dõi số nguyên âm trong cửa sổ

---

### Mức Medium

#### 4. LeetCode 3 - Longest Substring Without Repeating Characters
Link: https://leetcode.com/problems/longest-substring-without-repeating-characters/

**Hint:**
- Window hợp lệ khi không có ký tự nào lặp
- Dùng map/set để theo dõi ký tự trong cửa sổ

---

#### 5. LeetCode 209 - Minimum Size Subarray Sum
Link: https://leetcode.com/problems/minimum-size-subarray-sum/

**Hint:**
- Tổng đủ lớn thì thu hẹp cửa sổ
- Tìm đoạn ngắn nhất nên mỗi lần hợp lệ phải thử co lại

---

#### 6. LeetCode 567 - Permutation in String
Link: https://leetcode.com/problems/permutation-in-string/

**Hint:**
- So khớp tần suất ký tự của cửa sổ độ dài cố định
- Một hoán vị của `s1` phải có cùng frequency

---

#### 7. LeetCode 438 - Find All Anagrams in a String
Link: https://leetcode.com/problems/find-all-anagrams-in-a-string/

**Hint:**
- Tương tự bài permutation in string
- Fixed-size window với frequency array/map

---

#### 8. LeetCode 1004 - Max Consecutive Ones III
Link: https://leetcode.com/problems/max-consecutive-ones-iii/

**Hint:**
- Window hợp lệ khi số lượng số 0 trong cửa sổ không vượt quá `k`
- Nếu vượt quá thì tăng `left`

---

#### 9. LeetCode 424 - Longest Repeating Character Replacement
Link: https://leetcode.com/problems/longest-repeating-character-replacement/

**Hint:**
- Theo dõi tần suất ký tự nhiều nhất trong cửa sổ
- Nếu số ký tự cần thay > `k` thì window invalid

---

#### 10. LeetCode 904 - Fruit Into Baskets
Link: https://leetcode.com/problems/fruit-into-baskets/

**Hint:**
- Bài toán tương đương longest subarray with at most 2 distinct values
- Dùng map đếm tần suất

---

### Mức Medium / Hard

#### 11. LeetCode 76 - Minimum Window Substring
Link: https://leetcode.com/problems/minimum-window-substring/

**Hint:**
- Dùng hash map cho chuỗi cần cover
- Mở rộng để đủ ký tự, thu hẹp để tối ưu độ dài

---

#### 12. LeetCode 239 - Sliding Window Maximum
Link: https://leetcode.com/problems/sliding-window-maximum/

**Hint:**
- Đây là bài sliding window rất nổi tiếng
- Dùng deque để giữ chỉ số các phần tử có giá trị giảm dần

---

#### 13. LeetCode 930 - Binary Subarrays With Sum
Link: https://leetcode.com/problems/binary-subarrays-with-sum/

**Hint:**
- Có thể giải bằng prefix sum + hash map
- Hoặc biến đổi qua kỹ thuật at most

---

#### 14. LeetCode 1248 - Count Number of Nice Subarrays
Link: https://leetcode.com/problems/count-number-of-nice-subarrays/

**Hint:**
- Đếm subarray có đúng `k` số lẻ
- Dùng kỹ thuật `exactly(k) = atMost(k) - atMost(k - 1)`

---

#### 15. LeetCode 992 - Subarrays with K Different Integers
Link: https://leetcode.com/problems/subarrays-with-k-different-integers/

**Hint:**
- Dùng công thức:
  `exactlyK = atMostK - atMost(K - 1)`
- Đây là pattern rất quan trọng

---

## 8. Pattern nâng cao cần nhớ

### 8.1. At most K
Đếm số subarray có **nhiều nhất K** phần tử/ký tự đặc biệt.

Đây là pattern rất mạnh:
```cpp 03-Sliding-Window/README.md
long long atMostK(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    int left = 0;
    long long ans = 0;

    for (int right = 0; right < nums.size(); right++) {
        if (freq[nums[right]] == 0) k--;
        freq[nums[right]]++;

        while (k < 0) {
            freq[nums[left]]--;
            if (freq[nums[left]] == 0) k++;
            left++;
        }

        ans += right - left + 1;
    }

    return ans;
}
```

---

### 8.2. Exactly K
Nhiều bài “đúng K” có thể biến thành:

```text
exactly(K) = atMost(K) - atMost(K - 1)
```

Pattern này rất quan trọng trong các bài:
- K distinct
- đúng K số lẻ
- đúng K phần tử thỏa điều kiện

---

## 9. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Nhận ra bài toán substring/subarray liên tiếp
- [ ] Phân biệt fixed-size window và variable-size window
- [ ] Dùng hash map/frequency array trong window
- [ ] Viết đúng logic mở rộng và thu hẹp cửa sổ
- [ ] Thành thạo pattern `atMost(K)` và `exactly(K)`
- [ ] Kết hợp Sliding Window với deque cho bài maximum/minimum

---

## 10. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 643. Maximum Average Subarray I  
2. 1456. Maximum Number of Vowels in a Substring of Given Length  
3. 121. Best Time to Buy and Sell Stock  
4. 3. Longest Substring Without Repeating Characters  
5. 209. Minimum Size Subarray Sum  
6. 567. Permutation in String  
7. 438. Find All Anagrams in a String  
8. 1004. Max Consecutive Ones III  
9. 904. Fruit Into Baskets  
10. 424. Longest Repeating Character Replacement  
11. 76. Minimum Window Substring  
12. 239. Sliding Window Maximum  
13. 930. Binary Subarrays With Sum  
14. 1248. Count Number of Nice Subarrays  
15. 992. Subarrays with K Different Integers

---

## 11. Gợi ý học như một mentor DSA

Khi gặp bài Sliding Window, hãy tự hỏi:

- Đây có phải subarray/substring liên tiếp không?
- Cửa sổ của mình đang lưu thông tin gì?
- Điều kiện nào khiến cửa sổ hợp lệ / không hợp lệ?
- Khi tăng `right`, mình phải update gì?
- Khi tăng `left`, mình phải rollback gì?
- Bài này là longest, shortest hay count?

Sau khi giải xong, hãy tự viết lại:

- Window state là gì?
- Invariant của window là gì?
- Vì sao mỗi phần tử chỉ vào/ra cửa sổ tối đa 1 lần?

---

## 12. Nhiệm vụ tiếp theo
Sau Sliding Window, bạn nên học tiếp:

- Stack & Queue
- Binary Search
- Linked List

Vì nhiều bài thực chiến sẽ kết hợp:
- Sliding Window + Hashing
- Sliding Window + Deque
- Sliding Window + Two Pointers

---

Chúc bạn luyện tốt. Nếu muốn, ở bước tiếp theo mình có thể tạo luôn:
1. **các file lời giải C++ mẫu** trong `03-Sliding-Window/solutions/`, hoặc  
2. **README cho chủ đề Stack & Queue** theo format tương tự.

- Lý thuyết
- Bài tập ví dụ
- Bài tập luyện tập

## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
