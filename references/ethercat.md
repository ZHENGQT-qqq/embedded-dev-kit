# EtherCAT 协议速查 — LAN9252 + CoE + CiA402

## LAN9252 寄存器映射

### SPI 通信基础

**16-bit 地址模式 (CMD[1:0]=01)：**
- 每次传输先发 2 字节地址 (MSB first)，后接数据
- 地址 bit[15:13] 选择块 (0=直接寻址, 1=间接寻址), bit[12:0] 为偏移
- 地址段: 0x0000–0x0FFF (直接), 0x1000–0x1FFF (间接 16-bit), 0x2000–0x3FFF (ESC 内部 RAM)

**SPI 时序要求 (Mode 3, CPOL=1, CPHA=1)：**
- SCK 空闲时为高，数据在 SCK 下降沿改变、上升沿采样
- /CS 从高到低后第一个 SCK 边沿之前需 ≥40ns 建立时间
- /CS 从低到高前最后一个 SCK 边沿之后需 ≥40ns 保持时间
- 连续访问期间 /CS 必须保持低电平

### 关键寄存器地址表

#### 系统与识别寄存器

| 寄存器名 | 地址 | 大小 | 描述 |
|---------|------|------|------|
| BYTE_TEST | 0x0064 | 32-bit | 字节序测试，应返回 0x87654321 |
| ID_REV | 0x0050 | 32-bit | 芯片 ID 和版本 |
| HW_CFG | 0x0074 | 32-bit | 硬件配置 |
| RESET_CTL | 0x01F8 | 32-bit | 复位控制寄存器 |
| PDI_CTL | 0x0140 | 16-bit | PDI 接口控制 |
| ECAT_CSR_DATA | 0x0300 | 变长 | ESC 片内 RAM 访问窗口 |

#### 中断寄存器

| 寄存器名 | 地址 | 大小 | 描述 |
|---------|------|------|------|
| IRQ_CFG | 0x0054 | 32-bit | IRQ 极性/模式配置 |
| IRQ_STATUS | 0x0058 | 32-bit | 当前中断状态 |

#### EtherCAT 核心寄存器 (ESC 地址空间)

| 寄存器名 | ESC 地址 | 大小 | 描述 |
|---------|----------|------|------|
| ESC_RST | 0x0040 | 16-bit | ESC 软件复位 |
| AL_CONTROL | 0x0120 | 16-bit | 应用层控制 |
| AL_STATUS | 0x0130 | 16-bit | 应用层状态 |
| AL_STATUS_CODE | 0x0134 | 16-bit | 应用层错误码 |
| AL_EVENT_REQUEST | 0x0220 | 32-bit | AL 事件请求 (允许主站请求) |
| AL_EVENT_MASK | 0x0204 | 32-bit | AL 事件屏蔽 |
| AL_EVENT_STATUS | 0x0210 | 32-bit | AL 事件状态 (读取+写1清除) |
| DC_SYNC_ACT | 0x0981 | 8-bit | DC SYNC 激活状态 |
| DC_SYNC0_CYCLE | 0x09A0 | 32-bit | SYNC0 周期时间 (ns) |
| DC_SYNC1_CYCLE | 0x09A4 | 32-bit | SYNC1 周期时间 (ns) |
| DC_SYS_TIME | 0x0910 | 64-bit | DC 系统时间 |
| DC_RCV_TIME | 0x0918 | 64-bit | 接收时间戳 |

#### SM (SyncManager) 寄存器

| 寄存器名 | SM0 地址 | SM1 地址 | SM2 地址 | SM3 地址 | 描述 |
|---------|---------|---------|---------|---------|------|
| SMx_PHYS_ADDR | 0x0800 | 0x0808 | 0x0810 | 0x0818 | 物理起始地址 (16-bit) |
| SMx_LEN | 0x0802 | 0x080A | 0x0812 | 0x081A | 长度 (16-bit) |
| SMx_CTRL | 0x0804 | 0x080C | 0x0814 | 0x081C | 控制/状态 |
| SMx_STATUS | 0x0806 | 0x080E | 0x0816 | 0x081E | 状态 |

**SM_CTRL 位定义：**
| 位 | 功能 |
|----|------|
| 0 | 方向: 0=主站写(输出), 1=主站读(输入) |
| 1-3 | 模式: 0=未使用, 2=3-buffer(邮箱), 1=2-buffer(PDO) |
| 4 | 使能 |
| 5 | 邮箱中断使能 |

#### FMMU 寄存器

