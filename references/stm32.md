# STM32 系列寄存器约定与平台参考

## 外设基地址映射 (Memory Map)

### STM32F4xx (Cortex-M4)

| 总线 | 地址范围 | 外设 |
|------|---------|------|
| APB1 | 0x40000000–0x4000FFFF | TIM2/3/4/5/6/7/12/13/14, RTC, WWDG, IWDG, SPI2/3, USART2/3, UART4/5, I2C1/2/3, CAN1/2, DAC, PWR |
| APB2 | 0x40010000–0x4001FFFF | TIM1/8/9/10/11, USART1/6, SPI1, SYSCFG, EXTI, ADC1/2/3, SDIO |
| AHB1 | 0x40020000–0x4007FFFF | GPIOA–GPIOK, RCC, DMA1/2, CRC, ETH, OTG, FMC |
| AHB2 | 0x50000000–0x5000FFFF | DCMI, RNG, HASH, CRYP |
| AHB3 | 0xA0000000–0xA0000FFF | FSMC (external) |

### STM32F1xx (Cortex-M3)

| 总线 | 地址范围 | 外设 |
|------|---------|------|
| APB1 | 0x40000000 | TIM2/3/4/5/6/7, RTC, WWDG, IWDG, SPI2/3, USART2/3, I2C1/2, CAN1, USB, BKP, PWR |
| APB2 | 0x40010000 | TIM1/8/9/10/11, USART1, SPI1, EXTI, AFIO, ADC1/2/3, SDIO |
| AHB  | 0x40020000 | GPIOA–GPIOG, RCC, DMA1/2, CRC, ETH, OTG, FSMC |

### STM32H7xx (Cortex-M7)

外设地址分为多个域 (Domain D1/D2/D3)，CD (Core Domain) / CD1 (Core Domain 1) 等。具体地址需查阅对应型号的 RM。

## 外设时钟树约定

### 时钟源命名

| 缩写 | 全称 | 典型频率 |
|------|------|---------|
| HSI | High-Speed Internal | 16 MHz |
| HSE | High-Speed External | 4–26 MHz (常用 8/25 MHz) |
| LSI | Low-Speed Internal | 32 kHz |
| LSE | Low-Speed External | 32.768 kHz |
| PLL | Phase-Locked Loop | 配置决定 |
| SYSCLK | System Clock | 最大 168 MHz (F4) / 72 MHz (F1) |
| HCLK | AHB Bus Clock | SYSCLK / AHB_PRESC |
| PCLK1 | APB1 Bus Clock | HCLK / APB1_PRESC, ≤42 MHz (F4) |
| PCLK2 | APB2 Bus Clock | HCLK / APB2_PRESC, ≤84 MHz (F4) |
| TIMCLK | Timer Clock | PCLKx × 2 (if PCLKx prescaler ≠ 1) |

### 外设时钟使能寄存器约定

- AHB1 外设: `RCC->AHB1ENR`
- AHB2 外设: `RCC->AHB2ENR`
- APB1 外设: `RCC->APB1ENR`
- APB2 外设: `RCC->APB2ENR`
- 有对应的 `LPENR` (Low Power Enable Register) 用于 Sleep 模式

F1 系列时钟使能寄存器命名略有不同 (`RCC->APB2ENR` vs `RCC_APB2ENR_USART1EN` 等)，但功能相同。

## 寄存器访问约定

### CMSIS 位定义命名规范

STM32 CMSIS 头文件中的位定义遵循：
```
<PERIPHERAL>_<REGISTER>_<BITNAME>_Pos    → 位位置 (0-31)
<PERIPHERAL>_<REGISTER>_<BITNAME>_Msk    → 位掩码 ((1<<Pos))
<PERIPHERAL>_<REGISTER>_<BITNAME>        → 别名 (等于 _Msk)
```

示例: `USART_CR1_UE_Pos = 0`, `USART_CR1_UE_Msk = 0x00000001`

### __IO / __I / __O 修饰符

```c
#define __I   volatile const   /* Read-only */
#define __O   volatile         /* Write-only */
#define __IO  volatile         /* Read-write */
```

## 中断向量表约定

### 中断号映射 (STM32F4)

| 外设 | IRQn | IRQ Handler 名称 |
|------|------|-----------------|
| USART1 | 37 | USART1_IRQHandler |
| USART2 | 38 | USART2_IRQHandler |
| USART3 | 39 | USART3_IRQHandler |
| SPI1 | 35 | SPI1_IRQHandler |
| SPI2 | 36 | SPI2_IRQHandler |
| SPI3 | 51 | SPI3_IRQHandler |
| I2C1_EV | 31 | I2C1_EV_IRQHandler |
| I2C1_ER | 32 | I2C1_ER_IRQHandler |
| TIM2 | 28 | TIM2_IRQHandler |
| DMA1_Stream0 | 11 | DMA1_Stream0_IRQHandler |
| DMA2_Stream0 | 56 | DMA2_Stream0_IRQHandler |

注意：F1 系列使用 `DMA1_Channel1_IRQHandler` 风格而非 `DMA1_Stream0` 风格。

## 外设复位与时钟控制 (RCC)

### 外设复位寄存器
- AHB1: `RCC->AHB1RSTR`
- APB1: `RCC->APB1RSTR`
- APB2: `RCC->APB2RSTR`

一般在外设初始化前先复位以确保已知状态：
```c
RCC->APB2RSTR |= RCC_APB2RSTR_USART1RST;
RCC->APB2RSTR &= ~RCC_APB2RSTR_USART1RST;
```

## 常见外设基地址速查

| 外设 | 实例 | F4 基地址 | F1 基地址 |
|------|------|---------|---------|
| GPIOA | — | 0x40020000 | 0x40010800 |
| USART1 | — | 0x40011000 | 0x40013800 |
| USART2 | — | 0x40004400 | 0x40004400 |
| SPI1 | — | 0x40013000 | 0x40013000 |
| I2C1 | — | 0x40005400 | 0x40005400 |
| TIM1 | — | 0x40010000 | 0x40012C00 |
| ADC1 | — | 0x40012000 | 0x40012400 |
| DMA1 | — | 0x40026000 | 0x40020000 |
| DMA2 | — | 0x40026400 | 0x40020400 |
| RCC | — | 0x40023800 | 0x40021000 |

## 调试寄存器 (DBGMCU)

地址: 0xE0042000 (Core Debug 域)
用于调试时冻结定时器和看门狗：
```c
DBGMCU->CR |= DBGMCU_CR_DBG_SLEEP | DBGMCU_CR_DBG_STOP | DBGMCU_CR_DBG_STANDBY;
```
