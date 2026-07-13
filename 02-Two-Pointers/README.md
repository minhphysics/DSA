# 02 - Two Pointers

## Mục tiêu
Tổng hợp lý thuyết, ví dụ và bài tập LeetCode cho chủ đề Two Pointers.

## Nội dung
- Lý thuyết
- Bài tập ví dụ# 02 - Two Pointers

## Mục tiêu
Chủ đề này giúp bạn làm quen với một kỹ thuật cực kỳ phổ biến trong LeetCode và phỏng vấn kỹ thuật:

- Dùng hai con trỏ để giảm độ phức tạp từ `O(n^2)` xuống `O(n)`
- Xử lý mảng đã sắp xếp
- Tìm cặp phần tử thỏa điều kiện
- Tối ưu bài toán palindrome, partition, merge, remove duplicates
- Kết hợp với greedy, sliding window, linked list

---

## 1. Lý thuyết cốt lõi

### 1.1. Two Pointers là gì?
Two Pointers là kỹ thuật dùng **hai biến chỉ số** để duyệt dữ liệu theo cách thông minh hơn thay vì brute force.

Hai con trỏ thường xuất hiện ở các dạng:

- `left` và `right` đi từ hai đầu vào giữa
- `slow` và `fast` cùng đi từ trái sang phải nhưng tốc độ/ý nghĩa khác nhau
- Một con trỏ để đọc, một con trỏ để ghi
- Hai con trỏ trên hai mảng khác nhau

---

### 1.2. Khi nào nên nghĩ đến Two Pointers?
Hãy nghĩ đến kỹ thuật này khi đề bài có các dấu hiệu:

- Mảng đã **sorted**
- Cần tìm **pair** có tổng/hiệu/điều kiện nào đó
- Cần xử lý đối xứng từ hai đầu
- Cần loại phần tử trùng lặp tại chỗ
- Cần dịch chuyển phần tử theo điều kiện
- Linked List có bài toán tìm cycle, middle, merge

---

### 1.3. Các pattern phổ biến

#### Pattern 1: Hai đầu vào giữa
Thường dùng khi:
- mảng đã sort
- palindrome
- trapping/area/container

```cpp 02-Two-Pointers/README.md
int left = 0, right = nums.size() - 1;
while (left < right) {
    // xử lý nums[left], nums[right]

    if (...) left++;
    else right--;
}
```

#### Pattern 2: Slow - Fast pointers
Thường dùng khi:
- remove duplicates
- remove element
- linked list cycle
- tìm middle node

```cpp 02-Two-Pointers/README.md
int slow = 0;
for (int fast = 0; fast < nums.size(); fast++) {
    if (...) {
        nums[slow] = nums[fast];
        slow++;
    }
}
```

#### Pattern 3: Một con trỏ mỗi mảng
Thường dùng khi:
- merge sorted arrays
- so sánh hai chuỗi
- intersection của hai mảng đã sort

```cpp 02-Two-Pointers/README.md
int i = 0, j = 0;
while (i < a.size() && j < b.size()) {
    if (a[i] < b[j]) i++;
    else if (a[i] > b[j]) j++;
    else {
        // match
        i++;
        j++;
    }
}
```

---

## 2. Ý tưởng tư duy quan trọng

### 2.1. Vì sao Two Pointers tối ưu?
Thay vì thử mọi cặp `i, j` dẫn tới `O(n^2)`, ta lợi dụng cấu trúc của dữ liệu để dịch chuyển con trỏ một cách có chủ đích.

Ví dụ với mảng đã sort:
- Nếu tổng quá nhỏ → tăng `left`
- Nếu tổng quá lớn → giảm `right`

Mỗi con trỏ di chuyển tối đa `n` lần, nên tổng độ phức tạp thường là `O(n)`.

---

### 2.2. Khi nào không nên dùng?
Không phải bài nào có 2 chỉ số cũng là Two Pointers.

