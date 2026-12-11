---
layout: default
title: Component Selection
---

# Component Selection

For each part in the Bill of Materials, this page compares the selected part against other types of parts that do a similar job, then gives the choice and the reasoning. Prices are the unit prototype prices from the BOM (11/4/2026).

<!-- IMAGES: each image line below is commented out. To show a picture, save it in the assets folder with the filename shown (or change the filename) and remove the <!-- and --> around that line. -->

---

## Microcontroller

### 1. PIC18F56Q71 Curiosity Nano (selected)

<!-- ![Add image: PIC18F56Q71 Curiosity Nano](assets/mcu-1.jpg) -->

- $10.61/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Microchip-Technology/EV01G21A?qs=sGAEpiMZZMuqBwn8WqcFUipNgoezRlc4%2FIjKGu4wbeDzQiLSjFbQ3g%3D%3D)
- [Datasheet (hardware user guide)](https://www.mouser.com/datasheet/3/282/1/PIC18F56Q71_CuriosityNano_HW_UG_DS50003481.pdf)

| Pros | Cons |
|---|---|
| • Programmer and debugger are built into the board, so only a USB cable is needed<br>• Provides a USB virtual serial port to the PC<br>• Every microcontroller pin is brought out to headers<br>• Works directly with MPLAB X and MCC, which generated the project's drivers | • Costs more than a bare microcontroller<br>• Board is larger than a custom layout would be<br>• Tied to the Microchip toolchain |

### 2. Bare PIC18F56Q71 chip on a custom PCB

<!-- ![Add image: bare microcontroller](assets/mcu-2.jpg) -->

| Pros | Cons |
|---|---|
| • Lowest part cost<br>• Smallest final board | • Needs a separate programmer<br>• Needs its own clock, reset, and power circuitry<br>• Surface-mount package is harder to prototype and rework |

### 3. Arduino-style or ESP32 development board

<!-- ![Add image: Arduino or ESP32 board](assets/mcu-3.jpg) -->

| Pros | Cons |
|---|---|
| • Inexpensive<br>• Very large community and example code | • Different toolchain, so the existing PIC firmware would need rewriting<br>• Fewer peripherals matched to the project's UART and ADC setup |

**Choice:** Option 1: PIC18F56Q71 Curiosity Nano

**Rationale:** The built-in debugger and USB serial port make development much faster than a bare chip, and the existing firmware already uses the Microchip toolchain. The extra cost over a bare chip is small for a prototype.

---

## Power Input Connector

### 1. DC barrel jack, 5.5 mm / 2.1 mm (selected)

<!-- ![Add image: DC barrel jack](assets/jack-1.jpg) -->

- $1.75/each
- [Link to product](https://www.mouser.com/en/ProductDetail/SparkFun/PRT-00119?qs=WyAARYrbSnbnQpS9xf%252Bx5A%3D%3D)

| Pros | Cons |
|---|---|
| • Matches common wall power supplies<br>• Cheap and easy to find<br>• Simple to solder and mount | • Polarity and voltage are not standardized between supplies<br>• Plugging in the wrong supply can damage the board |

### 2. USB-C power connector

<!-- ![Add image: USB-C connector](assets/jack-2.jpg) -->

| Pros | Cons |
|---|---|
| • Very common cable and charger<br>• Delivers 5 V directly | • Needs extra circuitry to request power<br>• Limited to 5 V without a power-delivery chip<br>• Harder to solder |

### 3. Screw terminal block

<!-- ![Add image: screw terminal block](assets/jack-3.jpg) -->

| Pros | Cons |
|---|---|
| • Accepts a bench supply or bare wires<br>• Secure connection | • Easy to connect with reversed polarity<br>• Not compatible with plug-in wall supplies |

**Choice:** Option 1: DC barrel jack

**Rationale:** A wall supply is the simplest way to provide the 7.5 V or more that the LM7805 needs, and the barrel jack is the standard connector for it.

---

## Overcurrent Protection

### 1. Fuse holder with replaceable fuse (selected)

<!-- ![Add image: PCB fuse holder](assets/fuse-1.jpg) -->

- $0.64/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Wurth-Elektronik/696106003002?qs=sGAEpiMZZMuxTAA0eeO5G4B6PR9Rh8ggScEwQJ9n4m1SmoGpvHrFQg%3D%3D)
- [Datasheet](https://www.we-online.com/catalog/datasheet/696106003002.pdf)

| Pros | Cons |
|---|---|
| • Reliably cuts power in a short circuit<br>• Fuse can be swapped for a different rating<br>• Cheap | • A blown fuse must be replaced by hand<br>• Takes board space |

### 2. Resettable PTC fuse

<!-- ![Add image: PTC resettable fuse](assets/fuse-2.jpg) -->

| Pros | Cons |
|---|---|
| • Resets itself after the fault clears<br>• Small | • Slower to trip<br>• Adds a small voltage drop<br>• Trip current varies with temperature |

### 3. No protection

| Pros | Cons |
|---|---|
| • Cheapest and smallest | • A short circuit can damage the board, wiring, or wall supply |

**Choice:** Option 1: Fuse holder

**Rationale:** A fuse is a low-cost way to protect the supply and wiring during prototyping, when wiring mistakes are most likely, and the holder lets the rating be changed without resoldering.

---

## Voltage Regulator

### 1. LM7805 linear regulator, TO-220 (selected)

<!-- ![Add image: LM7805 regulator](assets/reg-1.jpg) -->

- $1.86/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Texas-Instruments/LM7805CT-NOPB?qs=OYMYEaN9QmBS2GvaX6GSkQ%3D%3D)
- [Datasheet](https://www.ti.com/lit/gpn/lm7800)

| Pros | Cons |
|---|---|
| • Three pins and very few external parts<br>• Accepts input up to 35 V<br>• No switching noise<br>• Through-hole package is easy to hand solder | • Turns the extra input voltage into heat<br>• Needs about 7.5 V in for 5 V out<br>• May need a heatsink at higher currents |

### 2. Switching buck converter module

<!-- ![Add image: buck converter module](assets/reg-2.jpg) -->

| Pros | Cons |
|---|---|
| • Much more efficient, so very little heat<br>• Handles large voltage drops without a heatsink | • More expensive<br>• Switching noise can disturb analog readings<br>• More complex layout or an added module |

### 3. Low-dropout (LDO) regulator

<!-- ![Add image: LDO regulator](assets/reg-3.jpg) -->

| Pros | Cons |
|---|---|
| • Works with an input only slightly above 5 V<br>• Lower quiescent current | • Still heats up by the same input-to-output difference<br>• Many parts handle less current than the LM7805 |

**Choice:** Option 1: LM7805 linear regulator

**Rationale:** The load is small, so the simplicity and low noise of a linear regulator outweigh its inefficiency. The power budget shows the heat should be checked, and a lower-voltage wall supply or a heatsink reduces it.

---

## Regulator Capacitors

### 1. Leaded ceramic capacitor, 0.33 µF, 50 V, BX (selected for C1)

<!-- ![Add image: leaded ceramic capacitor](assets/cap-1.jpg) -->

- $4.12/each
- [Link to product](https://www.mouser.com/en/ProductDetail/KEMET/C066T334K5X5CS?qs=sGAEpiMZZMuMW9TJLBQkXsdd8p8aH65oEG8VN%252BbLMAU%3D)
- [Datasheet](https://www.mouser.com/datasheet/3/72/1/F3101_MIL_PRF_39014.pdf)

| Pros | Cons |
|---|---|
| • 0.33 µF is the input capacitor value typically shown for the LM7805<br>• 50 V rating gives headroom on the input<br>• Through-hole leads are easy to solder<br>• Stable and rugged | • Much more expensive than a surface-mount capacitor<br>• Larger |

### 2. Surface-mount ceramic capacitor, 0.1 µF, 100 V, X7R, 0805 (selected for C2)

<!-- ![Add image: 0805 ceramic capacitor](assets/cap-2.jpg) -->

- $0.15/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Walsin/MG21B104K101CT?qs=7D1LtPJG0i0otz5CFAosWA%3D%3D)
- [Datasheet](https://www.passivecomponent.com/wp-content/uploads/datasheet/WTC_MLCC_Automotive_MG.pdf)

| Pros | Cons |
|---|---|
| • Very cheap<br>• Tiny, so it can sit close to the regulator pins<br>• Low resistance for good high-frequency filtering | • Harder to hand solder than a leaded part<br>• Can crack if the board flexes |

### 3. Aluminum electrolytic capacitor

<!-- ![Add image: electrolytic capacitor](assets/cap-3.jpg) -->

| Pros | Cons |
|---|---|
| • Cheap for large capacitance<br>• Good for bulk energy storage | • Polarized, so it can be installed backwards<br>• Higher resistance and wears out with age<br>• Poor at filtering high-frequency noise |

**Choice:** Option 1 for C1 and Option 2 for C2

**Rationale:** Small ceramic capacitors close to the regulator match its datasheet recommendation and filter fast noise well. The leaded part for C1 is easy to solder during prototyping, and the cost difference can be reduced by moving to a surface-mount part for production, as the production price in the BOM already assumes.

---

## Connectors to Other Boards

### 1. 2×4 pin header, 0.1 in pitch (selected)

<!-- ![Add image: 2x4 pin header](assets/header-1.jpg) -->

- $1.23/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Amphenol-FCI/67996-208HLF?qs=sGAEpiMZZMvlX3nhDDO4AEsbePljJFjKhS%2F%252BUT78ZII%3D)
- [Datasheet](https://cdn.amphenol-cs.com/media/wysiwyg/files/drawing/67996.pdf)

| Pros | Cons |
|---|---|
| • Standard spacing that fits jumper wires, ribbon cable, and breadboards<br>• Easy to probe and rework<br>• Compact | • No locking, so connections can work loose<br>• Can be plugged in the wrong way round without keying |

### 2. Locking connector (JST-XH style)

<!-- ![Add image: JST connector](assets/header-2.jpg) -->

| Pros | Cons |
|---|---|
| • Keyed, so it only fits one way<br>• Locks in place | • Cables need crimping<br>• More expensive |

### 3. Screw terminal block

<!-- ![Add image: screw terminal block](assets/header-3.jpg) -->

| Pros | Cons |
|---|---|
| • Secure for heavier wire<br>• No special tools | • Bulky<br>• Slow to connect and disconnect |

**Choice:** Option 1: 2×4 pin header

**Rationale:** Pin headers allow quick wiring changes while the design is still being tested, and the 0.1 in spacing matches the rest of the prototype hardware.

---

## Indicator LEDs

### 1. Green SMD LED, 0402 (selected)

<!-- ![Add image: 0402 LED](assets/led-1.jpg) -->

- $0.29/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Dialight/599-1A80-147F?qs=sGAEpiMZZMt82OzCyDsLFLVDvQtOIH0EjW8RcT%252B1rzE%3D)
- [Datasheet](https://www.mouser.com/datasheet/3/350/1/C18789.pdf)

| Pros | Cons |
|---|---|
| • Extremely small<br>• Suits a compact, machine-assembled board<br>• Low power | • Very hard to solder by hand<br>• Dim and small to see<br>• Needs a series resistor to limit current |

### 2. Through-hole 5 mm LED

<!-- ![Add image: 5 mm LED](assets/led-2.jpg) -->

| Pros | Cons |
|---|---|
| • Easy to solder and replace<br>• Bright and easy to see | • Large<br>• Needs through-holes and extra board space |

### 3. SMD LED, 0603 or 0805

<!-- ![Add image: 0805 LED](assets/led-3.jpg) -->

| Pros | Cons |
|---|---|
| • Easier to hand solder than 0402<br>• Still small and inexpensive | • Larger than 0402 |

**Choice:** Option 1: 0402 SMD LED

**Rationale:** Small surface-mount indicators keep the board compact and the cost low, and a status light only needs a small current.

---

## Temperature Sensing

### 1. NTC thermistor, 100 Ω, surface mount (selected)

<!-- ![Add image: NTC thermistor](assets/temp-1.jpg) -->

- $0.12/each
- [Link to product](https://www.mouser.com/en/ProductDetail/Panasonic-Industry/ERT-J1VA101J?qs=sGAEpiMZZMsZt0HrY5I79knXTKm4FRROrF9SSJvhEVQ%3D)
- [Datasheet](https://industrial.panasonic.com/cdbs/www-data/pdf/AUA0000/AUA0000C8.pdf)

| Pros | Cons |
|---|---|
| • Very cheap and tiny<br>• Fast response to temperature change<br>• Read with a simple voltage divider and the existing ADC | • Resistance changes in a curve, so it needs a lookup or calculation<br>• Low 100 Ω value means more current and self-heating than higher-value thermistors<br>• Less accurate without calibration |

### 2. Analog temperature IC (LM35 or TMP36 style)

<!-- ![Add image: analog temperature sensor](assets/temp-2.jpg) -->

| Pros | Cons |
|---|---|
| • Output is linear with temperature<br>• Simple to read | • More expensive<br>• Larger<br>• Needs its own supply connection |

### 3. Digital temperature sensor (DS18B20 or I²C type)

<!-- ![Add image: digital temperature sensor](assets/temp-3.jpg) -->

| Pros | Cons |
|---|---|
| • Accurate with no calibration<br>• Sends the reading as a number | • Needs a driver and a communication pin<br>• Most expensive of the three |

**Choice:** Option 1: NTC thermistor

**Rationale:** For monitoring temperature in a prototype, the thermistor is the cheapest and smallest option, and the microcontroller's ADC can read it without extra parts.
