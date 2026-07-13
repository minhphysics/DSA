# 14 - Greedy

## Mục tiêu
Chủ đề này giúp bạn nắm được một tư duy giải bài rất quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu bản chất của **Greedy**
- Nhận diện bài có lựa chọn cục bộ tối ưu dẫn đến lời giải toàn cục
- Thành thạo các pattern interval scheduling, jump game, sort + greedy
- Giải các bài minimum/maximum với quyết định tối ưu từng bước
- Phân biệt khi nào greedy đúng, khi nào cần DP

---

## 1. Lý thuyết cốt lõi

### 1.1. Greedy là gì?
Greedy là chiến lược:
- ở mỗi bước, chọn phương án có vẻ tốt nhất ngay lúc đó
- hy vọng dẫn tới lời giải tối ưu toàn cục

Khác với DP:
- Greedy không xét hết mọi khả năng
- Greedy dựa trên cấu trúc bài toán cho phép "quyết định cục bộ đúng"

---

### 1.2. Khi nào nên nghĩ đến Greedy?
Hãy nghĩ đến greedy khi đề bài có các dấu hiệu:

- Cần min / max số thao tác
- Có thể sort trước rồi ra quyết định
- Quyết định hiện tại không làm hỏng tối ưu về sau
- Có từ khóa:
  - minimum number
  - maximum number
  - can reach
  - non-overlapping
  - schedule
  - merge
- Bài có thể duyệt từ trái sang phải và duy trì một invariant

---

### 1.3. Điều khó nhất của greedy
Khó nhất không phải code, mà là:
- nhận ra greedy có đúng hay không

Một lời giải greedy thường cần một trong hai kiểu trực giác/chứng minh:
- **exchange argument**
- **staying ahead**
- hoặc trực giác cấu trúc rất rõ ràng

---

## 2. Pattern cực kỳ quan trọng

### 2.1. Sort + Greedy
Rất nhiều bài greedy bắt đầu bằng việc sort.

Ví dụ:
- Merge Intervals
- Non-overlapping Intervals
- Minimum Number of Arrows to Burst Balloons
- Task assignment kiểu sort hai đầu

---

### 2.2. Interval Scheduling
Pattern kinh điển:
- muốn chọn được nhiều interval nhất
- hãy ưu tiên interval kết thúc sớm nhất

---

### 2.3. Greedy theo "reach"
Dùng trong:
- Jump Game
- Jump Game II

Ý tưởng:
- theo dõi xa nhất có thể đi tới
- nếu luôn duy trì reach tốt nhất thì không cần xét lại mọi lựa chọn

---

### 2.4. Greedy với heap
Nhiều bài greedy nâng cao dùng heap để:







- ví dụ course schedule, task scheduler, IPO

---

## 3. Ý tưởng tư duy quan trọng

### 3.1. Greedy thường rất ngắn nhưng không dễ nghĩ
Một khi đã nhận ra greedy đúng:
- code thường rất ngắn
- độ phức tạp tốt

Nhưng phải hiểu **vì sao quyết định cục bộ là an toàn**.

---

### 3.2. Nếu không chắc greedy đúng, hãy thử phản ví dụ
Cách kiểm tra rất hữu ích:
- thử tự tạo test mà greedy có thể fail
- nếu fail, có thể bài này cần DP hoặc search khác

---

### 3.3. Greedy hay đi cùng invariant
Ví dụ:
- `maxReach` là vị trí xa nhất có thể đạt
- `end` là biên của số bước hiện tại
- `prevEnd` là interval kết thúc sớm nhất đang giữ

---

## 4. Template C++ thường dùng

### 4.1. Sort intervals rồi duyệt
```cpp
sort(intervals.begin(), intervals.end());

vector<vector<int>> ans;
ans.push_back(intervals[0]);

for (int i = 1; i < intervals.size(); i++) {
    if (intervals[i][0] <= ans.back()[1]) {
        ans.back()[1] = max(ans.back()[1], intervals[i][1]);
    } else {
        ans.push_back(intervals[i]);
    }
}
```

### 4.2. Greedy reach
```cpp
int maxReach = 0;
for (int i = 0; i < nums.size(); i++) {
    if (i > maxReach) return false;
    maxReach = max(maxReach, i + nums[i]);
}
return true;
```

### 4.3. Chọn interval kết thúc sớm nhất
```cpp
sort(intervals.begin(), intervals.end(),
    [](auto& a, auto& b) {
        return a[1] < b[1];
    });

int count = 0;
int lastEnd = INT_MIN;

for (auto& interval : intervals) {
    if (interval[0] >= lastEnd) {
        count++;
        lastEnd = interval[1];
    }
}
```

---

## 5. Sai lầm thường gặp

