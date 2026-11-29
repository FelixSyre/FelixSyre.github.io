---
title: "指针上篇：地址、类型与指针算术"
date: 2026-11-29T10:10:00+08:00
draft: false
tags: ["C语言", "指针"]
categories: ["C语言系列"]
summary: "把指针拆成三个问题：它是什么、类型决定什么、加减走多远。搞清这三件事，后面的内存和链表才有地基。"
ShowToc: true
---

这是指针系列的第一篇，只解决**最基础的三件事**：指针存的是什么、类型决定了什么、`+1` 到底走了多远。这三件事没立住，后面谈内存管理和链表都是空中楼阁。

## 本系列篇目

- **上篇（本篇）**：地址、类型与指针算术
- 中篇：[栈、堆与动态内存](/posts/pointer-memory/)
- 进阶：[指针与结构体](/posts/pointer-struct/)
- 实战：[链表与指针](/posts/linked-list/)
- 延伸：[常用数据结构](/posts/data-structures/)

## 一、变量住在哪

内存被切成字节，每个字节有一个编号，这个编号叫**地址**。变量不是“凭空存在”，它占据一段连续的地址空间。

```c
int a = 42;
printf("%p\n", (void *)&a);   // 类似 0061FF1C，就是 a 的起始地址
```

指针是**另一个变量**，它里面装的不是数字本身，而是别人的地址。

<figure>
  <img src="/images/pointer-memory.png" alt="指针指向变量所在的内存格子">
  <figcaption>p 的值是 0x1004，即变量 a 的起始地址</figcaption>
</figure>

```c
int a = 42;
int *p = &a;      // p 里存着 a 的地址

printf("%d\n", *p);   // 42
*p = 100;             // a 变成 100
```

## 二、两个运算符，互为逆运算

| 写法 | 读法 | 结果类型 |
|---|---|---|
| `&a` | 取 a 的地址 | `int *` |
| `*p` | 沿 p 的地址取值 | `int` |
| `&p` | 取指针自己的地址 | `int **` |

`*&a` 等于 `a`，`&*p` 等于 `p`（只要 p 有效）。这条恒等式能帮你验证自己有没有绕晕。

## 三、声明怎么读：星号属于变量

```c
int *a, b;    // a 是 int*，b 是 int
int *a, *b;   // 两个都是指针
```

读声明的通用方法：**从变量名往外读**。

```c
int (*fp)(int);   // fp 是“指向函数的指针”，该函数接受 int、返回 int
int *arr[5];      // arr 是“5 个元素的数组”，每个元素是 int*
```

`const` 的位置决定谁不能改：

| 写法 | 含义 |
|---|---|
| `const int *p` | 不能通过 p 改指向的值，p 本身可以改指向 |
| `int *const p` | p 不能再指向别处，但可以通过 p 改值 |
| `const int *const p` | 两者都不能改 |

## 四、类型决定步长

指针的类型不是注释，它决定三件事：**指向的对象多大、解引用时怎么解释、加减时走多远**。

<figure>
  <img src="/images/pointer-step.png" alt="不同类型指针的步长对比">
  <figcaption>p + 1 的跨度等于 sizeof(*p)</figcaption>
</figure>

| 类型 | `sizeof(*p)` | `p + 1` 偏移 |
|---|---|---|
| `char *` | 1 | 1 字节 |
| `short *` | 2 | 2 字节 |
| `int *` | 4 | 4 字节 |
| `double *` | 8 | 8 字节 |
| `struct Node *` | 结构体大小 | 一个结构体 |

```c
int arr[3] = {10, 20, 30};
int *p = arr;

printf("%d\n", *(p + 1));   // 20，不是 14
```

如果误用 `char *` 去遍历 `int` 数组，每步只走 1 字节，取出来的值会是乱码式的结果 —— 这就是“类型不匹配”最隐蔽的后果。

## 五、指针算术只有四个合法动作

1. `p + n`、`p - n`：偏移 n 个元素，必须落在同一数组内（或末尾后一位）
2. `p++`、`p--`：等价于 `p += 1`
3. `p1 - p2`：得到元素个数，**不是字节数**
4. `p1 < p2`、`p1 == p2`：同一数组内比较位置

```c
int arr[5] = {1, 2, 3, 4, 5};
int *begin = &arr[0];
int *end   = &arr[5];          // 合法的“末尾后一位”

printf("%td\n", end - begin);  // 5，元素个数

for (int *it = begin; it != end; it++)
    printf("%d ", *it);        // 1 2 3 4 5
```

用 `end = &arr[5]` 这种“尾后指针”做循环上界，是 C 里最干净的写法，不需要额外记长度。

## 六、指针与数组：语法糖与陷阱

`a[i]` 在标准里的定义就是 `*(a + i)`，所以 `i[a]` 也能编译，因为加法可交换。

```c
int a[3] = {1, 2, 3};
printf("%d %d\n", a[1], *(a + 1));   // 都是 2
```

但两者有本质差异：

| 对比 | `int a[3]` | `int *p` |
|---|---|---|
| `sizeof` | 12 | 8（64 位指针本身） |
| 可赋值 | 不行（数组名是常量地址） | 可以 |
| 传参后 | 退化成指针 | 仍是指针 |

```c
void f(int arr[10]) {
    printf("%zu\n", sizeof(arr));   // 8，不是 40
}
```

**数组作形参时会退化成指针**，长度在传参那一刻就丢了。所以必须额外传 `n`：

```c
void print_all(const int *arr, size_t n) {
    for (size_t i = 0; i < n; i++) printf("%d ", arr[i]);
}
```

## 七、三个高频错误

```c
int *p;            // 野指针：值是随机的
*p = 1;            // 未定义行为

int *q = 3;        // 把整数当地址用
*q = 1;            // 编译警告，运行时段错误

int a = 5;
int *r = &a;
free(r);           // 错误：这块内存不是 malloc 来的
```

正确做法：初始化成 `NULL`，用之前判断，用完置空。

```c
int *p = NULL;
if (p != NULL) *p = 1;
```

## 八、练习

**1. 手写 `strlen`**：用指针走到 `'\0'`，再相减得长度。

```c
size_t my_strlen(const char *s) {
    const char *p = s;
    while (*p) p++;
    return (size_t)(p - s);
}
```

**2. 用指针求数组和**，不许出现 `arr[i]`。

```c
int sum(const int *arr, size_t n) {
    int s = 0;
    for (const int *p = arr; p < arr + n; p++) s += *p;
    return s;
}
```

下一篇继续：指针为什么能指向堆内存、`malloc` 之后又为什么会失效。
