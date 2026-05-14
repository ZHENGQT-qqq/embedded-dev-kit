# 芯片手册解析完整工作流示例

以下展示从一个真实的芯片参考手册片段中提取外设寄存器信息的完整过程。

---

## 用户输入场景

用户提供 STM32F407 参考手册 RM0090 中 SPI 章节的关键页面文本：

```
30.9 SPI registers

30.9.1 SPI control register 1 (SPI_CR1)
Address offset: 0x00
Reset value: 0x0000

Bit 15 BIDIMODE: Bidirectional data mode enable
  0: 2-line unidirectional
  1: 1-line bidirectional
Bit 14 BIDIOE: Output enable in bidirectional mode
  0: Output disabled (receive only)
  1: Output enabled (transmit only)
Bits 13:12 CRCEN: Hardware CRC calculation enable
  0: CRC disabled (default)
  1: CRC enabled
Bit 11 CRCNEXT: CRC transfer next
  0: Next byte
  1: Next CRC
Bit 10 DFF: Data frame format
  0: 8-bit data frame format
  1: 16-bit data frame format
Bit 9 RXONLY: Receive only mode
  0: Full-duplex
  1: Output disabled (receive-only)
Bit 8 SSM: Software slave management
  0: Software slave management disabled
  1: Software slave management enabled
Bit 7 LSBFIRST: Frame format
  0: MSB first
  1: LSB first
Bit 6 SPE: SPI enable
  0: SPI disabled
  1: SPI enabled
Bits 5:3 BR[2:0]: Baud rate control
  000: fPCLK/2
  001: fPCLK/4
  010: fPCLK/8
  011: fPCLK/16
  100: fPCLK/32
  101: fPCLK/64
  110: fPCLK/128
  111: fPCLK/256
Bit 2 MSTR: Master selection
  0: Slave configuration
  1: Master configuration
Bit 1 CPOL: Clock polarity
  0: CK to 0 when idle
  1: CK to 1 when idle
Bit 0 CPHA: Clock phase
  0: First clock transition is first data capture edge
  1: Second clock transition is first data capture edge

30.9.2 SPI control register 2 (SPI_CR2)
Address offset: 0x04
Reset value: 0x0000

Bits 15:8 TXDMAEN: Tx buffer DMA enable
  0: Tx buffer DMA disabled
  1: Tx buffer DMA enabled
Bit 7 RXNEIE: RX buffer not empty interrupt enable
  0: RXNE interrupt masked
  1: RXNE interrupt enabled
...

30.9.4 SPI status register (SPI_SR)
Address offset: 0x08
Reset value: 0x0002

Bit 7 BSY: Busy flag
  0: SPI not busy
  1: SPI busy (communication or Tx buffer not empty)
Bit 6 OVR: Overrun flag
  0: No overrun
  1: Overrun occurred
...

SPI memory map:
SPI1 base: 0x40013000 (APB2)
SPI2 base: 0x40003800 (APB1)
SPI3 base: 0x40003C00 (APB1)
```

---

## 解析输出 — 宏定义格式