### 5.1. Chọn greedy theo trực giác nhưng không đúng
Nhiều bài có vẻ greedy nhưng thực ra sai.
Ví dụ:
- chọn phần tử lớn nhất hiện tại chưa chắc tối ưu

---

### 5.2. Sort sai key
Trong greedy, sort theo:
- start
- end
- profit
- length

có thể dẫn tới lời giải hoàn toàn khác nhau.

---

### 5.3. Không duy trì invariant rõ ràng
Nếu không biết biến mình đang giữ có ý nghĩa gì, rất dễ code sai.

---

### 5.4. Lẽ ra dùng DP nhưng lại cố greedy
Greedy rất hấp dẫn vì ngắn, nhưng không phải lúc nào cũng đúng.

---

## 6. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Maximum Subarray
**LeetCode 53** - Medium
Link: https://leetcode.com/problems/maximum-subarray/

#### Đề bài
Tìm tổng lớn nhất của một subarray liên tiếp.

#### Ý tưởng
Kadane có thể xem như greedy:
- nếu tổng hiện tại âm, bỏ nó đi và bắt đầu lại
- vì kéo theo một tổng âm không giúp ích cho tương lai

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int curr = nums[0];
        int best = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            curr = max(nums[i], curr + nums[i]);
            best = max(best, curr);
        }

        return best;
    }
};
```

#### Hint
- Nếu prefix trước đó làm hại kết quả, hãy bỏ nó đi
- Đây là pattern rất quan trọng

---

### Ví dụ 2: Jump Game
**LeetCode 55** - Medium
Link: https://leetcode.com/problems/jump-game/

#### Đề bài
Kiểm tra có thể đi từ đầu đến cuối mảng không.

#### Ý tưởng
Duy trì vị trí xa nhất có thể tới:
- nếu tại vị trí `i` mà `i > maxReach` thì thất bại
- ngược lại cập nhật `maxReach = max(maxReach, i + nums[i])`

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int maxReach = 0;

        for (int i = 0; i < nums.size(); i++) {
            if (i > maxReach) return false;
            maxReach = max(maxReach, i + nums[i]);
        }

        return true;
    }
};
```

#### Hint
- Không cần thử mọi đường nhảy
- Chỉ cần biết xa nhất hiện tại là đến đâu

---

### Ví dụ 3: Non-overlapping Intervals
**LeetCode 435** - Medium
Link: https://leetcode.com/problems/non-overlapping-intervals/

#### Đề bài
Xóa ít nhất bao nhiêu interval để các interval còn lại không overlap.

#### Ý tưởng
Tương đương với:
- giữ được nhiều interval không overlap nhất

Greedy đúng là:
- sort theo thời điểm kết thúc tăng dần
- luôn chọn interval kết thúc sớm nhất

#### Độ phức tạp
- Time: `O(n log n)`
- Space: `O(1)` hoặc `O(log n)` tùy sort

#### Code C++
```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(),
             [](const auto& a, const auto& b) {
                 return a[1] < b[1];
             });

        int count = 0;
        int end = intervals[0][1];

        for (int i = 1; i < intervals.size(); i++) {
            if (intervals[i][0] < end) {
                count++;
            } else {
                end = intervals[i][1];
            }
        }

        return count;
    }
};
```

#### Hint
- Để chừa nhiều chỗ nhất cho tương lai, hãy giữ interval kết thúc sớm
- Đây là interval scheduling kinh điển

---

## 7. Bài tập luyện tập theo mức độ

---

### Mức Easy / Medium

#### 1. LeetCode 53 - Maximum Subarray
Link: https://leetcode.com/problems/maximum-subarray/

**Hint:**
- Tổng âm kéo dài sẽ không giúp subarray sau tốt hơn

---

#### 2. LeetCode 55 - Jump Game
Link: https://leetcode.com/problems/jump-game/

**Hint:**
- Theo dõi `maxReach`

---

#### 3. LeetCode 45 - Jump Game II
Link: https://leetcode.com/problems/jump-game-ii/

**Hint:**
- Duyệt theo layer của các vị trí có thể reach
- Khi chạm biên hiện tại, tăng số bước

---

#### 4. LeetCode 134 - Gas Station
Link: https://leetcode.com/problems/gas-station/

**Hint:**
- Nếu từ A không thể đi qua B, thì mọi điểm giữa A và B cũng không thể là đáp án bắt đầu

---

#### 5. LeetCode 409 - Longest Palindrome
Link: https://leetcode.com/problems/longest-palindrome/

**Hint:**
- Dùng tất cả cặp ký tự chẵn
- Có thể thêm đúng một ký tự lẻ vào giữa

---

### Mức Medium

#### 6. LeetCode 435 - Non-overlapping Intervals
Link: https://leetcode.com/problems/non-overlapping-intervals/

**Hint:**
- Sort theo end
- Giữ interval kết thúc sớm nhất

