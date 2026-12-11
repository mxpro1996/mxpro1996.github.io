---
title: "[MSVC] pack/align对齐与影子实例（一）"
date: 2026-12-10
draft: false
categories: ["编程与工具"]
description: "同头文件/声明与宏，但影子实例"
---

设想这样一个场景，TU A 和 TU B都参照include了`C.h`，编译也是一路畅通，检查结构体定义Pass。\
一上机就搞笑了，ctx->member直接发生错位了，错误捕获一般是Access Voilation或者说Linux的bus error，又或者NULL专属的prefetch error啥的。\
第一反应是到处排查，但从语义上如果看不出问题，那十之八九是预处理出问题了。\
甲：`SDK怎么会留隐性bug？`\
乙：`是不是你按F5运行的姿势不对`

## 自然对齐

基本类型按照自身的大小和对齐粒度，建立地址亲和性。\
数组元素连续排列，`sizeof(int)` 保证下一个元素仍然满足自然对齐。
```
int values[2];
```

| 类型    | sizeof | 自然对齐 | 数组步长 |
| ----- | ------ | ---- | ---- |
| QWORD | 8      | 8    | 8    |
| DWORD | 4      | 4    | 4    |
| WORD  | 2      | 2    | 2    |
| BYTE  | 1      | 1    | 1    |

## struct：布局调整
ABI在这里复刻了自然对齐，但为了细粒度允许我们调整成员布局，配合同类亲缘要求支持复合整体对齐，主要是两个工具：

### **Pack：内部装箱**

`pack(n)` 可以理解为调整内部装箱的最大粒度。它使用 1/2/4/8 四个级别的积木，控制成员紧凑排布时采用多大的组织单元。

```c
#pragma pack(N)
struct S {
    char a;
    int b;
};
#pragma pack()
```

| Pack    | 装箱推演                                                                                   | 总大小 |
| ------- | -------------------------------------------------------------------------------------- | --- |
| **N=8** | `QWORD(B1 · pad · pad · pad · INT0)`                                                   | 8   |
| **N=4** | `DWORD(B1 · pad · pad · pad)`<br>`DWORD(INT0)`                                         | 8   |
| **N=2** | `WORD(B1 · pad)`<br>`WORD(INT0[0:1])`<br>`WORD(INT0[2:3])`                             | 6   |
| **N=1** | `BYTE(B1)`<br>`BYTE(INT0[0])`<br>`BYTE(INT0[1])`<br>`BYTE(INT0[2])`<br>`BYTE(INT0[3])` | 5   |

这里 `B1` 表示一个字节的 `char`，`INT0` 表示四个字节的 `int`。

可以看到，随着装箱粒度从 QWORD 降到 BYTE，成员之间的 padding 逐渐减少，结构体也随之变紧凑。

注：`INT0[0:3]` 按内存中的字节顺序编号，不预设大小端。

### Align：整体亲缘

`align` 负责提高整个结构体的对齐要求。

```c
struct S {
    char a;
    int b;
} __attribute__((packed, aligned(4)));
```

这里 `packed` 负责内部成员紧凑排列，`aligned(4)` 提高结构体整体对齐要求。

结构体大小需要包含相应的尾部 padding，保证数组中的下一个元素仍然满足整体对齐要求。

```c
struct S values[2];
```

### 一些原理
1. 访存要求（常规的aligned(4)）：\
   硬件本身是不知道除了总线访存外的细节的，ABI从上层转译时从LDRB/LDR/LDM各类访存指令进行规划，\
   32位系统里大部分基本类型都是掩码屏蔽实现的定向读，奇地址违反4字节的存储单元编址：\
   也就是模4非0情况下，这个起点会导致两次屏蔽读中介DWORD的拼合。
2. DMA / 缓存相关（aligned(16/64)）\
    有时候采取这个16/64字节一个严格对齐，主要是和行缓存相关
3. 其实align滥用主要是由于经验性规则，基本很少上专业的profier做性能测试；\
   不能否认的是，很多DMA后者ring缓冲区严苛的16/32字节对齐，其实是软件层面给硬件擦屁股，\
   一些IP核在设计期间就导致了对于基准值的对齐地址，访存/缓存更加有亲和性，反作用于编程其实是取舍；\
    需要强一致性读，无论粒度都能高并发吞吐率也不是什么难事，**加钱上高端IP就行**。

## **Pragma**

MSVC 使用 `#pragma pack` 控制结构体成员的最大对齐粒度。

```c
#pragma pack(1)
// ...
#pragma pack()
```

`pack()` 恢复默认打包值，通常为 8，也可能受到 `/Zp[n]` 编译选项影响。

如果需要恢复调用方原有的状态，应使用 `push/pop`：

```c
#pragma pack(push, 1)
// ...
#pragma pack(pop)
```

两者的区别在于：`pack()` 恢复默认值，`pop` 恢复此前保存的值。

WDK 将常用组合封装成了预制头文件：

```c
#include <pshpack1.h>
// ...
#include <poppack.h>
```

此外还有 `pshpack2.h`、`pshpack4.h` 和 `pshpack8.h`。

**关键是保证 pack 状态成对恢复，避免污染后续包含的头文件和编译单元。**

## 影子实例

假设两个编译单元包含同一个头文件，而头文件中修改了 pack 状态，却没有正确恢复：
那么后续代码可能继承这个状态。

同一份结构体声明，在不同编译单元中产生不同的成员偏移和 `sizeof`。

源代码里只有一个类型，实际却出现了两个布局不同的视图。

```c
// A.c
#include "C.h"

// B.c
#include "C.h"

#pragma pack(1)
typedef struct {
    char a;
    int b;
} DEVICE_CONTEXT;
```
