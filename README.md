# 🧩 Reverse Linked List II (LeetCode #92)

This project implements a C++ solution for the **LeetCode problem “92. Reverse Linked List II”**, which reverses a portion of a singly linked list between two given positions, `left` and `right`.

---

## 🧠 Problem Statement

Given the head of a singly linked list and two integers `left` and `right` (1-indexed), reverse the nodes of the list from position `left` to position `right`, and return the modified list.

### Example:

```text
Input:  head = [1, 2, 3, 4, 5], left = 2, right = 4
Output: [1, 4, 3, 2, 5]
```

---

## 🚀 Approach

This solution uses a **stack-based approach** to reverse the sublist between positions `left` and `right`:

1. Traverse to the node **just before** the `left` position.
2. Push all nodes between `left` and `right` onto a stack.
3. Pop nodes from the stack to reconnect them in reversed order.
4. Reattach the reversed sublist to the rest of the linked list.

This approach has:

* **Time Complexity:** O(n)
* **Space Complexity:** O(k) — where *k = right - left + 1* (for the stack)

---

## 🧩 Code Overview

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
#include <stack>
using namespace std;

class Solution {
public:
    ListNode* reverseBetween(ListNode* head, int left, int right) {
        if (!head || left == right) return head;

        stack<ListNode*> st;
        ListNode* dummy = new ListNode(0);
        dummy->next = head;
        ListNode* temp = dummy;

        // Move 'temp' to node before 'left'
        for (int i = 1; i < left; i++) {
            temp = temp->next;
        }

        // 'start' is the first node in the sublist
        ListNode* start = temp->next;
        ListNode* curr = start;

        // Push nodes between left and right into the stack
        for (int i = left; i <= right; i++) {
            st.push(curr);
            curr = curr->next;
        }

        // Pop and rebuild the reversed sublist
        while (!st.empty()) {
            temp->next = st.top();
            st.pop();
            temp = temp->next;
        }

        // Connect the remaining list
        temp->next = curr;

        return dummy->next;
    }
};
```

---

## 🧩 Example Walkthrough

Input:

```
head = [1, 2, 3, 4, 5], left = 2, right = 4
```

### Step-by-step:

1. Move pointer before `left` → node with value 1
2. Push [2, 3, 4] into the stack
3. Pop and reconnect → [4, 3, 2]
4. Connect tail (2 → 5)

Final list:

```
1 → 4 → 3 → 2 → 5
```

---

## 🧪 Complexity Analysis

| Type                 | Complexity                               |
| -------------------- | ---------------------------------------- |
| **Time Complexity**  | O(n) — each node visited once            |
| **Space Complexity** | O(k) — stack stores `right-left+1` nodes |

---

## ✅ Edge Cases

* `left == right` → No reversal needed (returns original list)
* Reversal starts at head (i.e., `left = 1`)
* Reversal ends at last node (i.e., `right = n`)

---

## 🧰 Tools & Environment

* **Language:** C++17
* **Compiler:** g++ / clang++
* **Platform:** LeetCode / Online Judge

---

## 💡 Alternative Approach

A more efficient solution can be achieved with **O(1) space** using pointer reversal directly instead of a stack.
However, this version focuses on readability and conceptual clarity.

