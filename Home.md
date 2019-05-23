# API - Convention

Communication is done through the serial port.

Currently the Arduino application cannot receive data.

### From Arduino
- `-s ` : Current state of the Arduino
- `-i ` : Temperature of thermal sensor
- `-p ` : Heating power

**Example : `-i 25.65 ` | `-s 1` | `-p 1000`**