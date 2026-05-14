# 代码对比与自动修复案例集

以下案例演示了"参考代码 vs 用户代码"的完整对比、分析和修复流程。

---

## 案例 1: UART 驱动 — 初始化序列与时钟配置对比

### 场景
用户基于 STM32F407 移植了一份 UART1 初始化代码，但通信异常（接收乱码、发送无响应）。

### 参考代码（已验证可行）

```c
typedef struct {
    volatile uint32_t SR;   /* 0x00 */
    volatile uint32_t DR;   /* 0x04 */
    volatile uint32_t BRR;  /* 0x08 */
    volatile uint32_t CR1;  /* 0x0C */
    volatile uint32_t CR2;  /* 0x10 */
    volatile uint32_t CR3;  /* 0x14 */
    volatile uint32_t GTPR; /* 0x18 */
} USART_TypeDef;

#define USART1_BASE  0x40011000UL
#define RCC_BASE     0x40023800UL
#define GPIOA_BASE   0x40020000UL

#define USART1  ((USART_TypeDef *)USART1_BASE)
#define RCC    ((volatile uint32_t *)RCC_BASE)
#define GPIOA  ((volatile uint32_t *)GPIOA_BASE)

/* RCC 寄存器偏移 */
#define RCC_AHB1ENR_OFFSET    0x30
#define RCC_APB2ENR_OFFSET    0x44

/* GPIOA 寄存器偏移 */
#define GPIOA_MODER_OFFSET    0x00
#define GPIOA_AFRL_OFFSET     0x20

/* USART1 位定义 */
#define USART_CR1_UE          (1U << 0)
#define USART_CR1_RE          (1U << 2)
#define USART_CR1_TE          (1U << 3)
#define USART_CR1_RXNEIE      (1U << 5)
#define USART_CR1_M           (1U << 12)  /* 8 data bits: M=0 */
#define USART_SR_TXE          (1U << 7)
#define USART_SR_RXNE         (1U << 5)
#define USART_SR_TC           (1U << 6)

void uart1_init(uint32_t baudrate)
{
    uint32_t pclk2 = 84000000UL;  /* APB2 时钟 84 MHz */

    /* 1. 使能时钟 */
    *(RCC + RCC_AHB1ENR_OFFSET / 4) |= (1U << 0);   /* GPIOA 时钟 */
    *(RCC + RCC_APB2ENR_OFFSET / 4) |= (1U << 4);   /* USART1 时钟 */

    /* 2. GPIO 配置: PA9→AF7(TX), PA10→AF7(RX) */
    uint32_t moder = *(GPIOA + GPIOA_MODER_OFFSET / 4);
    moder &= ~((3U << 18) | (3U << 20));              /* 清除 PA9/PA10 MODER */
    moder |= (2U << 18) | (2U << 20);                 /* AF 模式 */
    *(GPIOA + GPIOA_MODER_OFFSET / 4) = moder;

    uint32_t afrl = *(GPIOA + GPIOA_AFRL_OFFSET / 4);
    afrl |= (7U << 36) | (7U << 40);                  /* PA9→AF7, PA10→AF7 */
    *(GPIOA + GPIOA_AFRL_OFFSET / 4) = afrl;

    /* 3. 配置波特率: BRR = PCLK2 / (16 × baudrate) */
    USART1->BRR = pclk2 / baudrate;

    /* 4. 使能 USART: TE + RE + RXNEIE */
    USART1->CR1 = USART_CR1_UE | USART_CR1_TE | USART_CR1_RE | USART_CR1_RXNEIE;
}
```

### 用户代码

```c
#define USART1_BASE  0x40011000UL
#define RCC_BASE     0x40023800UL

#define USART1_CR1  (*(volatile uint32_t *)(USART1_BASE + 0x0C))
#define USART1_BRR  (*(volatile uint32_t *)(USART1_BASE + 0x08))

#define RCC_APB2ENR  (*(volatile uint32_t *)(RCC_BASE + 0x44))

void uart1_init(uint32_t baudrate)
{
    uint32_t pclk2 = 84000000UL;

    /* 1. 使能 USART1 时钟 */
    RCC_APB2ENR |= (1U << 4);   /* ← 遗漏 GPIOA 时钟使能! */

    /* 2. 配置波特率: 用户用了 OVER8 公式但未使能 OVER8 */
    USART1->BRR = pclk2 / (8 * baudrate);   /* ← 分母是8而非16! */

    /* 3. 使能 USART: 遗漏接收使能 RE */
    USART1->CR1 = (1U << 0) | (1U << 3) | (1U << 5);   /* UE | TE | RXNEIE, 缺 RE */
}
```

