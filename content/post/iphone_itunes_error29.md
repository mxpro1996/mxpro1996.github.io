---
title: "【IPhone】无原装电池解决Itunes报错29"
date: 2026-07-08T10:24:58+08:00
draft: false
slug: "iphone_diy_guide01"
categories: ["安全与逆向"]
tags: ["刷机", "逆向", "硬件电路"]
---
Itunes/爱思对旧机型（iPhone 4s）刷机常见错误29，是电池附带IC通信失败，多发于替换第三方电池后。
往年的处理方式，都是去寻找年久失修的原装电池救急。但近年Checkm8通过劫持启动链，给出了新解法。

### 概述（以A5为例）
A5作为CHECKM8里特例，需要RP2040/Arduino这些MCU参与时序注入实现pwnDFU劫持。对于Legacy-IOS-Kit的使用，这里不多赘述。详细可见该链接的利用描述：\
[Checkm8-A5](https://github.com/LukeZGD/Legacy-iOS-Kit/wiki/checkm8-a5) \
上面提到一个Y形线，也就是需要带外供电的OTG线，有小伙伴可能会选择购买该线缆或自制PCB实现。\
在setupapp社区下，使用OTG转接头+USB自制线外供电的新解已经是老生常谈。
![](/images/checkm8-a5.webp)

### 另一个新解（USB转串口模块 + 杜邦线）
但是本质上我们只需要让PICO能接从设备同时，保持住自身供电就行。为什么非要是自制供电线呢？作为EE/CS的嵌入式工程师，我想各位手上不会缺少CH340或者其他的USB转串口模块。\
直接用这些串口模块/调试器从排针供电即可。

### 后记
相信各位的checkm8环境已经部署完毕，那么无论是OTA/SHSH降级613或者说平刷935都畅通无阻，不会再触发标准刷机的电池重置流程，也就不会被错误29卡住。
