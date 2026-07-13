# 07 - Trees

## Mục tiêu
Chủ đề này giúp bạn nắm được một trong những cấu trúc dữ liệu quan trọng nhất trong LeetCode và phỏng vấn kỹ thuật:

- Hiểu cấu trúc của **Binary Tree** và **Binary Search Tree**
- Thành thạo DFS, BFS, recursion và traversal
- Giải các bài depth, height, diameter, path sum, LCA
- Nhận diện pattern tree + recursion, tree + divide and conquer
- Viết code C++ chắc tay, tránh lỗi null pointer

---

## 1. Lý thuyết cốt lõi

### 1.1. Tree là gì?
Tree là cấu trúc dữ liệu phân cấp gồm các node, trong đó:
- một node gốc gọi là `root`
- mỗi node có thể có các node con
- không có chu trình

Trong LeetCode, dạng phổ biến nhất là **Binary Tree**, mỗi node có tối đa 2 con:
- `left`
- `right`

```cpp
struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode() : val(0), left(nullptr), right(nullptr) {}
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
};
```

---

### 1.2. Các khái niệm quan trọng
- **Root**: node gốc
- **Leaf**: node lá, không có con
- **Depth**: số cạnh từ root đến node hiện tại
- **Height**: số cạnh dài nhất từ node đó xuống leaf
- **Subtree**: cây con bắt đầu từ một node
- **Ancestor / Descendant**: tổ tiên / hậu duệ

---

### 1.3. Binary Tree vs Binary Search Tree

#### Binary Tree
Chỉ yêu cầu mỗi node có tối đa 2 con, không có quy tắc về giá trị.

#### Binary Search Tree (BST)
Với mỗi node:
- mọi giá trị bên trái `< node->val`
- mọi giá trị bên phải `> node->val`

Nhờ tính chất này, nhiều thao tác có thể tối ưu hơn.

---

## 2. Khi nào nên nghĩ đến Trees?

Hãy nghĩ đến Trees khi đề bài có các dấu hiệu:

- Dữ liệu có quan hệ cha - con
- Cần duyệt theo level
- Cần tính depth / height / diameter
- Cần tìm đường đi từ root
- Cần xử lý subtree
- Cần tìm ancestor, successor, predecessor
- Có cấu trúc BST

---

## 3. Pattern cực kỳ quan trọng

### 3.1. DFS Traversal
DFS trên tree thường có 3 kiểu:

#### Preorder
- Root
- Left
- Right

#### Inorder
- Left
- Root
- Right

#### Postorder
- Left
- Right
- Root

```cpp
void dfs(TreeNode* root) {
    if (!root) return;

    // preorder
    dfs(root->left);
    // inorder
    dfs(root->right);
    // postorder
}
```

---

### 3.2. BFS / Level Order
Dùng queue để duyệt theo từng tầng.

```cpp
queue<TreeNode*> q;
q.push(root);

while (!q.empty()) {
    int sz = q.size();
    for (int i = 0; i < sz; i++) {
        TreeNode* node = q.front();
        q.pop();

        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }
}
```

---

### 3.3. Divide and Conquer trên Tree
Rất nhiều bài tree có thể nghĩ như sau:
- kết quả của node hiện tại phụ thuộc vào kết quả của cây con trái và phải

Ví dụ:
- max depth
- balanced tree
- diameter
- same tree
- subtree

---

### 3.4. BST Property
Nếu cây là BST, hãy tận dụng:
- trái nhỏ hơn root
- phải lớn hơn root

Pattern này dùng nhiều trong:
- search BST
- validate BST
- kth smallest
- lowest common ancestor in BST

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Đệ quy là tự nhiên nhất với tree
Mỗi node là "gốc của một cây con".
Vì vậy nhiều bài tree rất hợp với recursion.

Hãy luôn tự hỏi:
- Nếu bài toán đã giải được cho left subtree và right subtree, mình combine thế nào cho root?

---

### 4.2. DFS hay BFS?
- **DFS** hợp khi:
  - xử lý subtree
  - tính depth/height
  - path sum
  - recursion tự nhiên

- **BFS** hợp khi:
  - level order
  - shortest path theo số cạnh trong tree unweighted
  - xử lý từng tầng

---

### 4.3. Tránh nhầm depth và height
- Depth: từ root xuống node
- Height: từ node xuống leaf

Đây là chỗ rất nhiều người bị lẫn.

---

## 5. Template C++ thường dùng

### 5.1. DFS recursion
```cpp
void dfs(TreeNode* root) {
    if (!root) return;

    dfs(root->left);
    dfs(root->right);
}
```

### 5.2. BFS level order
```cpp
vector<vector<int>> ans;
if (!root) return ans;

queue<TreeNode*> q;
q.push(root);

while (!q.empty()) {
    int sz = q.size();
    vector<int> level;

    for (int i = 0; i < sz; i++) {
        TreeNode* node = q.front();
        q.pop();

        level.push_back(node->val);
        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }

    ans.push_back(level);
}
```

