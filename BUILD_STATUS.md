# Build Status - NUCLEO-L432KC Port

## Compilation Results ✓

Successfully compiled for NUCLEO-L432KC (STM32L432KCU6)

### Memory Usage:
- **Flash**: 67,800 bytes program + 736 bytes data = **68,536 / 262,144 bytes (26%)**
- **RAM**: 4,560 bytes BSS + 736 bytes data = **5,296 / 65,536 bytes (8%)**

### Build Output:
- firmware.bin: 68,540 bytes
- firmware.elf: 142,272 bytes
- firmware.map: 673,014 bytes

### Dependencies:
- TinyGPSPlus @ 1.1.0
- Adafruit MMC56x3 @ 1.0.2
- Adafruit Unified Sensor @ 1.1.15
- SPI @ 1.1.0
- Wire @ 1.0.0
- Servo @ 1.1.2

## Comparison with STM32F401CB Black Pill

| Feature | STM32F401CB | NUCLEO-L432KC |
|---------|-------------|---------------|
| CPU | 84 MHz | 80 MHz |
| Flash | 128 KB | 256 KB |
| RAM | 64 KB | 64 KB |
| Voltage | 3.3V | 3.3V |
| LED | PC13 (external) | PB3 (onboard) |
| PPM Pin | PB0 | PA8 (D7) |
| GPS UART | USART2 | USART2 |
| GPS RX/TX | PA3/PA2 | PA15/PA2 |
| Debug UART | USART1 | USART1 |

## Next Steps:
1. Test on physical NUCLEO-L432KC hardware
2. Verify all peripherals:
   - GPS on USART2 (PA15/PA2)
   - PPM receiver on PA8
   - HC12 telemetry on USART1 (PA9/PA10)
   - ICM-42688-P gyro on SPI1
   - IST8310 compass on I2C
   - ESC motors on PB6/PB7 (check I2C conflict)
3. Resolve I2C/ESC pin conflict if needed (consider moving I2C to A4/A5)

## Repository:
https://github.com/jbdupont-hue/Bouee_Regate_Nucleo-L432KC.git
