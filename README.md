# STM32 电控组前三次培训 基础作业

## 第一次作业完成内容

- 任务1：外接 LED 以 500ms 周期闪烁，使用 `HAL_Delay(500)`。
- 任务2：外接 LED 以 500ms 周期闪烁，不使用 `HAL_Delay`，使用 `HAL_GetTick()` 非阻塞计时。
- 任务3：按键 EXTI 控制 LED 开关，PB0 下降沿中断 + 20ms 软件消抖。
- 任务4：代码已提交到本仓库。

## 硬件与接线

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

不使用 `HAL_Delay`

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

## 构建与烧录

1. 用 Keil MDK-ARM 打开对应任务目录下的 `MDK-ARM/*.uvprojx`。
2. `F7` 编译。
3. `F8` 通过 ST-Link 下载。
4. 按开发板复位键运行。

## 第二次作业

-任务一：定时器中断消抖按钮。用TIM3的中断函数，每1ms确定一次PB0的状态，连续20ms即可确定按下或松开按钮，记录按下按钮的持续时间，判断是长按短按，长按则用翻转函数每100ms翻转一次小灯的亮灭。 
-任务二：pwm呼吸机和舵机。先在cubemx里配置pwm的频率，呼吸机选71的psc和999的ARR，使pwm频率为1khz，占空比ccr从0到1000调整亮度，每1ms加1或减一，来回就是2秒，正好是要求的周期;舵机选71的PSC和19999的ARR，pwm频率为72Mhz/（71+1）（19999+1），刚好为50hz。ccr与角度的换算：ccr=500+angle2000/180,0度对应的ccr为500,45度对应的1000,90度对应的1500,180度对应的2500。 
-任务三：ADC采集电位器电压。ADC时钟要除6配成12MHz，每200ms检测一次电压值，电压由ADC值根据voltage_ms=adc_value*3300/4095的公式换算可得。

##第三次作业
-任务一：串口和USB发送三节命令控制舵机。串口需注意TX与RX反接，串口助手必须使用HEX发送，第一字节固定为A5，第二字节转化为舵机角度，第三字节CRC进行校验。
-任务二：两行字符串最长公共连续子串。使用暴力枚举，串口助手用字符串发送。