| 寄存器名 | FMMU0 地址 | FMMU1 地址 | 描述 |
|---------|-----------|-----------|------|
| FMMUx_LOG_START | 0x0600 | 0x0610 | 逻辑起始地址 (32-bit) |
| FMMUx_LEN | 0x0604 | 0x0614 | 映射长度 (16-bit) |
| FMMUx_LOG_START_BIT | 0x0606 | 0x0616 | 逻辑起始位 (8-bit) |
| FMMUx_LOG_STOP_BIT | 0x0607 | 0x0617 | 逻辑终止位 (8-bit) |
| FMMUx_PHYS_START | 0x0608 | 0x0618 | 物理起始地址 (16-bit) |
| FMMUx_PHYS_START_BIT | 0x060A | 0x061A | 物理起始位 (8-bit) |
| FMMUx_TYPE | 0x060B | 0x061B | 类型: 0=未使用, 1=写, 2=读, 3=读写 |
| FMMUx_ACTIVATE | 0x060C | 0x061C | 激活: 0=禁用, 1=启用 |

### EEPROM (ESI)

- EEPROM 地址: 0x0050 (I2C 连接到 LAN9252 内部)
- 上电后 LAN9252 自动加载 ESI (EtherCAT Slave Information) 到内部 RAM
- ESI 前 32 字节为 ESC 配置区 (PDI 类型、SM 配置、FMMU 需求等)
- 通过 0x0500–0x050F 检查 PDI 配置状态

---

## EtherCAT 数据帧结构

### EtherCAT 子报文 (Datagram)

```
┌──────┬─────┬────────┬───────┬───────┬────────────┬──────┐
│ Cmd  │ Idx │ Addr   │ Len   │ Cir   │ Data       │ WKC  │
│ (8b) │(8b) │ (32b)  │(11b) │ (5b)  │ (1-1486B)  │(16b) │
└──────┴─────┴────────┴───────┴───────┴────────────┴──────┘
```

常用命令：
| 命令 | 代码 | 用途 |
|------|------|------|
| APRD | 1 | 自增位置读 |
| APWR | 2 | 自增位置写 |
| APRW | 3 | 自增位置读写 |
| FPRD | 4 | 固定地址读 |
| FPWR | 5 | 固定地址写 |
| FPRW | 6 | 固定地址读写 |
| BRD  | 7 | 广播读 |
| BWR  | 8 | 广播写 |
| BRW  | 9 | 广播读写 |
| LRD  | 10 | 逻辑地址读 |
| LWR  | 11 | 逻辑地址写 |
| LRW  | 12 | 逻辑地址读写 |

### WKC (Working Counter)
- 每经过一个匹配的从站，WKC 递增 1
- 主站检查 WKC 判断数据是否被正确处理
- **常见 Bug：** 从站地址不匹配导致 WKC=0

---

## CoE 对象字典

### 通信对象 (0x1000–0x0FFF)

| 索引 | 子索引 | 名称 | 类型 | 访问 | 典型值 |
|------|--------|------|------|------|--------|
| 0x1000 | 0 | Device Type | U32 | RO | 0x00020192 (伺服) |
| 0x1001 | 0 | Error Register | U8 | RO | bit0=通用错误 |
| 0x1008 | 0 | Device Name | STR | RO | "MyServoDrive" |
| 0x1009 | 0 | HW Version | STR | RO | "1.0.0" |
| 0x100A | 0 | SW Version | STR | RO | "1.0.0" |
| 0x1018 | 1 | Vendor ID | U32 | RO | 厂商ID |
| 0x1018 | 2 | Product Code | U32 | RO | 产品代码 |
| 0x1018 | 3 | Revision | U32 | RO | 版本号 |
| 0x1018 | 4 | Serial No | U32 | RO | 序列号 |

### PDO 映射对象 (0x1600–0x1603, 0x1A00–0x1A03)

**RxPDO 映射 (0x1600)：**
```
子索引0: 映射条目数 (0-8)
子索引1: 0x60400010  // 控制字 (0x6040, 16-bit)
子索引2: 0x607A0020  // 目标位置 (0x607A, 32-bit)
子索引3: 0x60FF0020  // 目标速度 (0x60FF, 32-bit)
子索引4: 0x60600008  // 操作模式 (0x6060, 8-bit)
```

**TxPDO 映射 (0x1A00)：**
```
子索引0: 映射条目数 (0-8)
子索引1: 0x60410010  // 状态字 (0x6041, 16-bit)
子索引2: 0x60640020  // 实际位置 (0x6064, 32-bit)
子索引3: 0x606C0020  // 实际速度 (0x606C, 32-bit)
子索引4: 0x60770010  // 实际扭矩 (0x6077, 16-bit)
```

**PDO 映射条目编码格式：**
```
位[31:16]: 对象索引 (如 0x6040)
位[15:8]:  子索引 (通常为 0)
位[7:0]:   位宽 (如 0x10 = 16-bit, 0x20 = 32-bit, 0x08 = 8-bit)
```

### SM 通信类型分配 (0x1C00–0x1C13)