### 一、差异总览

| 序号 | 差异位置 (用户代码) | 差异类型 | 严重程度 |
|------|-------------------|---------|---------|
| 1    | uart1_init 第5行    | 配置缺失 | 致命 |
| 2    | uart1_init 第7行    | 算法计算 | 致命 |
| 3    | uart1_init 第9行    | 寄存器配置 | 致命 |
| 4    | 全局                | 配置缺失 | 严重 |

### 二、差异详细说明

**差异1 — GPIO 时钟未使能 (致命)**
- 参考代码: `*(RCC + RCC_AHB1ENR_OFFSET/4) |= (1U << 0)` — 使能 GPIOA 时钟
- 用户代码: 无此行
- 影响: GPIOA 的 MODER/AFRL 寄存器不可写，TX/RX 引脚不工作。即使 UART 外设正确配置了，引脚也处于高阻态，无法收发

**差异2 — 波特率计算公式错误 (致命)**
- 参考代码: `BRR = pclk2 / baudrate`（默认 OVER8=0，16倍过采样）
- 用户代码: `BRR = pclk2 / (8 * baudrate)`（对应 OVER8=1，8倍过采样）
- 影响: 用户代码未设 OVER8=1 却用了 /8 公式，实际波特率是目标值的 2 倍，接收方采样点错位导致乱码

**差异3 — 未使能接收器 (致命)**
- 参考代码: `USART_CR1 = UE | TE | RE | RXNEIE`
- 用户代码: `USART_CR1 = UE | TE | RXNEIE`（缺少 RE）
- 影响: 接收器未使能，USART_SR_RXNE 永不置位，接收中断永不触发

**差异4 — GPIO 引脚未配置 (严重)**
- 参考代码: 配置 PA9/PA10 的 MODER 为 AF、AFRL 为 AF7
- 用户代码: 完全缺失
- 影响: 配合差异1，GPIO 引脚处于默认输入状态，UART 信号不输出到引脚

### 三、错误与风险列表

| 序号 | 位置 | 错误类别 | 描述 | 严重程度 | 风险 |
|------|------|---------|------|---------|------|
| 1 | 第5行 | 配置缺失 | GPIOA 时钟未使能 | 致命 | GPIO 寄存器不可写，引脚不工作 |
| 2 | 第7行 | 算法计算 | 波特率用了 /8 公式但 OVER8 未置位 | 致命 | 实际波特率翻倍，通信完全错误 |
| 3 | 第9行 | 寄存器配置 | CR1 缺少 RE (Receiver Enable) | 致命 | 无法接收数据 |
| 4 | 全局 | 配置缺失 | 未配置 GPIO 复用功能 | 严重 | UART 信号无法路由到引脚 |

### 四、修复后的完整代码