```c
/* ================================================================
   SPI Register Definitions — STM32F4xx
   Reference: RM0090 Rev 19, Section 30.9
   Bus: SPI1→APB2 (max 84 MHz), SPI2/3→APB1 (max 42 MHz)
   ================================================================ */

/* ── Base addresses ── */
#define SPI1_BASE           0x40013000UL
#define SPI2_BASE           0x40003800UL
#define SPI3_BASE           0x40003C00UL

/* ── Register offsets ── */
#define SPI_CR1_OFFSET      0x00   /* Control register 1 */
#define SPI_CR2_OFFSET      0x04   /* Control register 2 */
#define SPI_SR_OFFSET       0x08   /* Status register */
#define SPI_DR_OFFSET       0x0C   /* Data register */
#define SPI_CRCPR_OFFSET    0x10   /* CRC polynomial register */
#define SPI_RXCRCR_OFFSET   0x14   /* RX CRC register */
#define SPI_TXCRCR_OFFSET   0x18   /* TX CRC register */
#define SPI_I2SCFGR_OFFSET  0x1C   /* I2S configuration register */
#define SPI_I2SPR_OFFSET    0x20   /* I2S prescaler register */

/* ── Register absolute addresses (convenience macros) ── */
#define SPI1_CR1  (*(volatile uint32_t *)(SPI1_BASE + SPI_CR1_OFFSET))
#define SPI1_CR2  (*(volatile uint32_t *)(SPI1_BASE + SPI_CR2_OFFSET))
#define SPI1_SR   (*(volatile uint32_t *)(SPI1_BASE + SPI_SR_OFFSET))
#define SPI1_DR   (*(volatile uint32_t *)(SPI1_BASE + SPI_DR_OFFSET))
/* ... etc for SPI2, SPI3 ... */

/* ════════════════════════════════════════════════════════════════
   SPI_CR1 — Control Register 1 (offset 0x00, reset 0x0000)
   ════════════════════════════════════════════════════════════════ */

#define SPI_CR1_CPHA_Pos        0
#define SPI_CR1_CPHA_Msk        (0x1UL << SPI_CR1_CPHA_Pos)
#define SPI_CR1_CPHA            SPI_CR1_CPHA_Msk          /* alias for readability */

#define SPI_CR1_CPOL_Pos        1
#define SPI_CR1_CPOL_Msk        (0x1UL << SPI_CR1_CPOL_Pos)
#define SPI_CR1_CPOL            SPI_CR1_CPOL_Msk

#define SPI_CR1_MSTR_Pos        2
#define SPI_CR1_MSTR_Msk        (0x1UL << SPI_CR1_MSTR_Pos)
#define SPI_CR1_MSTR            SPI_CR1_MSTR_Msk

#define SPI_CR1_BR_Pos          3
#define SPI_CR1_BR_Msk          (0x7UL << SPI_CR1_BR_Pos)
#define SPI_CR1_BR_DIV2         0x0  /* fPCLK/2   */
#define SPI_CR1_BR_DIV4         0x1  /* fPCLK/4   */
#define SPI_CR1_BR_DIV8         0x2  /* fPCLK/8   */
#define SPI_CR1_BR_DIV16        0x3  /* fPCLK/16  */
#define SPI_CR1_BR_DIV32        0x4  /* fPCLK/32  */
#define SPI_CR1_BR_DIV64        0x5  /* fPCLK/64  */
#define SPI_CR1_BR_DIV128       0x6  /* fPCLK/128 */
#define SPI_CR1_BR_DIV256       0x7  /* fPCLK/256 */

#define SPI_CR1_SPE_Pos         6
#define SPI_CR1_SPE_Msk         (0x1UL << SPI_CR1_SPE_Pos)
#define SPI_CR1_SPE             SPI_CR1_SPE_Msk

#define SPI_CR1_LSBFIRST_Pos    7
#define SPI_CR1_LSBFIRST_Msk    (0x1UL << SPI_CR1_LSBFIRST_Pos)
#define SPI_CR1_LSBFIRST        SPI_CR1_LSBFIRST_Msk

#define SPI_CR1_SSM_Pos         8
#define SPI_CR1_SSM_Msk         (0x1UL << SPI_CR1_SSM_Pos)

#define SPI_CR1_RXONLY_Pos      9
#define SPI_CR1_RXONLY_Msk      (0x1UL << SPI_CR1_RXONLY_Pos)

#define SPI_CR1_DFF_Pos         10
#define SPI_CR1_DFF_Msk         (0x1UL << SPI_CR1_DFF_Pos)

#define SPI_CR1_CRCNEXT_Pos     11
#define SPI_CR1_CRCNEXT_Msk     (0x1UL << SPI_CR1_CRCNEXT_Pos)

#define SPI_CR1_CRCEN_Pos       12
#define SPI_CR1_CRCEN_Msk       (0x1UL << SPI_CR1_CRCEN_Pos)

#define SPI_CR1_BIDIOE_Pos      14
#define SPI_CR1_BIDIOE_Msk      (0x1UL << SPI_CR1_BIDIOE_Pos)

#define SPI_CR1_BIDIMODE_Pos    15
#define SPI_CR1_BIDIMODE_Msk    (0x1UL << SPI_CR1_BIDIMODE_Pos)

/* ════════════════════════════════════════════════════════════════
   SPI_CR2 — Control Register 2 (offset 0x04, reset 0x0000)
   ════════════════════════════════════════════════════════════════ */

#define SPI_CR2_RXDMAEN_Pos     0
#define SPI_CR2_RXDMAEN_Msk     (0x1UL << SPI_CR2_RXDMAEN_Pos)
#define SPI_CR2_TXDMAEN_Pos     1
#define SPI_CR2_TXDMAEN_Msk     (0x1UL << SPI_CR2_TXDMAEN_Pos)
#define SPI_CR2_SSOE_Pos        2
#define SPI_CR2_SSOE_Msk        (0x1UL << SPI_CR2_SSOE_Pos)
#define SPI_CR2_FRF_Pos         4
#define SPI_CR2_FRF_Msk         (0x1UL << SPI_CR2_FRF_Pos)
#define SPI_CR2_ERRIE_Pos       5
#define SPI_CR2_ERRIE_Msk       (0x1UL << SPI_CR2_ERRIE_Pos)
#define SPI_CR2_RXNEIE_Pos      6
#define SPI_CR2_RXNEIE_Msk      (0x1UL << SPI_CR2_RXNEIE_Pos)
#define SPI_CR2_TXEIE_Pos       7
#define SPI_CR2_TXEIE_Msk       (0x1UL << SPI_CR2_TXEIE_Pos)

/* ════════════════════════════════════════════════════════════════
   SPI_SR — Status Register (offset 0x08, reset 0x0002)
   ════════════════════════════════════════════════════════════════ */

#define SPI_SR_RXNE_Pos         0
#define SPI_SR_RXNE_Msk         (0x1UL << SPI_SR_RXNE_Pos)
#define SPI_SR_TXE_Pos          1
#define SPI_SR_TXE_Msk          (0x1UL << SPI_SR_TXE_Pos)
#define SPI_SR_CHSIDE_Pos       2
#define SPI_SR_CHSIDE_Msk       (0x1UL << SPI_SR_CHSIDE_Pos)
#define SPI_SR_UDR_Pos          3
#define SPI_SR_UDR_Msk          (0x1UL << SPI_SR_UDR_Pos)
#define SPI_SR_CRCERR_Pos       4
#define SPI_SR_CRCERR_Msk       (0x1UL << SPI_SR_CRCERR_Pos)
#define SPI_SR_MODF_Pos         5
#define SPI_SR_MODF_Msk         (0x1UL << SPI_SR_MODF_Pos)
#define SPI_SR_OVR_Pos          6
#define SPI_SR_OVR_Msk          (0x1UL << SPI_SR_OVR_Pos)
#define SPI_SR_BSY_Pos          7
#define SPI_SR_BSY_Msk          (0x1UL << SPI_SR_BSY_Pos)
#define SPI_SR_FRE_Pos          8
#define SPI_SR_FRE_Msk          (0x1UL << SPI_SR_FRE_Pos)
```

