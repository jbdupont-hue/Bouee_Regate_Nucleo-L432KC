# NUCLEO-L432KC Port Notes

This project has been ported from STM32F401 Black Pill to NUCLEO-L432KC.

## Pin Mapping Changes

### Key Differences:
- **LED_GPS**: Changed from PC13 to PB3 (onboard LED)
- **GPS_RX/TX**: Changed to PA15(RX)/PA2(TX) for USART2
- **PPM_PIN**: Changed from PB0 to PA8 (D7)
- **I2C pins**: Note that MAG_SCL/SDA share pins with ESC (PB6/PB7)
  - If conflict occurs, use alternative I2C pins: PB8(SCL)/PB9(SDA)

### NUCLEO-L432KC Arduino Pin Reference:
- D0-D12: Digital pins
- A0-A7: Analog pins  
- D13: PA5 (SPI SCK)
- D12: PA6 (SPI MISO)
- D11: PA7 (SPI MOSI)
- D7: PA8 (PPM)
- D4/D5: PB7/PB6 (I2C SDA/SCL or ESC)

### Important Notes:
1. **Power**: NUCLEO-L432KC runs at 3.3V - ensure all peripherals are compatible
2. **I2C Conflict**: MAG_SCL/SDA share pins with ESC. Consider using:
   - Alternative I2C pins (A4/A5: PB9/PB8), OR
   - Different ESC pins
3. **LED**: Uses onboard LED (PB3) instead of external LED

## Testing Checklist:
- [ ] Verify GPS communication on USART2 (PA15/PA2)
- [ ] Test PPM receiver on PA8
- [ ] Confirm I2C compass works (resolve pin conflict if needed)
- [ ] Test SPI gyro on PA4(CS)/PA5/PA6/PA7
- [ ] Verify ESC control on PB6/PB7 or alternate pins
- [ ] Test HC12 telemetry on USART1 (PA9/PA10)