Không nên cố dùng Two Pointers nếu:
- Không có tính chất hỗ trợ việc di chuyển con trỏ
- Dữ liệu không sort và cũng không thể tận dụng quan hệ thứ tự
- Bài toán thực chất cần hash map, prefix sum hoặc DP

---

## 3. Template C++ thường dùng

### 3.1. Tìm cặp trong mảng đã sort
```cpp 02-Two-Pointers/README.md
int left = 0, right = numbers.size() - 1;

while (left < right) {
    int sum = numbers[left] + numbers[right];

    if (sum == target) {
        return {left, right};
    } else if (sum < target) {
        left++;
    } else {
        right--;
    }
}
```

### 3.2. Remove duplicates tại chỗ
```cpp 02-Two-Pointers/README.md
int slow = 1;
for (int fast = 1; fast < nums.size(); fast++) {
    if (nums[fast] != nums[fast - 1]) {
        nums[slow] = nums[fast];
        slow++;
    }
}
return slow;
```

### 3.3. Kiểm tra palindrome
```cpp 02-Two-Pointers/README.md
int left = 0, right = s.size() - 1;
while (left < right) {
    if (s[left] != s[right]) return false;
    left++;
    right--;
}
return true;
```

---

## 4. Sai lầm thường gặp

### 4.1. Quên điều kiện dừng
Phải rất cẩn thận với:
- `left < right`
- `left <= right`
- cập nhật con trỏ trong mọi nhánh

Nếu quên cập nhật một nhánh có thể gây infinite loop.

---

### 4.2. Dùng Two Pointers trên mảng chưa sort khi không hợp lệ
Ví dụ bài Two Sum:
- Nếu cần trả về index gốc và mảng chưa sort, Two Pointers không phải cách tiện nhất
- Hash map thường hợp hơn

---

### 4.3. Nhầm giữa slow-fast và sliding window
- **Two Pointers**: hai con trỏ có thể độc lập, không nhất thiết tạo thành “cửa sổ hợp lệ”
- **Sliding Window**: duy trì một đoạn liên tiếp thỏa điều kiện

---

### 4.4. Ghi đè dữ liệu sai khi xử lý in-place
Trong các bài remove duplicates / move zeroes:
- `fast` dùng để đọc
- `slow` dùng để ghi

Đừng để hai vai trò này bị nhầm.

---

## 5. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Valid Palindrome
**LeetCode 125** - Easy  
Link: https://leetcode.com/problems/valid-palindrome/

#### Đề bài
Cho chuỗi `s`, hãy kiểm tra xem sau khi bỏ các ký tự không phải chữ hoặc số và không phân biệt hoa thường, chuỗi có phải palindrome không.

#### Ý tưởng
Dùng hai con trỏ:
- `left` từ đầu chuỗi
- `right` từ cuối chuỗi

Bỏ qua ký tự không hợp lệ, rồi so sánh hai đầu.

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp 02-Two-Pointers/README.md
class Solution {
public:
    bool isPalindrome(string s) {
        int left = 0, right = s.size() - 1;

        while (left < right) {
            while (left < right && !isalnum(s[left])) left++;
            while (left < right && !isalnum(s[right])) right--;

            if (tolower(s[left]) != tolower(s[right])) return false;

            left++;
            right--;
        }

        return true;
    }
};
```

#### Hint
- So sánh từ hai đầu
- Bỏ qua ký tự không phải chữ/số
- Đừng quên chuyển về cùng kiểu chữ thường

---

### Ví dụ 2: Two Sum II - Input Array Is Sorted
**LeetCode 167** - Easy  
Link: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/

#### Đề bài
Cho mảng đã được sắp xếp tăng dần, tìm hai số có tổng bằng `target`.

#### Ý tưởng
Vì mảng đã sort:
- Nếu tổng nhỏ hơn target → tăng `left`
- Nếu tổng lớn hơn target → giảm `right`

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp 02-Two-Pointers/README.md
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int left = 0, right = numbers.size() - 1;

        while (left < right) {
            int sum = numbers[left] + numbers[right];

            if (sum == target) {
                return {left + 1, right + 1};
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }

        return {};
    }
};
```

