## Project 1: OnboardLED
- This project implements blinking of the onboard LED of STM32 Nucleo G474RET6 using STM 32 HAL library.
- The project was configured using STM32CubeMX and developed in STM32CubeIDE.
- The microcontroller pin 'PA5' was configured as it is internally mapped to the onboard user LED 'LD2'.
- <img width="567" height="572" alt="Screenshot 2026-08-26 212946" src="https://github.com/user-attachments/assets/9e575857-ab03-41a3-8f82-509269da9ba6" />
- The target output of blinking the onboard LED is achieved by toggling its state using HAL_GPIO_TogglePin() function and implementing a delay using HAL_Delay() function.

## Project 2: ExternalLED
- This project implements blinking of an external LED, wired on a breadboard, using STM32 Nucleo G474RET6 using STM 32 HAL library.
- The hardware includes a red LED and a 330Ω resistor connected in series.
- Anode of the LED is connected to the microcontroller pin 'PB0' which is mapped to the Arduino 'A3' header pin.
- <img width="488" height="568" alt="Screenshot 2026-08-26 213032" src="https://github.com/user-attachments/assets/5510f621-3f30-44ee-a2d2-1195193c4c22" />

- Cathode of the LED is connected to the resistor. The other terminal of the is connected to the GND to complete the circuit.
- The blinking implemented uses the same logic as that of the OnboardLED project

## Project 3: CANloopback
- This project implements CAN in loopback mode within an STM32 Nucleo G474RET6.
- The result observed will be the blinking of the internal LED and a hexadecimal dataset printed on the serial monitor.
- The PA12 and PA11 pins were configured for FDCAN implementation.
- PA12 acts as the transmitter TX and PA11 acts as the receiver RX.
- The microcontroller pin 'PA5' was configured as it is internally mapped to the onboard user LED 'LD2'.
- <img width="422" height="405" alt="Screenshot 2026-12-03 221306" src="https://github.com/user-attachments/assets/8a1ffc5c-349d-4935-aadf-624c4bb76f78" />
- The blinking implemented uses the same logic as that of the OnboardLED project.

## Project 4: CAN
- This project implements CAN in normal mode between two STM32 Nucleo G474RET6 boards.
- The same CubeMX configuration as CANloopback project is used.
- The result observed is: One board blinking 5 times at 150ms blink rate and the other board blinking 3 times at 250ms blink rate.
