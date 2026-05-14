# 瑞萨 RA/RX/RL78 系列参考

## 瑞萨 RA 系列 (Cortex-M23/M33/M4)

基于 Arm Cortex-M，使用瑞萨 FSP (Flexible Software Package) 框架。

### 外设访问方式

瑞萨 RA 使用两种方式访问外设寄存器：
1. **Direct register access** — 通过 CMSIS 头文件的 `R_XXX->REG` 结构体
2. **FSP API** — `R_XXX_Open()`, `R_XXX_Read()`, `R_XXX_Write()`, `R_XXX_Close()`

### 外设基地址

RA 系列外设基地址因具体型号（RA2/RA4/RA6/RA8）而异，典型地址空间：
- 外设 I/O: 0x40000000–0x400FFFFF
- 系统控制: 0x4001E000–0x4001FFFF

### 时钟系统

- 主时钟 (MOSC/SOSC) → PLL → SYS_CLK (System Clock)
- 外设模块时钟 (PCLKA/PCLKB/PCLKC/PCLKD)
- 需要在外设使用前在 FSP Configuration 中使能对应时钟

### FSP 代码示例

```c
/* FSP-style UART init */
fsp_err_t err;
err = R_SCI_UART_Open(&g_uart0_ctrl, &g_uart0_cfg);
if (err != FSP_SUCCESS) {
    /* handle error */
}
```

### 中断

- NVIC 中断号在 `vector_data.h` 中定义
- FSP 中断回调通过 `user_uart_callback()` 注册

## 瑞萨 RX 系列 (RXv2/RXv3 内核)

瑞萨自有 32 位 CISC 内核，寄存器命名与 ARM 完全不同。

### 外设寄存器命名

- 寄存器直接以功能命名（如 `SCI0.SCR` — Serial Control Register）
- 不使用 CMSIS 风格的 `_Pos`/`_Msk` 宏

### 位操作指令

RX 内核支持硬件位操作指令 (BSET/BCLR/BTST)，编译器通常自动识别：
```c
SCI0.SCR.BIT.TE = 1;  /* 编译器生成 BSET 指令 */
```

### 端序

RX 支持双端序（little/big selectable），默认为小端序。

## 瑞萨 RL78 系列 (16 位内核)

超低功耗 16 位 MCU，寄存器宽度多为 8 位。

### 寄存器和 SFR

- 外设寄存器称为 SFR (Special Function Register)
- 8 位访问，部分寄存器需要 16 位成对操作
- 必须通过 `#pragma sfr` 或编译器内置地址空间声明

### 代码示例

```c
#pragma sfr
__sfr __at(0xFFF00) uint8_t P0;   /* Port 0 register */
__sfr __at(0xFFF20) uint8_t PM0;  /* Port 0 mode register */
```

## 通用移植要点

从 STM32 移植到瑞萨时：
1. 瑞萨 FSP 配置工具生成的 `hal_data.h` 包含所有外设配置
2. 不可绕过 FSP 直接操作寄存器（除非使用 Direct Register Access 模式）
3. 中断回调是用户定义的 `void callback(uart_callback_args_t *p_args)`
4. 时钟配置通过 FSP GUI 生成，不建议手动修改
