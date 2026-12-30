# Yuxiang_HT1621_SegmentLCD (Arduino & PlatformIO Library)

Zero-dependency MIT-licensed **HT1621 (32×4, 1/4 Duty, 1/3 Bias)** C++ driver for custom monochrome segment LCD displays (**TN / HTN / STN / FSTN / VA Negative**, **7 segment LCD display** readouts, `-40°C to +85°C`), maintained by **[Yuxiang Display (Shenzhen Yu Xiang Photoelectric Technology Co., Ltd.)](https://www.yuxiang-display.com/en/)**.

Drives up to **128 segments (32 SEG × 4 COM)** with a balanced AC waveform (preventing DC electrolysis burn-in below 50 mV) using only 3 MCU GPIO pins (`CS`, `WR`, `DATA`) plus an optional LCD backlight pin (`BL`).

## Quick Start

```cpp
#include <HT1621_SegmentLCD.h>

HT1621_SegmentLCD lcd(/*cs=*/10, /*wr=*/11, /*data=*/12, /*bl=*/9);

void setup() {
  lcd.begin(HT1621_SegmentLCD::CMD_BIAS_1_3_4C); // 1/3 Bias, 4 COM, RC 256kHz
  lcd.testAllOn(); // Verify all 128 segments at power-on
  delay(800);
  lcd.clearAll();
}

void loop() {
  lcd.writeRam(0, 0x0F); // Map COM0..COM3 bits on SEG0 to your glass truth table
  delay(1000);
}
```

See `examples/SmartMeterDemo/SmartMeterDemo.ino` for a full 6-digit smart meter readout (`1234.50`) with a blinking status icon on `SEG12, COM0`.

## Free Engineering Resources & Companion Repositories

- **STM32 HAL + Full Engineering Toolkit (GitHub):** [segment-lcd-engineering-rfq-toolkit](https://github.com/zengd337-cpu/segment-lcd-engineering-rfq-toolkit)
- **GitLab Mirror:** [segment-lcd-engineering-rfq-toolkit](https://gitlab.com/zengd337/segment-lcd-engineering-rfq-toolkit)
- **Interactive COM/SEG Pin & Bias Calculator:** [Calculate LCD Pins Online](https://www.yuxiang-display.com/en/segment-display/#yx-seg-calc-wrap)
- **Free 4-Page Design & RFQ Guide (Zenodo Permanent DOI):** [10.5281/zenodo.25746770](https://doi.org/10.5281/zenodo.25746770) | [Direct PDF](https://www.yuxiang-display.com/Yuxiang-Custom-Segment-LCD-Design-RFQ-Guide.pdf)

## About the Maintainer

**Shenzhen Yu Xiang Photoelectric Technology Co., Ltd. (Yuxiang Display)** — IATF 16949:2016, ISO 9001:2015, ISO 14001:2015, and ISO 45001 certified (RoHS & REACH compliant) segment LCD display manufacturer operating 5,000 m² cleanroom facilities in Shenzhen & Fujian, China since 2015 (120+ employees, 10M+ annual capacity, 100% pre-shipment inspection, 36-month factory warranty):
- [Custom Monochrome Segment LCDs](https://www.yuxiang-display.com/en/segment-display/) — NRE tooling from `$90 USD`, 2D/3D drawings in `2–3 business days`, samples in `as fast as 7 days`, `20-day` mass production
- [Custom LCD-Only Backlights](https://www.yuxiang-display.com/en/led-backlight/)
- [Turnkey Segment LCD on PCBA](https://www.yuxiang-display.com/en/pcba-solution/)
- Contact: Kevin Mao — `kevinmao@yuxiang-display.com` | WhatsApp: `+86 150 1368 2031`
