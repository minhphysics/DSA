# 08 - Heap & Priority Queue

## Mục tiêu
Chủ đề này giúp bạn nắm được một cấu trúc dữ liệu rất quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cách hoạt động của **Heap** và **Priority Queue**
- Nhận diện các bài top K, kth smallest/largest, merge nhiều dãy
- Tối ưu các bài cần truy cập phần tử lớn nhất/nhỏ nhất nhanh
- Thành thạo min-heap, max-heap trong C++
- Kết hợp heap với greedy, graph, interval, linked list

---

## 1. Lý thuyết cốt lõi

### 1.1. Heap là gì?
Heap là cấu trúc dữ liệu cây nhị phân gần hoàn chỉnh, thường dùng để:
- lấy phần tử lớn nhất nhanh
- hoặc lấy phần tử nhỏ nhất nhanh

Có 2 loại chính:

#### Max Heap
Node cha luôn lớn hơn hoặc bằng các node con.
Phần tử lớn nhất ở đỉnh.

#### Min Heap
Node cha luôn nhỏ hơn hoặc bằng các node con.
Phần tử nhỏ nhất ở đỉnh.

---

### 1.2. Priority Queue là gì?
Trong C++, `priority_queue` là cấu trúc dùng heap ở bên dưới.

Mặc định:
- `priority_queue<int>` là **max-heap**

```cpp
priority_queue<int> pq;
pq.push(5);
pq.push(2);
pq.push(8);

cout << pq.top(); // 8
```

Để tạo **min-heap**:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;
pq.push(5);
pq.push(2);
pq.push(8);

cout << pq.top(); // 2
```

---

### 1.3. Độ phức tạp
Với heap:
- `top()` : `O(1)`
- `push()` : `O(log n)`
- `pop()` : `O(log n)`

Đây là lý do heap rất mạnh khi:
- cần thường xuyên lấy min/max
- nhưng dữ liệu liên tục thay đổi

---

## 2. Khi nào nên nghĩ đến Heap?

Hãy nghĩ đến Heap / Priority Queue khi đề bài có các dấu hiệu:

- Tìm **k phần tử lớn nhất / nhỏ nhất**
- Tìm **kth largest / kth smallest**
- Cần liên tục lấy phần tử min/max hiện tại
- Cần merge nhiều danh sách đã sorted
- Cần xử lý theo thứ tự ưu tiên
- Có từ khóa:
  - top k
  - closest
  - smallest range
  - meeting rooms
  - task scheduling

---

## 3. Pattern cực kỳ quan trọng

### 3.1. Top K
Nếu cần top K:
- dùng **min-heap** kích thước `k` để giữ K phần tử tốt nhất

Ví dụ top K lớn nhất:
- nếu heap có hơn `k` phần tử, pop phần tử nhỏ nhất

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

for (int x : nums) {
    pq.push(x);
    if (pq.size() > k) pq.pop();
}
```

---

### 3.2. K-way Merge
Khi có nhiều list đã sorted:
- push phần tử đầu của mỗi list vào min-heap
- mỗi lần lấy phần tử nhỏ nhất ra
- rồi push phần tử tiếp theo của list đó

Pattern này dùng trong:
- Merge K Sorted Lists
- Kth Smallest in Sorted Matrix
- Smallest Range Covering Elements from K Lists

---

### 3.3. Scheduling / Greedy + Heap
Heap rất hay kết hợp với greedy trong các bài:
- meeting rooms
- task scheduler
- CPU scheduling
- reorganize string

---

### 3.4. Streaming Data
Heap rất hợp khi dữ liệu đến dần theo stream:
- Median Finder
- kth largest in a stream

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Heap không phải để sort toàn bộ
Nếu chỉ cần:
- phần tử lớn nhất / nhỏ nhất hiện tại
- top K
- kth largest/smallest

thì heap thường tối ưu hơn sort toàn bộ.

Ví dụ:
- sort toàn bộ: `O(n log n)`
- heap size `k`: `O(n log k)`

