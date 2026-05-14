# EtherCAT 从站代码调试案例集

以下案例均来自基于 LAN9252 + STM32 的 EtherCAT 从站真实调试场景。

---

## 案例 1: SPI /CS 提前拉高导致 LAN9252 寄存器读取异常

### 用户代码 (有 Bug)

```c
// 从 LAN9252 读一个 16-bit 寄存器
uint16_t lan9252_read_reg(uint16_t addr)
{
    uint8_t tx[4] = {(addr >> 8) & 0xFF, addr & 0xFF, 0, 0};
    uint8_t rx[4] = {0};
    CS_LOW();
    HAL_SPI_Transmit(&hspi2, tx, 2, 100);   // 发地址
    CS_HIGH();                                // ← /CS 拉高了!
    CS_LOW();
    HAL_SPI_Receive(&hspi2, rx, 2, 100);     // 读数据 — 但 LAN9252 状态机已复位
    CS_HIGH();
    return (rx[0] << 8) | rx[1];
}
```

### 问题分析

LAN9252 要求在同一个 /CS 低电平期间完成整个 SPI 事务（地址 + 数据）。一旦 /CS 拉高，SPI 状态机复位，后续再拉低就是新事务的开始。

- 中间拉高 /CS → 第二段读到的不是寄存器值，而是随机数据或 0x0000
- 这会导致所有寄存器读取失败，设备无法初始化

### 修复

```c
uint16_t lan9252_read_reg(uint16_t addr)
{
    uint8_t tx[4] = {(addr >> 8) & 0xFF, addr & 0xFF, 0x00, 0x00};
    uint8_t rx[4] = {0};

    CS_LOW();
    HAL_SPI_TransmitReceive(&hspi2, tx, rx, 4, 100);  // 全程保持 /CS 低
    CS_HIGH();

    return (rx[2] << 8) | rx[3];
}

void lan9252_write_reg(uint16_t addr, uint16_t data)
{
    uint8_t tx[4] = {
        (addr >> 8) & 0xFF,
        addr & 0xFF,
        (data >> 8) & 0xFF,
        data & 0xFF
    };
    CS_LOW();
    HAL_SPI_Transmit(&hspi2, tx, 4, 100);
    CS_HIGH();
}
```

**额外建议：** 使用 `HAL_SPI_TransmitReceive`（全双工）而非单独的 `Transmit`+`Receive`，避免中间的软件延迟。

---

## 案例 2: SM 物理地址重叠导致 PDO 数据覆盖邮箱数据

### 用户代码 (有 Bug)

```c
// SM 初始化
sm_config[0].phys_addr = 0x1000;  // SM0 邮箱输出, 长度 256
sm_config[1].phys_addr = 0x1100;  // SM1 邮箱输入, 长度 256
sm_config[2].phys_addr = 0x1100;  // SM2 RxPDO, 长度 64  ← 与 SM1 重叠!
sm_config[3].phys_addr = 0x1140;  // SM3 TxPDO, 长度 64
```

### 问题分析

SM1 地址范围: 0x1100–0x11FF
SM2 地址范围: 0x1100–0x113F

SM1 和 SM2 物理地址重叠。当主站发送 PDO 数据到 SM2 时，数据会直接覆盖 SM1 邮箱数据区域，导致 SDO 通信被 PDO 数据破坏。

### 修复

```c
/* SM 地址规划: 确保所有 SM 不重叠 */
#define SM0_OFFSET  0x1000  /* 邮箱输出, 256 字节 */
#define SM1_OFFSET  0x1100  /* 邮箱输入, 256 字节 */
#define SM2_OFFSET  0x1200  /* RxPDO,     128 字节 */
#define SM3_OFFSET  0x1280  /* TxPDO,     128 字节 */
/* 总 RAM 使用: 768 字节，在 LAN9252 4KB DPRAM 范围内 */

/* 编译时验证不重叠 */
_Static_assert(SM0_OFFSET + 256 <= SM1_OFFSET, "SM0/SM1 overlap");
_Static_assert(SM1_OFFSET + 256 <= SM2_OFFSET, "SM1/SM2 overlap");
_Static_assert(SM2_OFFSET + 128 <= SM3_OFFSET, "SM2/SM3 overlap");
_Static_assert(SM3_OFFSET + 128 <= 0x2000,    "SM3 exceeds DPRAM");
```

