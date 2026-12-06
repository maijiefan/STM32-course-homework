# STM32 电控组前三次培训 基础作业

## 第一次作业完成内容

- 任务1：外接 LED 以 500ms 周期闪烁，使用 `HAL_Delay(500)`。
- 任务2：外接 LED 以 500ms 周期闪烁，不使用 `HAL_Delay`，使用 `HAL_GetTick()` 非阻塞计时。
- 任务3：按键 EXTI 控制 LED 开关，PB0 下降沿中断 + 20ms 软件消抖。

### 硬件与接线

- 开发板：STM32F103C8T6 最小系统板
- 烧录器：ST-Link V2，SWD 接口
- LED：PA0 → 330Ω → LED 长脚 → LED 短脚 → GND
- LED 为高电平点亮
- 按键：PB0 → 按键 → GND
- 按键使用内部上拉，按下为低电平，下降沿触发
- ST-Link 与开发板共地

## 任务说明

### 任务1

工程目录：`第一次作业-任务1/`

核心逻辑：

    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
    HAL_Delay(500);

### 任务2

工程目录：`第一次作业-任务2/`

核心逻辑：

    if ((HAL_GetTick() - last_tick) >= 500U)
    {
        last_tick = HAL_GetTick();
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
    }

不使用 `HAL_Delay`。

### 任务3

工程目录：`第一次作业-任务3/`

- PB0 配置为 GPIO_EXTI0
- 上拉输入，下降沿触发
- 中断回调只记录时间戳和标志
- 主循环等待 20ms 后重新读取 PB0，仍为低电平才翻转 LED
- 现象：按一次翻转一次，长按只翻转一次

核心逻辑：

    if (key_pending && ((HAL_GetTick() - key_edge_tick) >= 20U))
    {
        key_pending = 0;

        if (HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin) == GPIO_PIN_RESET)
        {
            HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
        }
    }

### 构建与烧录

1. 用 Keil MDK-ARM 打开对应任务目录下的 `MDK-ARM/*.uvprojx`。
2. `F7` 编译。
3. `F8` 通过 ST-Link 下载。
4. 按开发板复位键运行。

## 第二次作业

- 任务一：定时器中断消抖按钮。用 TIM3 的中断函数，每 1ms 确定一次 PB0 的状态，连续 20ms 即可确定按下或松开按钮，记录按下按钮的持续时间，判断是长按短按；长按则每 100ms 翻转一次小灯，实现 5Hz 快闪。
- 任务二：PWM 呼吸灯和舵机。呼吸灯选 PSC=71、ARR=999，PWM 频率为 1kHz，占空比 CCR 从 0 到 1000 调整亮度，每 20ms 更新一次，每次加/减 20，约 2 秒一个周期；舵机选 PSC=71、ARR=19999，PWM 频率为 50Hz。CCR 与角度的换算：`CCR = 500 + angle × 2000 / 180`，0° 对应 500，45° 对应 1000，90° 对应 1500，180° 对应 2500。
- 任务三：ADC 采集电位器电压。ADC 时钟分频为 6，得到 12MHz，每 200ms 检测一次电压值，电压由 ADC 值换算：`voltage_mv = adc_value × 3300 / 4095`。

## 第三次作业

- 任务一：串口和 USB 发送 3 字节命令控制舵机。串口注意 TX 与 RX 交叉连接，串口助手必须使用 HEX 发送；第一字节固定为 A5，第二字节为舵机角度，第三字节为 CRC8 校验。
- 任务二：两行字符串最长公共连续子串。使用暴力枚举，串口助手用字符串方式发送，不使用 HEX。

### 第三次作业工程目录

- `Task1_UART/`：任务一 串口版
- `Task1_USB/`：任务一 USB CDC 版
- `Task2_string/`：任务二 字符串处理
