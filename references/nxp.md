# NXP Kinetis / LPC / i.MX RT 参考

## Kinetis 系列 (Cortex-M0+/M4/M7)

Kinetis 使用 Freescale/NXP 的 SDK (KSDK) 或 MCUXpresso SDK。

### 外设寄存器命名

- 与 STM32 风格不同，使用 `XXX_REG_BIT` 命名
- 定义在 `MKxxF512.h` 或 `MKLxxZ4.h` 头文件中

### 时钟系统

- Kinetis 使用 MCG (Multipurpose Clock Generator) 取代传统的 RCC
- 时钟模式: FEI / FEE / FBI / FBE / PEE / PBE / BLPI / BLPE

### GPIO

```c
/* Kinetis: GPIO 使用 PCR (Pin Control Register) */
PORTB->PCR[18] = PORT_PCR_MUX(1) | PORT_PCR_DSE_MASK;
GPIOB->PDDR |= (1 << 18);   /* pin direction */
GPIOB->PCOR = (1 << 18);    /* clear output (set low) */
GPIOB->PSOR = (1 << 18);    /* set output (set high) */
GPIOB->PTOR = (1 << 18);    /* toggle output */
```

## LPC 系列 (Cortex-M0+/M3/M4)

LPC 使用 LPCOpen 或 MCUXpresso SDK。

### 外设寄存器

```c
/* LPC17xx/40xx — legacy style */
LPC_UART0->THR = ch;
LPC_UART0->IER = UART_IER_THRE | UART_IER_RLS;

/* LPC8xx/54xxx — MCUXpresso SDK */
USART_WriteByte(DEMO_USART, ch);
```

### 引脚功能选择

LPC 使用 IOCON (I/O Configuration) 寄存器：
```c
Chip_IOCON_PinMuxSet(LPC_IOCON, 0, 2, IOCON_FUNC1 | IOCON_MODE_INACT);
```

## i.MX RT 系列 (Cortex-M7)

i.MX RT 是跨界 MCU（Cortex-M7 @ 600 MHz+），对代码生成需注意：

### 内存布局
- ITCM: 32 KB (放关键代码和 ISR)
- DTCM: 32 KB (放关键数据)
- OCRAM: 256/512 KB
- SDRAM: 外部 (大容量但慢)

### 外设访问
- 使用 MCUXpresso SDK，API 风格与 Kinetis/LPC 一致
- 寄存器定义在 `MIMXRTxxxx.h` 中

### 性能注意事项
- Flash (QSPI/OSPI) 比内部 RAM 慢很多 — 关键代码必须放 ITCM
- Cache (L-Cache) 配置影响 Flash 执行性能
- D-Cache 一致性 — DMA 缓冲区需要 Cache 维护操作