---

## 案例 3: CiA402 状态机跳过中间态直接进入 OP

### 用户代码 (有 Bug)

```c
void cia402_state_machine(uint16_t controlword)
{
    switch (controlword & 0x0F) {
    case 0x06: /* Shutdown */
        state = STATE_READY_TO_SWITCH_ON;
        break;
    case 0x07: /* Switch On */
        state = STATE_SWITCHED_ON;
        break;
    case 0x0F: /* Enable Operation */
        state = STATE_OPERATION_ENABLED;       // ← 无条件直接跳转!
        break;
    case 0x00: /* Disable */
        state = STATE_SWITCH_ON_DISABLED;
        break;
    }
}
```

### 问题分析

1. Enable Operation (0x0F) 应该只能在 `STATE_SWITCHED_ON` 状态下生效
2. 当前代码无条件跳转 — 主站可以在 `STATE_SWITCH_ON_DISABLED` 状态下直接跳到 `STATE_OPERATION_ENABLED`
3. 这违背了 CiA402 规范，TwinCAT 主站可能会报错

### 修复

```c
typedef enum {
    STATE_NOT_READY = 0,
    STATE_SWITCH_ON_DISABLED,
    STATE_READY_TO_SWITCH_ON,
    STATE_SWITCHED_ON,
    STATE_OPERATION_ENABLED,
    STATE_QUICK_STOP_ACTIVE,
    STATE_FAULT_REACTION,
    STATE_FAULT,
} Cia402State_t;

void cia402_state_machine(uint16_t controlword, Cia402State_t *state,
                          uint16_t *statusword, bool has_fault)
{
    uint16_t cmd = controlword & 0x008F; /* bits 7,3,2,1,0 */

    /* Fault 状态优先处理 */
    if (has_fault && *state != STATE_FAULT) {
        *state = STATE_FAULT_REACTION;  /* 先进入 Fault Reaction 过渡 */
        return;
    }

    switch (*state) {
    case STATE_NOT_READY:
        /* 初始化完成后自动进入 */
        *state = STATE_SWITCH_ON_DISABLED;
        break;

    case STATE_SWITCH_ON_DISABLED:
        if (cmd == 0x0006) *state = STATE_READY_TO_SWITCH_ON;  /* Shutdown */
        break;

    case STATE_READY_TO_SWITCH_ON:
        if (cmd == 0x0007)      *state = STATE_SWITCHED_ON;
        if (cmd == 0x0000)      *state = STATE_SWITCH_ON_DISABLED;
        if (cmd == 0x0002)      *state = STATE_QUICK_STOP_ACTIVE;
        break;

    case STATE_SWITCHED_ON:
        if (cmd == 0x000F)      *state = STATE_OPERATION_ENABLED;  /* ← 只有这里可以 */
        if (cmd == 0x0006)      *state = STATE_READY_TO_SWITCH_ON;
        if (cmd == 0x0000)      *state = STATE_SWITCH_ON_DISABLED;
        if (cmd == 0x0002)      *state = STATE_QUICK_STOP_ACTIVE;
        break;

    case STATE_OPERATION_ENABLED:
        if (cmd == 0x0007)      *state = STATE_SWITCHED_ON;
        if (cmd == 0x0000)      *state = STATE_SWITCH_ON_DISABLED;
        if (cmd == 0x0002)      *state = STATE_QUICK_STOP_ACTIVE;
        break;

    case STATE_QUICK_STOP_ACTIVE:
        if (cmd == 0x0000)      *state = STATE_SWITCH_ON_DISABLED;
        if (cmd == 0x0006)      *state = STATE_READY_TO_SWITCH_ON;
        break;

    case STATE_FAULT_REACTION:
        /* 执行故障反应动作(如刹车)，然后自动进入 Fault */
        *state = STATE_FAULT;
        break;

    case STATE_FAULT:
        if (cmd == 0x0080) *state = STATE_SWITCH_ON_DISABLED;  /* Fault Reset 上升沿 */
        break;
    }

    /* 构造状态字 */
    *statusword = cia402_build_statusword(*state);
}
```

---

## 案例 4: DC SYNC0 中断中做了太多事导致丢包

