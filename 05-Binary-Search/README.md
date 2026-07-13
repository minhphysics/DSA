# 05 - Binary Search

## Mục tiêu
Chủ đề này giúp bạn nắm được một trong những kỹ thuật tối ưu quan trọng nhất trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu bản chất của **Binary Search**
- Áp dụng trên mảng đã sắp xếp và trên **answer space**
- Tìm kiếm biên trái / biên phải
- Nhận diện bài toán "điều kiện đơn điệu"
- Viết code C++ chắc tay, tránh lỗi off-by-one

---

## 1. Lý thuyết cốt lõi

### 1.1. Binary Search là gì?
Binary Search là kỹ thuật tìm kiếm bằng cách chia đôi không gian tìm kiếm sau mỗi bước.

Nếu dữ liệu hoặc đáp án có tính chất **đơn điệu**, ta có thể:
- kiểm tra `mid`
- loại bỏ một nửa không gian
- tiếp tục trên nửa còn lại

Độ phức tạp:
- Time: `O(log n)`
- Space: `O(1)` với iterative approach

---

### 1.2. Khi nào nên nghĩ đến Binary Search?
Hãy nghĩ đến Binary Search khi đề bài có các dấu hiệu:

- Mảng đã **sorted**
- Cần tìm vị trí đầu tiên / cuối cùng thỏa điều kiện
- Có từ khóa:
  - minimum possible
  - maximum possible
  - first true
  - last false
- Đáp án có thể kiểm tra bằng hàm `check(mid)`
- Điều kiện có tính chất **monotonic**

---

### 1.3. Hai dạng cực kỳ quan trọng

#### Dạng 1: Search trên mảng đã sắp xếp
Ví dụ:
- tìm phần tử bằng target
- lower_bound / upper_bound
- first/last position

#### Dạng 2: Search trên không gian đáp án
Ví dụ:
- minimum speed
- minimum capacity
- maximum feasible value

Ở dạng này, ta không search trực tiếp trong mảng, mà search trên miền giá trị đáp án.

---

## 2. Điều kiện đơn điệu là gì?

Một bài có thể dùng Binary Search nếu tồn tại tính chất như:

- với mọi `x` nhỏ hơn ngưỡng nào đó → sai
- từ ngưỡng đó trở đi → đúng

Hoặc ngược lại:
- ban đầu đúng
- qua ngưỡng thì sai

Ví dụ:
- tốc độ ăn chuối càng lớn thì càng dễ hoàn thành đúng giờ
- capacity của tàu càng lớn thì càng dễ ship đúng số ngày

Đây gọi là **monotonic predicate**.

---

## 3. Template C++ thường dùng

### 3.1. Binary Search cơ bản
```cpp
int left = 0, right = nums.size() - 1;

while (left <= right) {
    int mid = left + (right - left) / 2;

    if (nums[mid] == target) {
        return mid;
    } else if (nums[mid] < target) {
        left = mid + 1;
    } else {
        right = mid - 1;
    }
}
return -1;
```

---

### 3.2. Tìm biên trái đầu tiên thỏa điều kiện
```cpp
int left = 0, right = n - 1;
int ans = n;

while (left <= right) {
    int mid = left + (right - left) / 2;
    if (check(mid)) {
        ans = mid;
        right = mid - 1;
    } else {
        left = mid + 1;
    }
}
```

---

### 3.3. Search trên answer space
```cpp
int left = minValue, right = maxValue;
int ans = right;

while (left <= right) {
    int mid = left + (right - left) / 2;

    if (can(mid)) {
        ans = mid;
        right = mid - 1;
    } else {
        left = mid + 1;
    }
}
return ans;
```

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Binary Search không chỉ để "tìm số"
Nhiều bạn nghĩ Binary Search chỉ dùng để tìm `target` trong mảng sorted.

Thực tế, dạng hay gặp hơn trong phỏng vấn là:
- tìm **đáp án nhỏ nhất / lớn nhất** thỏa điều kiện

Tư duy chuẩn là:
1. xác định miền đáp án
2. định nghĩa hàm `check(mid)`
3. chứng minh `check(mid)` đơn điệu
4. binary search trên đáp án

---

### 4.2. First True / Last True
Nhiều bài có thể quy về:
- tìm vị trí đầu tiên mà `check(mid) = true`
- hoặc vị trí cuối cùng mà `check(mid) = true`

Đây là pattern rất quan trọng.

---

### 4.3. Vì sao dễ sai?
Binary Search dễ lỗi vì:
- sai điều kiện `left <= right` hoặc `left < right`
- cập nhật sai `left = mid` thay vì `left = mid + 1`
- quên lưu `ans`
- nhầm biên trái và biên phải

---

## 5. Sai lầm thường gặp

### 5.1. Tràn số khi tính mid
Sai:
```cpp
int mid = (left + right) / 2;
```

Đúng:
```cpp
int mid = left + (right - left) / 2;
```

---

### 5.2. Infinite loop do cập nhật biên sai
Ví dụ:
- nếu `mid` không bị loại khỏi không gian tìm kiếm, vòng lặp có thể không tiến triển