## 解析输出 — 结构体格式

```c
/* ================================================================
   SPI register map structure — matches hardware layout exactly
   ================================================================ */

typedef struct {
    __IO uint32_t CR1;        /* 0x00: Control register 1 */
    __IO uint32_t CR2;        /* 0x04: Control register 2 */
    __IO uint32_t SR;         /* 0x08: Status register */
    __IO uint32_t DR;         /* 0x0C: Data register (16-bit access) */
    __IO uint32_t CRCPR;      /* 0x10: CRC polynomial register */
    __IO uint32_t RXCRCR;     /* 0x14: RX CRC register */
    __IO uint32_t TXCRCR;     /* 0x18: TX CRC register */
    __IO uint32_t I2SCFGR;    /* 0x1C: I2S configuration register */
    __IO uint32_t I2SPR;      /* 0x20: I2S prescaler register */
} SPI_TypeDef;

/* Base address instances */
#define SPI1  ((SPI_TypeDef *)0x40013000UL)
#define SPI2  ((SPI_TypeDef *)0x40003800UL)
#define SPI3  ((SPI_TypeDef *)0x40003C00UL)

/* ════════════════════════════════════════════════════════════════
   Bit-field overlay for SPI_CR1 (using anonymous union)
   ════════════════════════════════════════════════════════════════ */

typedef union {
    uint32_t reg;
    struct {
        uint32_t CPHA      : 1;   /* bit  0: Clock phase */
        uint32_t CPOL      : 1;   /* bit  1: Clock polarity */
        uint32_t MSTR      : 1;   /* bit  2: Master selection */
        uint32_t BR        : 3;   /* bit  5-3: Baud rate control */
        uint32_t SPE       : 1;   /* bit  6: SPI enable */
        uint32_t LSBFIRST  : 1;   /* bit  7: Frame format */
        uint32_t SSM       : 1;   /* bit  8: Software slave management */
        uint32_t RXONLY    : 1;   /* bit  9: Receive only */
        uint32_t DFF       : 1;   /* bit 10: Data frame format */
        uint32_t CRCNEXT   : 1;   /* bit 11: CRC transfer next */
        uint32_t CRCEN     : 1;   /* bit 12: Hardware CRC enable */
        uint32_t           : 1;   /* bit 13: reserved (BIDIOE on some MCUs) */
        uint32_t BIDIOE    : 1;   /* bit 14: Output in bidirectional mode */
        uint32_t BIDIMODE  : 1;   /* bit 15: Bidirectional data mode */
        uint32_t           : 16;  /* bit 31-16: reserved */
    } b;
} SPI_CR1_Union;
```

