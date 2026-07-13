# 15 - Intervals

## Mục tiêu







Chủ đề này giúp bạn nắm được một nhóm bài rất phổ biến trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cách biểu diễn và xử lý **Intervals**
- Nhận diện các bài merge, insert, overlap, meeting rooms
- Thành thạo pattern sort + scan
- Kết hợp với greedy, heap, prefix/sweep line
- Viết code C++ chắc tay, tránh lỗi biên và overlap condition

---

## 1. Lý thuyết cốt lõi

### 1.1. Interval là gì?
Interval là một đoạn `[start, end]` biểu diễn:
- khoảng thời gian
- đoạn số
- vùng hoạt động
- cửa sổ sự kiện

Ví dụ:
- lịch họp `[9, 11]`
- đoạn trên trục số `[2, 5]`

---

### 1.2. Các bài interval thường hỏi gì?
- Hai interval có overlap không?
- Merge các interval chồng lấn
- Thêm một interval mới
- Xóa ít nhất bao nhiêu interval để hết overlap
- Cần bao nhiêu phòng họp
- Tìm giao / hợp của nhiều interval

---

### 1.3. Điều kiện overlap cơ bản
Với 2 interval:
- `a = [s1, e1]`
- `b = [s2, e2]`

Chúng overlap nếu:
```text
max(s1, s2) <= min(e1, e2)
```

Trong nhiều bài sau khi sort theo start, chỉ cần kiểm tra:
```text
intervals[i][0] <= currentEnd
```

---

## 2. Khi nào nên nghĩ đến Intervals?

Hãy nghĩ đến chủ đề này khi đề bài có các dấu hiệu:

- Input là các đoạn `[start, end]`
- Có từ khóa:
  - overlap
  - merge
  - insert interval
  - meeting rooms
  - schedule
  - range
- Cần xử lý các khoảng trên trục thời gian/số
- Cần đếm số đoạn giao nhau hoặc tối ưu lịch

---

## 3. Pattern cực kỳ quan trọng

### 3.1. Sort + Scan
Đây là pattern quan trọng nhất của interval.

Thông thường:
1. sort theo `start`
2. duyệt từ trái sang phải
3. giữ interval hiện tại

---

### 3.2. Merge Overlapping Intervals
Sau khi sort theo `start`:
- nếu interval mới overlap với interval cuối cùng trong kết quả → merge
- ngược lại → push interval mới

---

### 3.3. Interval Scheduling / Greedy by End
Một số bài interval không phải merge, mà là:
- chọn được nhiều interval nhất
- hoặc xóa ít interval nhất

Khi đó thường sort theo `end`.

---

### 3.4. Heap cho Meeting Rooms
Khi cần biết bao nhiêu interval đang hoạt động đồng thời:
- sort theo start
- min-heap giữ end times đang active

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Sort theo gì là mấu chốt
Nhiều bài interval khác nhau chỉ vì khác sort key:
- sort theo `start`
- sort theo `end`

Nếu muốn:
- merge / insert / intersect → thường sort theo `start`
- chọn nhiều interval nhất → thường sort theo `end`

---

### 4.2. Giữ invariant rõ ràng
Ví dụ:
- `ans.back()` là interval đã merge cuối cùng
- heap lưu end time của các room đang bận
- `end` là end của interval đã chọn cuối cùng

---

### 4.3. Intervals thường giao với Greedy rất mạnh
Nhiều bài interval thực chất là greedy + sorting.
Đây là combo cực kỳ phổ biến trong phỏng vấn.

---

## 5. Template C++ thường dùng

### 5.1. Merge intervals
```cpp
sort(intervals.begin(), intervals.end());

vector<vector<int>> ans;
for (auto& interval : intervals) {
    if (ans.empty() || ans.back()[1] < interval[0]) {
        ans.push_back(interval);
    } else {
        ans.back()[1] = max(ans.back()[1], interval[1]);
    }
}
```

### 5.2. Sort theo end
```cpp
sort(intervals.begin(), intervals.end(),
     [](const auto& a, const auto& b) {
         return a[1] < b[1];
     });
```