```c
typedef struct {
    volatile uint32_t SR;   /* 0x00 */
    volatile uint32_t DR;   /* 0x04 */
    volatile uint32_t BRR;  /* 0x08 */
    volatile uint32_t CR1;  /* 0x0C */
    volatile uint32_t CR2;  /* 0x10 */
    volatile uint32_t CR3;  /* 0x14 */
    volatile uint32_t GTPR; /* 0x18 */
} USART_TypeDef;

#define USART1_BASE  0x40011000UL
#define RCC_BASE     0x40023800UL
#define GPIOA_BASE   0x40020000UL

#define USART1  ((USART_TypeDef *)USART1_BASE)
#define RCC    ((volatile uint32_t *)RCC_BASE)
#define GPIOA  ((volatile uint32_t *)GPIOA_BASE)

#define RCC_AHB1ENR_OFFSET  0x30
#define RCC_APB2ENR_OFFSET  0x44
#define GPIOA_MODER_OFFSET  0x00
#define GPIOA_AFRL_OFFSET   0x20

#define USART_CR1_UE        (1U << 0)
#define USART_CR1_RE        (1U << 2)
#define USART_CR1_TE        (1U << 3)
#define USART_CR1_RXNEIE    (1U << 5)

void uart1_init(uint32_t baudrate)
{
    uint32_t pclk2 = 84000000UL;

    /* 1. 使能时钟 */
    *(RCC + RCC_AHB1ENR_OFFSET / 4) |= (1U << 0);   /* GPIOA 时钟 — 修复: 新增 */
    *(RCC + RCC_APB2ENR_OFFSET / 4) |= (1U << 4);   /* USART1 时钟 */

    /* 2. GPIO 配置: PA9→AF7(TX), PA10→AF7(RX) — 修复: 新增 */
    uint32_t moder = *(GPIOA + GPIOA_MODER_OFFSET / 4);
    moder &= ~((3U << 18) | (3U << 20));
    moder |= (2U << 18) | (2U << 20);
    *(GPIOA + GPIOA_MODER_OFFSET / 4) = moder;

    uint32_t afrl = *(GPIOA + GPIOA_AFRL_OFFSET / 4);
    afrl |= (7U << 36) | (7U << 40);
    *(GPIOA + GPIOA_AFRL_OFFSET / 4) = afrl;

    /* 3. 配置波特率: OVER8=0, 16倍过采样 — 修复: 分母从8改为16 */
    USART1->BRR = pclk2 / baudrate;

    /* 4. 使能 USART: TE + RE + RXNEIE — 修复: 补上 RE */
    USART1->CR1 = USART_CR1_UE | USART_CR1_TE | USART_CR1_RE | USART_CR1_RXNEIE;
}
```

### 五、修改说明

| 序号 | 修改位置 | 修改前 | 修改后 | 修改原因 |
|------|---------|--------|--------|---------|
| 1 | 头文件区 | 缺少 USART_TypeDef 结构体 | 新增结构体定义 | 结构体访问比裸地址宏更安全 |
| 2 | 头文件区 | 缺少 GPIOA 基地址和相关宏 | 新增 GPIOA_BASE/RCC_AHB1ENR 等 | 支持 GPIO 配置 |
| 3 | 第1步 | 仅使能 USART1 时钟 | 同时使能 GPIOA + USART1 时钟 | GPIOA 时钟不使能则引脚不工作 |
| 4 | 第2步 (新增) | 缺失 | 新增 GPIO MODER/AFRL 配置 | PA9/PA10 必须配为 AF7 才能复用 USART |
| 5 | 波特率 | `pclk2 / (8 * baudrate)` | `pclk2 / baudrate` | OVER8=0 时用 16 倍过采样公式，分母应为 1 |
| 6 | CR1 配置 | `(1U<<0)|(1U<<3)|(1U<<5)` | `UE|TE|RE|RXNEIE` | 补充 RE 位使能接收，并用命名宏替代魔数 |

---

## 案例 2: FOC Park 变换 — 公式符号与角度单位对比

### 场景
用户的无感 FOC 电机低速抖动，Id/Iq 打印显示 Iq 符号不稳定。

### 参考代码（已验证可行）

```c
/* Park 变换: Iαβ → Idq */
static inline void park_transform(float I_alpha, float I_beta,
                                  float sin_theta, float cos_theta,
                                  float *Id, float *Iq)
{
    *Id =  I_alpha * cos_theta + I_beta * sin_theta;
    *Iq = -I_alpha * sin_theta + I_beta * cos_theta;
}

/* 在 FOC 主循环中调用 */
float theta_elec = encoder_to_elec_angle(raw_angle, POLE_PAIRS);
float sin_th = arm_sin_f32(theta_elec);
float cos_th = arm_cos_f32(theta_elec);
park_transform(I_alpha, I_beta, sin_th, cos_th, &Id, &Iq);
```

### 用户代码

```c
/* Park 变换: Iαβ → Idq */
static inline void park_transform(float I_alpha, float I_beta,
                                  float sin_theta, float cos_theta,
                                  float *Id, float *Iq)
{
    *Id = I_alpha * cos_theta + I_beta * sin_theta;
    *Iq = I_alpha * sin_theta - I_beta * cos_theta;   /* ← 符号错误 */
}

/* 调用点 — 角度未转换 */
float theta_mech = (float)encoder_cnt * 360.0f / 4096.0f;  /* 度 */
float sin_th = sinf(theta_mech * PI / 180.0f);
float cos_th = cosf(theta_mech * PI / 180.0f);
park_transform(I_alpha, I_beta, sin_th, cos_th, &Id, &Iq);
/* ← 机械角度直接传入了 Park，未乘极对数 */
```

