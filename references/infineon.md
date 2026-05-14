# Infineon XMC / PSOC 参考

## XMC 系列 (Cortex-M0/M4)

XMC 系列面向工业控制和电源转换，由 Infineon 的 DAVE IDE 或 ModusToolbox 支持。

### 外设寄存器访问

```c
/* XMC — CMSIS-like direct register access */
XMC_UART_CH0->TRB = data;       /* Transmit/Receive Buffer */
XMC_UART_CH0->CCR |= USIC_CH_CCR_RSIEN_Msk;  /* Enable receive interrupt */

/* 或使用 XMCLib (XMC Low-Level Library) */
XMC_UART_CH_Init(XMC_UART0_CH0, &uart_config);
XMC_UART_CH_Transmit(XMC_UART0_CH0, data);
```

### 外设特色 — USIC

XMC 的外设核心是 USIC (Universal Serial Interface Channel) — 一个可配置为 UART/SPI/I2C/LIN 的统一外设模块。寄存器布局对每种协议通用，通过模式配置区分。

### CCU4/CCU8 定时器

XMC 自带 CCU4 (Capture Compare Unit 4) 和 CCU8，专用于 PWM 生成和定时控制。寄存器结构与 STM32 TIM 完全不同。

## PSOC 系列 (Cortex-M0/M4 + 可编程数字/模拟)

PSOC 4/6 的独特之处在于 UDB (Universal Digital Block) — 可编程数字逻辑。

### 开发方式

- PSOC Creator: 原理图+代码，通过 Component Catalog 拖放 UART/SPI/I2C 等
- ModusToolbox: 支持 PSOC 6，使用 HAL 驱动或 PDL (Peripheral Driver Library)

### PDL 代码示例

```c
/* PSOC 6 — PDL (Peripheral Driver Library) */
Cy_GPIO_Pin_Init(P0_3, &pin_config);
Cy_SCB_UART_Init(SCB1, &uart_config, &uart_context);
Cy_SCB_UART_PutArray(SCB1, (void *)tx_data, length);
```

### 特殊注意

- PSOC 的引脚路由非常灵活（通过 HSIOM 寄存器），与 STM32 的 AF 机制类似但更强大
- CapSense 是 PSOC 的核心 IP，涉及专用硬件
- PSOC 6 有双核 (Cortex-M4 + Cortex-M0+)，代码需考虑核间通信 (IPC)
