# 12 - Trie

## Mục tiêu
Chủ đề này giúp bạn nắm được một cấu trúc dữ liệu rất mạnh trong các bài xử lý chuỗi và từ điển:

- Hiểu cách hoạt động của **Trie**
- Thành thạo insert, search, startsWith
- Nhận diện các bài prefix, dictionary, word search
- Kết hợp Trie với DFS / Backtracking
- Viết code C++ rõ ràng, tránh lỗi con trỏ và quản lý node

---

## 1. Lý thuyết cốt lõi

### 1.1. Trie là gì?
Trie là cây tiền tố dùng để lưu trữ tập hợp chuỗi.

Ý tưởng:
- mỗi node đại diện cho một prefix
- đường đi từ root đến node biểu diễn một chuỗi con
- node có thể đánh dấu kết thúc của một từ hoàn chỉnh

Trie rất mạnh khi cần:
- kiểm tra một từ có tồn tại không
- kiểm tra một prefix có tồn tại không
- tìm nhiều từ có chung prefix

---

### 1.2. Cấu trúc node cơ bản
Với bảng chữ cái thường là 26 chữ cái tiếng Anh:

```cpp
struct TrieNode {
    TrieNode* children[26];
    bool isWord;

    TrieNode() {
        for (int i = 0; i < 26; i++) children[i] = nullptr;
        isWord = false;
    }
};
```

---

### 1.3. Các thao tác chính

#### Insert
Chèn từng ký tự của từ vào trie.

#### Search
Kiểm tra một từ hoàn chỉnh có tồn tại không.

#### StartsWith
Kiểm tra có từ nào bắt đầu bằng prefix đó không.

---

## 2. Khi nào nên nghĩ đến Trie?

Hãy nghĩ đến Trie khi đề bài có các dấu hiệu:

- Làm việc với nhiều chuỗi
- Cần kiểm tra prefix nhanh
- Có từ khóa:
  - dictionary
  - prefix
  - autocomplete
  - search suggestion
  - replace words
  - word search
- Cần tìm nhiều từ trên board/string
- Có thể dùng hash set, nhưng prefix information là quan trọng

---

## 3. Pattern cực kỳ quan trọng

### 3.1. Trie cơ bản
Hỗ trợ:
- insert
- search
- startsWith

Đây là nền tảng của các bài trie.

---

### 3.2. Trie + DFS trên board
Dùng trong:
- Word Search II

Ý tưởng:
- trie giúp biết prefix hiện tại còn hợp lệ không
- DFS/backtracking đi trên board
- prune rất mạnh khi prefix không tồn tại

---

### 3.3. Trie + string replacement
Dùng trong:
- Replace Words

Ý tưởng:
- với mỗi từ trong câu, tìm prefix ngắn nhất có trong dictionary

---

### 3.4. Trie + bitwise
Ngoài trie ký tự, còn có:
- Binary Trie cho bit
- dùng trong bài maximum XOR

---

## 4. Ý tưởng tư duy quan trọng

### 4.1. Trie khác hash set ở đâu?
Hash set:
- kiểm tra một từ có tồn tại nhanh

Trie:
- kiểm tra từ có tồn tại nhanh
- **và** kiểm tra prefix có tồn tại nhanh

Đó là lý do trie vượt trội trong nhiều bài prefix search.

---

### 4.2. Khi nào Trie đáng dùng?
Trie đáng dùng khi:
- có nhiều query
- prefix là thông tin quan trọng
- số lượng từ lớn
- cần prune theo prefix

Nếu chỉ cần lưu vài từ và không cần prefix:
- hash set có thể đơn giản hơn

---

### 4.3. Cái khó của Trie là gì?
Không khó về ý tưởng, nhưng dễ sai ở:
- quản lý children
- null pointer
- node kết thúc từ
- memory management

---

## 5. Template C++ thường dùng

### 5.1. Trie cơ bản
```cpp
class Trie {
private:
    struct TrieNode {
        TrieNode* children[26];
        bool isWord;

        TrieNode() {
            for (int i = 0; i < 26; i++) children[i] = nullptr;
            isWord = false;
        }
    };

    TrieNode* root;

public:
    Trie() {
        root = new TrieNode();
    }

    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) {
                node->children[idx] = new TrieNode();
            }
            node = node->children[idx];
        }
        node->isWord = true;
    }

    bool search(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return node->isWord;
    }

    bool startsWith(string prefix) {
        TrieNode* node = root;
        for (char c : prefix) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return true;
    }
};
```

