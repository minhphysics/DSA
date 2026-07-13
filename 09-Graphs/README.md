# 09 - Graphs

## Mục tiêu
Chủ đề này giúp bạn nắm được một trong những nhóm bài quan trọng và xuất hiện rất nhiều trong LeetCode/phỏng vấn:

- Hiểu cách biểu diễn **Graph**
- Thành thạo DFS, BFS, Topological Sort, Union Find
- Nhận diện bài connected components, cycle detection, shortest path
- Giải các bài trên grid, directed graph, undirected graph
- Viết code C++ chắc tay, tránh lỗi visited và duyệt trùng

---

## 1. Lý thuyết cốt lõi

### 1.1. Graph là gì?
Graph là cấu trúc dữ liệu gồm:
- **Vertex / Node**: đỉnh
- **Edge**: cạnh nối giữa các đỉnh

Graph dùng để mô hình hóa quan hệ giữa các đối tượng:
- bạn bè trong mạng xã hội
- đường đi giữa các thành phố
- prerequisite giữa các môn học
- ô trong grid kết nối với ô lân cận

---

### 1.2. Các loại graph thường gặp

#### Undirected Graph
Cạnh hai chiều:
- nếu có cạnh `u - v` thì đi được cả hai hướng

#### Directed Graph
Cạnh có hướng:
- `u -> v` không đồng nghĩa với `v -> u`

#### Weighted Graph
Mỗi cạnh có trọng số.

#### Unweighted Graph
Mỗi cạnh xem như trọng số bằng nhau.

---

### 1.3. Cách biểu diễn graph

#### Adjacency List
Phổ biến nhất trong LeetCode.

```cpp
vector<vector<int>> adj(n);
adj[u].push_back(v);
adj[v].push_back(u); // nếu là undirected graph
```

#### Adjacency Matrix
Ít dùng hơn vì tốn bộ nhớ `O(n^2)`.

```cpp
vector<vector<int>> graph(n, vector<int>(n, 0));
graph[u][v] = 1;
```

---

## 2. Khi nào nên nghĩ đến Graph?

Hãy nghĩ đến Graph khi đề bài có các dấu hiệu:

- Có các đối tượng và quan hệ giữa chúng
- Có từ khóa:
  - connected
  - path
  - route
  - prerequisite
  - dependency
  - islands
  - network
- Dữ liệu là ma trận/grid và có thể di chuyển giữa các ô
- Cần tìm thành phần liên thông
- Cần phát hiện chu trình
- Cần thứ tự phụ thuộc

---

## 3. Pattern cực kỳ quan trọng

### 3.1. DFS
Dùng cho:
- duyệt graph
- connected components
- cycle detection
- backtracking trên graph
- clone graph

```cpp
void dfs(int u, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) dfs(v, adj, visited);
    }
}
```

---

### 3.2. BFS
Dùng cho:
- shortest path trong graph không trọng số
- level traversal
- multi-source BFS
- bài toán lan truyền

```cpp
queue<int> q;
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

---

### 3.3. Topological Sort
Dùng trong directed acyclic graph (DAG):
- course schedule
- dependency resolution
- build order

Có 2 cách phổ biến:
- DFS + stack
- Kahn's algorithm (indegree + queue)

---

### 3.4. Union Find / Disjoint Set Union
Dùng cho:
- connected components
- cycle detection trong undirected graph
- minimum spanning tree
- dynamic connectivity

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Grid cũng là graph
Rất nhiều bài ma trận thực chất là graph:
- mỗi ô là một node
- các ô kề nhau là các cạnh

Ví dụ:
- Number of Islands
- Rotting Oranges
- Pacific Atlantic Water Flow

---

### 4.2. DFS hay BFS?
- **DFS** hợp khi:
  - chỉ cần duyệt hết
  - kiểm tra liên thông
  - xử lý recursive structure
  - backtracking

- **BFS** hợp khi:
  - cần khoảng cách ngắn nhất trong graph không trọng số
  - duyệt theo lớp
  - multi-source expansion

---

### 4.3. Directed graph khác undirected graph ở cycle detection
- Undirected graph: cần tránh cạnh quay lại parent
- Directed graph: thường dùng trạng thái 3 màu hoặc recursion stack

---

## 5. Template C++ thường dùng

### 5.1. DFS trên adjacency list
```cpp
void dfs(int u, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) {
            dfs(v, adj, visited);
        }
    }
}
```

### 5.2. BFS trên adjacency list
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

### 5.3. DFS trên grid
```cpp
void dfs(vector<vector<char>>& grid, int r, int c) {
    int rows = grid.size(), cols = grid[0].size();

    if (r < 0 || c < 0 || r >= rows || c >= cols || grid[r][c] != '1') {
        return;
    }

    grid[r][c] = '0';

    dfs(grid, r + 1, c);
    dfs(grid, r - 1, c);
    dfs(grid, r, c + 1);
    dfs(grid, r, c - 1);
}
```

### 5.4. Kahn's algorithm
```cpp
queue<int> q;
for (int i = 0; i < n; i++) {
    if (indegree[i] == 0) q.push(i);
}

