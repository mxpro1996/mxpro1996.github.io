---
title: "[MSVC] 关于预处理污染的影子实例"
date: 2026-12-10
draft: false
categories: ["编程与工具"]
description: "同头文件/声明与宏，但是影子实例却藏在视图中"
---

首先设想这样一个场景，TU A 和 TU B都参照include了`C.h`，编译也是一路畅通，检查结构体定义Pass。

## Reaction
一上机就搞笑了，ctx->member直接发生错位了，错误捕获一般是Access Voilation或者说Linux的bus error，又或者NULL专属的prefetch error啥的。\
第一反应是到处排查，但从语义上如果看不出问题，那十之八九是预处理出问题了。
最大的灯下黑：\
甲：`SDK怎么会留隐性bug？`\
乙：`是不是你按F5运行的姿势不对`

## Cause
到了MSVC就不得不和#pragma打交道，一般是拿来关警告、配对齐还有防头文件递归：
最常见的是，这种用法随手就能写出来，但是不如push/pop类别规范。
```c
/* xxx.h */
#pragma pack(1)
// ...
#pragma pack()
```
紧凑目标值的影响域，手动收齐回pack()缺省的8或CL编译参数`/Zp[n]`的指定值。\
```c
/* yyy.h */
#include "xxx.h"

typedef struct _ {
  xxx InstanceOfxxx;
// 虽然yyy.h没有写pack()，但是对齐已经传染到
}yyy;
```
有时候尾部`#pragma pack()`，被include传染给某个TU的*.c源文件，那么就出现两个描述 (俗称影子实例/视图)。

## 到底什么是对齐？
一切以访存高效为目的，abi面向总线位数设定自然对齐序，也就是
```c
ABI Natural Alignment
        |
        +-- align: enlarge alignment requirement
        |
        +-- pack:  reduce member alignment constraint

struct {
  char x;
  int y;
}xxx;
normal:  sizeof(xxx) = char(x->4) + int(y->4)
aligned(n)/pack(n): sizeof() padding/left %n = 0
```