| 索引 | 描述 | 值 |
|------|------|---|
| 0x1C00 | SM0 通信类型 | 1 (邮箱输出) |
| 0x1C01 | SM1 通信类型 | 1 (邮箱输入) |
| 0x1C02 | SM2 通信类型 | 3 (过程数据输出=RxPDO) |
| 0x1C03 | SM3 通信类型 | 3 (过程数据输入=TxPDO) |
| 0x1C12 | SM2 PDO 分配 | 子索引0=1, 子索引1=0x1600 |
| 0x1C13 | SM3 PDO 分配 | 子索引0=1, 子索引1=0x1A00 |

---

## CiA402 驱动协议速查

### 状态机转换命令字

| 命令 | 控制字 (0x6040) | 状态字 (0x6041) 期望值 |
|------|----------------|---------------------|
| Shutdown | 0x06 | 0x0021 (Ready to Switch On) |
| Switch On | 0x07 | 0x0023 (Switched On) |
| Switch On + Enable | 0x0F | 0x0027 (Operation Enabled) |
| Disable Voltage | 0x00 | 0x0040 (Switch On Disabled) |
| Quick Stop | 0x02 | 0x0017 (Quick Stop Active) |
| Disable Operation | 0x07 | 0x0023 (Switched On) |
| Fault Reset | 0x80 (上升沿) | 0x0040 (Switch On Disabled) |

**状态机代码审查要点：**
```c
// 不允许的跳转 — 直接跳到 Operation Enabled
if (controlword == 0x0F && current_state == STATE_SWITCH_ON_DISABLED) {
    state = STATE_OPERATION_ENABLED;  // ❌ 必须经过 SWITCHED_ON
}

// 正确做法：
if (controlword == 0x06 && state == STATE_SWITCH_ON_DISABLED) {
    state = STATE_READY_TO_SWITCH_ON;
} else if (controlword == 0x07 && state == STATE_READY_TO_SWITCH_ON) {
    state = STATE_SWITCHED_ON;
} else if (controlword == 0x0F && state == STATE_SWITCHED_ON) {
    state = STATE_OPERATION_ENABLED;
} else if (controlword == 0x80 && (state == STATE_FAULT || state == STATE_FAULT_REACTION)) {
    state = STATE_SWITCH_ON_DISABLED;
}
```

### CiA402 常用对象 (0x6000–0x6FFF)

| 索引 | 名称 | 类型 | CSP 模式用法 |
|------|------|------|------------|
| 0x6040 | 控制字 | U16 | 写: 控制命令 |
| 0x6041 | 状态字 | U16 | 读: 当前状态 |
| 0x6060 | 操作模式 | S8 | 写: 8=CSP |
| 0x6061 | 当前模式显示 | S8 | 读: 当前模式 |
| 0x6064 | 实际位置 | S32 | 读: 编码器位置 |
| 0x606C | 实际速度 | S32 | 读: 编码器速度 |
| 0x6077 | 实际扭矩 | S16 | 读: Iq/额定电流 *1000 |
| 0x607A | 目标位置 | S32 | 写: CSP 目标 |
| 0x6081 | 速度曲线 | U32 | 写: 最大运行速度 |
| 0x6083 | 加速度曲线 | U32 | 写: 加速度 |
| 0x6084 | 减速度曲线 | U32 | 写: 减速度 |
| 0x6085 | Quick Stop 减速度 | U32 | 写: 急停减速度 |
| 0x60FF | 目标速度 | S32 | 写: CSV 目标 |

### 单位约定

| 量 | 单位 | 说明 |
|----|------|------|
| 位置 | 编码器脉冲数 / 用户定义单位 | 取决于编码器分辨率和齿轮比 |
| 速度 | 脉冲/s / 或 rpm (通过 0x608F 配置) | FOC 内部用机械 rad/s |
| 扭矩 | ‰ (千分) 额定扭矩 | 1000 = 100% 额定扭矩 |
| 加速度 | 位置单位/s² | |

---

## 调试信号检查顺序 (总线不通时)

```
1. 硬件层
   ├── 电源: 3.3V / 1.2V 正常
   ├── 晶振: 25 MHz 起振
   ├── SPI: BYTE_TEST 返回 0x87654321
   ├── ID_REV 返回正确的芯片 ID
   └── nIRQ 引脚电平正常 (未卡死)
   
2. ESC 层
   ├── EEPROM Loaded 状态 (0x0502 bit0) = 1
   ├── AL_STATUS 初始 = 0x0001 (INIT)
   ├── SM 寄存器可读写
   └── DC 系统时间在递增
   
3. EtherCAT 链路
   ├── 网线连接 (Link 指示灯亮)
   ├── Wireshark 能抓到主站发出的 EtherCAT 帧
   ├── 从站地址匹配 (AL_STATUS 从 INIT 变化)
   └── WKC > 0 (主站侧确认)

4. CoE 层
   ├── SDO 能读取 0x1000 (Device Type)
   ├── SDO 能读取 0x1018 (Identity Object)
   └── PDO 映射可被主站配置

5. CiA402 层
   ├── 控制字写入后状态字变化
   ├── 状态机正常流转
   └── CSP 模式下目标位置更新后实际位置跟踪
```