Khi `k` nhỏ hơn nhiều so với `n`, heap rất lợi.

---

### 4.2. Min-heap hay Max-heap?
Quy tắc nhớ nhanh:

- Muốn giữ **k phần tử lớn nhất** → dùng **min-heap**
- Muốn giữ **k phần tử nhỏ nhất** → dùng **max-heap**

Vì phần tử "tệ nhất trong nhóm đang giữ" nên nằm ở đỉnh để dễ loại bỏ.

---

### 4.3. Heap thường đi cùng thông tin phụ
Nhiều bài không push chỉ giá trị, mà push:
- `pair`
- `vector`
- custom struct

Ví dụ:
- `{distance, node}`
- `{value, row, col}`
- `{time, roomId}`

---

## 5. Template C++ thường dùng

### 5.1. Max-heap
```cpp
priority_queue<int> maxHeap;
maxHeap.push(10);
maxHeap.push(5);
maxHeap.push(20);

while (!maxHeap.empty()) {
    cout << maxHeap.top() << " ";
    maxHeap.pop();
}
```

### 5.2. Min-heap
```cpp
priority_queue<int, vector<int>, greater<int>> minHeap;
minHeap.push(10);
minHeap.push(5);
minHeap.push(20);
```

### 5.3. Heap của pair
```cpp
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
pq.push({2, 100});
pq.push({1, 200});
```

### 5.4. Custom comparator
```cpp
struct Compare {
    bool operator()(const pair<int, int>& a, const pair<int, int>& b) {
        return a.second > b.second;
    }
};

priority_queue<pair<int, int>, vector<pair<int, int>>, Compare> pq;
```

---

## 6. Sai lầm thường gặp

### 6.1. Dùng sai loại heap
Rất nhiều lỗi đến từ việc:
- lẽ ra cần min-heap nhưng lại dùng max-heap
- hoặc ngược lại

Hãy luôn tự hỏi:
- mình cần lấy phần tử tốt nhất hay phần tử tệ nhất trong nhóm đang giữ?

---

### 6.2. Push value thay vì push đầy đủ thông tin
Ví dụ merge K sorted lists:
- nếu chỉ push giá trị, bạn sẽ không biết nó đến từ list nào
- nên thường phải push cả node hoặc chỉ số

---

### 6.3. Nghĩ rằng heap luôn tốt hơn sort
Không đúng.

Nếu chỉ cần sort một lần duy nhất và xử lý toàn bộ:
- sort có thể đơn giản hơn

Heap mạnh khi:
- dữ liệu cập nhật động
- cần truy xuất cực trị lặp đi lặp lại
- chỉ cần top K thay vì toàn bộ thứ tự

---

### 6.4. Quên điều kiện heap rỗng
Trước khi gọi `top()`:
- phải chắc chắn heap không rỗng

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Kth Largest Element in an Array
**LeetCode 215** - Medium
Link: https://leetcode.com/problems/kth-largest-element-in-an-array/

#### Đề bài
Tìm phần tử lớn thứ `k` trong mảng.

#### Ý tưởng
Dùng min-heap kích thước `k`:
- duyệt từng phần tử
- giữ lại `k` phần tử lớn nhất
- đỉnh heap là phần tử lớn thứ `k`

#### Độ phức tạp
- Time: `O(n log k)`
- Space: `O(k)`

#### Code C++
```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        priority_queue<int, vector<int>, greater<int>> pq;

        for (int x : nums) {
            pq.push(x);
            if (pq.size() > k) pq.pop();
        }

        return pq.top();
    }
};
```

#### Hint
- Không cần sort toàn bộ mảng
- Chỉ cần giữ lại `k` phần tử lớn nhất

---

### Ví dụ 2: Top K Frequent Elements
**LeetCode 347** - Medium
Link: https://leetcode.com/problems/top-k-frequent-elements/

#### Đề bài
Tìm `k` phần tử xuất hiện nhiều nhất.

#### Ý tưởng
- Đếm tần suất bằng hash map
- Dùng min-heap kích thước `k` theo tần suất