### 5.3. Hàm trả về giá trị từ subtree
```cpp
int solve(TreeNode* root) {
    if (!root) return 0;

    int left = solve(root->left);
    int right = solve(root->right);

    return max(left, right) + 1;
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Quên base case `if (!root)`
Tree recursion gần như luôn cần base case:
```cpp
if (!root) return ...;
```

---

### 6.2. Nhầm preorder / inorder / postorder
Vị trí xử lý node hiện tại rất quan trọng.

- xử lý trước recursive call → preorder
- ở giữa → inorder
- sau cùng → postorder

---

### 6.3. Dùng biến global không cẩn thận
Nhiều bài như diameter, max path sum dùng biến global/reference để cập nhật kết quả tốt nhất.
Phải rất cẩn thận reset đúng giá trị ban đầu.

---

### 6.4. Với BST, quên tận dụng tính chất sorted
Inorder của BST cho ra dãy tăng dần.
Đây là một lợi thế rất mạnh.

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Maximum Depth of Binary Tree
**LeetCode 104** - Easy
Link: https://leetcode.com/problems/maximum-depth-of-binary-tree/

#### Đề bài
Tìm độ sâu lớn nhất của binary tree.

#### Ý tưởng
Depth của node hiện tại:
- bằng `1 + max(depth(left), depth(right))`

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(h)` với `h` là chiều cao cây

#### Code C++
```cpp
class Solution {
public:
    int maxDepth(TreeNode* root) {
        if (!root) return 0;
        return 1 + max(maxDepth(root->left), maxDepth(root->right));
    }
};
```

#### Hint
- Hãy nghĩ theo cây con
- Kết quả của root phụ thuộc vào depth của hai nhánh con

---

### Ví dụ 2: Same Tree
**LeetCode 100** - Easy
Link: https://leetcode.com/problems/same-tree/

#### Đề bài
Kiểm tra hai cây có giống hệt nhau không.

