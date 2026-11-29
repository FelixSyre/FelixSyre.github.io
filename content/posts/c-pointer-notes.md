---
title: "C 语言指针笔记：从取地址到函数指针的完整路径"
date: 2026-11-29T09:30:00+08:00
draft: false
tags: ["C语言", "指针", "内存", "嵌入式"]
categories: ["学习笔记"]
summary: "从内存与地址的直觉出发，一路讲到指针算术、数组、字符串、二级指针、动态内存、函数指针和链表实现，配图解与完整可编译案例。"
cover:
  image: "/images/pointer-step.png"
  alt: "指针加一的跨度由类型决定"
  caption: "p + 1 跨越的长度 = sizeof(*p)"
ShowToc: true
TocOpen: false
---

指针不难，难的是**一开始就没有建立“内存是一条带编号的走廊”这个直觉**。这篇笔记按难度分五层，每层只解决一个问题，最后用三个完整案例把所有知识串起来。

## 系列导航

本文是总览，深入内容拆成了五篇，按顺序读最省力：

| 篇目 | 主题 | 适合什么时候读 |
|---|---|---|
| [指针上篇](/posts/pointer-basics/) | 地址、类型、指针算术 | 刚接触指针 |
| [指针中篇](/posts/pointer-memory/) | 栈、堆、动态内存 | 开始用 `malloc` |
| [指针进阶](/posts/pointer-struct/) | 指针与结构体、对齐 | 写结构体和驱动 |
| [链表实战](/posts/linked-list/) | 插入、反转、删除 | 准备面试或写容器 |
| [数据结构](/posts/data-structures/) | 栈、队列、二叉树、哈希 | 做项目选型 |

## 阅读路线

| 层级 | 主题 | 解决什么问题 |
|---|---|---|
| 入门 | 地址、`&` 与 `*` | 指针到底存了什么 |
| 基础 | 指针类型与步长 | 为什么 `p + 1` 有时走 1 字节，有时走 8 字节 |
| 进阶 | 指针与数组、字符串、函数参数 | `a[i]` 和 `*(a+i)` 为什么等价 |
| 提高 | 二级指针、动态内存 | 怎么在函数里改变调用者的指针 |
| 困难 | 函数指针、链表 | 把指针当数据用，写出真正的数据结构 |

## 一、先建立直觉：内存是一条带编号的走廊

内存被切成一个个字节，每个字节都有一个编号，这个编号就是**地址**。变量放在里面，指针是另一个变量，只不过它里面存的是“别人的门牌号”。

<figure>
  <img src="/images/pointer-memory.png" alt="指针指向变量所在的内存格子">
  <figcaption>p 的值是 0x1004，也就是变量 a 的起始地址</figcaption>
</figure>

```c
int a = 42;
int *p = &a;          // p = 0x1004（示意），指向 a

printf("%d\n", *p);   // 42：顺着 p 的地址去取值
*p = 100;             // 等价于 a = 100：顺着地址去写值
```

三个写法必须分清：

| 写法 | 含义 | 常见误用 |
|---|---|---|
| `p` | 地址本身（一个数） | 误以为它是值 |
| `*p` | 该地址里存的值 | 对未初始化的指针用 |
| `&p` | 指针变量自己的地址（二级指针的来源） | 与 `p` 混用 |

一条最短的判断题：**`*` 是“沿着地址去看”，`&` 是“问它住在哪”**。两者互为逆运算，`*&a` 就是 `a`。

## 二、声明与初始化：星号属于变量，不属于类型

```c
int *a, b;   // a 是 int*，b 是 int —— 星号只修饰 a
int *a, *b;  // 两个都是指针，这才对
```

指针的类型不是装饰，它决定了三件事：**指向的对象多大、解引用时怎么解释、加减时走多远**。

初始化只有两种正确写法：

```c
int x = 1;
int *p = &x;      // 指向一个确定的变量
int *q = NULL;    // 先置空，用之前判断
```

**野指针**是未初始化或已失效的指针，它的值随机，解引用就是随机访问内存，轻则崩溃重则改坏别的变量。嵌入式里这类错误往往表现为“莫名其妙重启”。

```c
if (q != NULL) {
    *q = 3;       // 只在确定有效时解引用
}
```

## 三、指针算术：`p + 1` 到底加了多少

`p + 1` 不是加一个字节，而是加**一个元素**的长度，长度等于 `sizeof(*p)`。