#### Độ phức tạp
- Time: `O(n log k)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> freq;
        for (int x : nums) freq[x]++;

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

        for (auto& [num, count] : freq) {
            pq.push({count, num});
            if (pq.size() > k) pq.pop();
        }

        vector<int> ans;
        while (!pq.empty()) {
            ans.push_back(pq.top().second);
            pq.pop();
        }

        return ans;
    }
};
```

#### Hint
- Heap nên lưu `{frequency, value}`
- Giữ heap size = `k`

---

### Ví dụ 3: Merge k Sorted Lists
**LeetCode 23** - Hard
Link: https://leetcode.com/problems/merge-k-sorted-lists/

#### Đề bài
Trộn `k` linked list đã sort thành một linked list đã sort.

#### Ý tưởng
- Push head của mỗi list vào min-heap
- Mỗi lần lấy node nhỏ nhất ra
- Nếu node đó còn `next`, push `next` vào heap

#### Độ phức tạp
- Time: `O(N log k)`
- Space: `O(k)`

#### Code C++
```cpp
class Compare {
public:
    bool operator()(ListNode* a, ListNode* b) {
        return a->val > b->val;
    }
};

class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        priority_queue<ListNode*, vector<ListNode*>, Compare> pq;

        for (ListNode* node : lists) {
            if (node) pq.push(node);
        }

        ListNode dummy(0);
        ListNode* tail = &dummy;

        while (!pq.empty()) {
            ListNode* node = pq.top();
            pq.pop();

            tail->next = node;
            tail = tail->next;

            if (node->next) pq.push(node->next);
        }

        return dummy.next;
    }
};
```

#### Hint
- Đây là K-way merge kinh điển
- Heap luôn chứa node nhỏ nhất hiện tại của mỗi list

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Easy / Medium

#### 1. LeetCode 703 - Kth Largest Element in a Stream
Link: https://leetcode.com/problems/kth-largest-element-in-a-stream/

**Hint:**
- Dùng min-heap kích thước `k`
- Mỗi lần thêm phần tử mới thì cân bằng lại heap

---

#### 2. LeetCode 1046 - Last Stone Weight
Link: https://leetcode.com/problems/last-stone-weight/

**Hint:**
- Luôn lấy 2 viên đá lớn nhất
- Max-heap là phù hợp nhất

---

#### 3. LeetCode 215 - Kth Largest Element in an Array
Link: https://leetcode.com/problems/kth-largest-element-in-an-array/

**Hint:**
- Giữ min-heap kích thước `k`

---

#### 4. LeetCode 347 - Top K Frequent Elements
Link: https://leetcode.com/problems/top-k-frequent-elements/

**Hint:**
- Đếm tần suất trước
- Sau đó dùng heap

---

#### 5. LeetCode 973 - K Closest Points to Origin
Link: https://leetcode.com/problems/k-closest-points-to-origin/

**Hint:**
- Dùng max-heap kích thước `k`
- Giữ `k` điểm gần gốc tọa độ nhất

---

### Mức Medium

#### 6. LeetCode 23 - Merge k Sorted Lists
Link: https://leetcode.com/problems/merge-k-sorted-lists/

**Hint:**
- Push head của mỗi list vào min-heap
- Mỗi lần lấy nhỏ nhất rồi push node kế tiếp

---

#### 7. LeetCode 378 - Kth Smallest Element in a Sorted Matrix
Link: https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/

**Hint:**
- Có thể giải bằng heap hoặc binary search
- Heap theo kiểu merge các hàng đã sorted

---

#### 8. LeetCode 373 - Find K Pairs with Smallest Sums
Link: https://leetcode.com/problems/find-k-pairs-with-smallest-sums/

**Hint:**
- Mỗi trạng thái là một cặp chỉ số
- Dùng min-heap theo tổng

---

#### 9. LeetCode 621 - Task Scheduler
Link: https://leetcode.com/problems/task-scheduler/

