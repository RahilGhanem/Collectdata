# Pico W Ducky

A USB Rubber Ducky implementation for the Raspberry Pi Pico W that offers both keystroke injection capabilities and a convenient web interface for payload management.

## Overview

This project turns your Raspberry Pi Pico W into a versatile keystroke injection tool with the following features:

- Executes DuckyScript payloads for automated keystroke injection
- Provides a web interface for managing, editing, and deploying payloads
- Supports multiple payload selection through GPIO pins
- Includes a programming mode for easy updates
- Configurable USB visibility for stealth operation

## Hardware Requirements

- Raspberry Pi Pico W (or Pico with modifications)
- Button connected to GP22 for payload execution
- Payload selection switches (optional):
  - Payload 1: GP4 to GND
  - Payload 2: GP5 to GND
  - Payload 3: GP10 to GND
  - Payload 4: GP11 to GND
- Programming mode: GP0 to GND
- USB storage visibility: GP15 to GND (behavior differs between Pico and Pico W)

## Setup Instructions

1. Flash CircuitPython onto your Raspberry Pi Pico W
2. Copy all files from this repository to the CIRCUITPY drive
3. Create a `secrets.py` file with your WiFi credentials:
   ```python
   secrets = {
       'ssid': 'YourAccessPointName',
       'password': 'YourPassword'
   }
   ```

## Usage

### Running Payloads

1. Connect the Pico W to a target computer
2. Select a payload using the selection switches (if installed)
3. Press the button connected to GP22 to execute the selected payload

### Web Interface

1. Connect the Pico W to power
2. It will create a WiFi access point with the credentials in your `secrets.py`
3. Connect to this access point from another device
4. Navigate to the IP address shown on the Pico W's serial output
5. Use the web interface to:
   - View available payloads
   - Edit existing payloads
   - Create new payloads
   - Run payloads directly from the web interface

### USB Storage Visibility

- **Pico**: 
  - GP15 not connected: USB storage visible
  - GP15 connected to GND: USB storage hidden
- **Pico W**:
  - GP15 not connected: USB storage hidden (default for web access)
  - GP15 connected to GND: USB storage visible

## Creating Payloads

Create `.dd` files with DuckyScript commands. Example commands include:

```
REM This is a comment
DELAY 1000
GUI r
DELAY 500
STRING notepad
ENTER
DELAY 1000
STRING Hello, World!
```

See the included `payload.dd` for a more comprehensive example.

## Advanced Features

- Support for variables and expressions
- Conditional statements (IF/ELSE)
- Loops and functions
- String manipulation
- Random character generation

## Security Notice

This tool is intended for educational purposes and authorized testing only. Using keystroke injection tools without permission is illegal and unethical.

## Team Members

- Amira Roumili
- Hadjer Bourdjiba
- Imane Haddad
- Rahil Ghanem
- Meriem Ghorab