<figure>
  <img src="/images/pointer-step.png" alt="三种指针类型的步长对比">
  <figcaption>指针加一的跨度由它指向的类型决定</figcaption>
</figure>

| 类型 | `sizeof(*p)` | `p + 1` 偏移 |
|---|---|---|
| `char *` | 1 | 1 字节 |
| `short *` | 2 | 2 字节 |
| `int *` | 4 | 4 字节 |
| `double *` | 8 | 8 字节 |
| `struct Node *` | 结构体大小 | 一个结构体 |

这正是指针遍历数组能成立的原因：

```c
int arr[5] = {10, 20, 30, 40, 50};
int *p = arr;          // 指向 arr[0]

for (int i = 0; i < 5; i++) {
    printf("%d ", *(p + i));   // 每次跳 4 字节，正好落到下一个 int
}
// 输出：10 20 30 40 50
```

两个必须记住的边界：

- `p + n` 只能落在**同一数组内或末尾后一位**，越界计算本身是未定义行为。
- 两个指针相减得到**元素个数**，不是字节数：`&arr[4] - &arr[0] == 4`。

## 四、指针与数组：`a[i]` 只是语法糖

C 标准里 `a[i]` 的等价形式是 `*(a + i)`，所以 `i[a]` 也能编译通过，因为加法可交换。这句话不是玩梗，它解释了指针和数组为什么几乎可以混用。

```c
int a[3] = {1, 2, 3};
printf("%d %d\n", a[1], *(a + 1));   // 都是 2
```

但两者有三个本质差异：

| 对比 | 数组 `int a[3]` | 指针 `int *p` |
|---|---|---|
| `sizeof` | 12（整个数组） | 8（64 位下的指针本身） |
| 能否赋值 | `a = p` 编译报错 | `p = a` 合法 |
| 是否可改指向 | 不能，数组名是常量地址 | 可以随意改 |

最害人的是 `sizeof`：

```c
void f(int arr[10]) {
    printf("%zu\n", sizeof(arr));   // 8，不是 40
}
```

数组作形参会**退化成指针**，长度信息在传参那一刻就丢了。所以函数签名必须额外传长度：

```c
void print_all(const int *arr, size_t n) {
    for (size_t i = 0; i < n; i++) printf("%d ", arr[i]);
    putchar('\n');
}
```

## 五、指针与字符串

C 没有字符串类型，字符串就是**以 `'\0'` 结尾的字符数组**，指针只是看到它的一种方式。

```c
char s1[] = "hello";   // 数组：6 字节，可修改
char *s2  = "hello";   // 指针：指向只读区，写它会崩

s1[0] = 'H';           // 合法
// s2[0] = 'H';        // 未定义行为，段错误高发区
```

手写 `strlen` 是理解指针最短的练习：

```c
size_t my_strlen(const char *s) {
    const char *p = s;
    while (*p != '\0') p++;   // 指针一路走到结尾
    return (size_t)(p - s);   // 指针相减得到字符个数
}
```

`const char *` 里的 `const` 承诺“我只读”，这是把字符串安全传出去的标准写法。

## 六、指针作参数：为什么 `swap` 必须传地址

C 的函数参数是**按值传递**，形参是实参的副本。想在函数里改调用者的变量，只能把变量的地址传进去。

```c
void swap_wrong(int a, int b) { int t = a; a = b; b = t; }  // 改的是副本

void swap(int *a, int *b) {
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void) {
    int x = 1, y = 2;
    swap(&x, &y);   // 传地址，函数里通过 * 改到原变量
    printf("%d %d\n", x, y);   // 2 1
}
```

反过来，**返回局部变量的地址是严重错误**：

```c
int *bad(void) {
    int local = 5;
    return &local;   // 函数返回后 local 已销毁，指针悬空
}
```

要么返回 `static` 变量、要么返回 `malloc` 的堆内存、要么让调用者传缓冲区进来 —— 三种做法对应三种生命周期。

## 七、二级指针：要改的是“指针本身”

一级指针能改“指针指向的内容”，改不了“指针指向哪里”。要改后者，得把指针的地址传进去，这就是二级指针。

<figure>
  <img src="/images/double-pointer.png" alt="二级指针的指向关系">
  <figcaption>pp 指向 p，p 指向 a，因此 **pp 能改 p 的值</figcaption>
</figure>

```c
void reset(int **pp) {
    *pp = NULL;      // 修改的是调用者的指针
}

int main(void) {
    int a = 7;
    int *p = &a;
    reset(&p);       // 传指针的地址
    // 此时 p == NULL
}
```

