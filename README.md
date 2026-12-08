# STM32 PCB Design | Custom STM32F103C8T6 Development Board

A custom STM32-based development board designed from scratch using **KiCad**, featuring an STM32F103 microcontroller, USB interface, onboard 3.3V power regulation, crystal oscillator, SWD debugging interface, and dedicated UART and I2C connectors.

The project covers the complete PCB development workflow, including schematic design, component selection, footprint assignment, PCB layout, routing, copper zone filling, 3D visualization, and manufacturing file generation.

---

## Project Overview

The objective of this project was to design a custom STM32 development board rather than relying on pre-built development modules.

The board integrates the essential circuitry required to operate an STM32 microcontroller independently, including its power supply, clock generation, reset and boot configuration, USB connectivity, and peripheral interfaces.

The design is based on the **STM32F103C8Tx** microcontroller and follows hardware design concepts demonstrated in Phil's Lab STM32 hardware design tutorial.

### Key Features

- Custom STM32F103C8Tx-based development board.
- USB Micro-B interface for USB connectivity and power input.
- AMS1117-3.3 voltage regulator for onboard 3.3V power generation.
- External 8 MHz crystal oscillator circuit.
- Dedicated reset and BOOT0 configuration circuitry.
- SWD interface for programming and debugging.
- UART interface for serial communication.
- I2C interface for connecting external sensors and peripherals.
- Individual decoupling capacitors for stable power delivery.
- Filtered analog power supply (VDDA).
- Four PCB mounting holes.
- Custom PCB layout with routed tracks and copper-filled regions.
- Front and back 3D PCB visualization.
- Generated PCB manufacturing files.

---

## 1. Complete Schematic Design

The schematic was developed in KiCad and organized into functional sections to make the circuit easier to understand, modify, and troubleshoot.

The main sections include:

1. Power supply circuit.
2. STM32 microcontroller and USB interface.
3. Crystal oscillator circuit.
4. Reset and boot configuration.
5. SWD programming and debugging interface.
6. UART and I2C peripheral connections.
7. PCB mounting holes.


## 2. Microcontroller and USB Interface

The central component of the board is the **STM32F103C8Tx**, which handles the processing and control operations.

The microcontroller circuit includes the necessary power, clock, reset, and communication connections required for standalone operation.

### Microcontroller

| Parameter | Description |
|---|---|
| Microcontroller | STM32F103C8Tx |
| MCU Architecture | ARM Cortex-M3 |
| Operating Voltage | 3.3V |
| External Clock | 8 MHz Crystal |
| Programming Interface | SWD |
| USB Interface | USB Micro-B |

### Power Decoupling

Multiple capacitors are connected across the microcontroller's power supply pins to maintain a stable supply voltage.

The design includes:

- 100nF capacitors for individual VDD power pin decoupling.
- 10µF bulk capacitor on the 3.3V supply.
- Separate VDDA filtering using a ferrite bead and capacitors.

### Crystal Oscillator

An external 8 MHz crystal oscillator provides the clock reference for the microcontroller.

The oscillator circuit includes two 10pF load capacitors connected between the crystal terminals and ground.

### Reset and Boot Configuration

The board incorporates dedicated reset and boot configuration circuitry.

- NRST circuitry provides the microcontroller reset functionality.
- A BOOT0 selection switch allows configuration of the boot mode.
- A 10kΩ resistor is included in the boot configuration circuit.
- A 100nF capacitor is included in the reset circuitry.

### USB Interface

A USB Micro-B connector provides the USB interface.

The USB data connections are routed to the STM32 USB pins:

- USB D+ → PA12
- USB D- → PA11

A 1.5kΩ pull-up resistor is included on the USB D+ line, as shown in the schematic.

USB VBUS provides the nominal 5V input used by the onboard power supply circuit.


## 3. Power Supply Design

The board uses an **AMS1117-3.3 linear voltage regulator** to generate the 3.3V supply required by the STM32 microcontroller and other onboard circuitry.

