# 01 - Array & Hashing

## Mục tiêu
Tổng hợp lý thuyết, ví dụ và bài tập LeetCode cho chủ đề Array & Hashing.

## Nội dung
- Lý thuyết
- Bài tập ví dụ
- Bài tập luyện tập

## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
# 01 - Array & Hashing

## Mục tiêu
Chủ đề này giúp bạn làm quen với các kỹ thuật nền tảng xuất hiện rất thường xuyên trong LeetCode và phỏng vấn kỹ thuật:

- Duyệt mảng hiệu quả
- Đếm tần suất bằng hash map
- Kiểm tra phần tử tồn tại bằng hash set
- Ánh xạ giá trị → chỉ số
- Tiền xử lý để tối ưu từ `O(n^2)` xuống `O(n)`

---

## 1. Lý thuyết cốt lõi

### 1.1. Array là gì?
Array là cấu trúc dữ liệu lưu các phần tử liên tiếp trong bộ nhớ.

**Ưu điểm:**
- Truy cập phần tử theo chỉ số rất nhanh: `O(1)`
- Duyệt toàn bộ mảng: `O(n)`

**Nhược điểm:**
- Tìm kiếm một giá trị bất kỳ thường là `O(n)` nếu mảng chưa được sắp xếp
- Chèn/xóa giữa mảng tốn chi phí lớn

---

### 1.2. Hashing là gì?
Hashing là kỹ thuật ánh xạ một key sang vị trí lưu trữ để truy cập nhanh.

Trong C++ thường dùng:
- `unordered_map<K, V>`: lưu cặp key-value
- `unordered_set<T>`: lưu tập giá trị không trùng

**Độ phức tạp trung bình:**
- Insert: `O(1)`
- Find: `O(1)`
- Erase: `O(1)`

> Lưu ý: trong trường hợp xấu nhất có thể là `O(n)`, nhưng khi luyện LeetCode thường xem là `O(1)` trung bình.

---

### 1.3. Khi nào nên nghĩ đến Array + Hashing?
Hãy nghĩ đến kỹ thuật này khi đề bài có các dấu hiệu:

- Cần kiểm tra một phần tử đã xuất hiện chưa
- Cần đếm số lần xuất hiện
- Cần tìm cặp / nhóm phần tử thỏa điều kiện nhanh hơn brute force
- Cần tìm phần tử đầu tiên / duy nhất / lặp lại
- Làm việc với chuỗi ký tự và tần suất

---

### 1.4. Mẫu tư duy phổ biến

#### Mẫu 1: Kiểm tra tồn tại
```cpp 01-Array-Hashing/README.md
unordered_set<int> seen;
for (int x : nums) {
    if (seen.count(x)) {
        // x đã xuất hiện trước đó
    }
    seen.insert(x);
}
```

#### Mẫu 2: Đếm tần suất
```cpp 01-Array-Hashing/README.md
unordered_map<int, int> freq;
for (int x : nums) {
    freq[x]++;
}
```

#### Mẫu 3: Tìm phần bù
Ví dụ tìm `a + b = target`
```cpp 01-Array-Hashing/README.md
unordered_map<int, int> pos;
for (int i = 0; i < nums.size(); i++) {
    int need = target - nums[i];
    if (pos.count(need)) {
        // tìm thấy đáp án
    }
    pos[nums[i]] = i;
}
```

#### Mẫu 4: So sánh hai tập/tần suất
Rất hay dùng trong bài anagram, intersection, grouping...

---

## 2. Template C++ thường dùng

### 2.1. Hash Set
```cpp 01-Array-Hashing/README.md
#include <unordered_set>
using namespace std;

unordered_set<int> s;
s.insert(10);
s.insert(20);
if (s.count(10)) {
    // tồn tại
}
s.erase(20);
```

### 2.2. Hash Map
```cpp 01-Array-Hashing/README.md
#include <unordered_map>
using namespace std;

unordered_map<int, int> mp;
mp[5]++;
mp[10] = 3;

if (mp.count(10)) {
    // tồn tại key = 10
}
```

### 2.3. Duyệt map
```cpp 01-Array-Hashing/README.md
for (auto &[key, value] : mp) {
    // xử lý key, value
}
```

---

## 3. Sai lầm thường gặp

### 3.1. Dùng `map` thay vì `unordered_map`
- `map`: `O(log n)`
- `unordered_map`: `O(1)` trung bình

Trong đa số bài Array & Hashing, ưu tiên `unordered_map` / `unordered_set`.

### 3.2. Ghi đè mất chỉ số cũ
Trong bài như Two Sum, phải chú ý thứ tự:
- kiểm tra trước
- rồi mới lưu giá trị hiện tại

### 3.3. Quên xử lý số âm / giá trị lớn
Nếu dùng mảng đếm thay cho hash map, phải chắc rằng miền giá trị nhỏ và không âm.

### 3.4. So sánh vector/string sai cách tư duy
Nhiều bài có thể giải bằng cách chuẩn hóa dữ liệu làm key.
Ví dụ anagram:
- sort string rồi dùng string đã sort làm key
- hoặc dùng vector đếm 26 ký tự làm key

