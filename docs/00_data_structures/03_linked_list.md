# 链表定义

## 单链表

```C++
struct ListNode {
    int val;  // 节点上存储的元素
    ListNode *next;  // 指向下一个节点的指针
    ListNode(int x) : val(x), next(NULL) {}  // 节点的构造函数
};
```

通过自己定义构造函数初始化节点：

```C++
ListNode* head = new ListNode(5);
```

使用默认构造函数初始化节点：

```cpp
ListNode* head = new ListNode();
head->val = 5;
```

## 链表和数组的区别

|     | 插入/删除时间复杂度 | 查询时间复杂度 | 使用场景             |
| --- | ---------- | ------- | ---------------- |
| 数组  | O(n)       | O(1)    | 数据量固定，频繁查询，较少增删  |
| 链表  | O(1)       | O(n)    | 数据量不固定，频繁增删，较少查询 |


# 链表操作

## 删除节点

时间复杂度O(1)

```C++
if (cur->next != nullptr) {  
	ListNode* tmp = cur->next;
	cur->next = cur->next->next;
	delete tmp;
}
```


### 添加节点

时间复杂度O(1)

```C++
int var = 0;
ListNode* newNode = new ListNode(val);
newNode->next = cur->next;
cur->next = newNode;
```


# 题目汇总


## 61. 旋转链表

https://leetcode.cn/problems/rotate-list/

给你一个链表的头节点 `head` ，旋转链表，将链表每个节点向右移动 `k` 个位置。

```C++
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
class Solution {
public:
	ListNode* rotateRight(ListNode* head, int k) {
		if (k == 0 || head == nullptr || head->next == nullptr)
			return head;
		
		int len = 1;
		ListNode* iter = head;
		while (iter->next != nullptr) {
			iter = iter->next;
			len++;
		}
		
		int add = len - k % len;
		if (add == len)
			return head;
		
		iter->next = head;
		while (add--) {
			iter = iter->next;
		}
		ListNode* ret = iter->next;
		iter->next = nullptr;
		return ret;
	}
};

```



## 1 两数相加

给你两个 非空 的链表，表示两个非负的整数。它们每位数字都是按照 逆序 的方式存储的，并且每个节点只能存储 一位 数字。

请你将两个数相加，并以相同形式返回一个表示和的链表。

```cpp
class Solution {
public:
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        ListNode* head = new ListNode(0);
        ListNode* p = head;
        int flag = 0, num = 0;
        while (l1 && l2) {
            num = (l1->val + l2->val + flag) % 10;
            flag = (l1->val + l2->val + flag) / 10;
            ListNode* node = new ListNode(num);
            p->next = node;
            p = p->next;
            l1 = l1->next;
            l2 = l2->next;
        }
        while (l1) {
            num = (l1->val + flag) % 10;
            flag = (l1->val + flag) / 10;
            ListNode* node = new ListNode(num);
            p->next = node;
            p = p->next;
            l1 = l1->next;
        }
        while (l2) {
            num = (l2->val + flag) % 10;
            flag = (l2->val + flag) / 10;
            ListNode* node = new ListNode(num);
            p->next = node;
            p = p->next;
            l2 = l2->next;
        }
        if (flag == 1) {
            ListNode* node = new ListNode(1);
            p->next = node;
        }
        return head->next;
    }
};
```

## 2 移除链表元素

删除链表中等于给定值 val 的所有节点。

设置虚拟节点

```csharp
class Solution {
public:
    ListNode* removeElements(ListNode* head, int val) {
        ListNode* dummyHead = new ListNode(0); // 设置一个虚拟头结点
        dummyHead->next = head; // 将虚拟头结点指向head，这样方面后面做删除操作
        ListNode* cur = dummyHead;
        while (cur->next != NULL) {
            if(cur->next->val == val) {
                ListNode* tmp = cur->next;
                cur->next = cur->next->next;
                delete tmp;
            } else {
                cur = cur->next;
            }
        }
        head = dummyHead->next;
        delete dummyHead;
        return head;
    }
};
```

## 3 设计链表

题意：

在链表类中实现这些功能：

- get(index)：获取链表中第 index 个节点的值。如果索引无效，则返回-1。
- addAtHead(val)：在链表的第一个元素之前添加一个值为 val 的节点。插入后，新节点将成为链表的第一个节点。
- addAtTail(val)：将值为 val 的节点追加到链表的最后一个元素。
- addAtIndex(index,val)：在链表中的第 index 个节点之前添加值为 val 的节点。如果 index 等于链表的长度，则该节点将附加到链表的末尾。如果 index 大于链表长度，则不会插入节点。如果index小于0，则在头部插入节点。
- deleteAtIndex(index)：如果索引 index 有效，则删除链表中的第 index 个节点。

