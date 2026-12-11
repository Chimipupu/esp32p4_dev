# ESP32-P4X 評価F/W個人開発

## 開発環境

- SoC
  - ESP32-P4X
    - FPU: 単精度
    - チップリビジョン
      - V3.2
    - Clock
      - 400MHz
    - CPU
      - 32bit RISC-V `RV32IMAFC`
      - コア数: x2
    - Flash
      - 16MB
    - RAM
      - SRAM: 768 KB
      - PSRAM: 32 MB
    - FPU
      - 単精度
    - GPIO
      - 55本
- デバッガ
    - ESP32-P4X内蔵 JTAG
- 基板
    - `WT9932P4-TINY`
        - RGBLED: WS2812 x1個
        - WiFi/Bluetooth: (N/A)
    - `JS-ESP32P4-M3-DEV`
        - RGBLED: (N/A)
        - WiFi/Bluetooth: ESP32-C6
- ドライバ
  - ESP-IDF v6.1.1
- OS
  - FreeRTOS
- IDE
  - Arduino IDE v2.3.11

<div align="left">
  <img src="/doc/Arduino_build_config_js-esp32p4-m3-dev.png">
</div>