The regulator receives its input from the USB VBUS supply.

### Power Supply Specifications

| Component | Function |
|---|---|
| AMS1117-3.3 | 5V to 3.3V voltage regulation |
| C12 – 22µF | Regulator input capacitor |
| C13 – 22µF | Regulator output capacitor |
| D1 – Red LED | Power indication |
| R3 – 1.5kΩ | LED current-limiting resistor |

### Analog Power Filtering

A separate filtering network is incorporated into the VDDA supply to reduce unwanted noise.

It includes:

- Ferrite bead (FB1).
- 10nF capacitor.
- 1µF capacitor.
- 10µF capacitor.

This provides additional filtering for the microcontroller's analog supply.

### PCB Mounting Holes

Four mounting holes are incorporated into the PCB layout to facilitate mechanical mounting and enclosure integration.


## 4. Peripheral Interfaces

The PCB provides dedicated connectors for external communication and debugging.

### UART Interface

A dedicated UART connector exposes the USART1 TX and RX signals.

This interface can be used for:

- Serial communication.
- Debugging and monitoring.
- Communication with external microcontrollers.
- Connecting USB-to-UART converters.

### I2C Interface

A dedicated I2C connector exposes the SDA and SCL signals along with power and ground.

This interface allows the board to communicate with external devices such as:

- Temperature and humidity sensors.
- OLED displays.
- EEPROM modules.
- Other I2C-compatible peripherals.

### SWD Programming and Debugging

A dedicated 4-pin SWD connector provides access to the microcontroller's Serial Wire Debug interface.

| Pin | Signal |
|---|---|
| 1 | 3.3V |
| 2 | SWDIO |
| 3 | SWCLK |
| 4 | GND |

The SWD interface can be used with an ST-Link programmer/debugger for firmware programming and hardware debugging.

---

## 5. PCB Layout and Routing

After completing the schematic, the components were assigned appropriate footprints and transferred to the PCB editor.

The PCB layout was developed with attention to component placement, signal routing, power distribution, connector accessibility, and overall board organization.

### Layout Considerations

- STM32 microcontroller positioned near the center of the board.
- Decoupling capacitors placed close to the MCU power connections.
- Crystal oscillator placed close to its corresponding MCU pins.
- USB connector positioned along the board edge.
- UART, SWD, and I2C connectors arranged for convenient external connections.
- Power supply components grouped together.
- BOOT switch positioned for easy accessibility.
- Four mounting holes placed near the PCB corners.
- Silkscreen labels added to identify connectors and important components.

### PCB Routing

The PCB tracks were routed to establish the connections between the microcontroller, power supply, connectors, and other components.



### Copper-Filled Regions

Copper zones were added to the PCB to provide ground connectivity and improve the overall power distribution and grounding layout.

The filled copper regions were inspected after completing the routing process.


## 6. 3D PCB Visualization

KiCad's 3D viewer was used to inspect the completed PCB and visualize the physical arrangement of the components.

This helped review component placement, connector orientation, mounting hole positions, and the overall board appearance.

### Front View

The front view displays the STM32 microcontroller, USB connector, BOOT switch, power supply circuitry, and peripheral headers.



### Back View

The back view provides a visualization of the reverse side of the PCB, including the mounting holes, exposed pads, and copper layout.



## 7. Manufacturing Files

After completing the schematic and PCB layout, the design was prepared for PCB fabrication.

Manufacturing outputs were generated from KiCad to prepare the board for production.

The manufacturing package covers the following file categories:

| Manufacturing File | Purpose |
|---|---|
| Gerber Files | PCB copper, solder mask, silkscreen, and board outline information |
| Drill Files (Excellon) | Hole locations and drilling information |
| BOM (Bill of Materials) | Component list and required quantities, if included in the assembly export |
| Pick-and-Place Files | Component placement coordinates for automated assembly, if generated |

The generated fabrication files can be provided to PCB manufacturing services such as JLCPCB or PCBWay.

**Manufacturing files should be maintained in a separate directory within the project repository.**

---