#### Hint
- Khác với Two Sum thường ở chỗ mảng đã sort
- Tận dụng thứ tự để quyết định di chuyển con trỏ

---

### Ví dụ 3: Remove Duplicates from Sorted Array
**LeetCode 26** - Easy  
Link: https://leetcode.com/problems/remove-duplicates-from-sorted-array/

#### Đề bài
Xóa phần tử trùng lặp trong mảng đã sort sao cho mỗi phần tử chỉ xuất hiện một lần. Làm tại chỗ.

#### Ý tưởng
- `fast` đi qua từng phần tử
- `slow` chỉ vị trí ghi phần tử khác biệt tiếp theo

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp 02-Two-Pointers/README.md
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        if (nums.empty()) return 0;

        int slow = 1;
        for (int fast = 1; fast < nums.size(); fast++) {
            if (nums[fast] != nums[fast - 1]) {
                nums[slow] = nums[fast];
                slow++;
            }
        }

        return slow;
    }
};
```

#### Hint
- Vì mảng đã sort, các phần tử trùng nhau nằm cạnh nhau
- Chỉ cần giữ lại lần xuất hiện đầu tiên của mỗi giá trị

---

## 6. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 125 - Valid Palindrome
Link: https://leetcode.com/problems/valid-palindrome/

**Hint:**
- Hai con trỏ từ hai đầu
- Bỏ qua ký tự không hợp lệ
- So sánh không phân biệt hoa thường

---

#### 2. LeetCode 167 - Two Sum II - Input Array Is Sorted
Link: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/

**Hint:**
- Mảng đã sort
- Tổng nhỏ thì tăng trái, tổng lớn thì giảm phải

---

#### 3. LeetCode 26 - Remove Duplicates from Sorted Array
Link: https://leetcode.com/problems/remove-duplicates-from-sorted-array/

**Hint:**
- `fast` để duyệt
- `slow` để ghi kết quả không trùng

---

#### 4. LeetCode 27 - Remove Element
Link: https://leetcode.com/problems/remove-element/

**Hint:**
- Giữ lại những phần tử khác `val`
- Dùng `slow` để ghi lại mảng kết quả tại chỗ

---

#### 5. LeetCode 283 - Move Zeroes
Link: https://leetcode.com/problems/move-zeroes/

**Hint:**
- Đưa tất cả số khác 0 lên trước
- Sau đó điền 0 vào phần còn lại

---

### Mức Medium

#### 6. LeetCode 11 - Container With Most Water
Link: https://leetcode.com/problems/container-with-most-water/

**Hint:**
- Diện tích phụ thuộc vào cạnh ngắn hơn
- Muốn hy vọng tốt hơn, hãy di chuyển con trỏ ở cạnh thấp hơn

---

#### 7. LeetCode 15 - 3Sum
Link: https://leetcode.com/problems/3sum/

**Hint:**
- Sort mảng trước
- Cố định một phần tử, sau đó dùng Two Pointers cho phần còn lại
- Nhớ skip duplicate

---

#### 8. LeetCode 16 - 3Sum Closest
Link: https://leetcode.com/problems/3sum-closest/

**Hint:**
- Sort mảng
- Với mỗi vị trí cố định, dùng hai con trỏ để tìm tổng gần target nhất

---

#### 9. LeetCode 18 - 4Sum
Link: https://leetcode.com/problems/4sum/

**Hint:**
- Sort mảng
- Cố định 2 phần tử, dùng Two Pointers cho 2 phần tử còn lại
- Xử lý duplicate cẩn thận

---

#### 10. LeetCode 42 - Trapping Rain Water
Link: https://leetcode.com/problems/trapping-rain-water/

**Hint:**
- Giữ `leftMax` và `rightMax`
- Bên nào thấp hơn thì xử lý bên đó trước

---

### Mức Medium / Hard

#### 11. LeetCode 75 - Sort Colors
Link: https://leetcode.com/problems/sort-colors/

**Hint:**
- Dutch National Flag
- Dùng 3 vùng: 0, 1, 2
- Có thể coi là biến thể của nhiều con trỏ

---

#### 12. LeetCode 80 - Remove Duplicates from Sorted Array II
Link: https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/

**Hint:**
- Cho phép xuất hiện tối đa 2 lần
- So sánh với phần tử cách `slow - 2`

---

#### 13. LeetCode 344 - Reverse String
Link: https://leetcode.com/problems/reverse-string/

**Hint:**
- Hoán đổi hai đầu rồi tiến vào giữa

---

#### 14. LeetCode 977 - Squares of a Sorted Array
Link: https://leetcode.com/problems/squares-of-a-sorted-array/

**Hint:**
- Giá trị âm lớn về độ lớn sau bình phương có thể nằm ở đầu mảng
- So sánh trị tuyệt đối ở hai đầu

---

#### 15. LeetCode 881 - Boats to Save People
Link: https://leetcode.com/problems/boats-to-save-people/

**Hint:**
- Sort mảng
- Ghép người nhẹ nhất với nặng nhất nếu có thể
- Nếu không ghép được thì người nặng nhất đi riêng

---

## 7. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Nhận ra khi nào mảng sort có thể dùng hai con trỏ
- [ ] Dùng pattern `left-right` thành thạo
- [ ] Dùng pattern `slow-fast` để xử lý in-place
- [ ] Biết cách skip duplicate trong các bài như 3Sum, 4Sum
- [ ] Phân biệt Two Pointers và Sliding Window
- [ ] Viết lời giải C++ tối ưu `O(n)` hoặc `O(n log n)` tùy bài

---

## 8. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 125. Valid Palindrome  
2. 344. Reverse String  
3. 26. Remove Duplicates from Sorted Array  
4. 27. Remove Element  
5. 283. Move Zeroes  
6. 167. Two Sum II  
7. 977. Squares of a Sorted Array  
8. 11. Container With Most Water  
9. 15. 3Sum  
10. 16. 3Sum Closest  
11. 42. Trapping Rain Water  
12. 75. Sort Colors  
13. 80. Remove Duplicates from Sorted Array II  
14. 881. Boats to Save People  
15. 18. 4Sum

---

## 9. Gợi ý học như một mentor DSA

Với mỗi bài, hãy tự hỏi:

- Dữ liệu có sort không?
- Mình có thể dùng hai đầu để thu hẹp phạm vi không?
- Mình có thể dùng một con trỏ đọc, một con trỏ ghi không?
- Nếu tổng quá lớn / quá nhỏ thì nên di chuyển bên nào?
- Bài này có cần skip duplicate không?

Sau khi giải xong, hãy tự tổng kết:

- Vì sao Two Pointers đúng?
- Mỗi con trỏ di chuyển tối đa bao nhiêu lần?
- Có cách brute force nào và cách này tối ưu hơn ở đâu?

---

## 10. Nhiệm vụ tiếp theo
Sau Two Pointers, bạn nên học tiếp:

- Sliding Window
- Linked List
- Intervals

Vì nhiều bài thực chiến sẽ kết hợp:
- Two Pointers + Sorting
- Two Pointers + Greedy
- Two Pointers + Linked List

---

Chúc bạn luyện tốt. Nếu muốn, ở bước tiếp theo mình có thể tạo luôn:
1. **các file lời giải C++ mẫu** trong `02-Two-Pointers/solutions/`, hoặc  
2. **README cho chủ đề Sliding Window** theo format tương tự.

- Bài tập luyện tập

## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