Phải rất cẩn thận với:
- `left = mid + 1`
- `right = mid - 1`

---

### 5.3. Không xác định rõ mình đang tìm gì
Trước khi code, phải trả lời rõ:
- Tìm một phần tử exact?
- Tìm vị trí đầu tiên hợp lệ?
- Tìm đáp án nhỏ nhất hợp lệ?
- Tìm đáp án lớn nhất hợp lệ?

---

### 5.4. Chọn sai khoảng search
Trong answer space binary search, việc chọn:
- `left` nhỏ nhất có thể
- `right` lớn nhất có thể

rất quan trọng.

---

## 6. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Binary Search
**LeetCode 704** - Easy
Link: https://leetcode.com/problems/binary-search/

#### Đề bài
Cho mảng tăng dần `nums` và số `target`, trả về chỉ số của `target`, nếu không có thì trả về `-1`.

#### Ý tưởng
Binary Search cơ bản trên mảng đã sorted.

#### Độ phức tạp
- Time: `O(log n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) return mid;
            if (nums[mid] < target) left = mid + 1;
            else right = mid - 1;
        }

        return -1;
    }
};
```

#### Hint
- Mỗi lần so sánh với `mid`, ta loại bỏ được một nửa mảng
- Đừng quên cập nhật `left` hoặc `right` đúng cách

---

### Ví dụ 2: Find First and Last Position of Element in Sorted Array
**LeetCode 34** - Medium
Link: https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/

#### Đề bài
Tìm vị trí đầu tiên và cuối cùng của `target` trong mảng đã sort.

#### Ý tưởng
Chạy binary search 2 lần:
- một lần tìm first occurrence
- một lần tìm last occurrence

#### Độ phức tạp
- Time: `O(log n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    int findFirst(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1, ans = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] >= target) right = mid - 1;
            else left = mid + 1;
            if (nums[mid] == target) ans = mid;
        }
        return ans;
    }

    int findLast(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1, ans = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] <= target) left = mid + 1;
            else right = mid - 1;
            if (nums[mid] == target) ans = mid;
        }
        return ans;
    }

    vector<int> searchRange(vector<int>& nums, int target) {
        return {findFirst(nums, target), findLast(nums, target)};
    }
};
```

#### Hint
- Một binary search thường không đủ
- Hãy nghĩ theo kiểu "biên trái" và "biên phải"

---

### Ví dụ 3: Koko Eating Bananas
**LeetCode 875** - Medium
Link: https://leetcode.com/problems/koko-eating-bananas/

#### Đề bài
Koko phải ăn hết số chuối trong `h` giờ. Mỗi giờ ăn tối đa `k` quả từ một đống. Tìm `k` nhỏ nhất.

#### Ý tưởng
Đây là binary search trên **đáp án**.

- Nếu tốc độ `k` đủ để ăn hết trong `h` giờ → có thể thử nhỏ hơn
- Nếu không đủ → phải tăng `k`