**Hint:**
- Greedy + max-heap
- Luôn chọn task còn nhiều nhất để làm trước

---

#### 10. LeetCode 767 - Reorganize String
Link: https://leetcode.com/problems/reorganize-string/

**Hint:**
- Max-heap theo frequency
- Mỗi lần lấy 2 ký tự có tần suất cao nhất

---

### Mức Medium / Hard

#### 11. LeetCode 295 - Find Median from Data Stream
Link: https://leetcode.com/problems/find-median-from-data-stream/

**Hint:**
- Dùng 2 heap:
  - max-heap cho nửa nhỏ
  - min-heap cho nửa lớn

---

#### 12. LeetCode 502 - IPO
Link: https://leetcode.com/problems/ipo/

**Hint:**
- Sort theo capital yêu cầu
- Dùng max-heap để chọn project lợi nhuận lớn nhất đang khả thi

---

#### 13. LeetCode 480 - Sliding Window Median
Link: https://leetcode.com/problems/sliding-window-median/

**Hint:**
- Nâng cấp từ Median Finder
- Xử lý xóa phần tử khó hơn nhiều

---

#### 14. LeetCode 632 - Smallest Range Covering Elements from K Lists
Link: https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/

**Hint:**
- K-way merge + theo dõi max hiện tại
- Min-heap lưu phần tử nhỏ nhất hiện tại từ mỗi list

---

#### 15. LeetCode 857 - Minimum Cost to Hire K Workers
Link: https://leetcode.com/problems/minimum-cost-to-hire-k-workers/

**Hint:**
- Sort theo ratio wage/quality
- Dùng max-heap để giữ `k` quality nhỏ nhất có lợi

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Two Heaps
Pattern rất quan trọng cho:
- median
- dynamic balancing

Một heap giữ nửa nhỏ, một heap giữ nửa lớn.

---

### 9.2. Top K với heap kích thước k
Nếu chỉ cần top K:
- đừng sort toàn bộ nếu không cần
- heap size `k` thường hiệu quả hơn

---

### 9.3. K-way Merge
Pattern kinh điển khi có:
- nhiều list/array sorted
- cần trộn hoặc lấy phần tử nhỏ nhất tiếp theo

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Dùng min-heap và max-heap thành thạo trong C++
- [ ] Giải được top K / kth largest / kth smallest
- [ ] Nhận ra pattern K-way merge
- [ ] Dùng heap với pair/custom comparator
- [ ] Kết hợp heap với greedy
- [ ] Nhận ra khi nào heap tốt hơn sort

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 1046. Last Stone Weight
2. 703. Kth Largest Element in a Stream
3. 215. Kth Largest Element in an Array
4. 347. Top K Frequent Elements
5. 973. K Closest Points to Origin
6. 23. Merge k Sorted Lists
7. 378. Kth Smallest Element in a Sorted Matrix
8. 373. Find K Pairs with Smallest Sums
9. 621. Task Scheduler
10. 767. Reorganize String
11. 295. Find Median from Data Stream
12. 502. IPO
13. 632. Smallest Range Covering Elements from K Lists
14. 857. Minimum Cost to Hire K Workers
15. 480. Sliding Window Median

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Heap, hãy tự hỏi:

- Mình có cần lấy min/max liên tục không?
- Có phải bài top K không?
- Có nên giữ heap kích thước cố định `k` không?
- Nên dùng min-heap hay max-heap?
- Có cần push thêm metadata như index, row, node không?

Sau khi giải xong, hãy tự viết lại:

- Vì sao heap phù hợp hơn sort?
- Heap đang lưu cái gì?
- Mỗi thao tác push/pop có ý nghĩa gì trong lời giải?

---

## 13. Nhiệm vụ tiếp theo
Sau Heap & Priority Queue, bạn nên học tiếp:

- Graphs
- Greedy
- Dynamic Programming

Vì nhiều bài nâng cao sẽ kết hợp:
- Heap + Graph (Dijkstra)
- Heap + Greedy
- Heap + Linked List
- Heap + Sliding Window

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
