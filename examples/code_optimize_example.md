# 嵌入式 C 代码优化示例

以下示例展示常见嵌入式代码缺陷及优化方案，均基于真实项目场景。

---

## 示例 1: 寄存器访问缺少 volatile

### 原始代码（有问题）
```c
/* LED connected to GPIOB pin 12 */
uint32_t *gpioa_odr = (uint32_t *)0x40020014;

void led_on(void)
{
    *gpioa_odr |= (1 << 12);
    delay_ms(100);
    *gpioa_odr &= ~(1 << 12);
}
```

**问题：**
1. 缺少 `volatile` — 编译器可能将两次写入合并为一次，LED 不闪烁
2. 变量名 `gpioa_odr` 但注释说 GPIOB — 混淆
3. 未使用读-改-写保护
4. 用 `uint32_t *` 指向外设地址，但没有 volatile 时编译器可以自由 reorder、合并、甚至消除这些访存
5. 每次调用重新计算地址，实际上一旦赋过值就不需要重新赋

### 优化后
```c
/* LED on GPIOB pin 12 — BSRR avoids RMW hazards */
#define GPIOB_BSRR  (*(volatile uint32_t *)0x40020418)
#define GPIOB_BSRR_SET(n)  ((uint32_t)(1U << (n)))
#define GPIOB_BSRR_RESET(n) ((uint32_t)(1U << ((n) + 16U)))

void led_on(void)
{
    GPIOB_BSRR = GPIOB_BSRR_SET(12);
}

void led_off(void)
{
    GPIOB_BSRR = GPIOB_BSRR_RESET(12);
}

void led_toggle(void)
{
    /* Use ODR if BSRR-based toggle not available */
    volatile uint32_t *odr = (volatile uint32_t *)0x40020414;
    *odr ^= (1U << 12);
}
```

**改进点：**
- `volatile` 确保每次访问都生成真实的内存读写指令
- 使用 `BSRR` 寄存器做原子位操作（写1置位，写1到高16位复位），天然避免读-改-写竞争
- 宏 `GPIOB_BSRR_SET/RESET` 语义清晰

---

## 示例 2: 死循环缺少超时保护

### 原始代码（有问题）
```c
void flash_erase_sector(uint32_t sector_addr)
{
    FLASH->CR |= FLASH_CR_SER;           /* sector erase enable */
    FLASH->AR = sector_addr;             /* sector address */
    FLASH->CR |= FLASH_CR_STRT;          /* start erase */

    while (FLASH->SR & FLASH_SR_BSY) {   /* wait for completion */
        /* If hardware hangs, this loops forever → watchdog reset */
    }
}
```

**问题：**
- 无超时保护 — Flash 操作失败或硬件异常时看门狗会复位系统
- 没有检查 Flash 操作是否被允许（写保护、PGSERR 等）
- 无错误状态检查

### 优化后
```c
#define FLASH_TIMEOUT_MS  500U

typedef enum {
    FLASH_OK = 0,
    FLASH_ERR_TIMEOUT,
    FLASH_ERR_WRITE_PROTECTED,
    FLASH_ERR_PROGRAMMING,
    FLASH_ERR_PARALLELISM,
    FLASH_ERR_PGS,
    FLASH_ERR_WRPERR
} FlashStatus_t;

static FlashStatus_t flash_wait_ready(uint32_t timeout_ms)
{
    uint32_t tick_start = HAL_GetTick();  /* or your system tick */

    while (FLASH->SR & FLASH_SR_BSY) {
        if ((HAL_GetTick() - tick_start) >= timeout_ms) {
            return FLASH_ERR_TIMEOUT;
        }
        /* Optional: feed watchdog here if needed
           IWDG->KR = 0xAAAA; */
    }

    /* Check error flags after BSY clears */
    uint32_t sr = FLASH->SR;
    if (sr & FLASH_SR_WRPERR)  return FLASH_ERR_WRITE_PROTECTED;
    if (sr & FLASH_SR_PGSERR)  return FLASH_ERR_PROGRAMMING;
    if (sr & FLASH_SR_PGPERR)  return FLASH_ERR_PARALLELISM;
    if (sr & FLASH_SR_PGAERR)  return FLASH_ERR_PGS;

    return FLASH_OK;
}

FlashStatus_t flash_erase_sector(uint32_t sector_addr)
{
    /* Ensure no ongoing operation */
    FlashStatus_t status = flash_wait_ready(FLASH_TIMEOUT_MS);
    if (status != FLASH_OK) return status;

    /* Unlock if needed (assuming already unlocked) */

    FLASH->CR &= ~FLASH_CR_PSIZE;  /* clear parallelism bits */
    FLASH->CR |= FLASH_CR_PSIZE_1; /* x32 parallelism on STM32F4 */
    FLASH->CR |= FLASH_CR_SER;
    FLASH->AR = sector_addr;
    FLASH->CR |= FLASH_CR_STRT;

    /* Memory barrier to ensure the STRt bit is written before next read */
    __DSB();

    status = flash_wait_ready(FLASH_TIMEOUT_MS);

    FLASH->CR &= ~FLASH_CR_SER;  /* clear SER bit */
    return status;
}
```

