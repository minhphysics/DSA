# 04 - Stack & Queue

## Mục tiêu
Chủ đề này giúp bạn nắm được hai cấu trúc dữ liệu cực kỳ quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cách hoạt động của **Stack** và **Queue**
- Nhận diện các bài toán LIFO / FIFO
- Ứng dụng vào parsing, monotonic stack, BFS, simulation
- Tối ưu nhiều bài từ brute force xuống `O(n)`
- Viết lời giải C++ rõ ràng, đúng pattern

---

## 1. Lý thuyết cốt lõi

### 1.1. Stack là gì?
Stack là cấu trúc dữ liệu hoạt động theo nguyên tắc:

- **LIFO** = Last In, First Out

Phần tử được thêm vào sau cùng sẽ được lấy ra trước.

Các thao tác chính trong C++:
- `push(x)` : thêm phần tử
- `pop()` : xóa phần tử ở đỉnh
- `top()` : xem phần tử ở đỉnh
- `empty()` : kiểm tra rỗng

```cpp
#include <stack>
using namespace std;

stack<int> st;
st.push(10);
st.push(20);
cout << st.top(); // 20
st.pop();
cout << st.top(); // 10
```

---

### 1.2. Queue là gì?
Queue là cấu trúc dữ liệu hoạt động theo nguyên tắc:

- **FIFO** = First In, First Out

Phần tử vào trước sẽ ra trước.

Các thao tác chính trong C++:
- `push(x)` : thêm phần tử vào cuối
- `pop()` : xóa phần tử ở đầu
- `front()` : xem phần tử đầu
- `back()` : xem phần tử cuối
- `empty()` : kiểm tra rỗng

```cpp
#include <queue>
using namespace std;

queue<int> q;
q.push(10);
q.push(20);
cout << q.front(); // 10
q.pop();
cout << q.front(); // 20
```

---

### 1.3. Deque là gì?
Deque (double-ended queue) cho phép thêm/xóa ở cả hai đầu.

Rất hữu ích trong:
- sliding window maximum
- monotonic queue
- một số bài simulation

```cpp
#include <deque>
using namespace std;

deque<int> dq;
dq.push_back(1);
dq.push_front(2);
dq.pop_back();
dq.pop_front();
```

---

## 2. Khi nào nên nghĩ đến Stack hoặc Queue?

### 2.1. Nghĩ đến Stack khi:
- Cần xử lý dấu ngoặc
- Cần undo / backtrack trạng thái gần nhất
- Cần xét phần tử gần nhất bên trái/phải
- Duyệt biểu thức
- Cần **monotonic stack**
- Có tính chất "cái vào sau xử lý trước"

### 2.2. Nghĩ đến Queue khi:
- Cần xử lý theo thứ tự đến trước làm trước
- BFS trên tree/graph
- Simulation theo lượt
- Bài toán "lan truyền" theo tầng
- Duyệt level order

---

## 3. Các pattern cực kỳ quan trọng

### 3.1. Stack để matching
Dùng trong:
- valid parentheses
- remove adjacent duplicates
- decode string
- basic calculator

---

### 3.2. Monotonic Stack
Là stack luôn duy trì tăng hoặc giảm đơn điệu.

Rất hay dùng trong:
- Next Greater Element
- Daily Temperatures
- Largest Rectangle in Histogram
- Stock Span

Ví dụ monotonic decreasing stack:
```cpp
stack<int> st;
for (int i = 0; i < nums.size(); i++) {
    while (!st.empty() && nums[st.top()] < nums[i]) {
        st.pop();
    }
    st.push(i);
}
```

---

### 3.3. Queue cho BFS
Dùng trong:
- Binary Tree Level Order Traversal
- Number of Islands
- Rotting Oranges
- Shortest path trên graph unweighted

```cpp
queue<int> q;
q.push(start);

while (!q.empty()) {
    int u = q.front();
    q.pop();

    for (int v : adj[u]) {
        // nếu chưa thăm thì push vào queue
    }
}
```

---