### 一、差异总览

| 序号 | 差异位置 (用户代码) | 差异类型 | 严重程度 |
|------|-------------------|---------|---------|
| 1 | park_transform 第6行 | 算法计算 | 致命 |
| 2 | 调用点 第1-2行        | 算法计算 | 致命 |
| 3 | 调用点 整体           | 算法计算 | 建议 |

### 二、差异详细说明

**差异1 — Park 变换 Iq 符号错误 (致命)**
- 参考: `*Iq = -I_alpha * sin_theta + I_beta * cos_theta`
- 用户: `*Iq = I_alpha * sin_theta - I_beta * cos_theta`
- 用户公式 = 参考公式 × (-1)，即 Iq 符号取反
- 影响: 转矩方向反转。速度环指令正转，Iq 实际产生负转矩。电机低速时方向挣扎、电流抖动

**差异2 — 角度未乘极对数 (致命)**
- 参考: `theta_elec = encoder_to_elec_angle(raw_angle, POLE_PAIRS)` — 内部包含 `× pole_pairs`
- 用户: `theta_mech = encoder_cnt * 360° / CPR` — 纯机械角度
- 影响: 4 对极电机的 Park 变换只用机械角的 1/4 周期，Id/Iq 变成 4 倍频率的正弦波而非直流。电流环无法跟踪

**差异3 — 角度单位 (建议)**
- 参考: 内部使用弧度
- 用户: 度→每次调用 sinf/cosf 前转换
- 影响: 无功能性 bug，但多了两次乘法和三次调用。建议统一用弧度

### 三、错误与风险列表

| 序号 | 位置 | 错误类别 | 描述 | 严重程度 | 风险 |
|------|------|---------|------|---------|------|
| 1 | park_transform 第6行 | 算法计算 | Iq 公式符号反了 | 致命 | 转矩方向错误，电机抖动 |
| 2 | 调用点 | 算法计算 | 未乘极对数，机械角当电角用 | 致命 | Id/Iq 不是直流，电流环失效 |

### 四、修复后的完整代码

```c
#define MOTOR_POLE_PAIRS  4

/* 编码器原始值 → 电角度 (弧度), 归一化到 [0, 2π) */
static inline float encoder_to_elec_angle(uint16_t encoder_cnt, uint16_t cpr,
                                           uint8_t pole_pairs)
{
    float mech_angle = (float)encoder_cnt / (float)cpr * 2.0f * (float)M_PI;
    float elec_angle = mech_angle * (float)pole_pairs;
    while (elec_angle >= 2.0f * (float)M_PI) elec_angle -= 2.0f * (float)M_PI;
    while (elec_angle < 0.0f)                elec_angle += 2.0f * (float)M_PI;
    return elec_angle;
}

/* Park 变换: Iαβ → Idq (正确公式) */
static inline void park_transform(float I_alpha, float I_beta,
                                  float sin_theta, float cos_theta,
                                  float *Id, float *Iq)
{
    *Id =  I_alpha * cos_theta + I_beta * sin_theta;
    *Iq = -I_alpha * sin_theta + I_beta * cos_theta;
}

/* 在 FOC 主循环中调用 */
float theta_elec = encoder_to_elec_angle(encoder_cnt, ENCODER_CPR, MOTOR_POLE_PAIRS);
float sin_th = arm_sin_f32(theta_elec);
float cos_th = arm_cos_f32(theta_elec);
park_transform(I_alpha, I_beta, sin_th, cos_th, &Id, &Iq);
```

### 五、修改说明

| 序号 | 修改位置 | 修改前 | 修改后 | 修改原因 |
|------|---------|--------|--------|---------|
| 1 | park_transform Iq | `I_alpha*sin - I_beta*cos` | `-I_alpha*sin + I_beta*cos` | 标准 Park 变换 Iq 公式，修正符号 |
| 2 | 角度计算 | `encoder_cnt*360/CPR` (机械度) | 新增 `encoder_to_elec_angle()` 计算电弧度 | 补偿极对数，电机才能正常运转 |
| 3 | 三角函数参数 | 度转弧度 | 直接传弧度 | 新增函数已返回弧度，统一单位 |

---

## 案例 3: LAN9252 SPI 初始化 — 模式与时序对比

### 场景
用户驱动 LAN9252 时读 BYTE_TEST (0x0064) 有时候返回 0x87654321（正常），有时候返回 0x0000（失败），概率约 50%，降 SPI 速度到 10 MHz 以下才能稳定。

