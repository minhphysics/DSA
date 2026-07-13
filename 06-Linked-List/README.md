# 06 - Linked List

## Mục tiêu
Chủ đề này giúp bạn nắm được một cấu trúc dữ liệu rất quan trọng trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cách hoạt động của **Singly Linked List** và **Doubly Linked List**
- Thành thạo thao tác duyệt, chèn, xóa, đảo danh sách
- Nhận diện các pattern phổ biến như dummy node, slow-fast pointers, reverse
- Giải các bài merge, cycle, palindrome, intersection
- Viết code C++ chắc tay, tránh lỗi con trỏ

---

## 1. Lý thuyết cốt lõi

### 1.1. Linked List là gì?
Linked List là cấu trúc dữ liệu gồm các node, mỗi node chứa:
- giá trị
- con trỏ đến node tiếp theo

Trong LeetCode, kiểu dữ liệu thường gặp là:

```cpp
struct ListNode {
    int val;
    ListNode *next;
    ListNode() : val(0), next(nullptr) {}
    ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode *next) : val(x), next(next) {}
};
```

Khác với array:
- Array truy cập ngẫu nhiên `O(1)`
- Linked List chỉ duyệt tuần tự `O(n)`

---

### 1.2. Ưu và nhược điểm

**Ưu điểm:**
- Chèn/xóa node khi đã có con trỏ thích hợp rất tiện
- Không cần vùng nhớ liên tiếp như array

**Nhược điểm:**
- Không truy cập theo index nhanh được
- Dễ lỗi con trỏ hơn array
- Tốn thêm bộ nhớ cho pointer

---

### 1.3. Các loại Linked List thường gặp

#### Singly Linked List
Mỗi node chỉ trỏ đến node kế tiếp.

#### Doubly Linked List
Mỗi node có:
- `next`
- `prev`

Doubly Linked List rất tiện khi cần xóa/chèn ở cả hai phía.

#### Circular Linked List
Node cuối trỏ lại node đầu.

Trong LeetCode, phổ biến nhất vẫn là **singly linked list**.

---

## 2. Khi nào nên nghĩ đến Linked List?

Hãy nghĩ đến Linked List khi đề bài có các dấu hiệu:

- Dữ liệu là chuỗi các node nối tiếp nhau
- Cần thao tác chèn/xóa giữa danh sách
- Cần đảo danh sách
- Cần tìm middle node
- Cần kiểm tra cycle
- Cần merge hai danh sách đã sort
- Cần xử lý bằng slow-fast pointers

---

## 3. Pattern cực kỳ quan trọng

### 3.1. Dummy Node
Dummy node là node giả đặt trước head để code dễ hơn khi:
- xóa node đầu
- chèn vào đầu
- xử lý cạnh biên

```cpp
ListNode* dummy = new ListNode(0);
dummy->next = head;
```

Đây là pattern rất nên dùng.

---

### 3.2. Slow - Fast Pointers
Dùng để:
- tìm middle node
- phát hiện cycle
- tìm node trước middle
- tách list thành hai nửa

```cpp
ListNode* slow = head;
ListNode* fast = head;

while (fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
}
```

---

### 3.3. Reverse Linked List
Đây là kỹ thuật nền tảng cho rất nhiều bài:

```cpp
ListNode* prev = nullptr;
ListNode* curr = head;

while (curr) {
    ListNode* nextNode = curr->next;
    curr->next = prev;
    prev = curr;
    curr = nextNode;
}
return prev;
```

---

### 3.4. Merge Two Lists
Khi trộn hai linked list đã sort, thường dùng:
- dummy node
- con trỏ `tail` để nối dần

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Linked List khác Array ở đâu?
Với array:
- dễ lấy phần tử thứ `i`
- khó chèn/xóa ở giữa

Với linked list:
- khó truy cập ngẫu nhiên
- nhưng lại rất phù hợp cho chèn/xóa thông qua thay đổi pointer

---

### 4.2. Cái khó thật sự là gì?
Cái khó nhất trong linked list không phải thuật toán, mà là:
- giữ đúng liên kết giữa các node
- không làm mất phần list còn lại
- xử lý đúng `nullptr`
- tránh sai head/tail

---

### 4.3. Luôn vẽ hình
Khi học linked list, hãy tập thói quen:
- vẽ từng node
- vẽ mũi tên `next`
- mô phỏng trước khi code

Đây là cách học nhanh nhất.

---

## 5. Template C++ thường dùng

### 5.1. Duyệt linked list
```cpp
ListNode* curr = head;
while (curr) {
    // xử lý curr->val
    curr = curr->next;
}
```

### 5.2. Reverse linked list
```cpp
ListNode* prev = nullptr;
ListNode* curr = head;

while (curr) {
    ListNode* nextNode = curr->next;
    curr->next = prev;
    prev = curr;
    curr = nextNode;
}
return prev;
```

