# ESP32 DevKit V1 – Dual Coin-Heater Control

## Overview

This project allows two separate coin acceptors to control two individual terrace heaters. It uses an ESP32 DevKit V1 and communicates with Home Assistant via ESPHome and the ESPsomfyRTS integration.

## Hardware

* ESP32 DevKit V1
* 2x TM1637 4-digit display (wired in parallel)
* 2x XH-M916 Multi Coin Acceptor
* 1x Solenoid for coin return
* Start/stop button (per heater)
* Power source 5V + heater control

## Functional Description

### Coin Insertion

Each coin acceptor generates a pulse count depending on the coin value. The ESP counts pulses and calculates the corresponding number of paid seconds based on a configurable **Wattage** and **kWh price**.

### Running Logic

* Each heater has its own `running` boolean.
* If there are paid seconds left and the heater is `in_bedrijf` (active), pressing the Start/Stop button toggles the `running` state.
* If `running` is true, the countdown starts and the display blinks using the colon (:) every second.
* When the countdown reaches zero, `running` is set to false.

### Display

Both displays are controlled via shared GPIO (TM1637 CLK and DIO). They show the remaining time as HH\:MM. The colon blinks when active. Brightness is adjustable through a virtual Home Assistant light entity (e.g., `light.display_munt`), compatible with Adaptive Lighting.

### Heater Control

* Each heater is controlled in Home Assistant using ESPsomfyRTS.
* The ESP device only toggles "start/stop" via momentary switch logic, mapped to a Home Assistant switch.

## Home Assistant Integration

* Wattage and kWh price are adjustable via number entities.
* State is preserved over reboot using `restore_value: true` for key globals.
* Display brightness is controlled as a light entity.
* Coin return solenoid can be triggered from Home Assistant.

## Notes

* Make sure the coin acceptor pulse output uses a pull-down resistor or `INPUT_PULLDOWN` mode.
* Power the TM1637 displays from a stable 5V source, not directly from the ESP32 pin.
* Both displays share the same CLK and DIO lines and will mirror each other.
