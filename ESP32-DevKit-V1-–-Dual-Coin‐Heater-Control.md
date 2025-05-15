# ESP32 Coin Acceptor Heater Control System

## Overview

This ESPHome project uses an **ESP32 DevKit v1** to control two heaters via a dual coin acceptor interface. The display uses **TM1637 4-digit displays** (shared data and clock lines), and heaters are controlled using **ESPsomfyRTS** via Home Assistant. The ESP has only two physical buttons to start/stop each heater. Coin insertion adds runtime based on the price-per-kWh and power consumption.

---

## Hardware Used

- ESP32 DevKit v1  
- 2× XH-M916 coin acceptors  
- 2× TM1637 4-digit LED displays  
- 2× pushbuttons (for start/stop)  
- 1× solenoid (for coin tray release)  
- Home Assistant  
- ESPsomfyRTS (for heater control via HA)  
- Optional: Relay/MOSFET for solenoid  

---

## Features

- Two independent heaters (start/stop control)  
- Coin input per heater, configurable rate  
- Real-time display of remaining time per heater  
- Home Assistant integration (for runtime, control and brightness)  
- Solenoid output to open the coin tray  
- Display dimming via Home Assistant (as if it's a dimmable light)  

---

## Wiring Summary

| Function                      | GPIO Pin | Description                     |
|------------------------------|----------|---------------------------------|
| Coin Acceptor 1              | GPIO18   | Pulse input from coin slot 1    |
| Coin Acceptor 2              | GPIO19   | Pulse input from coin slot 2    |
| Start/Stop Button 1          | GPIO23   | Button for heater 1             |
| Start/Stop Button 2          | GPIO22   | Button for heater 2             |
| TM1637 CLK (Display 1)       | GPIO33   | Clock line for first display    |
| TM1637 DIO (Display 1)       | GPIO25   | Data line for first display     |
| TM1637 CLK (Display 2)       | GPIO35   | Clock line for second display   |
| TM1637 DIO (Display 2)       | GPIO32   | Data line for second display    |
| Solenoid Lock (Coin Box)     | GPIO13   | Activates the coinbox solenoid  |


[Dual_HeatForCoints_devkitv1.yaml](https://github.com/lauris-nl/HeatForCoins/blob/main/Dual_HeatForCoints_devkitv1.yaml)


---

## YAML Configuration

You will need to copy the actual working ESPHome YAML configuration from your working system. Key elements to include:

- Two `pulse_counter` sensors for each coin acceptor  
- Two `globals` for runtime per heater  
- Two TM1637 `display` blocks with logic to show HH:MM and blink when running  
- A `light` template for displ