### 5.3. Merge hai list đã sort
```cpp
ListNode dummy(0);
ListNode* tail = &dummy;

while (l1 && l2) {
    if (l1->val < l2->val) {
        tail->next = l1;
        l1 = l1->next;
    } else {
        tail->next = l2;
        l2 = l2->next;
    }
    tail = tail->next;
}

tail->next = l1 ? l1 : l2;
return dummy.next;
```

---

## 6. Sai lầm thường gặp

### 6.1. Làm mất phần còn lại của list
Ví dụ khi reverse:
- nếu đổi `curr->next` quá sớm mà chưa lưu `nextNode`
- bạn sẽ mất luôn phần sau

Luôn nhớ:
```cpp
ListNode* nextNode = curr->next;
```

---

### 6.2. Quên dùng dummy node
Nhiều bài sẽ code rối và nhiều if-else nếu không dùng dummy.

Nếu có khả năng thao tác tới head:
- hãy nghĩ ngay đến dummy node

---

### 6.3. Null pointer access
Rất thường gặp lỗi:
- `fast->next` khi `fast == nullptr`
- `head->next` khi `head == nullptr`

Phải kiểm tra điều kiện cẩn thận.

---

### 6.4. Nhầm node và value
Có bài yêu cầu:
- trả về node
- chứ không phải giá trị của node

Đọc đề rất kỹ.

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Reverse Linked List
**LeetCode 206** - Easy
Link: https://leetcode.com/problems/reverse-linked-list/

#### Đề bài
Đảo ngược singly linked list.

#### Ý tưởng
Dùng 3 con trỏ:
- `prev`
- `curr`
- `nextNode`

Mỗi bước:
- lưu node tiếp theo
- đảo chiều `curr->next`
- dịch con trỏ

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = nullptr;
        ListNode* curr = head;

        while (curr) {
            ListNode* nextNode = curr->next;
            curr->next = prev;
            prev = curr;
            curr = nextNode;
        }

        return prev;
    }
};
```

#### Hint
- Mỗi node chỉ cần đổi hướng một lần
- Phải lưu node tiếp theo trước khi đổi `next`

---

### Ví dụ 2: Merge Two Sorted Lists
**LeetCode 21** - Easy
Link: https://leetcode.com/problems/merge-two-sorted-lists/

#### Đề bài
Trộn hai linked list đã sort thành một list đã sort.

#### Ý tưởng
Dùng dummy node và con trỏ `tail`:
- luôn nối node nhỏ hơn vào kết quả
- cuối cùng nối phần còn lại

#### Độ phức tạp
- Time: `O(n + m)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
        ListNode dummy(0);
        ListNode* tail = &dummy;

        while (list1 && list2) {
            if (list1->val < list2->val) {
                tail->next = list1;
                list1 = list1->next;
            } else {
                tail->next = list2;
                list2 = list2->next;
            }
            tail = tail->next;
        }

        tail->next = list1 ? list1 : list2;
        return dummy.next;
    }
};
```

#### Hint
- Dummy node giúp tránh xử lý riêng node đầu tiên
- Luôn duy trì `tail` là node cuối của list kết quả

---

### Ví dụ 3: Linked List Cycle
**LeetCode 141** - Easy
Link: https://leetcode.com/problems/linked-list-cycle/

#### Đề bài
Kiểm tra linked list có cycle hay không.

#### Ý tưởng
Dùng slow-fast pointers:
- `slow` đi 1 bước
- `fast` đi 2 bước
- Nếu có cycle thì sẽ gặp nhau

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(1)`

#### Code C++
```cpp
class Solution {
public:
    bool hasCycle(ListNode *head) {
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;

            if (slow == fast) return true;
        }

        return false;
    }
};
```

#### Hint
- Nếu không có cycle thì `fast` sẽ chạm `nullptr`
- Nếu có cycle, fast sẽ "đuổi kịp" slow

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 206 - Reverse Linked List
Link: https://leetcode.com/problems/reverse-linked-list/

**Hint:**
- Dùng `prev`, `curr`, `nextNode`
- Cẩn thận không làm mất phần list phía sau

---

#### 2. LeetCode 21 - Merge Two Sorted Lists
Link: https://leetcode.com/problems/merge-two-sorted-lists/

**Hint:**
- Dùng dummy node
- Nối lần lượt node nhỏ hơn

---

#### 3. LeetCode 141 - Linked List Cycle
Link: https://leetcode.com/problems/linked-list-cycle/

**Hint:**
- Slow đi 1 bước, fast đi 2 bước
- Nếu gặp nhau thì có cycle

---

#### 4. LeetCode 83 - Remove Duplicates from Sorted List
Link: https://leetcode.com/problems/remove-duplicates-from-sorted-list/

**Hint:**
- Nếu `curr->val == curr->next->val` thì bỏ qua node trùng
- Mảng đã sort nên duplicate nằm cạnh nhau

---

#### 5. LeetCode 203 - Remove Linked List Elements
Link: https://leetcode.com/problems/remove-linked-list-elements/

**Hint:**
- Dùng dummy node để xử lý dễ cả trường hợp xóa head
- Nếu node kế tiếp có giá trị cần xóa thì nối bỏ qua