### 用户代码 (有 Bug)

```c
void EXTI9_5_IRQHandler(void)  /* SYNC0 中断 */
{
    if (EXTI->PR & EXTI_PR_PR6) {
        EXTI->PR = EXTI_PR_PR6;

        /* 读所有寄存器状态 */
        uint16_t al_event = lan9252_read_reg(0x0210);
        uint16_t al_status = lan9252_read_reg(0x0130);
        uint16_t sm2_status = lan9252_read_reg(0x0816);
        uint16_t sm3_status = lan9252_read_reg(0x081E);

        /* 处理 PDO 数据 */
        process_rxpdo();   /* ← 可能耗时 200+ μs! */
        process_txpdo();   /* ← 可能耗时 200+ μs! */

        /* 更新 FOC 参考值 — 直接在 ISR 里做! */
        foc_update_position_reference();
        foc_update_speed_reference();

        /* 调试打印 */
        printf("SYNC0: event=0x%04X, status=0x%04X\n", al_event, al_status);

        /* 清除事件 */
        lan9252_write_reg(0x0210, al_event);
        lan9252_write_reg(0x0220, 0);
    }
}
```

### 问题分析

1. ISR 中做 SPI 读寄存器 `lan9252_read_reg()` — SPI 传输本身需时间 (4字节 × 0.5 μs/byte ≈ 2 μs)，4 次读 = 8 μs
2. `process_rxpdo()` / `process_txpdo()` 包含大量 SPI 传输，可能耗时 200-400 μs
3. `printf` 在 ISR 中不可重入，且通过 SWO/Semihosting 极慢
4. 总共可能耗时 500 μs+ — 如果 SYNC0 周期只有 1 ms，丢了 50% 的时间窗口

### 修复

```c
/* 标志位 — ISR 只设置标志 */
static volatile bool sync0_received = false;

void EXTI9_5_IRQHandler(void)
{
    if (EXTI->PR & EXTI_PR_PR6) {
        EXTI->PR = EXTI_PR_PR6;
        sync0_received = true;    /* 仅设置标志，通知主循环 */
        /* 如果 FOC 电流环也需要同步，可以在这里触发 ADC */
    }
}

/* ── 主循环或在低优先级任务中 ── */
void ethercat_main_loop(void)
{
    if (!sync0_received) {
        /* 检查是否错过 SYNC0 (看门狗超时) */
        if (sync0_watchdog_timeout()) {
            handle_sync0_lost();
        }
        return;
    }
    sync0_received = false;

    /* 1. 批量读 RxPDO (使用 DMA 进一步优化) */
    uint8_t rxpdo_buf[RXPDO_SIZE];
    lan9252_read_burst(SM2_PHYS_ADDR, rxpdo_buf, RXPDO_SIZE);

    /* 2. 解析 PDO 数据 */
    uint16_t controlword  = (rxpdo_buf[0] << 8) | rxpdo_buf[1];
    int32_t  target_pos   = (int32_t)((rxpdo_buf[2] << 24) | (rxpdo_buf[3] << 16) |
                                      (rxpdo_buf[4] << 8)  |  rxpdo_buf[5]);
    int8_t   op_mode      = rxpdo_buf[6];

    /* 3. CiA402 状态机 */
    cia402_state_machine(controlword, &cia_state, &statusword, check_fault());

    /* 4. 更新 FOC 参考值 (快速赋值，不在 ISR 上下文) */
    if (cia_state == STATE_OPERATION_ENABLED) {
        foc_set_target_position(target_pos);  /* 原子赋值，FOC 主 ISR 消费 */
    }

    /* 5. 准备 TxPDO 数据 */
    int32_t actual_pos = foc_get_actual_position();
    int32_t actual_vel = foc_get_actual_speed();
    int16_t actual_torq = foc_get_actual_torque();

    uint8_t txpdo_buf[TXPDO_SIZE];
    txpdo_buf[0] = (statusword >> 8) & 0xFF;
    txpdo_buf[1] = statusword & 0xFF;
    txpdo_buf[2] = (actual_pos >> 24) & 0xFF;
    /* ... 依次填充 */

    /* 6. 批量写 TxPDO */
    lan9252_write_burst(SM3_PHYS_ADDR, txpdo_buf, TXPDO_SIZE);

    /* 7. 清除 SYNC0 事件 */
    uint16_t al_event = lan9252_read_reg(0x0210);
    lan9252_write_reg(0x0210, al_event);
}
```