while (!q.empty()) {
    int u = q.front();
    q.pop();

    for (int v : adj[u]) {
        indegree[v]--;
        if (indegree[v] == 0) q.push(v);
    }
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Quên visited
Nếu không đánh dấu visited đúng cách:
- dễ duyệt lặp vô hạn
- dễ TLE
- dễ đếm sai số component

---

### 6.2. Đánh dấu visited quá muộn
Trong BFS, thường nên đánh dấu visited ngay khi push vào queue, không phải khi pop ra.

---

### 6.3. Nhầm graph có hướng và vô hướng
Khi build graph:
- undirected: thêm 2 chiều
- directed: chỉ thêm 1 chiều

Sai chỗ này là sai toàn bài.

---

### 6.4. Grid boundary check sai
Bài grid rất hay lỗi:
- vượt chỉ số
- quên kiểm tra obstacle
- quên mark visited

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Number of Islands
**LeetCode 200** - Medium
Link: https://leetcode.com/problems/number-of-islands/

#### Đề bài
Cho grid gồm `'1'` và `'0'`, đếm số đảo.

#### Ý tưởng
Mỗi ô `'1'` chưa thăm là một đảo mới.
Từ đó dùng DFS/BFS để flood-fill toàn bộ đảo đó.

#### Độ phức tạp
- Time: `O(m * n)`
- Space: `O(m * n)` trong trường hợp recursion/queue

#### Code C++
```cpp
class Solution {
public:
    void dfs(vector<vector<char>>& grid, int r, int c) {
        int rows = grid.size(), cols = grid[0].size();

        if (r < 0 || c < 0 || r >= rows || c >= cols || grid[r][c] != '1') {
            return;
        }

        grid[r][c] = '0';

        dfs(grid, r + 1, c);
        dfs(grid, r - 1, c);
        dfs(grid, r, c + 1);
        dfs(grid, r, c - 1);
    }

    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        int count = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    count++;
                    dfs(grid, r, c);
                }
            }
        }

        return count;
    }
};
```

#### Hint
- Mỗi đảo là một connected component
- Flood-fill mỗi lần gặp một ô `'1'` chưa được thăm

---

### Ví dụ 2: Clone Graph
**LeetCode 133** - Medium
Link: https://leetcode.com/problems/clone-graph/

#### Đề bài
Clone một graph vô hướng liên thông từ node bất kỳ.

#### Ý tưởng
Dùng DFS/BFS + hash map:
- map từ node cũ sang node mới
- tránh clone lặp vô hạn do cycle

#### Độ phức tạp
- Time: `O(V + E)`
- Space: `O(V)`

#### Code C++
```cpp
class Solution {
public:
    unordered_map<Node*, Node*> mp;

    Node* cloneGraph(Node* node) {
        if (!node) return nullptr;
        if (mp.count(node)) return mp[node];

        Node* copy = new Node(node->val);
        mp[node] = copy;

        for (Node* nei : node->neighbors) {
            copy->neighbors.push_back(cloneGraph(nei));
        }

        return copy;
    }
};
```

#### Hint
- Cần nhớ node nào đã clone rồi
- Hash map là chìa khóa

---

### Ví dụ 3: Course Schedule
**LeetCode 207** - Medium
Link: https://leetcode.com/problems/course-schedule/

#### Đề bài
Cho số môn học và prerequisite, kiểm tra có thể hoàn thành tất cả môn hay không.

#### Ý tưởng
Bài toán phát hiện cycle trong directed graph.
Dùng topological sort:
- nếu topo sort lấy được đủ `numCourses` node → không có cycle

#### Độ phức tạp
- Time: `O(V + E)`
- Space: `O(V + E)`

#### Code C++
```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        vector<int> indegree(numCourses, 0);

        for (auto& p : prerequisites) {
            adj[p[1]].push_back(p[0]);
            indegree[p[0]]++;
        }

        queue<int> q;
        for (int i = 0; i < numCourses; i++) {
            if (indegree[i] == 0) q.push(i);
        }

        int taken = 0;
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            taken++;

            for (int v : adj[u]) {
                indegree[v]--;
                if (indegree[v] == 0) q.push(v);
            }
        }

        return taken == numCourses;
    }
};
```

#### Hint
- Nếu có cycle thì sẽ có node không bao giờ về indegree 0
- Đây là topo sort kiểu Kahn

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Medium

#### 1. LeetCode 200 - Number of Islands
Link: https://leetcode.com/problems/number-of-islands/

**Hint:**
- Grid là graph
- Dùng DFS/BFS flood-fill

---

#### 2. LeetCode 133 - Clone Graph
Link: https://leetcode.com/problems/clone-graph/

**Hint:**
- Dùng map old node -> new node
- Tránh clone lặp do cycle

---

#### 3. LeetCode 695 - Max Area of Island
Link: https://leetcode.com/problems/max-area-of-island/

**Hint:**
- DFS/BFS đếm kích thước component

---

#### 4. LeetCode 733 - Flood Fill
Link: https://leetcode.com/problems/flood-fill/

**Hint:**
- DFS/BFS trên grid
- Chỉ lan sang ô có màu ban đầu

---

#### 5. LeetCode 994 - Rotting Oranges
Link: https://leetcode.com/problems/rotting-oranges/

**Hint:**
- Multi-source BFS
- Ban đầu push tất cả cam thối vào queue

---

### Mức Medium / Hard

#### 6. LeetCode 207 - Course Schedule
Link: https://leetcode.com/problems/course-schedule/

**Hint:**
- Topological sort hoặc cycle detection trong directed graph

---

#### 7. LeetCode 210 - Course Schedule II
Link: https://leetcode.com/problems/course-schedule-ii/

**Hint:**
- Tương tự Course Schedule nhưng cần trả về thứ tự topo

---

#### 8. LeetCode 684 - Redundant Connection
Link: https://leetcode.com/problems/redundant-connection/

**Hint:**
- Dùng Union Find để phát hiện cạnh tạo cycle

---

#### 9. LeetCode 127 - Word Ladder
Link: https://leetcode.com/problems/word-ladder/

**Hint:**
- BFS vì cần số bước ít nhất
- Mỗi từ là một node ngầm

---

#### 10. LeetCode 417 - Pacific Atlantic Water Flow
Link: https://leetcode.com/problems/pacific-atlantic-water-flow/

**Hint:**
- Không flood từ từng ô ra biển
- Hãy flood ngược từ biển vào

---

### Mức Hard

#### 11. LeetCode 269 - Alien Dictionary
Link: https://leetcode.com/problems/alien-dictionary/

**Hint:**
- Xây directed graph từ thứ tự chữ
- Topological sort

---

#### 12. LeetCode 787 - Cheapest Flights Within K Stops
Link: https://leetcode.com/problems/cheapest-flights-within-k-stops/

**Hint:**
- Có thể dùng BFS theo số stop hoặc Dijkstra biến thể

---

#### 13. LeetCode 1584 - Min Cost to Connect All Points
Link: https://leetcode.com/problems/min-cost-to-connect-all-points/

**Hint:**
- Minimum Spanning Tree
- Prim hoặc Kruskal + Union Find

---

#### 14. LeetCode 743 - Network Delay Time
Link: https://leetcode.com/problems/network-delay-time/

**Hint:**
- Shortest path trên weighted graph
- Dijkstra là phù hợp

---

#### 15. LeetCode 1192 - Critical Connections in a Network
Link: https://leetcode.com/problems/critical-connections-in-a-network/

**Hint:**
- Tìm bridge trong graph
- Tarjan algorithm

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Multi-source BFS
Nếu có nhiều nguồn lan truyền cùng lúc:
- push tất cả vào queue ngay từ đầu

Ví dụ:
- Rotting Oranges
- Walls and Gates
- distance to nearest zero

---

### 9.2. Topological Sort
Pattern quan trọng cho directed acyclic graph:
- prerequisite
- dependency resolution
- build order

---

### 9.3. Union Find
Cực mạnh khi cần:
- kiểm tra hai node có cùng component không
- nối hai component
- phát hiện cycle trong undirected graph

---

### 9.4. Dijkstra / MST
Nhóm graph nâng cao rất hay gặp:
- shortest path weighted graph
- minimum spanning tree

Heap thường kết hợp mạnh ở đây.

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Biểu diễn graph bằng adjacency list
- [ ] Viết DFS / BFS thành thạo
- [ ] Giải bài grid như graph
- [ ] Dùng topological sort cho dependency
- [ ] Dùng Union Find cho connectivity/cycle
- [ ] Nhận ra khi nào cần shortest path hay MST

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 733. Flood Fill
2. 200. Number of Islands
3. 695. Max Area of Island
4. 994. Rotting Oranges
5. 133. Clone Graph
6. 207. Course Schedule
7. 210. Course Schedule II
8. 684. Redundant Connection
9. 127. Word Ladder
10. 417. Pacific Atlantic Water Flow
11. 743. Network Delay Time
12. 787. Cheapest Flights Within K Stops
13. 1584. Min Cost to Connect All Points
14. 269. Alien Dictionary
15. 1192. Critical Connections in a Network

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Graph, hãy tự hỏi:

- Node là gì? Edge là gì?
- Graph có hướng hay vô hướng?
- Có trọng số hay không?
- Cần DFS, BFS, topo sort hay union find?
- Nếu là grid, mình sẽ biểu diễn hàng xóm thế nào?

Sau khi giải xong, hãy tự viết lại:

- Vì sao dùng DFS/BFS là đúng?
- Điều kiện visited được cập nhật ở đâu?
- Nếu là directed graph, cycle detection hoạt động thế nào?

---

## 13. Nhiệm vụ tiếp theo
Sau Graphs, bạn nên học tiếp:

- Dynamic Programming
- Backtracking
- Greedy

Vì nhiều bài nâng cao sẽ kết hợp:
- Graph + Heap
- Graph + DP
- Graph + BFS/DFS
- Graph + Union Find

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
