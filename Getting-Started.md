# Getting Started

## Hardware Setup
1. **ESP32 Microcontroller**: Central processing unit of the game.
2. **NeoPixel LED Matrix**: Provides the visual display for the game.
3. **Joystick**: Used for controlling the snake’s movement.

### Wiring Instructions
- Connect the NeoPixel matrix's data input pin to GPIO 4 on the ESP32.
- Wire the joystick switches to the respective GPIOs listed in the code.
- Ensure all components share a common ground.

## Software Setup
- **Install the Arduino IDE** from [Arduino Website](https://www.arduino.cc/en/software).
- **Add the ESP32 Board to Arduino IDE**:
  - Follow [these instructions](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/) to add board support for the ESP32.
- **Install Adafruit NeoPixel Library**:
  - Go to `Sketch > Include Library > Manage Libraries` in the Arduino IDE.
  - Search for "Adafruit NeoPixel" and install the library.

## Uploading the Firmware
- Open the provided `ESP32Snake.ino` file with the Arduino IDE.
- Select the correct port and board under `Tools` menu.
- Click `Upload` to program your ESP32.