---

## 示例 3: ISR 中调用不可重入函数

### 原始代码（有问题）
```c
void USART1_IRQHandler(void)
{
    if (USART1->SR & USART_SR_RXNE) {
        uint8_t ch = USART1->DR;
        printf("RX: 0x%02X\n", ch);         /* ❌ printf in ISR */
        if (ch == '\r') {
            printf("New command received\n"); /* ❌ blocking, not reentrant */
        }
    }
}
```

**问题：**
- `printf` 通常不是可重入的（内部有 buffer、锁）
- `printf` 可能依赖中断来发送数据（如果 stdout 映射到 UART），导致死锁或优先级反转
- ISR 执行时间太长，阻塞其他中断

### 优化后
```c
/* Ring buffer for ISR → main thread communication */
#define CMD_BUF_SIZE 64
static volatile uint8_t  cmd_buf[CMD_BUF_SIZE];
static volatile uint8_t  cmd_head = 0;
static volatile uint8_t  cmd_tail = 0;
static volatile bool     cmd_ready = false;

void USART1_IRQHandler(void)
{
    if (USART1->SR & USART_SR_RXNE) {
        uint8_t ch = (uint8_t)USART1->DR;

        uint8_t next = (cmd_head + 1U) % CMD_BUF_SIZE;
        if (next != cmd_tail) {    /* buffer not full */
            cmd_buf[cmd_head] = ch;
            cmd_head = next;
            if (ch == '\r') {
                cmd_ready = true;  /* signal main loop */
            }
        }
    }

    /* Overrun error: read DR to clear */
    if (USART1->SR & USART_SR_ORE) {
        (void)USART1->DR;
    }
}

/* In main loop or a low-priority task: */
void process_commands(void)
{
    if (cmd_ready) {
        /* Copy out of ISR buffer with interrupts temporarily disabled */
        uint8_t local_buf[CMD_BUF_SIZE];
        uint8_t len = 0;

        __disable_irq();
        while (cmd_tail != cmd_head && len < CMD_BUF_SIZE) {
            local_buf[len++] = cmd_buf[cmd_tail];
            cmd_tail = (cmd_tail + 1U) % CMD_BUF_SIZE;
        }
        cmd_ready = false;
        __enable_irq();

        log_message("RX: %.*s\n", len, local_buf); /* Safe printf in thread context */
        dispatch_command(local_buf, len);
    }
}
```

---

## 示例 4: 未初始化变量

### 原始代码（有问题）
```c
typedef struct {
    uint16_t frequency;
    uint16_t duty_cycle;
    uint8_t  polarity;
} PWM_Config_t;

void pwm_init(PWM_Config_t cfg)
{
    /* cfg.polarity might be uninitialized garbage
       if caller forgot to set it */
    TIM1->CCER |= (cfg.polarity << 1);  /* random bit shift! */
}
```

**问题：**
- 按值传递结构体，调用方可能部分初始化
- 缺少参数校验
- 位偏移基于未验证的输入

### 优化后
```c
/* Safe defaults pattern */
#define PWM_DEFAULT_CONFIG  { \
    .frequency = 10000,       \
    .duty_cycle = 50,         \
    .polarity = 0             \
}

typedef enum {
    PWM_POL_ACTIVE_HIGH = 0,
    PWM_POL_ACTIVE_LOW  = 1
} PWM_Polarity_t;

typedef struct {
    uint16_t       frequency;
    uint16_t       duty_cycle;
    PWM_Polarity_t polarity;
} PWM_Config_t;

bool pwm_init(const PWM_Config_t *cfg)
{
    if (cfg == NULL) {
        return false;
    }

    /* Parameter validation */
    if (cfg->frequency == 0 || cfg->frequency > 1000000) {
        return false;
    }
    if (cfg->duty_cycle > 100) {
        return false;
    }
    if (cfg->polarity != PWM_POL_ACTIVE_HIGH &&
        cfg->polarity != PWM_POL_ACTIVE_LOW) {
        return false;
    }

    /* Use validated values */
    if (cfg->polarity == PWM_POL_ACTIVE_LOW) {
        TIM1->CCER |= TIM_CCER_CC1P;
    } else {
        TIM1->CCER &= ~TIM_CCER_CC1P;
    }

    return true;
}

/* Caller usage: */
PWM_Config_t cfg = PWM_DEFAULT_CONFIG;
cfg.frequency = 50000;  /* override only what's needed */
pwm_init(&cfg);
```

---

## 示例 5: 整数溢出

### 原始代码（有问题）
```c
uint32_t calculate_timeout_us(uint16_t prescaler, uint16_t period)
{
    /* If prescaler=65535 and period=65535, product = 0xFFFE0001 > 2^32 */
    return (prescaler * period) / (SystemCoreClock / 1000000UL);
}
```

