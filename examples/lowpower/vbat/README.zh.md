| 支持的目标 | ESP32-H2 | ESP32-P4 |
| ---------- | -------- | -------- |

# VBAT 示例

（有关示例的更多信息，请参阅上层 `examples` 目录中的 `README.md` 文件。）

当应用处于空闲并进入深度睡眠（deepsleep）时，你可能想断开主电源以节省电量（因为主电源通常也为板上其他耗电设备供电），但又希望 ESP 芯片保持 RTC 定时和唤醒功能。或者当主电源即将欠压时，你希望进入仅保持 RTC 定时的深度睡眠并由另一个电源供电。在这些情况下，你可以使用此功能，在进入深度睡眠时让芯片切换到备用电池电源。

此示例演示了 ESP 备用电池供电方案，具有以下特性：

- 支持在深度睡眠期间使用备用电源（VBAT），并且在主电源断开后 RTC 定时器可以继续计时。
- 支持 PMU 在睡眠/唤醒期间自动切换电源，在进入睡眠模式时自动切换到备用电源，唤醒时切换回主电源。
- 支持电池电压检测，在发生欠压时唤醒芯片并切换回主电源。
- 支持电池充电，在达到阈值电压时自动停止充电，且充电电流可配置。
- 支持在给电池充电时选择芯片的状态，选项包括保持活跃、进入轻睡眠（lightsleep）或进入深度睡眠（deepsleep）。

## 如何使用此示例

### 所需硬件

此示例应在带有备用电池的开发板上运行。目前支持以下开发板：
- [ESP32-P4-Function-EV-Board Rev](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4-function-ev-board/index.html#esp32-p4-function-ev-board)

```
                    0(%1)NC   ┌──────────┐
       BAT ─────^^^^───────┐    │          │
                         │    │          │  
                         │    │ ESP32-P4 │  
                         │    │          │  
   ESP_3V3 ─────^^^^──────┴───────┬────VBAT      │
                    0(%1)     └──────────┘
```

默认情况下，该开发板上的 ESP_VBAT 电源通过一个 0 Ω 电阻短接到 ESP_3V3。

**你需要将 ESP_3V3 上的 0 Ω 电阻重新焊到 BAT 的空焊盘上。（你可以在开发板的原理图文档中找到电阻位置）。然后将 `RTC_Battery +` 连接到电池正极，`RTC_Battery -` 连接到电池负极。**

### 配置项目

```
idf.py menuconfig
```

- 如果你使用不可充电电池，可以通过 `Component config → Hardware Settings → Power Supplier → RTC Backup Battery` 启用 VBAT 欠压唤醒（VBAT brownout wakeup）。
- 如果你使用可充电电池，可通过 `Component config → Hardware Settings → Power Supplier → RTC Backup Battery -> The battery for RTC battery is a rechargeable battery` 启用自动唤醒充电功能。
- 充电电流限制电阻可以通过 `Component config → Hardware Settings → Power Supplier → RTC Backup Battery -> vbat charger circuit resistor value (ohms)` 配置。
- 在等待电池充电期间芯片的状态可以通过 `Example Configuration → Configure the chip state while waiting for battery charging` 选择（例如保持活动、进入轻睡眠或进入深度睡眠）。
- 检查电池是否充满的周期可以通过 `Battery charging done check period (in seconds)` 选择。

### 构建并烧录

将项目构建并烧录到板子，然后运行监视（monitor）工具查看串口输出：

```
idf.py -p PORT flash monitor
```

（将 PORT 替换为要使用的串口名称。）

（要退出串口监视器，按下 Ctrl-]。）

有关使用 ESP-IDF 构建项目的完整步骤，请参阅入门指南（Getting Started Guide）。

## 示例输出

在首次启动时，此示例会检测到这是第一次启动并输出如下日志：

```
...
I (271) main_task: Started on CPU0
I (281) main_task: Calling app_main()
Not a deep sleep reset
Current RTC Time: 110106 (us)
Entering deep sleep
```

然后芯片将进入深度睡眠，并切换到 VBAT 电源。

如果使用不可充电电池，默认情况下当 VBAT 欠压时不会发生任何事情，但如果启用了 `CONFIG_ESP_VBAT_WAKEUP_CHIP_ON_VBAT_BROWNOUT`，当电池电压降到配置的欠压阈值 `ESP_VBAT_BROWNOUT_DET_LVL_SEL` 时，芯片会被唤醒并再次进入睡眠，但在深度睡眠期间不会切换到 VBAT 电源。

```
W VBAT: RTC battery voltage low, please change battery...
Battery is low, VBAT power will not be used during deep sleep!
Current RTC Time: 18493666 (us)
Entering deep sleep
```

如果使用可充电电池，当电池电压降到配置的充电阈值（`CONFIG_ESP_VBAT_DET_LVL_LOW_SEL`）时，芯片会被唤醒并开始给电池充电；当电池电压升到配置的停止充电阈值（`CONFIG_ESP_VBAT_DET_LVL_HIGH_SEL`）时，芯片会停止充电并重新进入深度睡眠，如此反复。将会输出如下日志：

```
...
W VBAT: RTC battery voltage low, start charging...
Wake up from Low power VBAT 
Battery is low, waiting for charging to complete before going to sleep!
W VBAT: RTC battery voltage reaches high limit , stop charging...
Current RTC Time: 20753113 (us)
Entering deep sleep
...
```