---

## 解析输出 — 汇总信息

```c
/* ================================================================
   SPI Module Summary — STM32F407
   ================================================================ */

/*
 * SPI1:
 *   Base:     0x40013000
 *   Bus:      APB2 (max 84 MHz on STM32F407 @168MHz SYSCLK)
 *   Clock:    PCLK2
 *   IRQ:      SPI1_IRQn (IRQ number 35)
 *   DMA TX:   DMA2_Stream3, Channel 3
 *   DMA RX:   DMA2_Stream2, Channel 3
 *   Pins:     NSS→PA4(AF5), SCK→PA5(AF5), MISO→PA6(AF5), MOSI→PA7(AF5)
 *
 * SPI2:
 *   Base:     0x40003800
 *   Bus:      APB1 (max 42 MHz on STM32F407)
 *   Clock:    PCLK1
 *   IRQ:      SPI2_IRQn (IRQ number 36)
 *   DMA TX:   DMA1_Stream4, Channel 0
 *   DMA RX:   DMA1_Stream3, Channel 0
 *   Pins:     NSS→PB12(AF5), SCK→PB13(AF5), MISO→PB14(AF5), MOSI→PB15(AF5)
 *
 * SPI3:
 *   Base:     0x40003C00
 *   Bus:      APB1 (max 42 MHz)
 *   IRQ:      SPI3_IRQn (IRQ number 51)
 *   DMA TX:   DMA1_Stream5, Channel 0
 *   DMA RX:   DMA1_Stream0, Channel 0
 *   Pins:     NSS→PA15(AF6), SCK→PB3(AF6), MISO→PB4(AF6), MOSI→PB5(AF6)
 */

/* ── Initialization helper macros ── */

/* Build CR1 from named parameters (readable, compiler-optimized to constant) */
#define SPI_CR1_VAL(mode, cpol, cpha, br, lsbfirst)  \
    ( ((mode)     == SPI_MODE_MASTER ? SPI_CR1_MSTR : 0)  \
    | ((cpol)     == SPI_CPOL_HIGH   ? SPI_CR1_CPOL : 0)  \
    | ((cpha)     == SPI_CPHA_2EDGE  ? SPI_CR1_CPHA : 0)  \
    | ((br)       << SPI_CR1_BR_Pos)                       \
    | ((lsbfirst) ? SPI_CR1_LSBFIRST : 0) )

/* Clock configuration lookup table */
static const uint8_t spi_br_divisors[] = {2, 4, 8, 16, 32, 64, 128, 256};

static inline uint8_t spi_find_br_div(uint32_t pclk_hz, uint32_t target_hz)
{
    for (uint8_t br = 0; br < 8; br++) {
        if (pclk_hz / spi_br_divisors[br] <= target_hz) {
            return br;
        }
    }
    return 7;  /* slowest: PCLK/256 */
}
```

---

## 工作流总结

从手册文本到可编译代码的标准流程：

```
用户提供 PDF/文本
      │
      ▼
 识别外设模块 (SPI, UART, I2C...)
      │
      ▼
 提取: 基地址、寄存器偏移、位段定义、复位值
      │
      ▼
 补充: 时钟源、总线、中断号、DMA映射、引脚复用
      │
      ├──→ 格式A: 宏定义 (LL库/裸机开发)
      │
      ├──→ 格式B: 结构体位域 (HAL风格)
      │
      └──→ 汇总表: 模块级参考卡片
      │
      ▼
 生成初始化配置辅助宏/函数
      │
      ▼
 附带移植说明
```

当手册信息不完整时（缺少中断号、DMA映射、引脚复用信息），主动标注 `/* TODO: 查阅 datasheet 确认 */` 而非猜测。