```cpp
class MyLinkedList {
public:
    struct LinkedNode {
        int val;
        LinkedNode* next;
        LinkedNode(int x) : val(x), next(nullptr) {}
    };

    MyLinkedList() {
        size = 0;
        dummyHead = new LinkedNode(0);
    }
    
    int get(int index) {
        if (index < 0 || index > size - 1) return -1;
        LinkedNode* cur = dummyHead->next;
        while(index--) {
            cur = cur -> next;
        }
        return cur->val;
    }
    
    void addAtHead(int val) {
        LinkedNode* newNode = new LinkedNode(val);
        newNode->next = dummyHead->next;
        dummyHead->next = newNode;
        size++;
    }
    
    void addAtTail(int val) {
        LinkedNode* cur = dummyHead;
        while (cur->next != nullptr) {
            cur = cur->next;
        }
        cur->next = new LinkedNode(val);
        size++;
    }
    
    void addAtIndex(int index, int val) {
        if (index < 0 || index > size) return;
        LinkedNode* cur = dummyHead;
        while (index--) {
            cur = cur->next;
        }
        LinkedNode* newNode = new LinkedNode(val);
        newNode->next = cur->next;
        cur->next = newNode;
        size++;
    }
    
    void deleteAtIndex(int index) {
        if (index < 0 || index > size - 1) return;
        LinkedNode* cur = dummyHead;
        while (index--) {
            cur = cur->next;
        }
        LinkedNode* deletedNode = cur->next;
        cur->next = cur->next->next;
        delete(deletedNode);
        size--;
    }
private:
    int size;
    LinkedNode* dummyHead;
};

/**
 * Your MyLinkedList object will be instantiated and called as such:
 * MyLinkedList* obj = new MyLinkedList();
 * int param_1 = obj->get(index);
 * obj->addAtHead(val);
 * obj->addAtTail(val);
 * obj->addAtIndex(index,val);
 * obj->deleteAtIndex(index);
 */
```

## 4 翻转链表

给你单链表的头节点 `head`，请你反转链表，并返回反转后的链表。

**双指针法**

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* temp; // 保存cur的下一个节点
        ListNode* cur = head;
        ListNode* pre = NULL;
        while(cur) {
            temp = cur->next;  // 保存一下 cur的下一个节点，因为接下来要改变cur->next
            cur->next = pre; // 翻转操作
            // 更新pre 和 cur指针
            pre = cur;
            cur = temp;
        }
        return pre;
    }
};
```

**递归（从前往后）**

```cpp
class Solution {
public:
    ListNode* reverse(ListNode* pre,ListNode* cur){
        if(cur == NULL) return pre;
        ListNode* temp = cur->next;
        cur->next = pre;
        // 可以和双指针法的代码进行对比，如下递归的写法，其实就是做了这两步
        // pre = cur;
        // cur = temp;
        return reverse(cur,temp);
    }
    ListNode* reverseList(ListNode* head) {
        // 和双指针法初始化是一样的逻辑
        // ListNode* cur = head;
        // ListNode* pre = NULL;
        return reverse(NULL, head);
    }

};
```

**递归（从后往前）**

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        // 边缘条件判断
        if(head == NULL) return NULL;
        if (head->next == NULL) return head;
        
        // 递归调用，翻转第二个节点开始往后的链表
        ListNode *last = reverseList(head->next);
        // 翻转头节点与第二个节点的指向
        head->next->next = head;
        // 此时的 head 节点为尾节点，next 需要指向 NULL
        head->next = NULL;
        return last;
    }
};
```

## 5 两两交换链表中的节点

给定一个链表，两两交换其中相邻的节点，并返回交换后的链表。

你不能只是单纯的改变节点内部的值，而是需要实际的进行节点交换。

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
class Solution {
public:
    ListNode* swapPairs(ListNode* head) {
        ListNode* dummyHead = new ListNode(0);
        dummyHead->next = head;
        ListNode* cur = dummyHead;
        while (cur->next != nullptr && cur->next->next != nullptr) {
            ListNode* temp1 = cur->next;
            ListNode* temp2 = cur->next->next->next;

            cur->next = cur->next->next;
            cur->next->next = temp1;
            temp1->next = temp2;
            cur = cur->next->next;
        }
        return dummyHead->next;
    }
};
```

## 6 链表相交

给你两个单链表的头节点 `headA` 和 `headB`，请你找出并返回两个单链表相交的起始节点。如果两个链表不存在相交节点，返回 `null`。

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode *getIntersectionNode(ListNode *headA, ListNode *headB) {
        ListNode* p = headA;
        ListNode* q = headB;
        int sizeA = 0, sizeB = 0;
        while (p != NULL) {
            p = p->next;
            sizeA++;
        }
        while (q != NULL) {
            q = q->next;
            sizeB++;
        }
        if (sizeA == 0 || sizeB == 0) return NULL;

        p = headA;
        q = headB;
        if (sizeA >= sizeB) {
            int k = sizeA - sizeB;
            while (k > 0) {
                p = p->next;
                k--;
            }
        } else {
            int k = sizeB - sizeA;
            while (k > 0) {
                q = q->next;
                k--;
            }
        }
        while(p != NULL) {
            if (p == q) return p;
            p = p->next;
            q = q->next;
        }
        return NULL;
    }
};
```

## 7 环形链表II

给定一个链表的头节点  `head`，返回链表开始入环的第一个节点。 _如果链表无环，则返回 `null`。_

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast != NULL && fast->next != NULL) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) {
                ListNode* node1 = head;
                ListNode* node2 = slow;
                while (node1 != node2) {
                    node1 = node1->next;
                    node2 = node2->next;
                }
                return node1;
            }
        }
        return NULL;
    }
};
```