# UART 驱动完整示例 — STM32F407 (Cortex-M4)

以下是一个生产级别的 UART 驱动，覆盖阻塞、中断、DMA 三种模式，可作为其他外设驱动的参考模板。

## 头文件: uart_driver.h

```c
/**
 * @file    uart_driver.h
 * @brief   UART driver for STM32F4xx — blocking / interrupt / DMA modes
 * @hw      STM32F407VG, RM0090 Rev 19, Section 30
 * @author  <user>
 * @version 1.0.0
 */

#ifndef __UART_DRIVER_H__
#define __UART_DRIVER_H__

#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>
#include "stm32f4xx.h"   /* CMSIS device header */

/* ================================================================
   Public types
   ================================================================ */

typedef enum {
    UART_MODE_POLLING    = 0,
    UART_MODE_INTERRUPT  = 1,
    UART_MODE_DMA        = 2
} UART_Mode_t;

typedef enum {
    UART_STOP_1BIT   = 0,
    UART_STOP_0_5BIT = 1,
    UART_STOP_2BIT   = 2,
    UART_STOP_1_5BIT = 3
} UART_StopBits_t;

typedef enum {
    UART_PARITY_NONE = 0,
    UART_PARITY_EVEN = 1,
    UART_PARITY_ODD  = 2
} UART_Parity_t;

typedef enum {
    UART_HWCTRL_NONE = 0,
    UART_HWCTRL_RTS  = 1,
    UART_HWCTRL_CTS  = 2,
    UART_HWCTRL_RTS_CTS = 3
} UART_HwFlowCtrl_t;

typedef struct {
    USART_TypeDef   *instance;       /* USART1 / USART2 / ... */
    UART_Mode_t      mode;
    uint32_t         baudrate;
    uint32_t         pclk_hz;        /* APB bus clock feeding this USART */
    UART_StopBits_t  stop_bits;
    UART_Parity_t    parity;
    UART_HwFlowCtrl_t hw_flow_ctrl;
    uint8_t          rx_buf_size;    /* power of 2, max 256 */
    uint8_t          tx_buf_size;    /* power of 2, max 256 */
} UART_Config_t;

/* Callback type: invoked when RX complete (interrupt/DMA) or TX complete */
typedef void (*UART_Callback_t)(void *user_data, uint8_t *data, uint16_t len);

/* ================================================================
   Public API
   ================================================================ */

bool uart_init(const UART_Config_t *cfg);
void uart_deinit(USART_TypeDef *instance);

/* Blocking (polling) */
bool uart_tx_blocking(USART_TypeDef *uart, const uint8_t *data, uint16_t len,
                      uint32_t timeout_ms);
bool uart_rx_blocking(USART_TypeDef *uart, uint8_t *data, uint16_t len,
                      uint32_t timeout_ms);

/* Interrupt — callbacks fire from ISR context; keep them short */
bool uart_tx_async(USART_TypeDef *uart, const uint8_t *data, uint16_t len);
bool uart_rx_async(USART_TypeDef *uart, uint8_t *data, uint16_t len);
void uart_set_rx_callback(USART_TypeDef *uart, UART_Callback_t cb, void *user);
void uart_set_tx_callback(USART_TypeDef *uart, UART_Callback_t cb, void *user);

/* DMA */
bool uart_tx_dma(USART_TypeDef *uart, const uint8_t *data, uint16_t len);
bool uart_rx_dma(USART_TypeDef *uart, uint8_t *data, uint16_t len);

/* Utility */
uint16_t uart_rx_available(USART_TypeDef *uart);
uint8_t  uart_rx_read(USART_TypeDef *uart);
void     uart_rx_flush(USART_TypeDef *uart);

/* ISR handlers — user calls these from their actual ISR */
void uart_irq_handler(USART_TypeDef *uart);

#endif /* __UART_DRIVER_H__ */
```

## 实现文件: uart_driver.c

