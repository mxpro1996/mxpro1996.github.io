---
title: "#pragma pack与影子实例/视图"
date: 2026-12-10
draft: false
categories: ["编程与工具"]
description: "同头文件/声明与宏，但影子实例/视图"
---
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
设想这样一个场景，TU A 和 TU B都参照include了`C.h`，编译也是一路畅通，检查结构体定义Pass。\
一上机就搞笑了，ctx->member直接发生错位了，错误捕获一般是Access Voilation或者说Linux的bus error，又或者NULL专属的prefetch error啥的。\
第一反应是到处排查，但从语义上如果看不出问题，那十之八九是预处理出问题了。\
甲：`SDK怎么会留隐性bug？`\
乙：`是不是你按F5运行的姿势不对`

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

