The `swap_nibbles` function swaps the two 4-bit nibbles of an 8-bit unsigned integer `x`. This operation is commonly used in embedded systems for tasks like data processing, byte manipulation, and communication protocols where byte order needs adjustment.

### Function Code

```c
uint8_t swap_nibbles(uint8_t x) 
{
    return ((x & 0x0F) << 4) | ((x & 0xF0) >> 4);
}
```

### How It Works

1. **Masking and Shifting**:
   - `x & 0x0F`: Extracts the lower nibble (bits 0-3) of `x`.
   - `x & 0xF0`: Extracts the upper nibble (bits 4-7) of `x`.
   
2. **Shifting and Combining**:
   - `((x & 0x0F) << 4)`: Shifts the lower nibble left by 4 positions to become the upper nibble.
   - `((x & 0xF0) >> 4)`: Shifts the upper nibble right by 4 positions to become the lower nibble.
   - `|`: Bitwise OR operator combines the shifted nibbles into the swapped result.

### Example

Let's demonstrate with an example where `x = 0b11011010`.

#### Binary Representation

```
x = 11011010 (binary)
```

#### Step-by-Step Execution

1. **Initial State**:
   ```
   x = 11011010
   ```

2. **Masking and Shifting**:
   - Lower nibble (`x & 0x0F`):
     ```
     x & 0x0F = 00001010
     (x & 0x0F) << 4 = 10100000
     ```
   - Upper nibble (`x & 0xF0`):
     ```
     x & 0xF0 = 11010000
     (x & 0xF0) >> 4 = 00001101
     ```

3. **Combining Results**:
   ```
   ((x & 0x0F) << 4) | ((x & 0xF0) >> 4) = 10100000 | 00001101 = 10101101
   ```

#### Result

```
Swapped nibbles: 10101101
```

#### Text Diagram

```plaintext
Initial value:
 x = 11011010

Step-by-step masking and shifting:

 1. Lower nibble:
    x & 0x0F = 00001010
    (x & 0x0F) << 4 = 10100000

 2. Upper nibble:
    x & 0xF0 = 11010000
    (x & 0xF0) >> 4 = 00001101

 3. Combined result:
    ((x & 0x0F) << 4) | ((x & 0xF0) >> 4) = 10100000 | 00001101 = 10101101
```

### Use Cases in Embedded Systems

#### When to Use

- **Data Transformation**: When byte order needs to be adjusted for compatibility with other systems or protocols.
- **Data Encoding**: In scenarios where nibble-swapping is part of encoding or decoding processes.
- **Peripheral Configuration**: Configuring communication interfaces where byte order affects data interpretation.

#### Real-World Example

Consider an embedded system that communicates with a sensor module where data bytes need to be swapped to match the expected format of a data logger.

### Example in Embedded Systems

```c
#include <stdint.h>
#include "bitops.h"

int main() 
{
    uint8_t sensor_data = 0b11011010; // Example sensor data

    uint8_t swapped_data = swap_nibbles(sensor_data);

    printf("Swapped nibbles: %d (0x%X)\n", swapped_data, swapped_data);

    return 0;
}
```

#### Output

```
Swapped nibbles: 173 (0xAD)
```

### Use Cases

- **Sensor Data Processing**:
  - Adjusting sensor data byte order before storing or transmitting.
- **Communication Protocols**:
  - Ensuring compatibility with protocols that require specific byte order.
- **Peripheral Control**:
  - Configuring peripheral devices where byte order affects communication protocols.

The `swap_nibbles` function provides a simple yet powerful operation for byte manipulation in embedded systems, ensuring seamless integration and compatibility across various hardware and communication protocols.