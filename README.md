## Important Note

The firmware in this repository is compatible with the ODrive v3.x (NRND) and is no longer under active development.

Firmware for the new generation of ODrives ([ODrive Pro](https://odriverobotics.com/shop/odrive-pro), [S1](https://odriverobotics.com/shop/odrive-s1), [Micro](https://odriverobotics.com/shop/odrive-micro), etc.) is currently being actively maintained and developed, however its source code is currently not publicly available. Access may be available under NDA, please [reach out to us](mailto:info@odriverobotics.com) for inquiries.

## DENG FOC 单轴带屏板适配说明

本仓库是官方 ODrive v3.x 固件的硬件适配分支，面向 **灯哥/DENG FOC 单轴带 ST7789 屏的 ODrive 兼容板**。除下述内容外，FOC、电流环、CAN/UART/USB 协议和 `odrivetool` 接口均保持官方 0.5.6 实现。

### 基线与提交

- 官方基线：`3a2e4dd1bfbda9e4c534d5c7d8428a99c361e783`（官方 `master`，包含 `fw-v0.5.6` 标签之后的 5 个修复）
- 硬件适配提交：`15f034d4 Add DENG FOC single-axis ST7789 HMI support`
- 构建板型：`v3.5-24V`
- 固件版本：`0.5.6-dev`（适配提交位于 `fw-v0.5.6` 标签之后）
- 适配提交包含 16 个文件，新增 2343 行、删除 42 行；构建产物未纳入版本控制

### 1. 单轴化

原官方固件是双轴 M0/M1 架构，本板只使用 M0：

- `Firmware/MotorControl/main.cpp` 只调用 `axes[0].motor_.setup()`、`axes[0].encoder_.setup()` 和 `axes[0].start_thread()`。
- `Firmware/Board/v3/Src/tim.c` 中 TIM8 的 M1 六路 PWM GPIO 复用初始化被 `#if 0` 禁用，避免 TIM8 作为控制环定时器的同时驱动 M1 功率级引脚。
- `AXIS_COUNT` 仍为 2，`axes[1]`、`motors[1]` 等对象仍然存在，但 M1 的电机、编码器和线程均未初始化，**M1 不可用**。
- 不应在 `axis1` 上配置或启动闭环控制；如需真正的单轴固件，应进一步裁剪 `AXIS_COUNT` 及相关配置。

### 2. LCD 与 HMI

新增 `Firmware/HMI/`，包含 ST7789 驱动、LCD 绘图/字库和 HMI 界面：

- 屏幕：ST7789，240×135，横屏，RGB565。
- 接口：GPIO 模拟 SPI，不使用硬件 SPI/I2C。
- 刷新线程：`HMI::Form_UpdataThread()`，周期 200 ms。
- 启动时显示初始化进度，进入 READY 后显示：
  - 母线电压 `Vbus`、母线电流 `Ibus`、MOSFET 温度 `Tfet`
  - 控制模式（Vol./Tor./Vel./Pos.）
  - 力矩、Iq/Id 实测值、Iq/Id 设定值
  - 速度、位置实测值和设定值
  - Axis/Motor/Encoder/Controller/ODrive 错误码（十六进制原始值）

LCD 引脚占用如下：

| LCD 信号 | MCU 引脚 | 原官方功能 |
|---|---|---|
| SCL | PB6 | M1_ENC_A / I2C1_SCL |
| SDA (MOSI) | PB7 | M1_ENC_B / I2C1_SDA |
| DC | PB1 | M1_CL / TIM8_CH3N |
| CS | PB0 | M1_BL / TIM8_CH2N |
| RES | PC15 | M1_ENC_Z |
| BL | PE15 | 未使用 |

这些引脚在 `Firmware/Board/v3/Inc/main.h` 中增加定义，并在 `LCD::Setup()` 内由 `LCD_GPIO_Init()` 重新配置为推挽输出。该初始化发生在 0.5.6 的 GPIO 模式初始化之后，因此会覆盖 ENC1/TIM8 的复用配置。

相关文件：

- `Firmware/HMI/hmi.cpp` / `hmi.hpp`
- `Firmware/HMI/LCD/lcd.cpp` / `lcd.hpp`
- `Firmware/HMI/LCD/st7789.c` / `st7789.h`
- `Firmware/HMI/LCD/lcd_font.h` / `lcd_pic.h`
- `Firmware/Tupfile.lua`（加入 HMI 源文件和 include 路径）

### 3. 编码器逻辑适配

相对官方 0.5.6，`Firmware/MotorControl/encoder.cpp` 有三处兼容性改动：

| 改动 | 官方行为 | 适配后行为 | 目的 |
|---|---|---|---|
| 绝对编码器预校准 | `pre_calibrated` 只对 HALL、SINCOS、ACIM 自动 ready | `MODE_FLAG_ABS` 也直接 ready | 保留已保存的 SPI 绝对编码器相位校准，避免每次上电重复校准 |
| 预校准失效判断 | `is_ready_ == false` 时清除 `config_.pre_calibrated` | 不再因 `!is_ready_` 清除，只在增量编码器未找到 index 时清除 | 避免启动时序或第一次 SPI 采样尚未完成时误删有效校准 |
| AMS 帧校验 | 检查偶校验位和错误位，失败则丢弃该帧 | 忽略校验位和错误位，直接取低 14 位位置 | 兼容校验位/错误位不符合标准 AS5047 帧格式的板载 SPI 磁编码器 |

这些改动是从原灯哥 0.5.1 固件继承的兼容性处理，不是官方推荐做法：

- **优势**：绝对编码器上电后不需要重新做偏移校准，启动更快、不会因校准转动机构；对校验位不兼容的编码器可以正常输出位置。
- **风险**：失去奇偶校验/错误位保护，受干扰的错误帧可能被接受，造成位置跳变或控制异常；同时可能保留过期或错误的 `pre_calibrated`/`phase_offset`。
- 如果使用标准 AS5047P 且校验正常，建议恢复官方的 AMS 校验逻辑以获得更好的可靠性。
- 更换编码器、修改 `cpr`、`direction` 或极对数后，必须重新校准并确认 `pre_calibrated`、`phase_offset` 和 `spi_error_rate`。

### 4. 构建与烧录

要求：`arm-none-eabi-gcc`、`tup`、Python 3（用于生成版本和接口文件）。Windows 环境可使用 WSL/Ubuntu，或自行安装 tup。

```bash
cd Firmware
make
```

构建产物：

- `Firmware/build/ODriveFirmware.hex`
- `Firmware/build/ODriveFirmware.bin`
- `Firmware/build/ODriveFirmware.elf`

`Firmware/tup.config` 已强制纳入版本控制并固定为 `v3.5-24V`；`.gitignore` 仍保留上游对 `tup.config` 的忽略规则。若烧录后需要保留旧配置，请先备份；0.5.2 起的 DFU 流程会擦除整片 Flash。

### 5. 已知限制

- 当前适配已完成编译验证，但**尚未在实物板上完成电机闭环、编码器和屏幕的完整验证**。
- M1 不可用，`axes[1]` 仅作为对象存在。
- HMI 只显示 M0 的状态。
- 编码器校验被绕过，噪声较大或线缆较长时建议恢复官方校验或增加硬件滤波。
- 固件显示为 `0.5.6-dev`，不是官方发布版本。

## Overview

![ODrive Logo](https://static1.squarespace.com/static/58aff26de4fcb53b5efd2f02/t/59bf2a7959cc6872bd68be7e/1505700483663/Odrive+logo+plus+text+black.png?format=1000w)

This project is all about accurately driving brushless motors, for cheap. The aim is to make it possible to use inexpensive brushless motors in high performance robotics projects, like [this](https://www.youtube.com/watch?v=WT4E5nb3KtY).

| Branch | Build Status |
|--------|--------------|
| master | [![Build Status](https://travis-ci.org/madcowswe/ODrive.png?branch=master)](https://travis-ci.org/madcowswe/ODrive) |
| devel  | [![Build Status](https://travis-ci.org/madcowswe/ODrive.png?branch=devel)](https://travis-ci.org/madcowswe/ODrive) |

[![pip install odrive (nightly)](https://github.com/madcowswe/ODrive/workflows/pip%20install%20odrive%20(nightly)/badge.svg)](https://github.com/madcowswe/ODrive/actions?query=workflow%3A%22pip+install+odrive+%28nightly%29%22)

Please refer to the [Developer Guide](https://docs.odriverobotics.com/v/latest/developer-guide.html#) to get started with ODrive firmware development.


### Repository Structure
 * **Firmware**: ODrive firmware
 * **tools**: Python library & tools
 * **docs**: Documentation

### Other Resources

 * [Main Website](https://www.odriverobotics.com/)
 * [User Guide](https://docs.odriverobotics.com/)
 * [Forum](https://discourse.odriverobotics.com/)
 * [Chat](https://discourse.odriverobotics.com/t/come-chat-with-us/281)
