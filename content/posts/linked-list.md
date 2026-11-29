---
title: "指针实战：手写单链表（插入、反转、删除）"
date: 2026-11-29T11:10:00+08:00
draft: false
tags: ["C语言", "指针", "链表", "数据结构"]
categories: ["C语言系列"]
summary: "链表是二级指针最好的练兵场。这篇给出可直接编译的完整实现：头插、尾插、查找、原地反转、按值删除，以及每一步为什么这么写。"
ShowToc: true
---

链表看起来简单，写起来最容易出错的地方只有两个：**改指针的顺序**、**头节点怎么处理**。把这两点想清楚，剩下的都是体力活。

## 本系列篇目

- [上篇：地址、类型与指针算术](/posts/pointer-basics/)
- [中篇：栈、堆与动态内存](/posts/pointer-memory/)
- [进阶：指针与结构体](/posts/pointer-struct/)
- **实战（本篇）**：链表与指针
- [延伸：常用数据结构](/posts/data-structures/)

## 一、结构长什么样

<figure>
  <img src="/images/linked-list.png" alt="单链表：head 指向第一个节点，每个节点的 next 指向下一个">
  <figcaption>最后一个节点的 next 是 NULL，表示链表结束</figcaption>
</figure>

```c
typedef struct Node {
    int          value;
    struct Node *next;
} Node;
```

链表有两种“空”的表达方式，本项目统一用带哨兵的无头版本：**head 为 NULL 即空链表**。

## 二、头插：一句就能完成

```c
void push_front(Node **head, int value) {
    Node *n = malloc(sizeof *n);
    if (!n) return;
    n->value = value;
    n->next  = *head;    // 新节点指向原来的头
    *head    = n;        // 头指针换人
}
```

顺序不能颠倒：如果先 `*head = n`，原来的链表就永久丢了。

## 三、尾插：为什么必须用二级指针

尾插分两种情况：空链表要把 `head` 本身改掉，非空链表只改最后一个节点的 `next`。二级指针让这两种情况合并成同一段代码。

```c
void push_back(Node **head, int value) {
    Node *n = malloc(sizeof *n);
    if (!n) return;
    n->value = value;
    n->next  = NULL;

    Node **pp = head;            // pp 指向“存放当前节点地址的那格”
    while (*pp) pp = &(*pp)->next;
    *pp = n;                     // 无论是 head 还是某个 next，赋值方式一样
}
```

`pp = &(*pp)->next` 是链表里最值的记的一句：**让指针的指针前进到下一个“指针槽位”**。

## 四、遍历与查找

```c
Node *find(Node *head, int value) {
    for (Node *p = head; p; p = p->next)
        if (p->value == value) return p;
    return NULL;
}
```

用 `for (Node *p = head; p; p = p->next)` 比 `while (p != NULL)` 更不容易漏掉前进语句。

## 五、反转：三指针原地掉头

面试高频题。核心是**先把下一个存起来，再改当前指向，最后两个指针一起走**。

```c
Node *reverse(Node *head) {
    Node *prev = NULL;
    Node *cur  = head;

    while (cur) {
        Node *next = cur->next;   // 1. 先存下一个
        cur->next  = prev;        // 2. 当前节点掉头
        prev = cur;               // 3. prev 前进
        cur  = next;              // 4. cur 前进
    }
    return prev;                  // 原来的尾节点成了新头
}
```

如果第 1 步漏掉，第 2 步一执行就断链，后面再也找不回来。这是这类题唯一容易错的地方。

## 六、按值删除：二级指针统一处理头节点

```c
void remove_all(Node **head, int target) {
    Node **pp = head;
    while (*pp) {
        if ((*pp)->value == target) {
            Node *dead = *pp;
            *pp = dead->next;     // 摘链
            free(dead);
        } else {
            pp = &(*pp)->next;    // 前进
        }
    }
}
```

删除头节点时，`pp` 就是 `head`，`*pp = dead->next` 直接改掉了头指针 —— 不需要单独写 `if (head->value == target)` 的分支。

## 七、释放：先存 next 再 free

```c
void free_list(Node *head) {
    while (head) {
        Node *next = head->next;   // 先记录
        free(head);
        head = next;               // 再前进
    }
}
```

顺序错了就是典型的“释放后使用”。

## 八、双向链表：多一个 prev

```c
typedef struct DNode {
    int           value;
    struct DNode *prev, *next;
} DNode;
```

插入时要改四个指针（前后各两个），删除时要改两个。好处是能 O(1) 反向遍历和删除已知节点，代价是每次操作多一次赋值、多 8 字节。

| 操作 | 单链表 | 双向链表 |
|---|---|---|
| 头部插入 | O(1) | O(1) |
| 尾部插入 | O(n)，除非维护 tail | O(1)，维护 tail |
| 按值查找 | O(n) | O(n) |
| 删除已知节点 | 需要前驱，O(n) | O(1) |

## 九、完整可运行示例

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node { int value; struct Node *next; } Node;

void push_back(Node **head, int v) {
    Node *n = malloc(sizeof *n);
    if (!n) return;
    n->value = v; n->next = NULL;
    Node **pp = head;
    while (*pp) pp = &(*pp)->next;
    *pp = n;
}

Node *reverse(Node *head) {
    Node *prev = NULL, *cur = head;
    while (cur) { Node *n = cur->next; cur->next = prev; prev = cur; cur = n; }
    return prev;
}

void print(Node *head) {
    for (Node *p = head; p; p = p->next) printf("%d -> ", p->value);
    puts("NULL");
}

void free_list(Node *head) {
    while (head) { Node *n = head->next; free(head); head = n; }
}

int main(void) {
    Node *head = NULL;
    for (int i = 1; i <= 5; i++) push_back(&head, i);

    print(head);              // 1 -> 2 -> 3 -> 4 -> 5 -> NULL
    head = reverse(head);
    print(head);              // 5 -> 4 -> 3 -> 2 -> 1 -> NULL
    free_list(head);
    return 0;
}
```

## 十、四个必踩的坑

| 坑 | 现象 | 修法 |
|---|---|---|
| 尾插不判空 | 空链表时崩 | 用二级指针统一处理 |
| 反转顺序错 | 链表只剩一个节点 | 先存 next |
| 删除只改 next 不 free | 内存泄漏 | 先存 `dead` 再 `free` |
| 释放时不存 next | 释放后访问已释放内存 | 先存 next |

下一步：栈、队列、二叉树这些结构，本质上都是“指针 + 约定”的不同组合。