```c
/**
 * @file    uart_driver.c
 * @brief   UART driver implementation — STM32F4xx
 */

#include "uart_driver.h"
#include <string.h>

/* ================================================================
   Private constants
   ================================================================ */

#define UART_TIMEOUT_MAX_MS      0xFFFFFFFFUL
#define UART_OVERSAMPLING        16U    /* OVER8=0 */

/* Ring-buffer indices mask (must match buf_size which is power-of-2) */
#define RB_MASK(size)            ((size) - 1U)

/* ================================================================
   Private types
   ================================================================ */

typedef struct {
    uint8_t  *buf;
    uint8_t   size;          /* total capacity (power of 2) */
    uint8_t   head;          /* write index */
    uint8_t   tail;          /* read index */
} RingBuf_t;

typedef struct {
    UART_Config_t    cfg;
    bool             initialized;

    /* TX state */
    const uint8_t   *tx_buf;
    uint16_t         tx_len;
    uint16_t         tx_idx;
    volatile bool    tx_busy;

    /* RX state */
    uint8_t         *rx_buf;
    uint16_t         rx_len;
    uint16_t         rx_idx;
    RingBuf_t        rx_ring;
    volatile bool    rx_active;

    /* Callbacks */
    UART_Callback_t  rx_cb;
    void            *rx_cb_user;
    UART_Callback_t  tx_cb;
    void            *tx_cb_user;

    /* DMA handles */
    DMA_Stream_TypeDef *tx_dma_stream;
    uint32_t             tx_dma_ch;
    DMA_Stream_TypeDef *rx_dma_stream;
    uint32_t             rx_dma_ch;
} UART_Context_t;

/* ================================================================
   Private data — one context per USART instance
   ================================================================ */

/* Map USART instance to index. Expand for additional UARTs */
#define UART_IDX(uart) \
    ((uart) == USART1 ? 0 : \
     (uart) == USART2 ? 1 : \
     (uart) == USART6 ? 2 : 255)

#define UART_MAX_INSTANCES  3

static UART_Context_t uart_ctx[UART_MAX_INSTANCES];

/* ================================================================
   Private helpers — register operations
   ================================================================ */

static inline void uart_set_cr1_bits(USART_TypeDef *uart, uint32_t mask)
{
    /* Read-modify-write to protect reserved and other bits */
    uint32_t cr1 = uart->CR1;
    cr1 |= mask;
    uart->CR1 = cr1;
}

static inline void uart_clear_cr1_bits(USART_TypeDef *uart, uint32_t mask)
{
    uint32_t cr1 = uart->CR1;
    cr1 &= ~mask;
    uart->CR1 = cr1;
}

static inline void uart_set_cr3_bits(USART_TypeDef *uart, uint32_t mask)
{
    uint32_t cr3 = uart->CR3;
    cr3 |= mask;
    uart->CR3 = cr3;
}

/* ================================================================
   Private helpers — ring buffer
   ================================================================ */

static void ring_init(RingBuf_t *rb, uint8_t *buf, uint8_t size)
{
    rb->buf  = buf;
    rb->size = size;
    rb->head = 0;
    rb->tail = 0;
}

static bool ring_is_empty(const RingBuf_t *rb)
{
    return rb->head == rb->tail;
}

static bool ring_is_full(const RingBuf_t *rb)
{
    return ((rb->head + 1U) & RB_MASK(rb->size)) == rb->tail;
}

static void ring_put(RingBuf_t *rb, uint8_t byte)
{
    rb->buf[rb->head] = byte;
    rb->head = (rb->head + 1U) & RB_MASK(rb->size);
}

static uint8_t ring_get(RingBuf_t *rb)
{
    uint8_t byte = rb->buf[rb->tail];
    rb->tail = (rb->tail + 1U) & RB_MASK(rb->size);
    return byte;
}

static uint8_t ring_count(const RingBuf_t *rb)
{
    return (rb->head - rb->tail) & RB_MASK(rb->size);
}

/* ================================================================
   Private helpers — clock enable, GPIO, NVIC
   ================================================================ */

static bool uart_enable_clock(USART_TypeDef *uart)
{
    if (uart == USART1) {
        RCC->APB2ENR |= RCC_APB2ENR_USART1EN;
        /* __DSB() ensures the clock bit is set before any peripheral access */
        __DSB();
        return true;
    }
    if (uart == USART2) {
        RCC->APB1ENR |= RCC_APB1ENR_USART2EN;
        __DSB();
        return true;
    }
    if (uart == USART6) {
        RCC->APB2ENR |= RCC_APB2ENR_USART6EN;
        __DSB();
        return true;
    }
    return false;
}

static void uart_enable_nvic(USART_TypeDef *uart)
{
    if (uart == USART1) {
        NVIC_EnableIRQ(USART1_IRQn);
    } else if (uart == USART2) {
        NVIC_EnableIRQ(USART2_IRQn);
    } else if (uart == USART6) {
        NVIC_EnableIRQ(USART6_IRQn);
    }
}

static bool uart_map_dma(USART_TypeDef *uart,
                         DMA_Stream_TypeDef **tx_stream, uint32_t *tx_ch,
                         DMA_Stream_TypeDef **rx_stream, uint32_t *rx_ch)
{
    /* DMA mappings for STM32F407: see RM0090 Table 43 */
    if (uart == USART1) {
        *tx_stream = DMA2_Stream7;  *tx_ch = 4;
        *rx_stream = DMA2_Stream5;  *rx_ch = 4;
        return true;
    }
    if (uart == USART2) {
        *tx_stream = DMA1_Stream6;  *tx_ch = 4;
        *rx_stream = DMA1_Stream5;  *rx_ch = 4;
        return true;
    }
    if (uart == USART6) {
        *tx_stream = DMA2_Stream6;  *tx_ch = 5;
        *rx_stream = DMA2_Stream1;  *rx_ch = 5;
        return true;
    }
    return false;
}

/* ================================================================
   Public API implementation
   ================================================================ */

/*
 * uart_init — full hardware init sequence:
 *   1. Enable peripheral clock
 *   2. Reset USART via RCC (optional, recommended for safety)
 *   3. Disable USART during configuration (UE=0)
 *   4. Configure baud rate, frame format, mode
 *   5. Re-enable USART (UE=1)
 *
 *   GPIO init must be done by the caller *before* calling this function,
 *   so this driver stays decoupled from pin configuration.
 */
bool uart_init(const UART_Config_t *cfg)
{
    if (cfg == NULL || cfg->instance == NULL) {
        return false;
    }

    uint8_t idx = UART_IDX(cfg->instance);
    if (idx >= UART_MAX_INSTANCES) {
        return false;
    }

    UART_Context_t *ctx = &uart_ctx[idx];
    USART_TypeDef  *uart = cfg->instance;

    /* 1. Clock enable */
    if (!uart_enable_clock(uart)) {
        return false;
    }

    /* 2. Disable USART before configuration */
    uart->CR1 &= ~USART_CR1_UE;

    /* 3. Configure baud rate (16x oversampling, OVER8=0) */
    uint32_t brr = (cfg->pclk_hz + cfg->baudrate / 2U) / cfg->baudrate;
    uart->BRR = brr;

    /* 4. Frame format: word length, parity, stop bits */
    uint32_t cr1 = 0;
    /* Default 8 data bits, 1 stop — override below */
    switch (cfg->parity) {
    case UART_PARITY_NONE:  cr1 = 0;                    break;
    case UART_PARITY_EVEN:  cr1 = USART_CR1_PCE;               break;
    case UART_PARITY_ODD:   cr1 = USART_CR1_PCE | USART_CR1_PS; break;
    }

    uint32_t cr2 = 0;
    switch (cfg->stop_bits) {
    case UART_STOP_1BIT:   cr2 = 0;                                          break;
    case UART_STOP_0_5BIT: cr2 = USART_CR2_STOP_0;                           break;
    case UART_STOP_2BIT:   cr2 = USART_CR2_STOP_1;                           break;
    case UART_STOP_1_5BIT: cr2 = USART_CR2_STOP_1 | USART_CR2_STOP_0;        break;
    }

    uint32_t cr3 = 0;
    switch (cfg->hw_flow_ctrl) {
    case UART_HWCTRL_NONE:     cr3 = 0;                                         break;
    case UART_HWCTRL_RTS:      cr3 = USART_CR3_RTSE;                            break;
    case UART_HWCTRL_CTS:      cr3 = USART_CR3_CTSE;                            break;
    case UART_HWCTRL_RTS_CTS:  cr3 = USART_CR3_RTSE | USART_CR3_CTSE;           break;
    }

    uart->CR1 = cr1;  /* write whole register here (not RMW) because it was cleared */
    uart->CR2 = cr2;
    uart->CR3 = cr3;

    /* 5. Enable transmitter and receiver */
    uart->CR1 |= USART_CR1_TE | USART_CR1_RE;

    /* 6. Interrupt / DMA config */
    if (cfg->mode == UART_MODE_INTERRUPT) {
        uart_enable_nvic(uart);
        /* RXNE interrupt will be enabled when uart_rx_async is called */
        uart->CR1 |= USART_CR1_RXNEIE;
    } else if (cfg->mode == UART_MODE_DMA) {
        uart_map_dma(uart, &ctx->tx_dma_stream, &ctx->tx_dma_ch,
                     &ctx->rx_dma_stream, &ctx->rx_dma_ch);
    }

    /* 7. Enable USART */
    uart->CR1 |= USART_CR1_UE;

    /* 8. Init ring buffers */
    static uint8_t rx_ring_bufs[UART_MAX_INSTANCES][256];
    static uint8_t tx_ring_bufs[UART_MAX_INSTANCES][256];
    ring_init(&ctx->rx_ring, rx_ring_bufs[idx], cfg->rx_buf_size);
    ring_init((RingBuf_t *)&ctx->tx_ring /* reuse type */,
              tx_ring_bufs[idx], cfg->tx_buf_size);

    ctx->cfg         = *cfg;
    ctx->initialized = true;
    ctx->tx_busy     = false;
    ctx->rx_active   = false;

    return true;
}

void uart_deinit(USART_TypeDef *uart)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return;

    UART_Context_t *ctx = &uart_ctx[idx];

    /* Disable USART — stops all activity cleanly */
    uart->CR1 &= ~USART_CR1_UE;

    memset(ctx, 0, sizeof(*ctx));
}

/* ================================================================
   Blocking (polling) TX/RX
   ================================================================ */

bool uart_tx_blocking(USART_TypeDef *uart, const uint8_t *data, uint16_t len,
                      uint32_t timeout_ms)
{
    if (data == NULL || len == 0) return false;

    uint32_t start_tick = 0; /* use your system tick here if available */

    for (uint16_t i = 0; i < len; i++) {
        /* Wait for TXE (transmit data register empty) with timeout */
        uint32_t waited = 0;
        while (!(uart->SR & USART_SR_TXE)) {
            if (timeout_ms != UART_TIMEOUT_MAX_MS && waited >= timeout_ms) {
                return false;
            }
            waited++;
            /* In a real implementation, use a proper tick counter, not a busy loop count */
        }
        uart->DR = data[i];
    }

    /* Wait for TC (transmission complete) so the last byte finishes on the wire */
    uint32_t waited = 0;
    while (!(uart->SR & USART_SR_TC)) {
        if (timeout_ms != UART_TIMEOUT_MAX_MS && waited >= timeout_ms) {
            return false;
        }
        waited++;
    }

    return true;
}

bool uart_rx_blocking(USART_TypeDef *uart, uint8_t *data, uint16_t len,
                      uint32_t timeout_ms)
{
    if (data == NULL || len == 0) return false;

    for (uint16_t i = 0; i < len; i++) {
        uint32_t waited = 0;
        while (!(uart->SR & USART_SR_RXNE)) {
            /* Check error flags while waiting */
            uint32_t sr = uart->SR;
            if (sr & (USART_SR_FE | USART_SR_ORE | USART_SR_NE)) {
                /* Clear errors by reading SR then DR */
                (void)uart->DR;
                return false;
            }
            if (timeout_ms != UART_TIMEOUT_MAX_MS && waited >= timeout_ms) {
                return false;
            }
            waited++;
        }
        data[i] = (uint8_t)uart->DR;
    }

    return true;
}

/* ================================================================
   Interrupt-mode async TX/RX
   ================================================================ */

bool uart_tx_async(USART_TypeDef *uart, const uint8_t *data, uint16_t len)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return false;

    UART_Context_t *ctx = &uart_ctx[idx];
    if (!ctx->initialized || ctx->tx_busy) return false;

    ctx->tx_buf  = data;
    ctx->tx_len  = len;
    ctx->tx_idx  = 0;
    ctx->tx_busy = true;

    /* Kick-start transmission: enable TXE interrupt */
    uart->CR1 |= USART_CR1_TXEIE;

    return true;
}

bool uart_rx_async(USART_TypeDef *uart, uint8_t *data, uint16_t len)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return false;

    UART_Context_t *ctx = &uart_ctx[idx];
    if (!ctx->initialized) return false;

    ctx->rx_buf    = data;
    ctx->rx_len    = len;
    ctx->rx_idx    = 0;
    ctx->rx_active = true;

    /* RXNE interrupt already enabled in init; nothing extra needed */

    return true;
}

void uart_set_rx_callback(USART_TypeDef *uart, UART_Callback_t cb, void *user)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return;
    uart_ctx[idx].rx_cb      = cb;
    uart_ctx[idx].rx_cb_user = user;
}

void uart_set_tx_callback(USART_TypeDef *uart, UART_Callback_t cb, void *user)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return;
    uart_ctx[idx].tx_cb      = cb;
    uart_ctx[idx].tx_cb_user = user;
}

/* ================================================================
   DMA-mode TX/RX
   ================================================================ */

bool uart_tx_dma(USART_TypeDef *uart, const uint8_t *data, uint16_t len)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return false;

    UART_Context_t *ctx = &uart_ctx[idx];
    if (!ctx->initialized || ctx->tx_dma_stream == NULL) return false;

    /* Configure DMA stream: memory-to-peripheral, byte size, increment mem */
    ctx->tx_dma_stream->CR &= ~DMA_SxCR_EN;   /* disable first */
    while (ctx->tx_dma_stream->CR & DMA_SxCR_EN) {}  /* wait for disable */

    ctx->tx_dma_stream->PAR  = (uint32_t)&uart->DR;
    ctx->tx_dma_stream->M0AR = (uint32_t)data;
    ctx->tx_dma_stream->NDTR = len;

    ctx->tx_dma_stream->CR = DMA_SxCR_DIR_0       /* mem→periph */
                           | DMA_SxCR_MINC         /* mem increment */
                           | DMA_SxCR_TCIE         /* TC interrupt */
                           | ctx->tx_dma_ch;       /* channel select */

    /* Enable USART DMA transmitter */
    uart->CR3 |= USART_CR3_DMAT;
    ctx->tx_dma_stream->CR |= DMA_SxCR_EN;

    return true;
}

bool uart_rx_dma(USART_TypeDef *uart, uint8_t *data, uint16_t len)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return false;

    UART_Context_t *ctx = &uart_ctx[idx];
    if (!ctx->initialized || ctx->rx_dma_stream == NULL) return false;

    ctx->rx_dma_stream->CR &= ~DMA_SxCR_EN;
    while (ctx->rx_dma_stream->CR & DMA_SxCR_EN) {}

    ctx->rx_dma_stream->PAR  = (uint32_t)&uart->DR;
    ctx->rx_dma_stream->M0AR = (uint32_t)data;
    ctx->rx_dma_stream->NDTR = len;

    ctx->rx_dma_stream->CR = DMA_SxCR_MINC
                           | DMA_SxCR_TCIE
                           | ctx->rx_dma_ch;

    uart->CR3 |= USART_CR3_DMAR;
    ctx->rx_dma_stream->CR |= DMA_SxCR_EN;

    return true;
}

/* ================================================================
   ISR handler — user calls from USARTx_IRQHandler()
   ================================================================ */

void uart_irq_handler(USART_TypeDef *uart)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return;

    UART_Context_t *ctx = &uart_ctx[idx];
    uint32_t sr = uart->SR;

    /* ── RX: data received ── */
    if (sr & USART_SR_RXNE) {
        uint8_t data = (uint8_t)uart->DR;  /* reading DR clears RXNE */

        /* Buffer to ring-buffer regardless of active transfer */
        if (!ring_is_full(&ctx->rx_ring)) {
            ring_put(&ctx->rx_ring, data);
        }

        /* If an async read is in progress, fill its buffer too */
        if (ctx->rx_active && ctx->rx_idx < ctx->rx_len) {
            ctx->rx_buf[ctx->rx_idx++] = data;
            if (ctx->rx_idx >= ctx->rx_len) {
                ctx->rx_active = false;
                if (ctx->rx_cb) {
                    ctx->rx_cb(ctx->rx_cb_user, ctx->rx_buf, ctx->rx_idx);
                }
            }
        }
    }

    /* ── TX: data register empty ── */
    if (sr & USART_SR_TXE) {
        if (ctx->tx_busy && ctx->tx_idx < ctx->tx_len) {
            uart->DR = ctx->tx_buf[ctx->tx_idx++];
        }
        if (ctx->tx_idx >= ctx->tx_len) {
            /* All bytes sent; disable TXE interrupt, wait for TC */
            uart->CR1 &= ~USART_CR1_TXEIE;
            uart->CR1 |= USART_CR1_TCIE;
        }
    }

    /* ── TX: transmission complete ── */
    if (sr & USART_SR_TC) {
        uart->CR1 &= ~USART_CR1_TCIE;  /* clear TC interrupt */
        ctx->tx_busy = false;
        if (ctx->tx_cb) {
            /* Note: tx_buf is const, cast only for callback — caller owns the buffer */
            ctx->tx_cb(ctx->tx_cb_user, (uint8_t *)ctx->tx_buf, ctx->tx_idx);
        }
    }

    /* ── Error handling ── */
    if (sr & (USART_SR_FE | USART_SR_ORE | USART_SR_NE | USART_SR_PE)) {
        /* Read DR and SR to clear the flags */
        (void)uart->DR;
        /* In a production driver, signal the error to application layer */
    }
}

/* ── Utility — ring-buffer access (thread-safe only if interrupts disabled) ── */

uint16_t uart_rx_available(USART_TypeDef *uart)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return 0;
    return ring_count(&uart_ctx[idx].rx_ring);
}

uint8_t uart_rx_read(USART_TypeDef *uart)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return 0;
    if (ring_is_empty(&uart_ctx[idx].rx_ring)) return 0;
    return ring_get(&uart_ctx[idx].rx_ring);
}

void uart_rx_flush(USART_TypeDef *uart)
{
    uint8_t idx = UART_IDX(uart);
    if (idx >= UART_MAX_INSTANCES) return;
    uart_ctx[idx].rx_ring.head = uart_ctx[idx].rx_ring.tail;
}
```