---

## 4. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Two Sum
**LeetCode 1** - Easy  
Link: https://leetcode.com/problems/two-sum/

#### Đề bài
Cho mảng `nums` và số nguyên `target`, tìm hai chỉ số sao cho:
`nums[i] + nums[j] = target`

Bạn có thể giả sử luôn có đúng một đáp án và không dùng cùng một phần tử hai lần.

#### Ý tưởng
Với mỗi `nums[i]`, ta cần tìm `target - nums[i]` đã xuất hiện trước đó chưa.

- Nếu có: trả về chỉ số
- Nếu chưa: lưu `nums[i] -> i`

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp 01-Array-Hashing/README.md
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> pos;

        for (int i = 0; i < nums.size(); i++) {
            int need = target - nums[i];
            if (pos.count(need)) {
                return {pos[need], i};
            }
            pos[nums[i]] = i;
        }

        return {};
    }
};
```

#### Hint
- Đừng dùng brute force `O(n^2)` ngay lập tức
- Tại mỗi vị trí `i`, hãy nghĩ: “mình đang thiếu số nào để đủ target?”
- Dùng hash map để lưu những số đã đi qua

---

### Ví dụ 2: Contains Duplicate
**LeetCode 217** - Easy  
Link: https://leetcode.com/problems/contains-duplicate/

#### Đề bài
Kiểm tra xem trong mảng có phần tử nào xuất hiện ít nhất 2 lần hay không.

#### Ý tưởng
Dùng `unordered_set`:
- Nếu phần tử đã tồn tại trong set → có duplicate
- Nếu chưa → insert vào set

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp 01-Array-Hashing/README.md
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        unordered_set<int> seen;

        for (int x : nums) {
            if (seen.count(x)) return true;
            seen.insert(x);
        }

        return false;
    }
};
```

#### Hint
- Bạn không cần đếm số lần xuất hiện đầy đủ
- Chỉ cần biết: phần tử này đã thấy trước đó chưa?

---

### Ví dụ 3: Valid Anagram
**LeetCode 242** - Easy  
Link: https://leetcode.com/problems/valid-anagram/

#### Đề bài
Cho hai chuỗi `s` và `t`, kiểm tra `t` có phải là anagram của `s` hay không.