典型应用是**在函数里分配内存并返回**：

```c
int alloc_int(int **out, int value) {
    int *mem = malloc(sizeof(int));
    if (mem == NULL) return -1;
    *mem = value;
    *out = mem;      // 让调用者的指针指向新内存
    return 0;
}
```

动态二维数组也靠它，注意先分配行指针，再分配每行：

```c
int **make_matrix(int rows, int cols) {
    int **m = malloc(rows * sizeof(int *));
    if (m == NULL) return NULL;
    for (int i = 0; i < rows; i++) {
        m[i] = malloc(cols * sizeof(int));
        if (m[i] == NULL) {          // 中途失败要回滚已分配的行
            while (i-- > 0) free(m[i]);
            free(m);
            return NULL;
        }
    }
    return m;
}
```

## 八、动态内存：四个错误各有名字

| 错误 | 表现 | 后果 |
|---|---|---|
| 内存泄漏 | `malloc` 后从不 `free` | 长时间运行的程序逐渐吃满内存 |
| 野指针 | 指针未初始化就解引用 | 随机崩溃，难复现 |
| 悬垂指针 | `free` 后继续用 | 数据被覆盖或崩溃 |
| 重复释放 | 对同一块 `free` 两次 | 堆管理器崩溃 |

正确姿势只有一条：**谁分配谁释放，释放后立刻置空**。

```c
int *p = malloc(10 * sizeof(int));
if (p == NULL) { /* 处理失败，不要继续用 */ }

p[0] = 1;
free(p);
p = NULL;      // 防止悬垂
```

三个函数的分工要清楚：

| 函数 | 是否清零 | 典型用途 |
|---|---|---|
| `malloc` | 否 | 分配确定大小的内存 |
| `calloc` | 是 | 数组，省去手写 `memset` |
| `realloc` | 保留原内容 | 扩容，**必须用临时变量接返回值** |

```c
int *tmp = realloc(p, 20 * sizeof(int));
if (tmp == NULL) {
    free(p);        // 扩容失败，原内存仍然有效，需要自己释放
    return -1;
}
p = tmp;            // 成功才覆盖，避免把原指针弄丢
```

## 九、函数指针：把“行为”也存进变量

函数指针的声明读法是：**从名字往外读**。

```c
int (*cmp)(const void *, const void *);   // cmp 是指针，指向返回 int 的函数
```

用 `typedef` 会好读很多：

```c
typedef int (*BinOp)(int, int);

int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }

int main(void) {
    BinOp ops[2] = {add, sub};        // 函数指针数组
    printf("%d\n", ops[0](3, 4));     // 7
    return 0;
}
```

标准库里的 `qsort` 就是靠回调实现“任意类型排序”：

```c
int by_int(const void *a, const void *b) {
    int x = *(const int *)a;          // void* 必须转回具体类型才能解引用
    int y = *(const int *)b;
    return (x > y) - (x < y);         // 不要直接返回 x - y，会溢出
}

int arr[] = {5, 2, 9, 1};
qsort(arr, 4, sizeof(int), by_int);
```

## 十、复杂案例一：函数指针表实现计算器

把“选哪个运算”从 `if-else` 里解放出来，新增运算只需在表里加一行。这是嵌入式命令解析里非常常见的写法。

```c
#include <stdio.h>
#include <string.h>

typedef int (*BinOp)(int, int);

static int op_add(int a, int b) { return a + b; }
static int op_sub(int a, int b) { return a - b; }
static int op_mul(int a, int b) { return a * b; }

typedef struct {
    const char *name;
    BinOp       fn;
} Entry;

static const Entry table[] = {
    {"add", op_add},
    {"sub", op_sub},
    {"mul", op_mul},
};

int main(void) {
    char cmd[16];
    int a = 6, b = 3;

    while (scanf("%15s", cmd) == 1) {
        size_t n = sizeof(table) / sizeof(table[0]);
        for (size_t i = 0; i < n; i++) {
            if (strcmp(cmd, table[i].name) == 0) {
                printf("%s(%d, %d) = %d\n", cmd, a, b, table[i].fn(a, b));
                break;
            }
            if (i + 1 == n) printf("unknown: %s\n", cmd);
        }
    }
    return 0;
}
```

## 十一、复杂案例二：单链表与指针反转

链表是“指针即结构”的典型：节点里存着下一个节点的地址。下面这段包含**尾插、遍历、原地反转、释放**四件事，反转部分是面试高频题。

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int value;
    struct Node *next;
} Node;