---

### Mức Medium

#### 6. LeetCode 19 - Remove Nth Node From End of List
Link: https://leetcode.com/problems/remove-nth-node-from-end-of-list/

**Hint:**
- Dùng 2 con trỏ cách nhau `n` bước
- Dùng dummy node để xử lý trường hợp xóa head

---

#### 7. LeetCode 876 - Middle of the Linked List
Link: https://leetcode.com/problems/middle-of-the-linked-list/

**Hint:**
- Slow-fast pointers
- Fast đi 2 bước, slow đi 1 bước

---

#### 8. LeetCode 143 - Reorder List
Link: https://leetcode.com/problems/reorder-list/

**Hint:**
- Tìm middle
- Reverse nửa sau
- Merge xen kẽ hai nửa

---

#### 9. LeetCode 2 - Add Two Numbers
Link: https://leetcode.com/problems/add-two-numbers/

**Hint:**
- Mô phỏng phép cộng như khi cộng tay
- Nhớ carry

---

#### 10. LeetCode 24 - Swap Nodes in Pairs
Link: https://leetcode.com/problems/swap-nodes-in-pairs/

**Hint:**
- Dùng dummy node
- Mỗi lần đổi chỗ 2 node liên tiếp

---

### Mức Medium / Hard

#### 11. LeetCode 234 - Palindrome Linked List
Link: https://leetcode.com/problems/palindrome-linked-list/

**Hint:**
- Tìm middle
- Reverse nửa sau
- So sánh hai nửa

---

#### 12. LeetCode 142 - Linked List Cycle II
Link: https://leetcode.com/problems/linked-list-cycle-ii/

**Hint:**
- Sau khi slow-fast gặp nhau, đặt một con trỏ về head
- Hai con trỏ đi cùng tốc độ sẽ gặp tại điểm bắt đầu cycle

---

#### 13. LeetCode 160 - Intersection of Two Linked Lists
Link: https://leetcode.com/problems/intersection-of-two-linked-lists/

**Hint:**
- Dùng 2 con trỏ đi qua cả hai list
- Khi chạm cuối thì chuyển sang head của list còn lại

---

#### 14. LeetCode 25 - Reverse Nodes in k-Group
Link: https://leetcode.com/problems/reverse-nodes-in-k-group/

**Hint:**
- Mỗi lần xử lý một nhóm `k` node
- Kiểm tra đủ `k` node trước khi reverse

---

#### 15. LeetCode 138 - Copy List with Random Pointer
Link: https://leetcode.com/problems/copy-list-with-random-pointer/

**Hint:**
- Có thể dùng hash map old node -> new node
- Hoặc interweaving technique để tối ưu space

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Dummy Node
Pattern gần như bắt buộc khi:
- xóa node
- chèn node
- merge list
- đổi vị trí node gần head

---

### 9.2. Slow - Fast
Pattern kinh điển cho:
- cycle detection
- middle node
- nth from end
- split list

---

### 9.3. Reverse rồi so sánh / merge
Nhiều bài linked list medium-hard thực chất là tổ hợp của 3 bước:
1. tìm middle
2. reverse một nửa
3. merge hoặc compare

Ví dụ:
- palindrome linked list
- reorder list
- reverse nodes in k-group

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Duyệt linked list an toàn
- [ ] Reverse list thành thạo
- [ ] Dùng dummy node đúng lúc
- [ ] Dùng slow-fast pointers cho cycle / middle / nth from end
- [ ] Merge hai list đã sort
- [ ] Xử lý bài split + reverse + merge

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 206. Reverse Linked List
2. 21. Merge Two Sorted Lists
3. 141. Linked List Cycle
4. 83. Remove Duplicates from Sorted List
5. 203. Remove Linked List Elements
6. 876. Middle of the Linked List
7. 19. Remove Nth Node From End of List
8. 24. Swap Nodes in Pairs
9. 2. Add Two Numbers
10. 143. Reorder List
11. 234. Palindrome Linked List
12. 160. Intersection of Two Linked Lists
13. 142. Linked List Cycle II
14. 25. Reverse Nodes in k-Group
15. 138. Copy List with Random Pointer

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Linked List, hãy tự hỏi:

- Có cần dummy node không?
- Có thể dùng slow-fast không?
- Có phải reverse một đoạn/list không?
- Mình đang thay đổi node hay chỉ thay đổi value?
- Nếu sửa `next`, mình có làm mất phần list phía sau không?

Sau khi giải xong, hãy tự viết lại:

- Node nào là head mới?
- Invariant của các con trỏ là gì?
- Vì sao liên kết vẫn đúng sau mỗi bước?

---

## 13. Nhiệm vụ tiếp theo
Sau Linked List, bạn nên học tiếp:

- Trees
- Heap & Priority Queue
- Graphs

Vì nhiều bài nâng cao sẽ kết hợp:
- Linked List + Heap
- Linked List + Two Pointers
- Linked List + Recursion
- Linked List + Divide and Conquer

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
