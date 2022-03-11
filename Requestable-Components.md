# Available Components
These components reside in authors' private libraries and are available upon request.

## External Jacks
* (TH) 2.1 x 5.5mm coax connector
### 3.5mm Jacks
* (TH) TR 2-cond, TRS 3-cond, TRRS 4-cond (all pending)
### Bluetooth HC-05
* (SMD) Samtec [[SMH-106-02-T-S|https://www.digikey.com/short/zchp22q5]] 6-pin @ 0.1" for [[HC-05 Bluetooth|https://smile.amazon.com/s?k=hc05+bluetooth+module]] module or Dupont connector.

## Communications
* UART, I2C - add extra UARTs accessible via I2C
  * (SMD) Ziolog [[ZDU0110RFX|https://www.digikey.com/en/products/detail/zilog/ZDU0110RFX/5878593]] Buffered serial I/O, various status indicators, programmable output pins (I/O, interrupts). Private library available (Arduino IDE).

## Digital Potentiometer/Rheostats
* (TH) AD [[DS18030-010+|https://www.digikey.com/short/frvjjm7d]] I2C Digital Potentiometer 2x10kΩ linear taper, 256 step, 16-DIP

## Drivers
* (SMD) Relay drivers (higher current w/ snubber diodes, often optically isolated)

## Tone Detector
* (TH) TI [[LM567CN|https://www.digikey.com/short/f1800nz2]] PLL Tone Detector, 8-DIP

## Transistors (BJT & MOSFETs)
For high- and low-side power switching. Power-up, LEDs, ...

## On-board I/O
* (SMD) I2C Multiplexer - allows the use of I2C devices with identical I2C address. Adafruit Learning Code.
* (SMD) MCP23x17 and MCP23x08 Port Expander - more I/O lines and interrupt options. Adafruit MCP23XXX library.

## Power
* Battery
  * (TH) JST XH2 RA - 2.5mm pitch connector used on Adafruit's Feather board as the battery terminal.
* DC Converter
  * DC buck and buck-boost converters, minimum components, 2 and 3 amp.
    * (SMD) Microchip [[LMZ22003TZE/NOPB|https://www.digikey.com/en/products/detail/texas-instruments/LMZ22003TZE-NOPB/2625394]] 3A 6-20V in
* Power Switches
  * 1- and 2-channel power switches for active power management by the MCU.
    * (SMD) Microchip [[MIC94066YML|https://www.digikey.com/en/products/detail/microchip-technology/MIC94066YML-TR/1207431]] 2-channel 1:1 2A
* Voltage and Current Sensors
  * (SMD) INA219 and similar. Adafruit library.

## Discretes
* Diodes
  * High current, low Vf Schottky diodes:
    * (SMD) [[B360A|https://www.digikey.com/en/products/detail/diodes-incorporated/B360A-13-F/724950]] 3A
***
### Legend
SMD - Surface Mount Device, some may be hand solderable.<br>
TH - Through Hole Component

Listed components are available for the Eagle library. Library tags will probably be added as more library options become available.