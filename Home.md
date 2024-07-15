## Welcome to the bitops Wiki!

The **bitops** library provides a collection of efficient bitwise operations in C, designed to simplify and optimize low-level operations. Below is an overview of the available APIs and their integration use cases.

### Getting Started
Before proceeding, please familiarize yourself with [binary operations](https://github.com/vkosuri/bitops/wiki/Quick-Notes-on-Binary-Numbers-and-Operations)

#### API Documentation

Explore detailed documentation for each API function:

- [add](https://github.com/vkosuri/bitops/wiki/add)
- [clear_bit](https://github.com/vkosuri/bitops/wiki/clear_bit)
- [clear_lsb](https://github.com/vkosuri/bitops/wiki/clear_lsb)
- [count_set_bits](https://github.com/vkosuri/bitops/wiki/count_set_bits)
- [find_msb](https://github.com/vkosuri/bitops/wiki/find_msb)
- [format_binary](https://github.com/vkosuri/bitops/wiki/format_binary)
- [is_even](https://github.com/vkosuri/bitops/wiki/is_even)
- [is_nth_bit_on](https://github.com/vkosuri/bitops/wiki/is_nth_bit_on)
- [is_power_of_2](https://github.com/vkosuri/bitops/wiki/is_power_of_2)
- [little_to_big_endian](https://github.com/vkosuri/bitops/wiki/little_to_big_endian)
- [multiply_by_n](https://github.com/vkosuri/bitops/wiki/multiply_by_n)
- [set_bit](https://github.com/vkosuri/bitops/wiki/set_bit)
- [set_bits](https://github.com/vkosuri/bitops/wiki/set_bits)
- [size_of_using_bitwise](https://github.com/vkosuri/bitops/wiki/size_of_using_bitwise)
- [subtract](https://github.com/vkosuri/bitops/wiki/subtract)
- [swap_nibbles](https://github.com/vkosuri/bitops/wiki/swap_nibbles)
- [toggle_bit](https://github.com/vkosuri/bitops/wiki/toggle_bit)
- [xor_without_operator](https://github.com/vkosuri/bitops/wiki/xor_without_operator)

### Integration with STM32, ARM, and Raayan Mini Development Boards

#### Usage

To integrate **bitops** into your STM32, ARM, or Raayan Mini projects:

1. **Clone the Repository**: Clone the repository into your project directory.
   ```bash
   git clone https://github.com/vkosuri/bitops.git
   ```

2. **Include the Library**: Include the necessary header files (`bitops.h`) in your source files where bitwise operations are required.

3. **Build Configuration**: Ensure the library is included in your build system (e.g., Makefile or IDE configuration).

#### Example

```c
#include "bitops.h"

// Example usage
int main() {
    uint8_t x = 0b10101010;
    uint8_t p = 3;
    
    x = set_bit(x, p);
    // Perform other operations

    return 0;
}
```

### Arduino Boards and Custom Boards

#### Usage

For Arduino and custom boards, integrate **bitops** similarly:

1. **Download and Include**: Download the repository or add it as a submodule in your Arduino project.
   
2. **Include Headers**: Include `bitops.h` in your Arduino sketch or project files.

3. **Compile and Upload**: Compile and upload your sketch to the Arduino board using the Arduino IDE or CLI.

#### Example

```c
#include "bitops.h"

// Example usage
void setup() {
    uint8_t x = 0b10101010;
    uint8_t p = 2;
    
    x = toggle_bit(x, p);
    // Continue with your Arduino code
}

void loop() {
    // Your Arduino loop
}
```