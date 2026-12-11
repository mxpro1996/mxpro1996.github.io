---
title: "[MSVC] 关于预处理污染的影子实例"
date: 2026-12-10
draft: false
categories: ["编程与工具"]
description: "同头文件/声明与宏，但影子实例"
---

首先设想这样一个场景，TU A 和 TU B都参照include了`C.h`，编译也是一路畅通，检查结构体定义Pass。

## Reaction
一上机就搞笑了，ctx->member直接发生错位了，错误捕获一般是Access Voilation或者说Linux的bus error，又或者NULL专属的prefetch error啥的。\
第一反应是到处排查，但从语义上如果看不出问题，那十之八九是预处理出问题了。
最大的灯下黑：\
甲：`SDK怎么会留隐性bug？`\
乙：`是不是你按F5运行的姿势不对`

## 自然对齐

ABI 为基本类型规定自然对齐。基本类型按照自身的大小和对齐粒度，建立地址亲和性。\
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

ABI 允许我们调整成员布局，主要是两个工具：

- `pack`：调整内部成员的最大对齐约束。
- `align`：提高结构体整体的对齐要求。

两者职责不同：`pack` 管内部装箱，`align` 管整体亲缘。

### Pack：内部装箱

`pack(n)` 可以理解为调整内部装箱的最大粒度。它限制成员采用的最大装箱值。

其实就是几个类型的积木，1/2/4/8四阶别控制成员的紧凑排布应该以多大的单元

```
#pragma pack(1)
struct S {
    char a;
    int b;
};
#pragma pack()
```

原本 `int` 需要满足自然对齐，现在成员可以紧跟在 `char` 后面。

这相当于打破基本类型原有的自然排布，换取更紧凑的结构体布局。

### Align：整体亲缘

`align` 负责提高整个结构体的对齐要求。

```
struct S {
    char a;
    int b;
} __attribute__((packed, aligned(4)));
```

这里 `packed` 负责内部成员紧凑排列，`aligned(4)` 提高结构体整体对齐要求。

结构体大小需要包含相应的尾部 padding，保证数组中的下一个元素仍然满足整体对齐要求。

```
struct S values[2];
```

## Pragma

MSVC 常见的 pragma：

```
#pragma warning(push)
#pragma warning(pop)

#pragma once

#pragma pack(n)
```

`#pragma pack()` 恢复默认打包值，通常为 8，也可能受到 `/Zp[n]` 影响。

它与下面的写法并不等价：

```
#pragma pack(push, 1)
// ...
#pragma pack(pop)
```

`push/pop` 会保存并恢复调用方原有的 pack 状态；直接使用 `pack()` 则恢复默认打包值。

WDK 提供了预制头文件：

```
#include <pshpack1.h>
// ...
#include <poppack.h>
```

以及 `pshpack2.h`、`pshpack4.h`、`pshpack8.h`。

使用时应注意成对恢复，避免将布局状态泄漏给后续代码。

## 影子实例

假设两个编译单元包含同一个头文件：

```
// A.c
#include "C.h"

// B.c
#include "C.h"
```

而头文件中修改了 pack 状态，却没有正确恢复：

```
#pragma pack(1)

typedef struct {
    char a;
    int b;
} DEVICE_CONTEXT;

// 忘记恢复
```

那么后续代码可能继承这个状态。

同一份结构体声明，在不同编译单元中产生不同的成员偏移和 `sizeof`。

源代码里只有一个类型，实际却出现了两个布局不同的视图。