#### Độ phức tạp
- Time: `O(n log M)` với `M` là giá trị lớn nhất trong `piles`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    bool canEat(vector<int>& piles, int h, int k) {
        long long hours = 0;
        for (int bananas : piles) {
            hours += (bananas + k - 1) / k;
        }
        return hours <= h;
    }

    int minEatingSpeed(vector<int>& piles, int h) {
        int left = 1;
        int right = *max_element(piles.begin(), piles.end());
        int ans = right;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (canEat(piles, h, mid)) {
                ans = mid;
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }

        return ans;
    }
};
```

#### Hint
- Đáp án không phải chỉ số, mà là "tốc độ"
- Tốc độ càng lớn thì càng dễ hoàn thành → có tính đơn điệu

---

## 7. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 704 - Binary Search
Link: https://leetcode.com/problems/binary-search/

**Hint:**
- Mảng đã sort
- So sánh với `mid` để bỏ nửa trái hoặc nửa phải

---

#### 2. LeetCode 35 - Search Insert Position
Link: https://leetcode.com/problems/search-insert-position/

**Hint:**
- Nếu không tìm thấy target, trả về vị trí nên chèn vào
- Bài này giống lower_bound

---

#### 3. LeetCode 69 - Sqrt(x)
Link: https://leetcode.com/problems/sqrtx/

**Hint:**
- Tìm số lớn nhất `mid` sao cho `mid * mid <= x`
- Cẩn thận overflow

---

#### 4. LeetCode 278 - First Bad Version
Link: https://leetcode.com/problems/first-bad-version/

**Hint:**
- Classic first true
- Nếu `mid` là bad thì đáp án nằm bên trái hoặc chính nó

---

#### 5. LeetCode 367 - Valid Perfect Square
Link: https://leetcode.com/problems/valid-perfect-square/

**Hint:**
- Search trên giá trị từ `1` đến `num`
- So sánh `mid * mid` với `num`

---

### Mức Medium

#### 6. LeetCode 34 - Find First and Last Position of Element in Sorted Array
Link: https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/

**Hint:**
- Tìm biên trái và biên phải bằng hai lần binary search

---

#### 7. LeetCode 33 - Search in Rotated Sorted Array
Link: https://leetcode.com/problems/search-in-rotated-sorted-array/

**Hint:**
- Luôn có ít nhất một nửa đang sorted
- Dựa vào đó để quyết định đi trái hay phải

---

#### 8. LeetCode 153 - Find Minimum in Rotated Sorted Array
Link: https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/

**Hint:**
- So sánh `nums[mid]` với `nums[right]`
- Nếu `nums[mid]` lớn hơn `nums[right]`, minimum ở bên phải

---

#### 9. LeetCode 875 - Koko Eating Bananas
Link: https://leetcode.com/problems/koko-eating-bananas/

**Hint:**
- Binary search trên tốc độ ăn
- Viết hàm check xem tốc độ đó có đủ không

---

#### 10. LeetCode 1011 - Capacity To Ship Packages Within D Days
Link: https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/

**Hint:**
- Binary search trên capacity
- Nếu capacity đủ ship trong `days` ngày thì thử nhỏ hơn

---

### Mức Medium / Hard

#### 11. LeetCode 74 - Search a 2D Matrix
Link: https://leetcode.com/problems/search-a-2d-matrix/

**Hint:**
- Có thể xem ma trận như một mảng 1 chiều sorted
- Ánh xạ index `mid` về `(row, col)`

---

#### 12. LeetCode 4 - Median of Two Sorted Arrays
Link: https://leetcode.com/problems/median-of-two-sorted-arrays/

**Hint:**
- Đây là bài rất nổi tiếng
- Binary search trên vị trí partition
- Cần đảm bảo left part và right part hợp lệ

---

#### 13. LeetCode 162 - Find Peak Element
Link: https://leetcode.com/problems/find-peak-element/

**Hint:**
- So sánh `nums[mid]` với `nums[mid + 1]`
- Nếu đang đi lên thì peak ở bên phải

---

#### 14. LeetCode 410 - Split Array Largest Sum
Link: https://leetcode.com/problems/split-array-largest-sum/

**Hint:**
- Binary search trên đáp án "largest subarray sum"
- Viết hàm check xem có thể chia thành ≤ `k` đoạn không

---

#### 15. LeetCode 378 - Kth Smallest Element in a Sorted Matrix
Link: https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/

**Hint:**
- Binary search trên giá trị
- Với mỗi `mid`, đếm có bao nhiêu phần tử `<= mid`

---

## 8. Pattern nâng cao cần nhớ

### 8.1. Lower Bound / Upper Bound
Rất nhiều bài thực chất là biến thể của:
- lower_bound: vị trí đầu tiên `>= target`
- upper_bound: vị trí đầu tiên `> target`

---

### 8.2. Binary Search on Answer
Pattern cực quan trọng:

- tối thiểu hóa một giá trị
- tối đa hóa một giá trị
- kiểm tra tính khả thi bằng `check(mid)`

Công thức tư duy:
1. tìm miền đáp án
2. viết `check(mid)`
3. xét tính đơn điệu
4. binary search

---

### 8.3. Rotated Array
Một nhóm bài kinh điển:
- Search in Rotated Sorted Array
- Find Minimum in Rotated Sorted Array

Tư duy chính:
- luôn có ít nhất một nửa còn sorted
- dùng nửa sorted để loại nửa không cần thiết

---

## 9. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Viết binary search cơ bản không lỗi
- [ ] Tìm first/last occurrence
- [ ] Nhận ra lower_bound / upper_bound
- [ ] Giải được rotated sorted array
- [ ] Binary search trên answer space
- [ ] Tự định nghĩa hàm `check(mid)` đúng

---

## 10. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 704. Binary Search
2. 35. Search Insert Position
3. 69. Sqrt(x)
4. 278. First Bad Version
5. 367. Valid Perfect Square
6. 34. Find First and Last Position of Element in Sorted Array
7. 153. Find Minimum in Rotated Sorted Array
8. 33. Search in Rotated Sorted Array
9. 875. Koko Eating Bananas
10. 1011. Capacity To Ship Packages Within D Days
11. 74. Search a 2D Matrix
12. 162. Find Peak Element
13. 378. Kth Smallest Element in a Sorted Matrix
14. 410. Split Array Largest Sum
15. 4. Median of Two Sorted Arrays

---

## 11. Gợi ý học như một mentor DSA

Khi gặp bài Binary Search, hãy tự hỏi:

- Không gian tìm kiếm là gì?
- Điều kiện nào là đơn điệu?
- Mình đang tìm exact value, first true hay last true?
- Nếu `check(mid)` đúng thì nên đi trái hay phải?
- Đáp án cần min hay max?

Sau khi giải xong, hãy tự viết lại:

- Vì sao bài này có monotonicity?
- Biên trái/phải được chọn như thế nào?
- Vì sao update `left/right` như vậy là đúng?

---

## 12. Nhiệm vụ tiếp theo
Sau Binary Search, bạn nên học tiếp:

- Linked List
- Trees
- Heap & Priority Queue

Vì nhiều bài nâng cao sẽ kết hợp:
- Binary Search + Greedy
- Binary Search + Prefix Sum
- Binary Search + Graph / Matrix
- Binary Search + Answer Space

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