### 5.2. Hàm đi theo prefix
```cpp
TrieNode* walk(string s) {
    TrieNode* node = root;
    for (char c : s) {
        int idx = c - 'a';
        if (!node->children[idx]) return nullptr;
        node = node->children[idx];
    }
    return node;
}
```

---

## 6. Sai lầm thường gặp

### 6.1. Nhầm `search` với `startsWith`
- `search("app")` yêu cầu `app` là một từ hoàn chỉnh
- `startsWith("app")` chỉ cần tồn tại prefix đó

---

### 6.2. Quên đánh dấu `isWord`
Nếu không mark `isWord = true`, trie chỉ biết prefix chứ không biết từ hoàn chỉnh.

---

### 6.3. Null pointer
Phải luôn kiểm tra:
- `node->children[idx]` có tồn tại không

---

### 6.4. Dùng Trie khi không cần
Nếu bài không cần prefix, đôi khi hash set/map đơn giản và đủ tốt hơn.

---

## 7. Bài tập ví dụ có hướng dẫn

---

### Ví dụ 1: Implement Trie (Prefix Tree)
**LeetCode 208** - Medium
Link: https://leetcode.com/problems/implement-trie-prefix-tree/

#### Đề bài
Cài đặt trie với các thao tác:
- `insert`
- `search`
- `startsWith`

#### Ý tưởng
Mỗi node lưu:
- 26 con trỏ tới node con
- cờ `isWord`

#### Độ phức tạp
Nếu độ dài chuỗi là `L`:
- Insert: `O(L)`
- Search: `O(L)`
- StartsWith: `O(L)`

#### Code C++
```cpp
class Trie {
private:
    struct TrieNode {
        TrieNode* children[26];
        bool isWord;

        TrieNode() {
            for (int i = 0; i < 26; i++) children[i] = nullptr;
            isWord = false;
        }
    };

    TrieNode* root;

public:
    Trie() {
        root = new TrieNode();
    }

    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) {
                node->children[idx] = new TrieNode();
            }
            node = node->children[idx];
        }
        node->isWord = true;
    }

    bool search(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return node->isWord;
    }

    bool startsWith(string prefix) {
        TrieNode* node = root;
        for (char c : prefix) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return true;
    }
};
```

#### Hint
- Từ hoàn chỉnh và prefix không phải lúc nào cũng giống nhau
- Cần dùng `isWord` để phân biệt

---

### Ví dụ 2: Design Add and Search Words Data Structure
**LeetCode 211** - Medium
Link: https://leetcode.com/problems/design-add-and-search-words-data-structure/

#### Đề bài
Thiết kế cấu trúc dữ liệu hỗ trợ:
- thêm từ
- tìm từ với ký tự wildcard `.`

#### Ý tưởng
- Insert vẫn như trie bình thường
- Search dùng DFS:
  - nếu là chữ cái thường → đi xuống một nhánh
  - nếu là `.` → thử tất cả nhánh con

#### Độ phức tạp
Phụ thuộc số lượng wildcard, tệ nhất có thể lớn hơn `O(L)`.

#### Code C++
```cpp
class WordDictionary {
private:
    struct TrieNode {
        TrieNode* children[26];
        bool isWord;

        TrieNode() {
            for (int i = 0; i < 26; i++) children[i] = nullptr;
            isWord = false;
        }
    };

    TrieNode* root;

    bool dfs(string& word, int idx, TrieNode* node) {
        if (!node) return false;
        if (idx == word.size()) return node->isWord;

        char c = word[idx];
        if (c == '.') {
            for (int i = 0; i < 26; i++) {
                if (dfs(word, idx + 1, node->children[i])) return true;
            }
            return false;
        } else {
            return dfs(word, idx + 1, node->children[c - 'a']);
        }
    }

public:
    WordDictionary() {
        root = new TrieNode();
    }

    void addWord(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) {
                node->children[idx] = new TrieNode();
            }
            node = node->children[idx];
        }
        node->isWord = true;
    }

    bool search(string word) {
        return dfs(word, 0, root);
    }
};
```