#### Ý tưởng
Hai cây giống nhau khi:
- cả hai cùng null, hoặc
- giá trị root giống nhau
- left subtree giống nhau
- right subtree giống nhau

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(h)`

#### Code C++
```cpp
class Solution {
public:
    bool isSameTree(TreeNode* p, TreeNode* q) {
        if (!p && !q) return true;
        if (!p || !q) return false;
        if (p->val != q->val) return false;

        return isSameTree(p->left, q->left) &&
               isSameTree(p->right, q->right);
    }
};
```

#### Hint
- So sánh từng cặp node tương ứng
- Base case với null rất quan trọng

---

### Ví dụ 3: Binary Tree Level Order Traversal
**LeetCode 102** - Medium
Link: https://leetcode.com/problems/binary-tree-level-order-traversal/

#### Đề bài
Trả về các node theo từng level từ trên xuống dưới.

#### Ý tưởng
Dùng BFS với queue.
Mỗi vòng xử lý đúng `q.size()` node của level hiện tại.

#### Độ phức tạp
- Time: `O(n)`
- Space: `O(n)`

#### Code C++
```cpp
class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        vector<vector<int>> ans;
        if (!root) return ans;

        queue<TreeNode*> q;
        q.push(root);

        while (!q.empty()) {
            int sz = q.size();
            vector<int> level;

            for (int i = 0; i < sz; i++) {
                TreeNode* node = q.front();
                q.pop();

                level.push_back(node->val);
                if (node->left) q.push(node->left);
                if (node->right) q.push(node->right);
            }

            ans.push_back(level);
        }

        return ans;
    }
};
```

#### Hint
- BFS duyệt theo tầng
- Dùng biến `sz` để biết có bao nhiêu node ở level hiện tại

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Easy

#### 1. LeetCode 104 - Maximum Depth of Binary Tree
Link: https://leetcode.com/problems/maximum-depth-of-binary-tree/

**Hint:**
- Root depth = `1 + max(left, right)`

---

#### 2. LeetCode 100 - Same Tree
Link: https://leetcode.com/problems/same-tree/

**Hint:**
- So sánh root, left subtree, right subtree

---

#### 3. LeetCode 226 - Invert Binary Tree
Link: https://leetcode.com/problems/invert-binary-tree/

**Hint:**
- Đổi `left` và `right` ở mỗi node

---

#### 4. LeetCode 572 - Subtree of Another Tree
Link: https://leetcode.com/problems/subtree-of-another-tree/

**Hint:**
- Với mỗi node của cây lớn, kiểm tra cây con có giống subRoot không

---

#### 5. LeetCode 543 - Diameter of Binary Tree
Link: https://leetcode.com/problems/diameter-of-binary-tree/

**Hint:**
- Ở mỗi node, đường kính đi qua node đó là `leftHeight + rightHeight`
- Dùng DFS để tính chiều cao và cập nhật đáp án

---

### Mức Medium

#### 6. LeetCode 102 - Binary Tree Level Order Traversal
Link: https://leetcode.com/problems/binary-tree-level-order-traversal/

**Hint:**
- BFS bằng queue
- Xử lý từng level bằng `size`

---

#### 7. LeetCode 98 - Validate Binary Search Tree
Link: https://leetcode.com/problems/validate-binary-search-tree/

**Hint:**
- Không chỉ so sánh với node cha
- Mỗi node phải nằm trong một khoảng `(low, high)`

---

#### 8. LeetCode 230 - Kth Smallest Element in a BST
Link: https://leetcode.com/problems/kth-smallest-element-in-a-bst/

**Hint:**
- Inorder của BST là dãy tăng dần
- Tìm phần tử thứ k trong thứ tự inorder

---

#### 9. LeetCode 105 - Construct Binary Tree from Preorder and Inorder Traversal
Link: https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/

**Hint:**
- Preorder cho biết root
- Inorder chia cây trái và cây phải

---

#### 10. LeetCode 236 - Lowest Common Ancestor of a Binary Tree
Link: https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/

**Hint:**
- Nếu `p` và `q` nằm ở hai nhánh khác nhau thì root hiện tại là LCA
- Dùng DFS trả về node tìm thấy

---

### Mức Medium / Hard

#### 11. LeetCode 124 - Binary Tree Maximum Path Sum
Link: https://leetcode.com/problems/binary-tree-maximum-path-sum/

**Hint:**
- Path có thể đi qua root của subtree
- Khi trả về cho cha, chỉ chọn một nhánh tốt nhất

---

#### 12. LeetCode 297 - Serialize and Deserialize Binary Tree
Link: https://leetcode.com/problems/serialize-and-deserialize-binary-tree/

**Hint:**
- Có thể dùng preorder + marker cho null
- Hoặc level order + marker

---

#### 13. LeetCode 114 - Flatten Binary Tree to Linked List
Link: https://leetcode.com/problems/flatten-binary-tree-to-linked-list/

**Hint:**
- Có thể làm theo reverse preorder
- Hoặc nối cây trái và cây phải cẩn thận

---

#### 14. LeetCode 199 - Binary Tree Right Side View
Link: https://leetcode.com/problems/binary-tree-right-side-view/

**Hint:**
- BFS lấy node cuối mỗi level
- Hoặc DFS ưu tiên đi phải trước

---

#### 15. LeetCode 437 - Path Sum III
Link: https://leetcode.com/problems/path-sum-iii/

**Hint:**
- Có thể giải bằng prefix sum trên tree
- Đây là bài rất hay để nâng cấp tư duy DFS

---

## 9. Pattern nâng cao cần nhớ

### 9.1. DFS trả về thông tin cho cha
Rất nhiều bài có thể viết dạng:
- hàm `dfs(root)` trả về một giá trị cho parent
- đồng thời cập nhật một đáp án toàn cục

Ví dụ:
- diameter
- max path sum
- balanced tree

---

### 9.2. Inorder của BST
Nếu cây là BST:
- inorder traversal cho kết quả tăng dần

Ứng dụng:
- validate BST
- kth smallest
- convert BST

---

### 9.3. Tree + Prefix Sum
Một số bài path sum nâng cao dùng:
- hashmap lưu prefix sum
- DFS trên tree

Đây là pattern rất mạnh.

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Viết DFS recursion thành thạo
- [ ] Viết BFS level order bằng queue
- [ ] Phân biệt preorder / inorder / postorder
- [ ] Tận dụng tính chất BST
- [ ] Giải được bài depth / diameter / path sum / LCA
- [ ] Tránh lỗi null pointer khi xử lý tree

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 104. Maximum Depth of Binary Tree
2. 100. Same Tree
3. 226. Invert Binary Tree
4. 102. Binary Tree Level Order Traversal
5. 543. Diameter of Binary Tree
6. 572. Subtree of Another Tree
7. 98. Validate Binary Search Tree
8. 230. Kth Smallest Element in a BST
9. 236. Lowest Common Ancestor of a Binary Tree
10. 199. Binary Tree Right Side View
11. 105. Construct Binary Tree from Preorder and Inorder Traversal
12. 114. Flatten Binary Tree to Linked List
13. 437. Path Sum III
14. 124. Binary Tree Maximum Path Sum
15. 297. Serialize and Deserialize Binary Tree

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Trees, hãy tự hỏi:

- Kết quả của node hiện tại phụ thuộc thế nào vào left/right subtree?
- Bài này nên dùng DFS hay BFS?
- Có thể viết recursion tự nhiên không?
- Nếu là BST, có thể tận dụng thứ tự không?
- Hàm `dfs` nên trả về gì cho node cha?

Sau khi giải xong, hãy tự viết lại:

- Base case là gì?
- Node hiện tại combine kết quả từ hai cây con như thế nào?
- Có dùng biến global/reference để cập nhật đáp án không?

---

## 13. Nhiệm vụ tiếp theo
Sau Trees, bạn nên học tiếp:

- Heap & Priority Queue
- Graphs
- Dynamic Programming

Vì nhiều bài nâng cao sẽ kết hợp:
- Tree + DFS
- Tree + BFS
- Tree + Heap
- Tree + DP

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