---

#### 7. LeetCode 452 - Minimum Number of Arrows to Burst Balloons
Link: https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/

**Hint:**
- Tương tự interval scheduling / interval grouping
- Sort theo end

---

#### 8. LeetCode 763 - Partition Labels
Link: https://leetcode.com/problems/partition-labels/

**Hint:**
- Với mỗi ký tự, cần biết lần xuất hiện cuối cùng
- Mở rộng partition đến last occurrence xa nhất

---

#### 9. LeetCode 846 - Hand of Straights
Link: https://leetcode.com/problems/hand-of-straights/

**Hint:**
- Sort hoặc dùng map theo thứ tự
- Luôn bắt đầu từ số nhỏ nhất còn lại

---

#### 10. LeetCode 1899 - Merge Triplets to Form Target Triplet
Link: https://leetcode.com/problems/merge-triplets-to-form-target-triplet/

**Hint:**
- Chỉ giữ các triplet không vượt target ở bất kỳ chiều nào

---

### Mức Medium / Hard

#### 11. LeetCode 122 - Best Time to Buy and Sell Stock II
Link: https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/

**Hint:**
- Lấy tất cả các đoạn tăng

---

#### 12. LeetCode 678 - Valid Parenthesis String
Link: https://leetcode.com/problems/valid-parenthesis-string/

**Hint:**
- Greedy theo khoảng số lượng dấu `(` có thể có
- Theo dõi lower và upper bound

---

#### 13. LeetCode 621 - Task Scheduler
Link: https://leetcode.com/problems/task-scheduler/

**Hint:**
- Có thể giải bằng greedy + counting
- Hoặc greedy + heap

---

#### 14. LeetCode 871 - Minimum Number of Refueling Stops
Link: https://leetcode.com/problems/minimum-number-of-refueling-stops/

**Hint:**
- luôn lấy lựa chọn tốt nhất hiện tại
- Greedy + max-heap
- Khi thiếu nhiên liệu, quay lại lấy trạm lớn nhất đã đi qua

---

#### 15. LeetCode 659 - Split Array into Consecutive Subsequences
Link: https://leetcode.com/problems/split-array-into-consecutive-subsequences/

**Hint:**
- Greedy + hash map
- Ưu tiên nối vào dãy đang thiếu số hiện tại

---

## 8. Pattern nâng cao cần nhớ

### 8.1. Interval Scheduling
Nếu muốn tối đa số interval không overlap:
- sort theo end tăng dần
- luôn chọn interval kết thúc sớm nhất

---

### 8.2. Reach Greedy
Nếu bài liên quan khả năng tiến tới:
- theo dõi xa nhất có thể đạt
- không cần thử tất cả đường

---

### 8.3. Greedy + Heap
Pattern mạnh khi:
- muốn luôn chọn phương án tốt nhất hiện tại
- nhưng tập lựa chọn thay đổi động

---

## 9. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Nhận ra bài sort + greedy
- [ ] Nhận ra interval scheduling
- [ ] Giải Jump Game / reach greedy
- [ ] Phân biệt greedy đúng và greedy "có vẻ đúng"
- [ ] Kết hợp greedy với heap khi cần
- [ ] Giải thích được invariant của lời giải

---

## 10. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 53. Maximum Subarray
2. 55. Jump Game
3. 45. Jump Game II
4. 122. Best Time to Buy and Sell Stock II
5. 409. Longest Palindrome
6. 134. Gas Station
7. 435. Non-overlapping Intervals
8. 452. Minimum Number of Arrows to Burst Balloons
9. 763. Partition Labels
10. 846. Hand of Straights
11. 1899. Merge Triplets to Form Target Triplet
12. 678. Valid Parenthesis String
13. 621. Task Scheduler
14. 871. Minimum Number of Refueling Stops
15. 659. Split Array into Consecutive Subsequences

---

## 11. Gợi ý học như một mentor DSA

Khi gặp bài Greedy, hãy tự hỏi:

- Quyết định tốt nhất ở hiện tại là gì?
- Vì sao quyết định đó không phá hỏng lời giải tối ưu?
- Có cần sort trước không?
- Biến invariant mình đang giữ là gì?
- Có phản ví dụ nào làm chiến lược này sai không?

Sau khi giải xong, hãy tự viết lại:

- Greedy choice là gì?
- Vì sao greedy choice là an toàn?
- Có thể chứng minh bằng exchange argument hay staying ahead không?

---

## 12. Nhiệm vụ tiếp theo
Sau Greedy, bạn nên học tiếp:

- Intervals
- Dynamic Programming nâng cao
- Graph + Heap

Vì nhiều bài thực chiến sẽ kết hợp:
- Greedy + Sorting
- Greedy + Heap
- Greedy + Intervals
- Greedy + Prefix Sum

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
