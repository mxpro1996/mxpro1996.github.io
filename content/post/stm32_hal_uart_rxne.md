---
title: "[HAL] STM32 RXNE 接替Receive_IT"
date: 2024-06-14T14:33:33+08:00
draft: false
slug: "esp8266"
categories: ["嵌入式与硬件"]
tags: ["STM32", "嵌入式"]
---

## 关闭IRQHandler生成
详见Cubemx中NVIC内选项

## 关闭优化
手动切到"-O0"（不开优化）

## 中断接收
```c
void USART3_IRQHandler(void)                	//串口3中断服务程序
{
    u8 Res;
    if(__HAL_UART_GET_IT_SOURCE(&huart3, UART_IT_RXNE) != RESET)  //接收中断
    {
        Res = USART3->DR;	//读取接收到的数据
        USART3_RX_BUF[USART3_RX_STA]=Res;
     
//		USART1->DR = Res;
//		while(__HAL_UART_GET_FLAG(&huart1,UART_FLAG_TXE)!=SET){}

		
        if(USART3_RX_BUF[USART3_RX_STA] == 'K')  // 表示接收到了“OK"回应
        {
            if(USART3_RX_BUF[USART3_RX_STA - 1] == 'O')
            {
                Flag_USART3_receive_OK = 1;  //OK接收成功
            }
        }
        USART3_RX_STA++;
        if(USART3_RX_STA > (USART3_REC_LEN - 1))
            USART3_RX_STA = 0;
    }
}
```

## 超时中断（或空闲）
随便选一个定时器时基中断，作为串口结束超时判断。