/* 尾插：需要二级指针，因为要修改 head 本身 */
int push_back(Node **head, int value) {
    Node *n = malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->value = value;
    n->next = NULL;

    if (*head == NULL) {      // 空链表：直接挂上
        *head = n;
        return 0;
    }
    Node *cur = *head;
    while (cur->next != NULL) cur = cur->next;
    cur->next = n;
    return 0;
}

/* 反转：三个指针依次推进，不分配新节点 */
Node *reverse(Node *head) {
    Node *prev = NULL;
    Node *cur  = head;

    while (cur != NULL) {
        Node *next = cur->next;   // 先记住下一个，否则断链后找不回来
        cur->next  = prev;        // 当前节点掉头
        prev = cur;               // prev 前进
        cur  = next;              // cur 前进
    }
    return prev;                  // 新头是最后一个节点
}

void print_list(const Node *head) {
    for (const Node *p = head; p != NULL; p = p->next)
        printf("%d -> ", p->value);
    printf("NULL\n");
}

void free_list(Node *head) {
    while (head != NULL) {
        Node *next = head->next;  // 先存下一个，再释放当前
        free(head);
        head = next;
    }
}

int main(void) {
    Node *head = NULL;
    for (int i = 1; i <= 5; i++) push_back(&head, i);

    print_list(head);          // 1 -> 2 -> 3 -> 4 -> 5 -> NULL
    head = reverse(head);
    print_list(head);          // 5 -> 4 -> 3 -> 2 -> 1 -> NULL
    free_list(head);
    return 0;
}
```

反转只要记住一句：**先存 `next`，再改 `cur->next`，最后两个指针一起走**。顺序错一步就是断链。

## 十二、常见陷阱速查

| 陷阱 | 错误写法 | 正确做法 |
|---|---|---|
| 野指针 | `int *p; *p = 1;` | `int *p = NULL;` 再判断 |
| 类型不匹配 | `int *p = 3;` | `int *p = &x;` 或强转 `(int *)` 且确保合法 |
| 数组长度 | `sizeof(arr)` 在函数里 | 额外传 `n` 或用宏在同一作用域算 |
| 字符串改字面量 | `char *s = "hi"; s[0]='H';` | 用 `char s[] = "hi";` |
| 返回局部地址 | `return &local;` | 返回 `static`／堆内存／出参缓冲区 |
| 忘记 `free` | 循环里 `malloc` 不释放 | 配对释放，或用 `free_list` 一类封装 |
| 释放后使用 | `free(p); *p = 1;` | `free(p); p = NULL;` |
| 溢出比较 | `return a - b;` 传给 `qsort` | `return (a > b) - (a < b);` |

## 十三、练习题（含解题过程）

**第 1 题**：写一个函数，把数组里的元素全部翻倍，要求原地修改。

解题过程分三步：先确认要改原数组，所以形参只能是指针；再确认长度必须一起传；最后遍历时用指针算术而不新增下标变量。

```c
void double_all(int *arr, size_t n) {
    for (size_t i = 0; i < n; i++) *(arr + i) *= 2;
}
```

**第 2 题**：不用库函数，判断两个字符串是否相同。

关键是逐字节比较并在遇到 `'\0'` 时同时结束：

```c
int same(const char *a, const char *b) {
    while (*a && *b) {
        if (*a != *b) return 0;
        a++; b++;
    }
    return *a == *b;   // 都停在 '\0' 才相等
}
```

**第 3 题**：用二级指针删除单链表中所有值为 `target` 的节点。

难点是删头节点和删中间节点要统一处理。用二级指针指向“当前指针的位置”，就不需要单独判断头节点：

```c
void remove_all(Node **head, int target) {
    Node **pp = head;                 // pp 指向“指向当前节点的指针”
    while (*pp != NULL) {
        if ((*pp)->value == target) {
            Node *dead = *pp;
            *pp = dead->next;         // 直接改指针，等于摘掉节点
            free(dead);
        } else {
            pp = &(*pp)->next;        // 前进到下一个指针的地址
        }
    }
}
```

这段代码是理解二级指针价值的最好例子：**它让“修改指针”这件事本身可以被循环推进**。

## 收尾

指针的所有难点都能归到三个问题：**它指向谁、它现在还有效吗、改它能影响到谁**。把这三个问题问清楚，二级指针、动态内存、链表反转就都不再神秘。