### 参考代码（已验证可行，SPI 20 MHz 稳定）

```c
/* SPI2 初始化, CPOL=1 CPHA=1 (Mode 3) */
void spi2_init_for_lan9252(void)
{
    /* 使能 SPI2 时钟 */
    RCC->APB1ENR |= RCC_APB1ENR_SPI2EN;

    /* GPIO 配置: PB12=NSS, PB13=SCK, PB14=MISO, PB15=MOSI */
    GPIOB->MODER   &= ~((3U<<24)|(3U<<26)|(3U<<28)|(3U<<30));
    GPIOB->MODER   |=  (2U<<24)|(2U<<26)|(2U<<28)|(2U<<30);  /* AF 模式 */
    GPIOB->AFR[1]  |= (5U<<16)|(5U<<20)|(5U<<24)|(5U<<28);   /* AF5 */

    /* SPI 配置 */
    SPI2->CR1 = 0;                   /* 清零后配置 */
    SPI2->CR1 = SPI_CR1_SSM          /* 软件 NSS */
              | SPI_CR1_SSI          /* NSS 内部高 */
              | SPI_CR1_MSTR         /* 主模式 */
              | SPI_CR1_BR_1         /* 波特率分频: fPCLK/16 ≈ 2.625 MHz (PCLK=42MHz) */
              | SPI_CR1_CPOL         /* CPOL=1 — 关键! */
              | SPI_CR1_CPHA;        /* CPHA=1 — 关键! */

    SPI2->CR2 = SPI_CR2_DS_2 | SPI_CR2_DS_1 | SPI_CR2_DS_0;  /* 8-bit 数据 */
    SPI2->CR2 |= SPI_CR2_SSOE;       /* NSS 输出使能 */

    SPI2->CR1 |= SPI_CR1_SPE;        /* 使能 SPI */
}

/* 读写函数 — /CS 全程保持低电平 */
uint16_t lan9252_read_reg(SPI_TypeDef *spi, uint16_t addr)
{
    uint8_t tx[4] = {(addr >> 8) & 0xFF, addr & 0xFF, 0x00, 0x00};
    uint8_t rx[4] = {0};

    CS_LOW();
    for (int i = 0; i < 4; i++) {
        while (!(spi->SR & SPI_SR_TXE)) {}
        *(volatile uint8_t *)&spi->DR = tx[i];
        while (!(spi->SR & SPI_SR_RXNE)) {}
        rx[i] = *(volatile uint8_t *)&spi->DR;
    }
    CS_HIGH();

    return (rx[2] << 8) | rx[3];
}
```

### 用户代码

```c
/* SPI2 初始化 */
void spi2_init(void)
{
    RCC->APB1ENR |= RCC_APB1ENR_SPI2EN;

    GPIOB->MODER |= (2U<<24)|(2U<<26)|(2U<<28)|(2U<<30);  /* ← 未清除再设! */
    GPIOB->AFR[1] |= (5U<<16)|(5U<<20)|(5U<<24)|(5U<<28); /* AF5 */

    SPI2->CR1 = SPI_CR1_MSTR
              | SPI_CR1_BR_0         /* ← 分频系数不同: BR=001 → fPCLK/4 = 10.5 MHz */
              | SPI_CR1_SSM
              | SPI_CR1_SSI;
    /* ← 遗漏 CPOL/CPHA 配置! 默认 CPOL=0 CPHA=0 = Mode 0 */

    SPI2->CR1 |= SPI_CR1_SPE;
}

/* 读写函数 — /CS 中间拉高了 */
uint16_t lan9252_read_reg(uint16_t addr)
{
    uint8_t tx[4] = {(addr >> 8) & 0xFF, addr & 0xFF, 0, 0};
    uint8_t rx[4] = {0};

    CS_LOW();
    spi_send(tx, 2);    /* ← 拆分成了两段 SPI 事务 */
    CS_HIGH();           /* ← /CS 拉高 — 状态机复位! */
    CS_LOW();
    spi_recv(rx, 2);
    CS_HIGH();

    return (rx[0] << 8) | rx[1];   /* ← rx索引错误: 应该用rx[2], rx[3] */
}
```

### 一、差异总览

