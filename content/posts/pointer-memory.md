---
title: "指针中篇：栈、堆与动态内存"
date: 2026-11-29T10:30:00+08:00
draft: false
tags: ["C语言", "指针", "内存"]
categories: ["C语言系列"]
summary: "指针失效的根源几乎都在生命周期。搞清栈、堆、静态区、常量区的存活范围，malloc 那一族函数才用得对。"
ShowToc: true
---

指针出问题，八成不是语法错，而是**“它指向的东西已经不在了”**。这篇把内存分区和生命周期讲清楚，`malloc` 那一族函数就不再可怕。

## 本系列篇目

- [上篇：地址、类型与指针算术](/posts/pointer-basics/)
- **中篇（本篇）**：栈、堆与动态内存
- [进阶：指针与结构体](/posts/pointer-struct/)
- [实战：链表与指针](/posts/linked-list/)
- [延伸：常用数据结构](/posts/data-structures/)

## 一、内存分四块，存活范围完全不同

| 区域 | 存什么 | 谁释放 | 存活时间 |
|---|---|---|---|
| 栈 stack | 局部变量、函数参数 | 编译器自动 | 函数返回即销毁 |
| 堆 heap | `malloc` 系列申请的内存 | **程序员手动** | 直到 `free` |
| 静态区 | 全局变量、`static` 变量 | 程序结束 | 整个进程 |
| 常量区 | 字符串字面量 | 不可写 | 整个进程 |

指针本身不决定生命周期，**它指向谁，就继承了谁的寿命**。

## 二、最典型的悬垂：返回局部变量地址

```c
int *bad(void) {
    int local = 5;
    return &local;     // 函数一返回，local 所在栈帧就作废
}
```

调用者拿到的是一个指向“已经被回收的栈空间”的指针。它可能还能读到 5，直到下一次函数调用把这块内存覆盖 —— 这种 bug 极难复现，所以危害更大。

三种正确做法：

```c
int *ok1(void) { static int v = 5;  return &v; }   // 静态区，长期有效
int *ok2(void) { return malloc(sizeof(int)); }    // 堆，调用者负责 free
void ok3(int *out) { *out = 5; }                  // 出参，由调用者提供空间
```

## 三、malloc 家族的分工

| 函数 | 是否清零 | 关键点 |
|---|---|---|
| `malloc(n)` | 否 | 失败返回 `NULL`，必须判断 |
| `calloc(cnt, size)` | 是 | 适合数组，省掉 `memset` |
| `realloc(p, n)` | 保留原内容 | 可能搬家，**必须用临时变量接** |
| `free(p)` | — | `p` 必须来自这三个函数之一 |

```c
int *p = malloc(10 * sizeof *p);   // 用 sizeof *p 而不是 sizeof(int)
if (p == NULL) return -1;          // 一定要判空
p[0] = 1;
free(p);
p = NULL;                          // 立刻置空，防止悬垂
```

`sizeof *p` 这种写法在改类型时不需要同步改代码，是更稳的习惯。

## 四、四类错误，各有名字

| 错误 | 代码 | 后果 |
|---|---|---|
| 内存泄漏 | `while (1) { p = malloc(1); }` | 长时间运行吃满内存 |
| 野指针 | `int *p; *p = 1;` | 随机崩溃 |
| 悬垂指针 | `free(p); *p = 1;` | 数据错乱或崩溃 |
| 重复释放 | `free(p); free(p);` | 堆管理器崩溃 |

“释放后置空”能同时挡住后两类：对 `NULL` 再 `free` 是合法的空操作。

## 五、二级指针：在函数里改变调用者的指针

要在函数内让调用者的指针指向新内存，必须传**指针的地址**。

<figure>
  <img src="/images/double-pointer.png" alt="二级指针的指向关系">
  <figcaption>pp 指向 p，因此 **pp 能改 p 的值</figcaption>
</figure>

```c
int make_int(int **out, int value) {
    int *mem = malloc(sizeof *mem);
    if (mem == NULL) return -1;
    *mem = value;
    *out = mem;      // 改的是调用者的指针
    return 0;
}

int main(void) {
    int *p = NULL;
    if (make_int(&p, 7) == 0) printf("%d\n", *p);
    free(p);
}
```

## 六、完整案例：可增长的动态数组

这是 `realloc` 最实用的场景 —— 容量不够时按倍数扩容。

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    int    *data;
    size_t  len;
    size_t  cap;
} IntVec;

int vec_push(IntVec *v, int value) {
    if (v->len == v->cap) {
        size_t newcap = v->cap ? v->cap * 2 : 4;
        int *tmp = realloc(v->data, newcap * sizeof *tmp);
        if (tmp == NULL) return -1;   // 失败时原内存仍有效
        v->data = tmp;
        v->cap  = newcap;
    }
    v->data[v->len++] = value;
    return 0;
}

void vec_free(IntVec *v) {
    free(v->data);
    v->data = NULL;
    v->len = v->cap = 0;
}

int main(void) {
    IntVec v = {0};
    for (int i = 1; i <= 10; i++) vec_push(&v, i);
    for (size_t i = 0; i < v.len; i++) printf("%d ", v.data[i]);
    putchar('\n');
    vec_free(&v);
    return 0;
}
```

注意三个细节：`realloc` 结果先接临时变量、`len` 与 `cap` 分开维护、释放后把指针和计数一起清空。

## 七、嵌入式里的两条额外提醒

- **栈很小**。很多 MCU 的栈只有几 KB，`int buf[1024]` 这种局部数组直接爆栈，表现是复位或跑飞。大缓冲区放静态区或堆。
- **`malloc` 不一定可靠**。碎片化之后可能申请失败，所以要么启动时一次性分配、要么使用静态内存池，运行期避免频繁申请释放。

## 八、练习

**1.** 写 `char *dup_str(const char *s)`，用 `malloc` 复制一份字符串，调用者负责 `free`。

```c
char *dup_str(const char *s) {
    size_t n = 0;
    while (s[n]) n++;
    char *p = malloc(n + 1);
    if (!p) return NULL;
    for (size_t i = 0; i <= n; i++) p[i] = s[i];   // 连 '\0' 一起拷
    return p;
}
```

**2.** 指出这段代码的问题：`int *p = malloc(5); int *q = p + 1; free(q);`

正确答案是 `q` 不是 `malloc` 返回的地址，`free` 非法 —— 这是 `free` 最常见的误用之一。

下一篇：结构体里为什么要用指针，`->` 和 `(*p).` 到底谁快。