### 5.3. Min-heap cho meeting rooms
```cpp
sort(intervals.begin(), intervals.end());

priority_queue<int, vector<int>, greater<int>> pq;

for (auto& interval : intervals) {
    if (!pq.empty() && pq.top() <= interval[0]) {
        pq.pop();
    }
    pq.push(interval[1]);
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Sort sai key
Một lỗi rất hay gặp:
- bài merge nhưng lại sort theo end
- bài scheduling nhưng lại sort theo start

---

Phải cực kỳ rõ:
- overlap strict hay non-strict?
- interval đóng hay nửa mở?

Trong LeetCode, đa số bài interval chuẩn dùng logic phổ biến như merge.

---

### 6.3. Quên cập nhật end sau khi merge
Khi merge:
- end mới phải là `max(end hiện tại, end interval mới)`

---

### 6.4. Không xử lý interval rỗng / đầu tiên
Khi dùng `ans.back()`, phải chắc chắn `ans` không rỗng.

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Merge Intervals
**LeetCode 56** - Medium
Link: https://leetcode.com/problems/merge-intervals/

#### Đề bài
Gộp tất cả các interval chồng lấn.

#### Ý tưởng
- Sort theo `start`
- Nếu overlap với interval cuối kết quả → merge
- Nếu không → thêm interval mới

#### Độ phức tạp
- Time: `O(n log n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());

        vector<vector<int>> ans;
        for (auto& interval : intervals) {
            if (ans.empty() || ans.back()[1] < interval[0]) {
                ans.push_back(interval);
            } else {
                ans.back()[1] = max(ans.back()[1], interval[1]);
            }
        }

        return ans;
    }
};
```

#### Hint
- Sort trước để các interval có khả năng overlap nằm gần nhau
- Chỉ cần so với interval cuối trong kết quả

---

### Ví dụ 2: Insert Interval
**LeetCode 57** - Medium
Link: https://leetcode.com/problems/insert-interval/

#### Đề bài
Thêm một interval mới vào danh sách interval không overlap và đã sort, rồi merge nếu cần.

#### Ý tưởng
Chia thành 3 phần:
1. các interval nằm hoàn toàn bên trái
2. các interval overlap với interval mới
3. các interval nằm hoàn toàn bên phải

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> ans;
        int i = 0, n = intervals.size();

        while (i < n && intervals[i][1] < newInterval[0]) {
            ans.push_back(intervals[i]);
            i++;
        }

        while (i < n && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = min(newInterval[0], intervals[i][0]);
            newInterval[1] = max(newInterval[1], intervals[i][1]);
            i++;
        }
        ans.push_back(newInterval);

        while (i < n) {
            ans.push_back(intervals[i]);
            i++;
        }

        return ans;
    }
};
```

#### Hint
- Vì input đã sort và không overlap, ta có thể xử lý tuyến tính
- Chỉ có một đoạn merge liên tiếp với `newInterval`

---

### Ví dụ 3: Meeting Rooms II
**LeetCode 253** - Medium
Link: https://leetcode.com/problems/meeting-rooms-ii/

#### Đề bài
Cho các khoảng thời gian họp, tìm số phòng họp ít nhất cần có.

#### Ý tưởng
- Sort theo start time
- Min-heap lưu end time của các cuộc họp đang chiếm phòng
- Nếu cuộc họp sớm nhất kết thúc trước khi cuộc họp mới bắt đầu, có thể reuse phòng

#### Độ phức tạp
- Time: `O(n log n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    int minMeetingRooms(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());

        priority_queue<int, vector<int>, greater<int>> pq;

        for (auto& interval : intervals) {
            if (!pq.empty() && pq.top() <= interval[0]) {
                pq.pop();
            }
            pq.push(interval[1]);
        }

        return pq.size();
    }
};
```

#### Hint
- Heap lưu thời điểm kết thúc của các phòng đang bận
- Phòng nào kết thúc sớm nhất nằm ở đỉnh heap

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Medium

#### 1. LeetCode 56 - Merge Intervals
Link: https://leetcode.com/problems/merge-intervals/

**Hint:**
- Sort theo start
- Merge với interval cuối kết quả nếu overlap

---

#### 2. LeetCode 57 - Insert Interval
Link: https://leetcode.com/problems/insert-interval/

**Hint:**
- Tách thành trái / overlap / phải

---

#### 3. LeetCode 252 - Meeting Rooms
Link: https://leetcode.com/problems/meeting-rooms/

**Hint:**
- Sort rồi kiểm tra hai interval kề nhau có overlap không

---

#### 4. LeetCode 253 - Meeting Rooms II
Link: https://leetcode.com/problems/meeting-rooms-ii/

**Hint:**
- Min-heap các end time

---

#### 5. LeetCode 435 - Non-overlapping Intervals
Link: https://leetcode.com/problems/non-overlapping-intervals/

**Hint:**
- Greedy theo end time

---

### Mức Medium / Hard

#### 6. LeetCode 452 - Minimum Number of Arrows to Burst Balloons
Link: https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/

**Hint:**
- Sort theo end
- Mỗi mũi tên bắn tại end của balloon kết thúc sớm nhất khả thi