| 序号 | 差异位置 (用户代码) | 差异类型 | 严重程度 |
|------|-------------------|---------|---------|
| 1 | spi2_init GPIO MODER | 寄存器配置 | 严重 |
| 2 | spi2_init SPI CR1    | 配置缺失 | 致命 |
| 3 | spi2_init SPI CR1    | 时序错误 | 严重 |
| 4 | lan9252_read_reg /CS | 时序错误 | 致命 |
| 5 | lan9252_read_reg rx  | 算法计算 | 致命 |
| 6 | spi2_init SPI CR2    | 配置缺失 | 严重 |

### 二、差异详细说明

**差异1 — GPIO MODER 未清除直接写入 (严重)**
- 参考: `GPIOB->MODER &= ~(...); GPIOB->MODER |= ...;`
- 用户: 直接 `|=`，未先清除
- 影响: 如果引脚之前被配置为模拟模式 (MODER=0b11)，`|=` 操作会将 0b11\|0b10=0b11 仍为模拟模式，SPI 功能不工作

**差异2 — 遗漏 CPOL/CPHA 配置 (致命)**
- 参考: `SPI_CR1_CPOL | SPI_CR1_CPHA` (Mode 3: CPOL=1, CPHA=1)
- 用户: 无 CPOL/CPHA 设置
- 影响: 默认 Mode 0 (CPOL=0, CPHA=0)。LAN9252 在 Mode 0 下时序余量紧张，高速时采样窗口偏了。这是"降速 10 MHz 以下才稳"的根因

**差异3 — 波特率分频系数不同 (严重)**
- 参考: `SPI_CR1_BR_1` → fPCLK/16 (保守值，稳定优先)
- 用户: `SPI_CR1_BR_0` → fPCLK/4
- 影响: 配合差异2，Mode 0 下 10.5 MHz 已经超出 LAN9252 的 Mode 0 时序容忍上限，导致间歇性读取失败

**差异4 — /CS 中间拉高 (致命)**
- 参考: 4 字节在一个 /CS 低周期内完成
- 用户: 地址发完拉高 /CS，再拉低读数据
- 影响: /CS 拉高后 LAN9252 SPI 状态机复位，第二段读到的是随机数据

**差异5 — 返回数据索引错误 (致命)**
- 参考: `(rx[2] << 8) | rx[3]` — SPI 全双工，地址返回字节在前两个，数据在后两个
- 用户: `(rx[0] << 8) | rx[1]` — 取了地址返回字节
- 影响: 读到的永远是地址回显，不是寄存器值

**差异6 — 遗漏 CR2 配置 (严重)**
- 参考: `SPI2->CR2 |= SPI_CR2_DS_2|...|SPI_CR2_SSOE;`
- 用户: 未配置 CR2
- 影响: DS (数据位宽) 未显式设 8-bit，SSOE 未使能导致 NSS 输出不可控

### 三、错误与风险列表

| 序号 | 位置 | 错误类别 | 描述 | 严重程度 | 风险 |
|------|------|---------|------|---------|------|
| 1 | spi2_init CR1 | 配置缺失 | CPOL/CPHA 未设，导致 SPI 模式不对 | 致命 | 高速通信失败，间歇性读取错误 |
| 2 | 读函数 /CS | 时序错误 | /CS 中途拉高复位 SPI 状态机 | 致命 | 寄存器值读不到真实数据 |
| 3 | 读函数 rx | 算法计算 | 取 rx[0:1] 而非 rx[2:3] | 致命 | 读到的永远是地址回显 |
| 4 | spi2_init MODER | 寄存器配置 | 未先清除再设置 | 严重 | 引脚复用功能可能未生效 |
| 5 | spi2_init BR | 时序错误 | 分频系数过大，频率偏高 | 严重 | 配合模式问题，通信不稳定 |
| 6 | spi2_init CR2 | 配置缺失 | DS/SSOE 未配置 | 严重 | 数据位宽不确定，NSS 不可控 |

### 四、修复后的完整代码