**关键改进：**
- ISR 只设标志位（<1 μs），所有工作推到主循环
- 批量读/写代替多次单寄存器访问（SPI 带宽利用率提升 3-4x）
- `process_rxpdo/txpdo` 替换为直接内存解析/填充，避免额外函数调用开销

---

## 案例 5: PDO 映射条目位宽配置错误

### 用户代码 (有 Bug)

```c
/* RxPDO 映射 (0x1600) */
const uint32_t rxpdo_mapping[] = {
    3,                          /* 子索引0: 映射条目数 */
    0x60400010,                 /* 控制字: 16-bit ✓ */
    0x607A0010,                 /* 目标位置: 误配为 16-bit! 实际是 32-bit */
    0x60FF0010,                 /* 目标速度: 误配为 16-bit! 实际是 32-bit */
};
```

### 问题分析

- 0x607A (目标位置) 在 CiA402 标准中是 S32 (32-bit)，但映射成了 16-bit
- 主站按照 16-bit 发送目标位置，高 16 位被截断
- 如果目标位置超过 65535，会错误回绕到 0

### 修复

```c
/* 映射条目格式: 位[31:16]=索引, 位[15:8]=子索引, 位[7:0]=位宽 */
/* 位宽: 0x08=8-bit, 0x10=16-bit, 0x20=32-bit */

const uint32_t rxpdo_mapping[] = {
    4,
    0x60400010,  /* 控制字:    索引0x6040, 子索引0, 16-bit */
    0x607A0020,  /* 目标位置:  索引0x607A, 子索引0, 32-bit — 修正! */
    0x60FF0020,  /* 目标速度:  索引0x60FF, 子索引0, 32-bit — 修正! */
    0x60600008,  /* 操作模式:  索引0x6060, 子索引0,  8-bit */
};

const uint32_t txpdo_mapping[] = {
    4,
    0x60410010,  /* 状态字:   16-bit */
    0x60640020,  /* 实际位置: 32-bit */
    0x606C0020,  /* 实际速度: 32-bit */
    0x60770010,  /* 实际扭矩: 16-bit */
};
```

---

## 案例 6: 控制字 Fault Reset 边沿检测缺失

### 用户代码 (有 Bug)

```c
/* 状态机中 Fault Reset 处理 */
if (controlword & 0x0080) {  /* bit7 = 1 → 直接复位故障 */
    state = STATE_SWITCH_ON_DISABLED;
}
```

### 问题分析

CiA402 规范要求 Fault Reset 是 **0→1 边沿触发**，不是电平触发。

- 主站为了复位故障，将 bit7 设为 1，但故障复位后主站可能保持 bit7=1 一段时间
- 如果下次进入 Fault，bit7 还是 1（尚未被主站清零），会立即复位故障 — 失去了故障保护的意义

### 修复

```c
static uint16_t prev_controlword = 0;

/* 边沿检测: 只当 bit7 从 0→1 时才触发复位 */
bool fault_reset_edge = ((prev_controlword & 0x0080) == 0) &&
                        ((controlword & 0x0080) != 0);
prev_controlword = controlword;

if (state == STATE_FAULT && fault_reset_edge) {
    state = STATE_SWITCH_ON_DISABLED;
    clear_fault_flags();
}
```

---

## 案例 7: EtherCAT ↔ FOC 单位转换不一致

### 用户代码 (有 Bug)

```c
/* CSP 模式下处理目标位置 */
// EtherCAT 目标位置: 编码器脉冲数
// 用户错误地当成弧度传给了 FOC
int32_t target_pos_pulses = read_pdo_target_position();   /* 如: 40000 pulses */
foc_set_target_position(target_pos_pulses);                // ← 单位错误!
/* FOC 期望输入是弧度，40000 rad ≈ 6366 圈 — 电机飞车 */
```

### 问题分析

- CiA402 位置单位由用户定义（通常配置为编码器脉冲数或自定义位置单位）
- FOC 内部用弧度或其定点表示
- 缺少单位转换层

### 修复

