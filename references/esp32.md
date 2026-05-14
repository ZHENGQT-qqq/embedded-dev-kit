# ESP32 驱动开发框架参考

ESP32 基于 Xtensa LX6 或 RISC-V 内核，使用 Espressif IDF (IoT Development Framework)。

## 驱动框架

ESP-IDF 的外设驱动使用两层模型：
1. **LL (Low-Level)** — `hal/xxx_ll.h`, 直接操作寄存器，宏定义形式
2. **HAL (Hardware Abstraction)** — `driver/xxx.h`, 高层 API，包含状态管理和互斥锁

生成驱动代码时优先使用 HAL API，仅在性能敏感场景下使用 LL。

## 外设基地址

ESP32 的外设基地址因芯片型号而异：

| 芯片 | 外设基地址 |
|------|----------|
| ESP32 | 0x3FF40000 (DPORT) |
| ESP32-S2 | 0x3F400000 |
| ESP32-S3 | 0x60000000 |
| ESP32-C3 | 0x60000000 (RISC-V) |
| ESP32-C6 | 0x60000000 |

## GPIO 驱动模式

```c
#include "driver/gpio.h"

/* 初始化 */
gpio_config_t io_conf = {
    .pin_bit_mask = (1ULL << GPIO_NUM_2),
    .mode         = GPIO_MODE_OUTPUT,
    .pull_up_en   = GPIO_PULLUP_DISABLE,
    .pull_down_en = GPIO_PULLDOWN_DISABLE,
    .intr_type    = GPIO_INTR_DISABLE
};
gpio_config(&io_conf);

/* 设置电平 */
gpio_set_level(GPIO_NUM_2, 1);
```

## UART 驱动

```c
#include "driver/uart.h"

uart_config_t uart_config = {
    .baud_rate  = 115200,
    .data_bits  = UART_DATA_8_BITS,
    .parity     = UART_PARITY_DISABLE,
    .stop_bits  = UART_STOP_BITS_1,
    .flow_ctrl  = UART_HW_FLOWCTRL_DISABLE,
    .source_clk = UART_SCLK_APB,
};
uart_driver_install(UART_NUM_0, 2048, 2048, 0, NULL, 0);
uart_param_config(UART_NUM_0, &uart_config);
uart_set_pin(UART_NUM_0, TXD_PIN, RXD_PIN, UART_PIN_NO_CHANGE, UART_PIN_NO_CHANGE);
```

## SPI 驱动

```c
#include "driver/spi_master.h"

spi_bus_config_t bus_cfg = {
    .mosi_io_num     = MOSI_PIN,
    .miso_io_num     = MISO_PIN,
    .sclk_io_num     = SCLK_PIN,
    .quadwp_io_num   = -1,
    .quadhd_io_num   = -1,
    .max_transfer_sz = 4092,
};
spi_bus_initialize(SPI2_HOST, &bus_cfg, SPI_DMA_CH_AUTO);

spi_device_interface_config_t dev_cfg = {
    .clock_speed_hz = 10 * 1000 * 1000,  /* 10 MHz */
    .mode           = 0,                  /* SPI mode 0: CPOL=0, CPHA=0 */
    .spics_io_num   = CS_PIN,
    .queue_size     = 7,
};
spi_device_handle_t spi_handle;
spi_bus_add_device(SPI2_HOST, &dev_cfg, &spi_handle);
```

## 中断处理

ESP-IDF 使用 FreeRTOS 任务模型：
- ISR 中只做最小处理（设置事件位、发送队列消息）
- 实际处理在独立任务中进行
- 使用 `xQueueSendFromISR()`, `xTaskNotifyFromISR()` 等 FreeRTOS ISR-safe API

```c
static void IRAM_ATTR gpio_isr_handler(void *arg)
{
    uint32_t gpio_num = (uint32_t)arg;
    xQueueSendFromISR(gpio_evt_queue, &gpio_num, NULL);
}
```

## 特殊注意事项

1. **IRAM_ATTR** — ISR 和其调用的函数必须放在 IRAM（指令 RAM）中，因为在 Flash 操作期间 Flash 不可读
2. **DRAM_ATTR** — DMA 缓冲区必须放在 DRAM 中
3. **DMA 内存对齐** — DMA 缓冲区通常需要 4 字节或 32 字节对齐（取决于外设）
4. **看门狗** — ESP32 有两个看门狗定时器（MWDT0/MWDT1），默认开启中断看门狗 (IWDT)
5. **电源管理** — 自动 Light Sleep 可能在 UART 接收时丢失数据
6. **RTC 外设** — 部分外设属于 RTC 域，在 Deep Sleep 期间仍可工作