```c
/* SPI2 初始化, CPOL=1 CPHA=1 (Mode 3) — 匹配 LAN9252 时序 */
void spi2_init_for_lan9252(void)
{
    RCC->APB1ENR |= RCC_APB1ENR_SPI2EN;

    /* GPIO: PB12=NSS, PB13=SCK, PB14=MISO, PB15=MOSI → AF5 */
    GPIOB->MODER &= ~((3U << 24) | (3U << 26) | (3U << 28) | (3U << 30));
    GPIOB->MODER |=  (2U << 24) | (2U << 26) | (2U << 28) | (2U << 30);
    GPIOB->AFR[1] &= ~(0xFU << 16 | 0xFU << 20 | 0xFU << 24 | 0xFU << 28);
    GPIOB->AFR[1] |=  (5U << 16) | (5U << 20) | (5U << 24) | (5U << 28);

    /* SPI 模式: Mode 3, 8-bit, 主模式 */
    SPI2->CR1 = 0;
    SPI2->CR1 = SPI_CR1_SSM
              | SPI_CR1_SSI
              | SPI_CR1_MSTR
              | SPI_CR1_BR_1            /* fPCLK/16, 保守稳定 */
              | SPI_CR1_CPOL            /* CPOL=1 */
              | SPI_CR1_CPHA;           /* CPHA=1 */

    SPI2->CR2 = SPI_CR2_DS_2 | SPI_CR2_DS_1 | SPI_CR2_DS_0;  /* 8-bit */
    SPI2->CR2 |= SPI_CR2_SSOE;

    SPI2->CR1 |= SPI_CR1_SPE;
}

/* LAN9252 读寄存器 — /CS 全程保持低电平 */
uint16_t lan9252_read_reg(uint16_t addr)
{
    uint8_t tx[4] = {(addr >> 8) & 0xFF, addr & 0xFF, 0x00, 0x00};
    uint8_t rx[4] = {0};

    CS_LOW();
    for (int i = 0; i < 4; i++) {
        while (!(SPI2->SR & SPI_SR_TXE)) {}
        *(volatile uint8_t *)&SPI2->DR = tx[i];
        while (!(SPI2->SR & SPI_SR_RXNE)) {}
        rx[i] = *(volatile uint8_t *)&SPI2->DR;
    }
    CS_HIGH();

    return (rx[2] << 8) | rx[3];
}
```

### 五、修改说明

| 序号 | 修改位置 | 修改前 | 修改后 | 修改原因 |
|------|---------|--------|--------|---------|
| 1 | MODER 配置 | 直接 `\|=` | 先 `&= ~(...)` 再 `\|=` | 清除旧模式位，确保 AF 配置生效 |
| 2 | AFR 配置 | 直接 `\|=` | 先清除再设置 | 防止旧 AF 值干扰 |
| 3 | CR1 配置 | 无 CPOL/CPHA | 新增 `SPI_CR1_CPOL\|SPI_CR1_CPHA` | LAN9252 推荐 Mode 3，高速稳定 |
| 4 | BR 分频 | `SPI_CR1_BR_0` (fPCLK/4) | `SPI_CR1_BR_1` (fPCLK/16) | 保守频率，Mode 3 下时序有保证 |
| 5 | CR2 配置 | 缺失 | 新增 DS=8bit, SSOE | 明确数据位宽，使能 NSS 输出 |
| 6 | 读函数 | 拆成两个 SPI 事务 | 合并为单次 4 字节全双工 | /CS 必须全程保持低电平 |
| 7 | 返回值 | `(rx[0]<<8)\|rx[1]` | `(rx[2]<<8)\|rx[3]` | SPI 全双工: 前 2 字节是地址回显，后 2 字节才是数据 |

---

## 调试流程总结

当用户提交"参考代码 vs 我的代码"对比请求时，按以下流程执行：

```
1. 功能域识别
   ├── 判断代码类别: 外设驱动 / 算法(FOC) / 协议栈(EtherCAT/CiA402)
   └── 确定专项对比规则

2. 对齐代码结构
   ├── 找到两份代码的对应功能块
   └── 标记用户代码中缺失/多余的功能块

3. 逐差异定性
   ├── 正确性错误 → 修复
   ├── 平台适配差异 → 保留 + 标注
   ├── 风格差异 → 忽略
   └── 参考代码的问题 → 标注但不引入

4. 按错误分类标注
   ├── 寄存器配置 / 时序 / 中断同步 / 状态机
   ├── 算法计算 / 变量数据 / 配置缺失
   └── 每项标注严重程度 + 风险 + 修复方案

5. 输出标准格式
   ├── 差异总览表
   ├── 差异详细说明
   ├── 错误列表 (含严重程度和风险)
   ├── 修复后完整代码 (以用户代码为基础)
   └── 修改说明表 (改了什么、为什么)
```