---

#### 7. LeetCode 986 - Interval List Intersections
Link: https://leetcode.com/problems/interval-list-intersections/

**Hint:**
- Two pointers trên hai danh sách interval đã sort

---

#### 8. LeetCode 1288 - Remove Covered Intervals
Link: https://leetcode.com/problems/remove-covered-intervals/

**Hint:**
- Sort khéo theo start tăng, end giảm
- Kiểm tra interval hiện tại có bị cover không

---

#### 9. LeetCode 759 - Employee Free Time
Link: https://leetcode.com/problems/employee-free-time/

**Hint:**
- Merge toàn bộ lịch làm việc rồi tìm khoảng trống
- Heap hoặc flatten + sort

---

#### 10. LeetCode 729 - My Calendar I
Link: https://leetcode.com/problems/my-calendar-i/

**Hint:**
- Kiểm tra overlap khi thêm booking mới
- Có thể dùng BST/map hoặc list intervals

---

### Mức Hard

#### 11. LeetCode 732 - My Calendar III
Link: https://leetcode.com/problems/my-calendar-iii/

**Hint:**
- Sweep line / difference map
- Đếm số overlap lớn nhất

---

#### 12. LeetCode 218 - The Skyline Problem
Link: https://leetcode.com/problems/the-skyline-problem/

**Hint:**
- Sweep line + heap
- Bài kinh điển về xử lý event intervals

---

#### 13. LeetCode 391 - Perfect Rectangle
Link: https://leetcode.com/problems/perfect-rectangle/

**Hint:**
- Có thể dùng geometry + set corner
- Liên quan đến cover interval/area consistency

---

#### 14. LeetCode 1272 - Remove Interval
Link: https://leetcode.com/problems/remove-interval/

**Hint:**
- Với mỗi interval, xét phần còn lại sau khi cắt

---

#### 15. LeetCode 1229 - Meeting Scheduler
Link: https://leetcode.com/problems/meeting-scheduler/

**Hint:**
- Sort hai danh sách slot
- Two pointers tìm overlap đủ dài

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Sort + Merge
Pattern cốt lõi cho hầu hết bài interval cơ bản.

---

### 9.2. Two Pointers trên hai danh sách interval
Dùng khi cả hai danh sách đã sort:
- interval intersection
- common available time

---

### 9.3. Heap cho active intervals
Dùng khi cần biết:
- có bao nhiêu interval đang mở
- room nào kết thúc sớm nhất

---

### 9.4. Sweep Line
Kỹ thuật mạnh cho:
- đếm số overlap tối đa
- xử lý event bắt đầu / kết thúc
- skyline, calendar III

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Nhận ra bài cần sort theo start hay end
- [ ] Merge intervals thành thạo
- [ ] Giải insert interval tuyến tính
- [ ] Dùng heap cho meeting rooms
- [ ] Dùng two pointers cho interval intersection
- [ ] Hiểu sweep line cho bài interval nâng cao

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 56. Merge Intervals
2. 57. Insert Interval
3. 252. Meeting Rooms
4. 253. Meeting Rooms II
5. 435. Non-overlapping Intervals
6. 452. Minimum Number of Arrows to Burst Balloons
7. 986. Interval List Intersections
8. 1288. Remove Covered Intervals
9. 1229. Meeting Scheduler
10. 759. Employee Free Time
11. 1272. Remove Interval
12. 729. My Calendar I
13. 732. My Calendar III
14. 218. The Skyline Problem
15. 391. Perfect Rectangle

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Intervals, hãy tự hỏi:

- Interval có cần sort không? Sort theo start hay end?
- Mình đang cần merge, chọn, đếm hay kiểm tra overlap?
- Có cần giữ các interval đang active không?
- Heap có giúp mình biết interval nào kết thúc sớm nhất không?
- Hai danh sách đã sort có thể dùng two pointers không?

Sau khi giải xong, hãy tự viết lại:

- Invariant của lần quét là gì?
- Điều kiện overlap được viết thế nào?
- Vì sao sort key hiện tại là đúng?

---

## 13. Nhiệm vụ tiếp theo
Sau Intervals, bạn nên:
- quay lại ôn các pattern tổng hợp
- luyện đề mix nhiều chủ đề
- bắt đầu mock interview theo nhóm công ty

Vì rất nhiều bài hard thực tế là sự kết hợp của:
- Intervals + Greedy
- Intervals + Heap
- Intervals + Binary Search
- Intervals + Sweep Line

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
4. merge hoặc tách tùy bài
### 6.2. Viết sai điều kiện overlap
