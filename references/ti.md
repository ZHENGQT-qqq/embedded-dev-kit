# TI MSP430 / Tiva / C2000 参考

## MSP430 (16 位 RISC 内核)

超低功耗 16 位 MCU，广泛用于传感器和电池供电设备。

### 外设寄存器

- 寄存器定义在 `msp430xxx.h` 头文件中
- 8 位和 16 位寄存器混合，需要关注指令字宽度

```c
/* MSP430 — 直接寄存器操作 */
UCA0CTL1 |= UCSWRST;          /* USCI_A0 控制寄存器 1 — 进入复位状态 */
UCA0BRW = 104;                /* 波特率: 1 MHz / 9600 = 104.17 */
UCA0MCTL = UCBRS_1 | UCBRF_0; /* 调制控制 */
UCA0CTL1 &= ~UCSWRST;         /* 释放复位 */
UCA0IE |= UCRXIE;             /* 使能接收中断 */
```

### 低功耗模式

MSP430 核心功能是低功耗模式 (LPM0–LPM4.5)：
```c
__bis_SR_register(LPM3_bits | GIE);  /* 进入 LPM3，开启全局中断 */
__no_operation();                     /* 唤醒后从这里执行 */
```

## Tiva C 系列 / TM4C (Cortex-M4F)

TI 的 ARM Cortex-M 系列 (原 Stellaris)，使用 TivaWare 或 SimpleLink SDK。

### 外设访问

```c
/* TivaWare — 直接寄存器访问 */
ROM_SysCtlPeripheralEnable(SYSCTL_PERIPH_UART0);
ROM_GPIOPinConfigure(GPIO_PA0_U0RX);
ROM_GPIOPinTypeUART(GPIO_PORTA_BASE, GPIO_PIN_0 | GPIO_PIN_1);
ROM_UARTConfigSetExpClk(UART0_BASE, ROM_SysCtlClockGet(), 115200,
    UART_CONFIG_WLEN_8 | UART_CONFIG_STOP_ONE | UART_CONFIG_PAR_NONE);
UARTCharPut(UART0_BASE, 'A');
```

### TivaWare 命名约定

- 驱动库前缀: `ROM_` (存在 ROM 中的函数) 或直接调用（Flash 中的函数）
- 外设基地址: `XXX_BASE` (如 `UART0_BASE = 0x4000C000`)
- 位定义: `UART_CTL_UARTEN` 风格

## C2000 / Delfino / Piccolo (C28x DSP 内核)

32 位定点 DSP 内核，用于电机控制、数字电源、光伏逆变器。

### 外设寄存器

- 使用位域结构体 (bit-field struct) 访问外设，与 STM32 CMSIS 风格相似
- 寄存器定义在 `F2837xD_sci.h` 等头文件中

```c
/* C2000 — 位域结构体访问 */
SciaRegs.SCICCR.all = 0x0007;    /* 1 stop bit, no loopback, no parity, 8 char bits */
SciaRegs.SCICTL1.all = 0x0003;   /* enable TX, RX */
SciaRegs.SCIHBAUD.all = 0x0000;  /* 9600 baud @ 50 MHz LSPCLK */
SciaRegs.SCILBAUD.all = 0x00A2;
SciaRegs.SCICTL1.all = 0x0023;   /* release SCI from reset */
```

### 特殊特性

| 特性 | 说明 |
|------|------|
| CLA (Control Law Accelerator) | 独立的 32 位浮点协处理器 |
| TMU (Trigonometric Math Unit) | 硬件三角函数加速 |
| VCU (Viterbi/Complex Math Unit) | 复数运算和 Viterbi 解码 |
| ePWM | 增强型 PWM，支持死区、相移、跳闸区域 |
| ADC | 12/16 位高速 ADC，支持同步采样和过采样 |

### 注意

- C2000 的位域结构体访问方式在部分编译器（如 TI C28x compiler）上不能保证原子性
- 驱动代码通常使用 TI 的 C2000Ware SDK 而非裸寄存器
- 中断使用 PIE (Peripheral Interrupt Expansion) 控制器进行二级中断管理
- 时序控制 (delay) 需要基于 CPU 时钟周期精确定时