### 3.4. Monotonic Queue / Deque
Dùng trong:
- Sliding Window Maximum
- các bài cần max/min trong cửa sổ trượt

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Stack thường giải quyết cái gì?
Stack rất mạnh khi bài toán có liên quan đến:
- thứ tự lồng nhau
- phần tử gần nhất chưa được xử lý
- xử lý ngược về phần tử "gần nhất trước đó"

### 4.2. Queue thường giải quyết cái gì?
Queue rất mạnh khi xử lý:
- các phần tử theo lớp / level
- lan truyền trạng thái
- khoảng cách ngắn nhất trong đồ thị không trọng số

---

## 5. Template C++ thường dùng

### 5.1. Valid Parentheses với stack
```cpp
stack<char> st;
for (char c : s) {
    if (c == '(' || c == '{' || c == '[') {
        st.push(c);
    } else {
        if (st.empty()) return false;
        if (c == ')' && st.top() != '(') return false;
        if (c == '}' && st.top() != '{') return false;
        if (c == ']' && st.top() != '[') return false;
        st.pop();
    }
}
return st.empty();
```

### 5.2. BFS với queue
```cpp
queue<int> q;
vector<bool> visited(n, false);

q.push(start);
visited[start] = true;

while (!q.empty()) {
    int u = q.front();
    q.pop();

    for (int v : adj[u]) {
        if (!visited[v]) {
            visited[v] = true;
            q.push(v);
        }
    }
}
```

### 5.3. Monotonic stack
```cpp
stack<int> st;
for (int i = 0; i < nums.size(); i++) {
    while (!st.empty() && nums[st.top()] < nums[i]) {
        int idx = st.top();
        st.pop();
        // nums[i] là next greater của nums[idx]
    }
    st.push(i);
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Gọi `top()` hoặc `front()` khi rỗng
Trước khi dùng:
- `st.top()`
- `q.front()`
- `dq.front()`

hãy chắc chắn container không rỗng.

---

### 6.2. Push giá trị hay push chỉ số?
Trong nhiều bài monotonic stack / sliding window:
- push **index** tốt hơn push value
- vì cần biết vị trí để tính khoảng cách hoặc kiểm tra còn trong window không

---

### 6.3. Nhầm giữa BFS và DFS
- Stack thường mô phỏng DFS / backtracking
- Queue thường mô phỏng BFS / level traversal

---

### 6.4. Quên xử lý phần tử còn lại trong stack
Nhiều bài monotonic stack cần:
- duyệt xong mảng
- rồi tiếp tục pop các phần tử còn lại để xử lý đáp án

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Valid Parentheses
**LeetCode 20** - Easy
Link: https://leetcode.com/problems/valid-parentheses/

#### Đề bài
Cho chuỗi chỉ gồm `()[]{}`, kiểm tra chuỗi có hợp lệ không.

#### Ý tưởng
- Gặp ngoặc mở → push vào stack
- Gặp ngoặc đóng → kiểm tra đỉnh stack có khớp không
- Cuối cùng stack phải rỗng

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<char> st;

        for (char c : s) {
            if (c == '(' || c == '{' || c == '[') {
                st.push(c);
            } else {
                if (st.empty()) return false;

                if (c == ')' && st.top() != '(') return false;
                if (c == '}' && st.top() != '{') return false;
                if (c == ']' && st.top() != '[') return false;

                st.pop();
            }
        }

        return st.empty();
    }
};
```

#### Hint
- Ngoặc đóng phải khớp với ngoặc mở gần nhất chưa được đóng
- Đây chính là tính chất LIFO

---

### Ví dụ 2: Implement Queue using Stacks
**LeetCode 232** - Easy
Link: https://leetcode.com/problems/implement-queue-using-stacks/

#### Đề bài
Cài đặt queue chỉ dùng stack.

#### Ý tưởng
Dùng hai stack:
- `inStack`: nhận phần tử mới
- `outStack`: phục vụ pop/front

Khi `outStack` rỗng, đổ toàn bộ từ `inStack` sang `outStack`.

#### Độ phức tạp
- Amortized `O(1)` cho mỗi thao tác