#### Hint
- Wildcard `.` làm cho search không còn là một đường duy nhất
- Cần DFS trên trie

---

### Ví dụ 3: Replace Words
**LeetCode 648** - Medium
Link: https://leetcode.com/problems/replace-words/

#### Đề bài
Cho dictionary các root words, thay từng từ trong câu bằng root ngắn nhất là prefix của nó nếu có.

#### Ý tưởng
- Insert tất cả root words vào trie
- Với mỗi từ trong câu, đi trên trie:
  - nếu gặp node `isWord = true` thì dừng ngay
  - đó là root ngắn nhất

#### Độ phức tạp
Tỷ lệ theo tổng độ dài các từ.

#### Code C++
```cpp
class Solution {
private:
    struct TrieNode {
        TrieNode* children[26];
        bool isWord;

        TrieNode() {
            for (int i = 0; i < 26; i++) children[i] = nullptr;
            isWord = false;
        }
    };

    TrieNode* root;

    void insert(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isWord = true;
    }

    string findRoot(const string& word) {
        TrieNode* node = root;
        string prefix;

        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return word;
            prefix += c;
            node = node->children[idx];
            if (node->isWord) return prefix;
        }

        return word;
    }

public:
    string replaceWords(vector<string>& dictionary, string sentence) {
        root = new TrieNode();
        for (string& word : dictionary) insert(word);

        stringstream ss(sentence);
        string word, result;

        while (ss >> word) {
            if (!result.empty()) result += " ";
            result += findRoot(word);
        }

        return result;
    }
};
```

#### Hint
- Không cần tìm tất cả prefix
- Chỉ cần prefix ngắn nhất hợp lệ

---

## 8. Bài tập luyện tập theo mức độ

---

### Mức Medium

#### 1. LeetCode 208 - Implement Trie (Prefix Tree)
Link: https://leetcode.com/problems/implement-trie-prefix-tree/

**Hint:**
- Cài 3 thao tác cơ bản: insert, search, startsWith

---

#### 2. LeetCode 211 - Design Add and Search Words Data Structure
Link: https://leetcode.com/problems/design-add-and-search-words-data-structure/

**Hint:**
- `.` cần thử nhiều nhánh
- Dùng DFS trên trie

---

#### 3. LeetCode 648 - Replace Words
Link: https://leetcode.com/problems/replace-words/

**Hint:**
- Tìm prefix ngắn nhất có trong dictionary

---

#### 4. LeetCode 820 - Short Encoding of Words
Link: https://leetcode.com/problems/short-encoding-of-words/

**Hint:**
- Có thể dùng trie trên chuỗi đảo ngược
- Suffix bài này có thể chuyển thành prefix của reversed word

---

#### 5. LeetCode 1268 - Search Suggestions System
Link: https://leetcode.com/problems/search-suggestions-system/

**Hint:**
- Trie hoặc sort + binary search đều được
- Nếu dùng trie, lưu gợi ý tại node hoặc DFS từ prefix node

---

### Mức Medium / Hard

#### 6. LeetCode 212 - Word Search II
Link: https://leetcode.com/problems/word-search-ii/

**Hint:**
- Trie + backtracking
- Dùng trie để prune prefix không hợp lệ

---

#### 7. LeetCode 421 - Maximum XOR of Two Numbers in an Array
Link: https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/

**Hint:**
- Dùng binary trie trên bit
- Với mỗi số, ưu tiên đi bit đối nghịch để maximize XOR

---

#### 8. LeetCode 677 - Map Sum Pairs
Link: https://leetcode.com/problems/map-sum-pairs/

**Hint:**
- Trie + lưu tổng prefix
- Hoặc trie + hash map để cập nhật delta

---

#### 9. LeetCode 336 - Palindrome Pairs
Link: https://leetcode.com/problems/palindrome-pairs/

**Hint:**
- Có nhiều cách giải
- Trie là một hướng mạnh nhưng cần xử lý palindrome suffix/prefix

---

