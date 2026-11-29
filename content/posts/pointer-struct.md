---
title: "指针进阶：指针与结构体"
date: 2026-11-29T10:50:00+08:00
draft: false
tags: ["C语言", "指针", "结构体"]
categories: ["C语言系列"]
summary: "结构体让指针有了真正的用途：传参不拷贝、自引用成链表、按偏移读寄存器。这一篇把 ->、对齐、柔性数组和位域讲透。"
ShowToc: true
---

指针单独用起来没什么意思，真正干活的时候，它几乎总是和结构体一起出现。这篇讲清楚四件事：**怎么通过指针访问成员、为什么传结构体要用指针、结构体在内存里怎么排、以及嵌入式最常见的几种玩法**。

## 本系列篇目

- [上篇：地址、类型与指针算术](/posts/pointer-basics/)
- [中篇：栈、堆与动态内存](/posts/pointer-memory/)
- **进阶（本篇）**：指针与结构体
- [实战：链表与指针](/posts/linked-list/)
- [延伸：常用数据结构](/posts/data-structures/)

## 一、结构体就是自定义的内存布局

```c
struct Student {
    int  id;
    int  age;
    char name[8];
};
```

三个成员在内存里**紧挨着顺序排列**，结构体本身的地址就是第一个成员的地址偏移 0 处。

<figure>
  <img src="/images/struct-layout.png" alt="结构体成员的内存布局与偏移">
  <figcaption>id 在偏移 0，age 在偏移 4，name 在偏移 8</figcaption>
</figure>

## 二、`->` 只是 `(*p).` 的简写

```c
struct Student s = {1, 20, "Sun"};
struct Student *p = &s;

printf("%d\n", (*p).id);   // 等价写法，括号不能省
printf("%d\n", p->id);     // 常用写法
```

括号必须加，因为 `.` 的优先级高于 `*`：写成 `*p.id` 会被理解成 `*(p.id)`，而 `p` 是指针，没有 `id` 成员，直接编译报错。

| 写法 | 含义 | 使用场景 |
|---|---|---|
| `s.id` | 结构体变量的成员 | 栈上的对象 |
| `p->id` | 指针所指结构体的成员 | 几乎总是这个 |
| `(*p).id` | 同上，显式解引用 | 想强调语义时 |

## 三、传参：值拷贝 vs 指针

```c
struct Big { int buf[256]; };   // 1024 字节

void by_value(struct Big b);        // 每次调用拷 1KB
void by_ptr(const struct Big *b);   // 只传 8 字节地址
```

结论很直接：**结构体超过两三个字段，一律传指针**。加 `const` 表示“我只读，不改你的数据”，这是接口设计的标准做法。

```c
void print_student(const struct Student *s) {
    printf("%d %d %s\n", s->id, s->age, s->name);   // 只读访问
}
```

如果想在函数里改内容，去掉 `const` 即可；想改“指针本身”，才需要二级指针（见中篇）。

## 四、自引用结构体：链表的起点

结构体里可以放一个指向**自己这种类型**的指针，这叫自引用。这是链表、树、图的基础。

```c
typedef struct Node {
    int          value;
    struct Node *next;      // 这里必须写 struct Node，不能写 Node
} Node;
```

为什么不能写 `Node *next`？因为 `typedef` 的别名要到 `};` 之后才生效。用 `struct Node *` 这种“标签形式”可以在定义过程中引用自己。

```c
Node n1 = {1, NULL};
Node n2 = {2, NULL};
n1.next = &n2;              // 串起来
printf("%d\n", n1.next->value);   // 2
```

`n1.next->value` 的读法是：先取 `n1.next`（一个指针），再访问它指向对象的 `value`。连续 `->` 可以一直链下去。

## 五、结构体数组与指针遍历

```c
struct Student cls[3] = {
    {1, 20, "A"}, {2, 21, "B"}, {3, 22, "C"}
};

for (struct Student *p = cls; p < cls + 3; p++)
    printf("%d:%s\n", p->id, p->name);
```

指针每次加一，跨越的是**整个结构体**（这里是 `sizeof(struct Student)`），不是 4 字节。这正是上篇讲的“类型决定步长”的实际应用。

## 六、对齐：为什么 `sizeof` 比成员之和大

```c
struct A { char c; int i; };    // sizeof 通常是 8，不是 5
```

编译器为了让 `int` 落在 4 字节边界上，会在 `c` 后面插入 3 字节填充。规则是：**每个成员按自身大小对齐，结构体总大小按最大成员对齐**。

| 成员顺序 | `sizeof` | 说明 |
|---|---|---|
| `char; int` | 8 | char 后填充 3 字节 |
| `int; char` | 8 | 尾部填充 3 字节 |
| `char; char; int` | 8 | 两个 char 共占 4 字节前半 |

所以**把大成员放前面、小成员凑一起**能省内存。通信协议的结构体更要注意，对齐会直接改变字节序布局，必须用 `#pragma pack(1)` 或手动序列化。

计算成员偏移的标准方式是 `offsetof`：

```c
#include <stddef.h>
printf("%zu\n", offsetof(struct Student, name));   // 8
```

## 七、嵌入式最常见的三种玩法

**1. 柔性数组**：结构体末尾放一个长度未知的数组，一次 `malloc` 拿到头和内容。

```c
typedef struct {
    size_t len;
    char   data[];     // 必须是最后一个成员
} Packet;

Packet *pkt = malloc(sizeof(Packet) + 64);
if (pkt) {
    pkt->len = 64;
    pkt->data[0] = 0x01;
}
```

**2. 位域映射寄存器**：用结构体描述硬件寄存器位，比手写移位可读性强。

```c
typedef struct {
    volatile unsigned enable   : 1;
    volatile unsigned mode     : 2;
    volatile unsigned reserved : 5;
} CtrlReg;
```

`volatile` 不能省，否则编译器可能把读写优化掉，导致寄存器根本没被写入。

**3. 结构体指针做硬件地址映射**：

```c
#define GPIO_BASE 0x40020000UL
typedef struct { volatile unsigned moder; volatile unsigned odr; } Gpio;
Gpio *gpio = (Gpio *)GPIO_BASE;
gpio->odr = 1;     // 直接写寄存器
```

这是嵌入式里指针最“硬”的用法：把整块寄存器区域当成结构体来访问。

## 八、练习

**1.** 定义 `struct Point { int x, y; }`，写一个函数用指针交换两个点的坐标。

```c
void swap_point(struct Point *a, struct Point *b) {
    struct Point t = *a;   // 整体赋值，编译器会逐成员拷
    *a = *b;
    *b = t;
}
```

**2.** 用 `offsetof` 验证你的结构体里 `name` 的真实偏移，再和“成员大小相加”对比，看差了几个字节。

下一篇：把这些拼起来，做一条真正能跑的单链表。