#### Code C++
```cpp
class MyQueue {
private:
    stack<int> inStack, outStack;

    void move() {
        if (outStack.empty()) {
            while (!inStack.empty()) {
                outStack.push(inStack.top());
                inStack.pop();
            }
        }
    }

public:
    void push(int x) {
        inStack.push(x);
    }

    int pop() {
        move();
        int val = outStack.top();
        outStack.pop();
        return val;
    }

    int peek() {
        move();
        return outStack.top();
    }

    bool empty() {
        return inStack.empty() && outStack.empty();
    }
};
```

#### Hint
- Queue là FIFO, stack là LIFO
- Dùng 2 stack để đảo thứ tự 2 lần

---

### Ví dụ 3: Daily Temperatures
**LeetCode 739** - Medium
Link: https://leetcode.com/problems/daily-temperatures/

#### Đề bài
Với mỗi ngày, tìm số ngày phải chờ để có nhiệt độ cao hơn trong tương lai.

#### Ý tưởng
Dùng monotonic decreasing stack lưu chỉ số các ngày có nhiệt độ chưa tìm được đáp án.

Khi gặp nhiệt độ hiện tại lớn hơn nhiệt độ ở đỉnh stack:
- pop ra
- cập nhật đáp án bằng hiệu chỉ số

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n = temperatures.size();
        vector<int> ans(n, 0);
        stack<int> st;

        for (int i = 0; i < n; i++) {
            while (!st.empty() && temperatures[i] > temperatures[st.top()]) {
                int idx = st.top();
                st.pop();
                ans[idx] = i - idx;
            }
            st.push(i);
        }

        return ans;
    }
};
```

#### Hint
- Cần tìm phần tử lớn hơn gần nhất bên phải
- Monotonic stack là pattern kinh điển

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 20 - Valid Parentheses
Link: https://leetcode.com/problems/valid-parentheses/

**Hint:**
- Gặp ngoặc mở thì push
- Gặp ngoặc đóng thì kiểm tra đỉnh stack

---

#### 2. LeetCode 232 - Implement Queue using Stacks
Link: https://leetcode.com/problems/implement-queue-using-stacks/

**Hint:**
- Dùng 2 stack
- Chỉ chuyển dữ liệu khi cần

---

#### 3. LeetCode 225 - Implement Stack using Queues
Link: https://leetcode.com/problems/implement-stack-using-queues/

**Hint:**
- Muốn queue hoạt động như stack thì phải xoay phần tử
- Sau khi push, đưa phần tử mới lên đầu queue

---

#### 4. LeetCode 844 - Backspace String Compare
Link: https://leetcode.com/problems/backspace-string-compare/

**Hint:**
- Có thể mô phỏng bằng stack
- Ký tự `#` nghĩa là xóa phần tử gần nhất trước đó

---

#### 5. LeetCode 1047 - Remove All Adjacent Duplicates In String
Link: https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/

**Hint:**
- Nếu ký tự hiện tại giống đỉnh stack thì pop
- Nếu khác thì push

---

### Mức Medium

#### 6. LeetCode 739 - Daily Temperatures
Link: https://leetcode.com/problems/daily-temperatures/

**Hint:**
- Tìm next greater element bên phải
- Dùng monotonic decreasing stack

---

#### 7. LeetCode 155 - Min Stack
Link: https://leetcode.com/problems/min-stack/

**Hint:**
- Cần lấy min trong `O(1)`
- Có thể dùng stack phụ lưu min tương ứng

---

#### 8. LeetCode 150 - Evaluate Reverse Polish Notation
Link: https://leetcode.com/problems/evaluate-reverse-polish-notation/

**Hint:**
- Gặp số thì push
- Gặp toán tử thì pop 2 số gần nhất để tính

---

#### 9. LeetCode 71 - Simplify Path
Link: https://leetcode.com/problems/simplify-path/

**Hint:**
- Tách path theo `/`
- Dùng stack để xử lý `.`, `..`, và tên thư mục

---

#### 10. LeetCode 853 - Car Fleet
Link: https://leetcode.com/problems/car-fleet/