#### 10. LeetCode 1032 - Stream of Characters
Link: https://leetcode.com/problems/stream-of-characters/

**Hint:**
- Trie trên chuỗi đảo ngược
- Query theo luồng ký tự từ cuối ngược về đầu

---

### Mức Hard

#### 11. LeetCode 472 - Concatenated Words
Link: https://leetcode.com/problems/concatenated-words/

**Hint:**
- Trie hoặc DP/hash set
- Kiểm tra một từ có thể ghép từ nhiều từ ngắn hơn không

---

#### 12. LeetCode 745 - Prefix and Suffix Search
Link: https://leetcode.com/problems/prefix-and-suffix-search/

**Hint:**
- Có nhiều kỹ thuật khác nhau
- Trie là một trong các hướng tiếp cận

---

#### 13. LeetCode 425 - Word Squares
Link: https://leetcode.com/problems/word-squares/

**Hint:**
- Trie giúp lấy nhanh các từ có cùng prefix
- Kết hợp backtracking

---

#### 14. LeetCode 440 - K-th Smallest in Lexicographical Order
Link: https://leetcode.com/problems/k-th-smallest-in-lexicographical-order/

**Hint:**
- Tư duy dạng trie ẩn trên dãy số từ điển
- Không cần xây trie thật

---

#### 15. LeetCode 1938 - Maximum Genetic Difference Query
Link: https://leetcode.com/problems/maximum-genetic-difference-query/

**Hint:**
- Binary trie + DFS trên tree
- Một bài nâng cao rất hay

---

## 9. Pattern nâng cao cần nhớ

### 9.1. Trie + DFS / Backtracking
Pattern rất mạnh cho:
- Word Search II
- word squares
- prefix-constrained search

---

### 9.2. Reversed Trie
Nếu bài liên quan suffix:
- đảo ngược chuỗi
- biến suffix thành prefix

---

### 9.3. Binary Trie
Không chỉ dùng cho string, trie còn dùng cho bit:
- maximum XOR
- query trên nhị phân

---

## 10. Checklist kỹ năng sau khi học xong

Sau khi hoàn thành chủ đề này, bạn nên làm được:

- [ ] Tự cài Trie cơ bản trong C++
- [ ] Phân biệt `search` và `startsWith`
- [ ] Kết hợp Trie với DFS/backtracking
- [ ] Nhận ra khi nào Trie tốt hơn hash set
- [ ] Dùng reversed trie cho suffix problems
- [ ] Biết binary trie cho XOR problems

---

## 11. Bài tập tự luyện thêm theo thứ tự đề xuất

1. 208. Implement Trie
2. 211. Design Add and Search Words Data Structure
3. 648. Replace Words
4. 820. Short Encoding of Words
5. 1268. Search Suggestions System
6. 677. Map Sum Pairs
7. 212. Word Search II
8. 421. Maximum XOR of Two Numbers in an Array
9. 1032. Stream of Characters
10. 336. Palindrome Pairs
11. 472. Concatenated Words
12. 425. Word Squares
13. 745. Prefix and Suffix Search
14. 440. K-th Smallest in Lexicographical Order
15. 1938. Maximum Genetic Difference Query

---

## 12. Gợi ý học như một mentor DSA

Khi gặp bài Trie, hãy tự hỏi:

- Prefix có phải phần quan trọng của bài không?
- Hash set có đủ không, hay cần truy vấn prefix?
- Trie node nên lưu gì ngoài children?
- Có cần dùng trie thường, reversed trie hay binary trie?
- Bài này có thể kết hợp backtracking không?

Sau khi giải xong, hãy tự viết lại:

- Node trie biểu diễn điều gì?
- Tại sao trie giúp prune hoặc query nhanh hơn?
- Chi phí bộ nhớ đổi lại lợi ích gì?

---

## 13. Nhiệm vụ tiếp theo
Sau Trie, bạn nên học tiếp:

- Bit Manipulation
- Greedy
- Intervals

Vì nhiều bài nâng cao sẽ kết hợp:
- Trie + Backtracking
- Trie + DFS
- Trie + Bitmask
- Trie + String Algorithms

---
## Solutions
Thư mục `solutions/` dùng để bạn tự code lời giải.