```c
/* 单位转换常量 — 在对象字典初始化时计算好 */
#define ENCODER_PPR        4096    /* 编码器线数 (ABZ 4倍频后) */
#define MOTOR_POLE_PAIRS   4
#define GEAR_RATIO         1       /* 减速比 (电机:负载) */

/* 编码器脉冲 → 机械弧度 */
static inline float pulses_to_mech_rad(int32_t pulses)
{
    return (float)pulses / (ENCODER_PPR * 4) * 2.0f * PI / GEAR_RATIO;
}

/* 机械弧度 → 编码器脉冲 */
static inline int32_t mech_rad_to_pulses(float rad)
{
    return (int32_t)(rad / (2.0f * PI) * (ENCODER_PPR * 4) * GEAR_RATIO);
}

/* 正确的位置对接 */
int32_t target_pos_pulses = read_pdo_target_position();
float target_pos_rad = pulses_to_mech_rad(target_pos_pulses);
foc_set_target_position(target_pos_rad);    /* FOC 内部用弧度 */

/* 反馈时反向转换 */
float actual_pos_rad = foc_get_actual_position();
int32_t actual_pos_pulses = mech_rad_to_pulses(actual_pos_rad);
write_pdo_actual_position(actual_pos_pulses);
```

---

## 案例 8: PDO 数据在 ISR 和主循环间存在竞争

### 用户代码 (有 Bug)

```c
/* 主循环更新 TxPDO 数据 */
void prepare_txpdo(void)
{
    txpdo.actual_pos = foc_get_actual_position();  /* 读 FOC 实时值 */
    txpdo.actual_vel = foc_get_actual_speed();
    txpdo.actual_torq = foc_get_actual_torque();
    /* 这三个值的采样时刻不同! 可能跨了两个 FOC 周期 */
    lan9252_write_burst(SM3_OFFSET, (uint8_t *)&txpdo, sizeof(txpdo));
}
```

### 问题分析

三个 `foc_get_xxx()` 调用之间可能触发 FOC ISR 更新了值：
- 位置是 T0 时刻读的
- 速度是 T0+50μs 时刻读的 (中间 FOC ISR 更新了一次)
- 扭矩是 T0+100μs 时刻读的 (中间 FOC ISR 又更新了一次)

主站收到的数据不一致 — 位置对不上速度。

### 修复

```c
/* 方案1: 在临界区中快照所有反馈值 */
static volatile int32_t foc_pos_snapshot;
static volatile int32_t foc_vel_snapshot;
static volatile int16_t foc_torq_snapshot;

/* FOC ISR 中更新快照 (每电流环周期一次) */
void foc_isr(void)
{
    /* ... FOC 计算 ... */
    foc_pos_snapshot   = actual_position_q24;
    foc_vel_snapshot   = actual_speed_q24;
    foc_torq_snapshot  = actual_torque_q15;
}

/* EtherCAT 主循环读快照 — 三个值来自同一时刻 */
void prepare_txpdo(void)
{
    __disable_irq();
    txpdo.actual_pos  = foc_pos_snapshot;
    txpdo.actual_vel  = foc_vel_snapshot;
    txpdo.actual_torq = foc_torq_snapshot;
    __enable_irq();

    lan9252_write_burst(SM3_OFFSET, (uint8_t *)&txpdo, sizeof(txpdo));
}
```

---

## 调试流程总结

当用户提交 LAN9252 + EtherCAT 代码调试问题时，按以下优先级排查：

```
1. SPI 通信验证
   └── 读 BYTE_TEST (0x0064) → 期望 0x87654321

2. ESC 基础配置
   └── ID_REV, 时钟, EEPROM 加载, PDI 模式

3. EtherCAT 链路
   └── Link 灯亮, Wireshark 能抓到帧, AL_STATUS 变化

4. SM / FMMU 配置
   └── 地址不重叠, 长度匹配, PDO 方向正确

5. CoE 对象字典
   └── SDO 可读 0x1000, PDO 映射入口位宽正确

6. CiA402 状态机
   └── 不跳状态, Fault Reset 边沿检测, 状态字与状态一致

7. FOC 对接
   └── 单位转换正确, 插补平滑, 数据一致性(临界区保护)

8. 实时性
   └── ISR 耗时 < SYNC0 周期的 5%, 主循环在下次 SYNC0 前处理完毕
```