**问题：**
- `prescaler * period` 在 32 位范围内可能溢出
- `SystemCoreClock / 1000000UL` 可能损失精度

### 优化后
```c
uint32_t calculate_timeout_us(uint32_t prescaler, uint32_t period)
{
    /* Promote to 64-bit for the multiplication */
    uint64_t product = (uint64_t)prescaler * (uint64_t)period;
    uint64_t clk_mhz = SystemCoreClock / 1000000ULL;

    if (clk_mhz == 0) {
        return 0;  /* safeguard against division by zero */
    }

    uint64_t result = product / clk_mhz;

    /* Clamp to uint32_t range */
    if (result > UINT32_MAX) {
        return UINT32_MAX;
    }

    return (uint32_t)result;
}
```

---

## 示例 6: 速度优化 — 位操作 vs 除法

### 原始代码
```c
uint32_t crc32_byte(uint8_t byte, uint32_t crc)
{
    crc ^= byte;
    for (int i = 0; i < 8; i++) {
        if (crc & 1) {
            crc = (crc >> 1) ^ 0xEDB88320;
        } else {
            crc >>= 1;
        }
    }
    return crc;
}

uint32_t crc32_buffer(const uint8_t *buf, size_t len)
{
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < len; i++) {
        crc = crc32_byte(buf[i], crc);
    }
    return crc ^ 0xFFFFFFFF;
}
```

### 优化后 — 查找表法（空间换时间）
```c
/* Pre-computed CRC32 lookup table — 1 KB in Flash */
static const uint32_t crc32_table[256] = {
    0x00000000, 0x77073096, 0xEE0E612C, 0x990951BA,
    0x076DC419, 0x706AF48F, 0xE963A535, 0x9E6495A3,
    /* ... full 256 entries ... */
    0x5A05DF1B, 0x2D02EF8D
};

uint32_t crc32_fast(const uint8_t *buf, size_t len)
{
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < len; i++) {
        crc = crc32_table[(crc ^ buf[i]) & 0xFF] ^ (crc >> 8);
    }
    return crc ^ 0xFFFFFFFF;
}
/* Speedup: ~5x on Cortex-M4 (bit-band vs LUT)
   Tradeoff: +1 KB Flash, 0 bytes RAM */
```

---

## 示例 7: 结构体对齐优化

### 原始代码（浪费 RAM）
```c
/* sizeof = 24 bytes on ARM (lots of padding) */
typedef struct {
    uint8_t  status;    /* 1 byte + 3 padding */
    uint32_t timestamp; /* 4 bytes */
    uint8_t  channel;   /* 1 byte + 1 padding */
    uint16_t value;     /* 2 bytes */
    uint32_t address;   /* 4 bytes */
    uint8_t  flags;     /* 1 byte + 3 padding */
    uint8_t  reserved;  /* 1 byte + 3 padding (at end) */
    uint32_t checksum;  /* 4 bytes */
} SensorData_t;
```

### 优化后（重组成员减少填充）
```c
/* sizeof = 20 bytes — saved 4 bytes (16.7% reduction) */
typedef struct {
    uint32_t timestamp; /* 4 — largest first */
    uint32_t address;   /* 4 */
    uint32_t checksum;  /* 4 */
    uint16_t value;     /* 2 */
    uint8_t  channel;   /* 1 */
    uint8_t  status;    /* 1 — packs with channel */
    uint8_t  flags;     /* 1 */
    uint8_t  reserved;  /* 1 — no trailing padding needed */
} SensorData_t;

/* Compile-time size check */
_Static_assert(sizeof(SensorData_t) == 20, "SensorData_t size mismatch");
```

---

## 性能优化清单速查

| 优化手段 | 效果 | 适用场景 | 注意 |
|---------|------|---------|------|
| 查找表替代 switch | 速度 ↑ 5-10x | 热路径分支密集 | 增加 Flash 占用 |
| 位操作替代乘除（2的幂） | 速度 ↑ 2-3x | 除法器慢的 MCU | 仅对编译期常量有效 |
| 循环展开 | 速度 ↑ 1.5-2x | 小循环固定次数 | 增加代码体积 |
| __builtin_clz/ctz | 速度 ↑ 5x | 位操作密集 | GCC/Clang 特有 |
| ITCM 放关键代码 | 速度 ↑ 2-5x | 中断热路径 | ITCM 容量有限 |
| 结构体重排 | RAM ↓ 10-30% | 结构体数组 | 不影响功能 |
| const 全局变量 | RAM ↓ | 只读数据 | 自动放 .rodata=Flash |
| LTO (-flto) | ROM ↓ 10-25% | 全项目优化 | 增加编译时间 |
| DMA 代替 memcpy | CPU 空闲 | 大数据搬移 | 需要对齐源/目标 |
| 双缓冲代替单缓冲 | 吞吐 ↑ 2x | 持续数据流 | 增加 RAM 占用 |