**Hint:**
- Sort theo vị trí
- Tính thời gian đến đích
- Dùng stack hoặc tư duy fleet từ phải sang trái

---

### Mức Medium / Hard

#### 11. LeetCode 84 - Largest Rectangle in Histogram
Link: https://leetcode.com/problems/largest-rectangle-in-histogram/

**Hint:**
- Dùng monotonic increasing stack
- Khi gặp cột thấp hơn, pop và tính diện tích

---

#### 12. LeetCode 85 - Maximal Rectangle
Link: https://leetcode.com/problems/maximal-rectangle/

**Hint:**
- Biến mỗi hàng thành một histogram
- Mỗi hàng giải bài Largest Rectangle in Histogram

---

#### 13. LeetCode 239 - Sliding Window Maximum
Link: https://leetcode.com/problems/sliding-window-maximum/

**Hint:**
- Dùng deque thay vì stack
- Giữ chỉ số các phần tử theo thứ tự giảm dần

---

#### 14. LeetCode 503 - Next Greater Element II
Link: https://leetcode.com/problems/next-greater-element-ii/

**Hint:**
- Mảng vòng tròn
- Mô phỏng bằng cách duyệt `2 * n` lần

---

#### 15. LeetCode 994 - Rotting Oranges
Link: https://leetcode.com/problems/rotting-oranges/

**Hint:**
- BFS đa nguồn
- Ban đầu push tất cả quả cam thối vào queue

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Next Greater / Next Smaller
Đây là pattern rất quan trọng của monotonic stack.

Nếu cần:
- phần tử lớn hơn gần nhất bên phải
- phần tử nhỏ hơn gần nhất bên trái
- khoảng cách đến phần tử thỏa điều kiện gần nhất

hãy nghĩ ngay đến monotonic stack.

---

### 9.2. BFS theo level
Rất nhiều bài queue dùng kỹ thuật:
- lấy `size = q.size()`
- xử lý đúng số phần tử của level hiện tại
- sau đó sang level tiếp theo

```cpp
while (!q.empty()) {
    int sz = q.size();
    for (int i = 0; i < sz; i++) {
        int u = q.front();
        q.pop();
        // xử lý level hiện tại
    }
}
```

---

### 9.3. Deque để giữ max/min
Trong sliding window maximum:
- front là phần tử lớn nhất hiện tại
- back luôn được duy trì giảm dần

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Dùng `stack` để xử lý matching và parsing
- [ ] Nhận ra bài monotonic stack
- [ ] Dùng `queue` để BFS theo level
- [ ] Dùng `deque` cho sliding window max/min
- [ ] Biết khi nào nên push index thay vì value
- [ ] Viết code C++ sạch, tránh lỗi container rỗng

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 20. Valid Parentheses
2. 1047. Remove All Adjacent Duplicates In String
3. 232. Implement Queue using Stacks
4. 225. Implement Stack using Queues
5. 844. Backspace String Compare
6. 150. Evaluate Reverse Polish Notation
7. 155. Min Stack
8. 739. Daily Temperatures
9. 71. Simplify Path
10. 853. Car Fleet
11. 994. Rotting Oranges
12. 239. Sliding Window Maximum
13. 503. Next Greater Element II
14. 84. Largest Rectangle in Histogram
15. 85. Maximal Rectangle

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Stack / Queue, hãy tự hỏi:

- Đây là LIFO hay FIFO?
- Có yếu tố "gần nhất chưa xử lý" không?
- Mình nên lưu value hay index?
- Có cần xử lý theo level không?
- Có cần giữ một cấu trúc đơn điệu không?

Sau khi giải xong, hãy tự viết lại:

- Vì sao stack/queue là cấu trúc phù hợp?
- Invariant của stack/deque là gì?
- Mỗi phần tử được push/pop tối đa bao nhiêu lần?

---

## 13. Nhiệm vụ tiếp theo
Sau Stack & Queue, bạn nên học tiếp:

- Binary Search
- Linked List
- Trees

Vì nhiều bài nâng cao sẽ kết hợp:
- Stack + Greedy
- Queue + BFS
- Deque + Sliding Window
- Stack + DP

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
