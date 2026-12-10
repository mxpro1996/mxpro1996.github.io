---
title: "第十五届预测点"
date: 2024-05-31T14:26:08+08:00
draft: false
slug: "0531"
categories: ["嵌入式与硬件"]
tags: ["嵌入式", "STM32"]
---

# 1. 双击按键
```c
void scanKeyUseStructAndTime(void)
{
	static struct keyState _key[4];
	
	//获取按键的最新状态
	_key[0].keyState = HAL_GPIO_ReadPin(GPIOB,GPIO_PIN_0);
	_key[1].keyState = HAL_GPIO_ReadPin(GPIOB,GPIO_PIN_1);
	_key[2].keyState = HAL_GPIO_ReadPin(GPIOB,GPIO_PIN_2);
	_key[3].keyState = HAL_GPIO_ReadPin(GPIOA,GPIO_PIN_0);
	
	//处理按键的最新状态
	for(int i=0;i<4;i++){
		switch (_key[i].judgeSate){
			//按键第一次按下
			case 0:
				if(_key[i].keyState == 0){
					//跳转按键的状态
					_key[i].judgeSate=1;
					//清空按键时间
					_key[i].keyTime=0;
				}
				break;
			//按键第二次按下 两次相隔10ms可以起到消抖作用	
			case 1:
				//按键再次按下 跳转按键状态
				if(_key[i].keyState == 0)
					_key[i].judgeSate=2;
				//上一次按键按下是抖动按下 属于无效状态 应该退回最开始的状态
				else 
					_key[i].judgeSate=0;
				break;
			//确定按键按下后的处理过程
			case 2:
				//等待松开过程,且非长按键
				if((_key[i].keyState==1) && _key[i].keyTime<30){	
					//可能双击按键的第一次，进入计时
					if(_key[i].doubleClickTimerFlag == 0) {
						_key[i].doubleClickTimerFlag = 1;
						_key[i].doubleClickTime = 0;
					}
					//在计时范围内又按了一次
					else{
						key[i].doubleFlag=1;//双击情况
						_key[i].doubleClickTimerFlag = 0;
					}
					_key[i].judgeSate = 0;
				}
				//松开且是长按键
				else if(_key[i].keyState==1 && _key[i].keyTime>=30)
				{
					_key[i].judgeSate = 0;
					key[i].longFlag = 1;
				
				}
				//按下 且为长按键
				else 
					_key[i].keyTime++;
				break;
		}
		//按键单次按下
		if(_key[i].doubleClickTimerFlag == 1 && _key[i].doubleClickTime >= 25) {
			key[i].flag = 1;
			_key[i].doubleClickTimerFlag = 0;
		}
		//按键双击 双击计时
		else if(_key[i].doubleClickTimerFlag == 1){
			_key[i].doubleClickTime++;
		}
	}
}
```

# 2. 串口不定长（两种方法）
```c
// RXNE+IDLE or DMA+IDLE
uint8_t RxBuffer[20];
__IO uint8_t RxCounter = 0;
uint8_t Rx_Temp;
void USER_UART_IDLECallback(UART_HandleTypeDef *huart);

/* Init
	__HAL_UART_ENABLE_IT(&huart1,UART_IT_IDLE);
	HAL_UART_Receive_IT(&huart1,(uint8_t*)&Rx_Temp,1);
	printf("HELLO WORLD!!\r\n");
*/

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
	if(huart->Instance == USART1){
		RxBuffer[RxCounter++] = Rx_Temp;
		HAL_UART_Receive_IT(&huart1,(uint8_t*)&Rx_Temp,1);
		// 记得这里一定要重新使能串口接收中断
	}
}

void USER_UART_IDLECallback(UART_HandleTypeDef *huart){
	if(huart->Instance == USART1){
		if(RESET != __HAL_UART_GET_FLAG(&huart1, UART_FLAG_IDLE)){
			USART1->RDR;	// 必须要读取数据寄存器，否则不能清除标志
			printf("%s\r\n",RxBuffer); // 将接收发送回去
			__HAL_UART_CLEAR_IDLEFLAG(huart); // 清中断标志
		}
	}
}

int fputc(int ch, FILE *f){
	HAL_UART_Transmit(&huart1, (uint8_t*) &ch,1,0xFF);
  	return ch;
}
// DMA is optional
```

# 3. 可编程电阻（MCP4017）
```C
// 0x5f,0x5e
void ADC_Process(void)
{
	u16 adc1_val,adc2_val;
	float volt_r37,volt_r38,volt_mcp;

	HAL_ADC_Start(&hadc1);
	volt_mcp=HAL_ADC_GetValue(&hadc1)/4096.0f*3.3f;
	
	HAL_ADC_Start(&hadc1);
	adc1_val=HAL_ADC_GetValue(&hadc1);
	volt_r38=adc1_val/4096.0f*3.3f;

	HAL_ADC_Start(&hadc2);
	adc2_val=HAL_ADC_GetValue(&hadc2);
	volt_r37=adc1_val/4096.0f*3.3f;
}
```
