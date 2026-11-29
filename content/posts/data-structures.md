---
title: "数据结构：从栈、队列到二叉树（C 实现）"
date: 2026-11-29T11:30:00+08:00
draft: false
tags: ["C语言", "数据结构", "指针"]
categories: ["C语言系列"]
summary: "数组、链表、栈、队列、二叉树、哈希，本质都是“内存布局 + 访问约定”。给出可直接用的 C 实现和选型建议。"
ShowToc: true
---

数据结构不是独立的学科，它只是**“在内存里怎么摆，以及按什么规则读写”**。掌握了指针和结构体，下面这些结构都能自己写出来。

## 本系列篇目

- [上篇：地址、类型与指针算术](/posts/pointer-basics/)
- [中篇：栈、堆与动态内存](/posts/pointer-memory/)
- [进阶：指针与结构体](/posts/pointer-struct/)
- [实战：链表与指针](/posts/linked-list/)
- **延伸（本篇）**：常用数据结构

## 一、先选型，再写代码

| 结构 | 访问方式 | 典型操作复杂度 | 适合场景 |
|---|---|---|---|
| 数组 | 下标 / 指针 | 随机访问 O(1)，插入删除 O(n) | 数量固定、频繁按下标读 |
| 链表 | 顺序遍历 | 头插删 O(1)，查找 O(n) | 频繁增删、长度不定 |
| 栈 | 后进先出 | push/pop O(1) | 括号匹配、撤销、函数调用 |
| 队列 | 先进先出 | 入队出队 O(1) | 串口收发缓冲、任务排队 |
| 二叉搜索树 | 比较后左右走 | 平均 O(log n)，最坏 O(n) | 有序动态集合 |
| 哈希表 | 键 → 桶 | 平均 O(1) | 快速查找、去重 |

一句话原则：**要按下标随机读用数组，要频繁插删用链表，要先进先出用环形队列，要按键查用哈希**。

## 二、栈：一个下标就够了

栈只需要“栈顶”一个位置，数组实现最省事。

```c
#include <stddef.h>

typedef struct {
    int    *data;
    size_t  cap;
    size_t  top;     // 下一个可写位置，等价于当前元素个数
} Stack;

int stack_init(Stack *s, int *buf, size_t cap) {
    if (!s || !buf || cap == 0) return -1;
    s->data = buf;
    s->cap  = cap;
    s->top  = 0;
    return 0;
}

int stack_push(Stack *s, int v) {
    if (s->top == s->cap) return -1;    // 溢出必须检查
    s->data[s->top++] = v;
    return 0;
}

int stack_pop(Stack *s, int *out) {
    if (s->top == 0) return -1;         // 下溢
    *out = s->data[--s->top];
    return 0;
}
```

两个约定贯穿所有“容器”：**溢出与下溢都必须返回错误码**，不要依赖调用者自觉。嵌入式里更推荐把缓冲区交给调用者（`buf` 由外部传），这样内存分配集中在启动阶段，运行期不再 `malloc`。

## 三、队列：环形缓冲区

普通数组队列会“越用越靠后”，所以用环形缓冲：读写指针走到末尾就回绕。

<figure>
  <img src="/images/ring-buffer.png" alt="环形缓冲区：head 指向下一个写入位置，tail 指向下一个读取位置">
  <figcaption>写满时 head 追上 tail，读空时 tail 追上 head</figcaption>
</figure>

```c
typedef struct {
    int    *buf;
    size_t  cap;
    size_t  head;    // 写位置
    size_t  tail;    // 读位置
    size_t  count;   // 当前元素数，用它区分“空”和“满”
} Ring;

void ring_init(Ring *r, int *buf, size_t cap) {
    r->buf = buf; r->cap = cap;
    r->head = r->tail = r->count = 0;
}

int ring_push(Ring *r, int v) {
    if (r->count == r->cap) return -1;
    r->buf[r->head] = v;
    r->head = (r->head + 1) % r->cap;
    r->count++;
    return 0;
}

int ring_pop(Ring *r, int *out) {
    if (r->count == 0) return -1;
    *out = r->buf[r->tail];
    r->tail = (r->tail + 1) % r->cap;
    r->count--;
    return 0;
}
```