#### Ý tưởng 1
Đếm tần suất ký tự của hai chuỗi rồi so sánh.

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)` nếu bảng chữ cái cố định 26 ký tự

#### Code C++
```cpp 01-Array-Hashing/README.md
class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.size() != t.size()) return false;

        vector<int> freq(26, 0);
        for (char c : s) freq[c - 'a']++;
        for (char c : t) freq[c - 'a']--;

        for (int x : freq) {
            if (x != 0) return false;
        }
        return true;
    }
};
```

#### Hint
- Anagram nghĩa là cùng ký tự, cùng số lượng, chỉ khác thứ tự
- Hãy nghĩ đến “đếm tần suất”

---

## 5. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 1 - Two Sum
Link: https://leetcode.com/problems/two-sum/

**Hint:**
- Mỗi phần tử cần một số bù là `target - nums[i]`
- Lưu những số đã đi qua vào hash map

---

#### 2. LeetCode 217 - Contains Duplicate
Link: https://leetcode.com/problems/contains-duplicate/

**Hint:**
- Dùng set để kiểm tra phần tử đã xuất hiện hay chưa
- Nếu gặp lại một số đã có trong set thì trả về `true`

---

#### 3. LeetCode 242 - Valid Anagram
Link: https://leetcode.com/problems/valid-anagram/

**Hint:**
- So sánh độ dài trước
- Đếm số lần xuất hiện từng ký tự

---

#### 4. LeetCode 349 - Intersection of Two Arrays
Link: https://leetcode.com/problems/intersection-of-two-arrays/

**Hint:**
- Dùng một set cho mảng thứ nhất
- Duyệt mảng thứ hai để lấy các phần tử chung
- Tránh phần tử trùng trong kết quả bằng set thứ hai

---

#### 5. LeetCode 219 - Contains Duplicate II
Link: https://leetcode.com/problems/contains-duplicate-ii/

**Hint:**
- Cần lưu chỉ số xuất hiện gần nhất của mỗi giá trị
- Nếu `abs(i - lastIndex[value]) <= k` thì hợp lệ

---

### Mức Medium

#### 6. LeetCode 49 - Group Anagrams
Link: https://leetcode.com/problems/group-anagrams/

**Hint:**
- Hai từ là anagram nếu sau khi sort sẽ giống nhau
- Dùng chuỗi đã sort làm key trong hash map

---

#### 7. LeetCode 128 - Longest Consecutive Sequence
Link: https://leetcode.com/problems/longest-consecutive-sequence/

**Hint:**
- Dùng `unordered_set`
- Chỉ bắt đầu đếm khi `x - 1` không tồn tại
- Sau đó mở rộng sang `x + 1, x + 2, ...`

---

#### 8. LeetCode 347 - Top K Frequent Elements
Link: https://leetcode.com/problems/top-k-frequent-elements/

**Hint:**
- Bước 1: đếm tần suất bằng hash map
- Bước 2: chọn `k` phần tử tần suất lớn nhất
- Có thể dùng bucket sort hoặc heap

---

#### 9. LeetCode 36 - Valid Sudoku
Link: https://leetcode.com/problems/valid-sudoku/

**Hint:**
- Kiểm tra riêng: hàng, cột, box 3x3
- Dùng set để đánh dấu đã xuất hiện
- Có thể mã hóa trạng thái thành string key

---

#### 10. LeetCode 560 - Subarray Sum Equals K
Link: https://leetcode.com/problems/subarray-sum-equals-k/

**Hint:**
- Dùng prefix sum
- Nếu `prefix[i] - prefix[j] = k` thì tồn tại subarray hợp lệ
- Suy ra cần đếm số lần xuất hiện của `currentSum - k`

---

### Mức Medium / Hard

#### 11. LeetCode 525 - Contiguous Array
Link: https://leetcode.com/problems/contiguous-array/

**Hint:**
- Đổi `0 -> -1`, `1 -> 1`
- Bài toán trở thành tìm subarray có tổng bằng 0 dài nhất
- Lưu vị trí xuất hiện đầu tiên của mỗi prefix sum

---

#### 12. LeetCode 454 - 4Sum II
Link: https://leetcode.com/problems/4sum-ii/

**Hint:**
- Tách thành hai phần: `a + b` và `c + d`
- Đếm tất cả tổng của hai mảng đầu bằng hash map
- Với hai mảng sau, tìm phần bù

---

#### 13. LeetCode 380 - Insert Delete GetRandom O(1)
Link: https://leetcode.com/problems/insert-delete-getrandom-o1/

**Hint:**
- Cần vừa truy cập ngẫu nhiên nhanh, vừa xóa nhanh
- Kết hợp `vector` + `unordered_map`
- Khi xóa, đổi phần tử cuối lên vị trí cần xóa

---

#### 14. LeetCode 659 - Split Array into Consecutive Subsequences
Link: https://leetcode.com/problems/split-array-into-consecutive-subsequences/

**Hint:**
- Dùng hai hash map:
  - `freq[x]`: còn bao nhiêu số `x`
  - `need[x]`: có bao nhiêu dãy đang cần `x`
- Ưu tiên nối vào dãy có sẵn trước khi tạo dãy mới

---

#### 15. LeetCode 41 - First Missing Positive
Link: https://leetcode.com/problems/first-missing-positive/

**Hint:**
- Đây là bài array rất nổi tiếng
- Chỉ quan tâm các số trong đoạn `[1..n]`
- Có thể dùng kỹ thuật đặt số đúng vị trí hoặc đánh dấu tại chỗ

---

## 6. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Dùng `unordered_set` để kiểm tra trùng lặp
- [ ] Dùng `unordered_map` để đếm tần suất
- [ ] Dùng hash map để tối ưu tìm cặp từ `O(n^2)` xuống `O(n)`
- [ ] Nhận ra bài toán prefix sum + hash map
- [ ] Phân biệt khi nào dùng array đếm, khi nào dùng hash map
- [ ] Viết lời giải C++ gọn và đúng độ phức tạp

---

## 7. Bài tập tự luyện thêm theo thứ tự đề xuất

Nếu bạn muốn luyện theo lộ trình từ dễ đến khó:

1. 217. Contains Duplicate  
2. 242. Valid Anagram  
3. 1. Two Sum  
4. 219. Contains Duplicate II  
5. 349. Intersection of Two Arrays  
6. 49. Group Anagrams  
7. 128. Longest Consecutive Sequence  
8. 347. Top K Frequent Elements  
9. 36. Valid Sudoku  
10. 560. Subarray Sum Equals K  
11. 525. Contiguous Array  
12. 454. 4Sum II  
13. 380. Insert Delete GetRandom O(1)  
14. 659. Split Array into Consecutive Subsequences  
15. 41. First Missing Positive

---

## 8. Gợi ý học như một mentor DSA

- Đừng học thuộc lời giải, hãy học **pattern**
- Với mỗi bài, tự hỏi:
  - Có cần kiểm tra phần tử đã thấy chưa?
  - Có cần đếm số lần xuất hiện không?
  - Có thể dùng phần bù (`target - x`) không?
  - Có prefix sum nào cần lưu lại không?
- Sau khi giải xong, hãy viết lại:
  - Time complexity
  - Space complexity
  - Vì sao hash map giúp tối ưu

---

## 9. Nhiệm vụ tiếp theo
Sau Array & Hashing, bạn nên học tiếp:
- Two Pointers
- Sliding Window

Vì rất nhiều bài hard thực chất là kết hợp:
- Array + Hashing
- Two Pointers
- Sliding Window

---

Chúc bạn luyện tốt. Nếu muốn, ở bước tiếp theo mình có thể tạo luôn:
1. **các file lời giải C++ mẫu** trong `01-Array-Hashing/solutions/`, hoặc  
2. **README cho chủ đề Two Pointers** theo format tương tự.
