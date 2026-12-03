# Bare-Metal STM32F4 Examples

Register-level C examples for the **STM32F415RGT6**. The projects progress from blinking an LED with memory-mapped registers to configuring UART, ADC, SysTick, general-purpose timers, and DMA. Each example is a standalone STM32CubeIDE project.

## Examples

| Peripheral | Projects |
| --- | --- |
| GPIO | [LED blink with register addresses](0_led_blink/), [LED blink with register structs](1_led_blink_struct/), [CMSIS GPIO output](2_GPIO_OUTPUT/), [GPIO set/reset](3_GPIO_brr/), [GPIO input](4_GPIO_Input/) |
| USART2 | [Transmit](5_UART_Tx/), [Reusable transmit driver](6_UART_Tx2_modul/), [Receive](8_UART_Rx/) |
| ADC | [Single conversion](9_ADC_single_conversion/), [Continuous conversion](10_ADC_continious_conversion/) |
| SysTick and timers | [SysTick delays](11_systick_delay/), [Timer polling](12_Timers/), [Output compare](13_outputCompare/), [Input capture](14_inputtCompare/) |
| DMA | [ADC and USART DMA experiments](ADC_DMA_DSP/) |

## Open a project

1. Open STM32CubeIDE and choose a fresh workspace. Use **File → Import → General → Existing Projects into Workspace** and select the example directory to import.
2. For examples that include `stm32f4xx.h`, open **Project Properties → C/C++ Build → Settings → MCU GCC Compiler → Include paths**. Replace the original machine’s CMSIS paths with paths to `Chip_headers/CMSIS/Include` and `Chip_headers/CMSIS/Device/ST/STM32F4xx/Include` in your clone. Keep the example’s own `Inc` path when present.
3. Select **Project → Build Project**. Check the pins in the example’s `Src/main.c` before connecting hardware or starting a debug session.

Start with [the first LED example](0_led_blink/Src/main.c) to see the register setup before moving on to the CMSIS-based projects. The included [CMSIS headers](Chip_headers/CMSIS/) provide the STM32 register definitions used in later examples.

## License

The repository has an [MIT license](LICENSE). The bundled ST device headers include a [separate license](Chip_headers/CMSIS/Device/ST/STM32F4xx/LICENSE.txt).
