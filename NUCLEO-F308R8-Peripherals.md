## I<sup>2</sup>C
The STM32F302R8 has three I<sup>2</sup>C (Inter-Integrated Circuit) peripherals, all of which are broken out to the headers on the NUCLEO development board.

| Peripheral | SDA Pin | SCL Pin | Wire Port Name |
|---|---|---|---|
| I2C1 | PA14/PB7/PB9 | PA15/PB6/PB8 | `Wire1` |
| I2C2 | PA10 | PA9 | `Wire2` |
| I2C3 | PB5 | PA8 | `Wire3` |

## U(S)ART
The STM32F302R8 has three USART (Universal Synchronous/Asynchronous Receiver Transmitter) peripherals, all of which are broken out to the headers on the NUCLEO development board.

On the NUCLEO-F302R8 development board, the USB/UART converter is connected to `Serial2` on pins PA2 and PA3.

| Peripheral | TX Pin | RX Pin | Serial Port Name |
|---|---|---|---|
| USART1 | PA9/PB6 | PA10/PB7 | `Serial1` |
| USART2 | PA2/PA14/PB3 | PA3/PA15/PB4 | `Serial2` |
| USART3 | PB9/PB10 | PB8/PB11 | `Serial3` |