为什么额外维护 `count`？因为当 `head == tail` 时，既可能是空也可能是满，必须靠第三个数区分。另一种做法是牺牲一个格子，`(head + 1) % cap == tail` 即满。

**这就是串口中断收数据的标准结构**：中断里只 `push`，主循环里 `pop`，两边都不需要关中断。

## 四、二叉搜索树：有序的指针结构

```c
typedef struct TNode {
    int           value;
    struct TNode *left, *right;
} TNode;

TNode *bst_insert(TNode *root, int v) {
    if (root == NULL) {
        TNode *n = malloc(sizeof *n);
        if (!n) return NULL;
        n->value = v; n->left = n->right = NULL;
        return n;
    }
    if (v < root->value)      root->left  = bst_insert(root->left,  v);
    else if (v > root->value) root->right = bst_insert(root->right, v);
    return root;              // 重复值直接忽略
}

int bst_contains(const TNode *root, int v) {
    while (root) {
        if (v == root->value) return 1;
        root = (v < root->value) ? root->left : root->right;
    }
    return 0;
}
```

**中序遍历就是升序输出**，这是它和数组最大的区别：

```c
void inorder(const TNode *root) {
    if (!root) return;
    inorder(root->left);
    printf("%d ", root->value);
    inorder(root->right);
}
```

要注意的退化：按顺序插入 `1,2,3,4,5` 会得到一条“斜链”，查找退化为 O(n)。工程上要么随机化插入顺序，要么用平衡树（红黑树、AVL），但那属于更深的主题。

## 五、哈希表：用空间换时间

思路是把“键”通过哈希函数映射到桶数组下标，冲突用链地址法解决。

| 要点 | 做法 |
|---|---|
| 哈希函数 | `h = key % bucket_count`（实际会用更均匀的混合函数） |
| 冲突处理 | 每个桶挂一条链表，冲突的键依次挂上去 |
| 负载因子 | 元素数 / 桶数，超过 0.7 左右就扩容重哈希 |
| 最坏情况 | 全部冲突 → 退化为一条链，O(n) |

对嵌入式来说，哈希表通常只在配置项、命令解析这类“键是字符串”的场景有用，代价是要额外维护桶数组和链表节点。

## 六、复杂度速查

| 操作 | 数组 | 链表 | 栈/队列 | BST（平均） | 哈希（平均） |
|---|---|---|---|---|---|
| 查找 | O(n) | O(n) | — | O(log n) | O(1) |
| 按下标访问 | O(1) | O(n) | — | — | — |
| 头部插入 | O(n) | O(1) | O(1) | — | O(1) |
| 删除已知节点 | O(n) | O(n)（单链）/ O(1)（双向） | O(1) | O(log n) | O(1) |
| 内存开销 | 最小 | 每节点多 8 字节 | 小 | 每节点多 16 字节 | 桶 + 链节点 |

## 七、给嵌入式场景的三条建议

1. **优先静态分配**。栈、队列的缓冲区在启动时就分配好，运行期只做 push/pop，避免碎片化。
2. **环形缓冲几乎是万能缓冲**。串口、ADC 采样、按键事件都能用它，且天然线程安全（单生产者单消费者）。
3. **链表慎用在小内存 MCU**。每个节点都有 8 字节指针开销和一次 `malloc`，几千字节 RAM 的芯片更适合用数组 + 索引。

## 八、练习

**1.** 用环形缓冲实现一个“最近 N 条日志”的保存器，满了覆盖最旧的一条。

**2.** 给 BST 加一个 `bst_min` 和 `bst_max`，体会“一直往左/往右走到底”的写法。

**3.** 思考题：栈和递归是什么关系？把递归改写成显式栈，需要保存哪些状态？

到这里，指针系列的五篇就闭环了：从地址出发，经过内存、结构体、链表，最后落到常见数据结构。真正的熟练，都来自把这些结构亲手写一遍。