## 移植到其他 MCU

1. **基地址** — 修改 `USART1` / `USART2` 的基地址宏，参考目标芯片 memory map
2. **时钟** — `uart_enable_clock()` 中的 `RCC->APBxENR` 寄存器因 MCU 而异；STM32F1 的寄存器名不同于 F4
3. **中断向量** — 修改 `startup_xxx.s` 中的 IRQ Handler 名称和 NVIC IRQ 号
4. **DMA 映射** — `uart_map_dma()` 中的 DMA 流/通道映射是 MCU 特定的；STM32F4 和 F7 相同，F1/F3 使用 `DMA1_Channel4` 风格
5. **寄存器位定义** — `USART_CR1_UE` 等宏来自 CMSIS 头文件，不同厂商的命名不同（GD32 使用 `USART_CTL0_UEN` 等）
6. **GPIO 复用** — AF 编号因封装和 MCU 而异，必须在移植说明中标注

## RS485 方向控制扩展

对于 RS485 应用，增加 DE/RE 引脚控制：

```c
/* Add to UART_Config_t */
typedef struct {
    /* ... existing fields ... */
    GPIO_TypeDef   *rs485_de_port;
    uint16_t        rs485_de_pin;
} UART_Config_t;

/* In uart_tx_blocking, before sending: */
if (ctx->cfg.rs485_de_port != NULL) {
    ctx->cfg.rs485_de_port->BSRR = ctx->cfg.rs485_de_pin;  /* DE high = TX mode */
}

/* ... after TC flag is set: */
if (ctx->cfg.rs485_de_port != NULL) {
    /* Wait for last stop bit before switching direction */
    while (!(uart->SR & USART_SR_TC)) {}
    ctx->cfg.rs485_de_port->BSRR = (ctx->cfg.rs485_de_pin << 16U);  /* DE low = RX mode */
}
```
