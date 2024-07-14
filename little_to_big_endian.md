### `little_to_big_endian` Function

```c
uint32_t little_to_big_endian(uint32_t x)
{
    return ((x & 0xFF000000) >> 24) |
           ((x & 0x00FF0000) >> 8) |
           ((x & 0x0000FF00) << 8) |
           ((x & 0x000000FF) << 24);
}
```

### Explanation

The `little_to_big_endian` function converts a 32-bit integer from little-endian to big-endian format. In little-endian format, the least significant byte (LSB) is stored first, whereas in big-endian format, the most significant byte (MSB) is stored first. This function swaps the byte order to change the endianness of the given 32-bit integer.

### Use Case

This function is used when you need to handle data that comes from or is sent to a system that uses a different endianness. For example, network protocols typically use big-endian format (also known as network byte order), so data sent over a network from a little-endian system (like many personal computers) needs to be converted.

### When and Where to Use

- **Networking**: When sending or receiving data over a network, converting to and from network byte order (big-endian).
- **File I/O**: When reading or writing binary files that use a specific endianness.
- **Cross-Platform Development**: When developing software that runs on systems with different endianness.

### Example with Markdown Diagram

Let's consider the 32-bit integer `0x12345678`.

**Little-endian Representation**:
```
Bytes:   0x78 0x56 0x34 0x12
Address:   0    1    2    3
```

**Big-endian Representation**:
```
Bytes:   0x12 0x34 0x56 0x78
Address:   0    1    2    3
```

### Step-by-Step Conversion

1. **Initial Value**: `0x12345678`

2. **Mask and Shift Operations**:
   - `((x & 0xFF000000) >> 24)`:
     - Mask: `0xFF000000` -> Isolate `0x12`
     - Shift: `0x12` -> Right shift by 24 -> `0x12`
   
   - `((x & 0x00FF0000) >> 8)`:
     - Mask: `0x00FF0000` -> Isolate `0x34`
     - Shift: `0x34` -> Right shift by 8 -> `0x00000034`
   
   - `((x & 0x0000FF00) << 8)`:
     - Mask: `0x0000FF00` -> Isolate `0x56`
     - Shift: `0x56` -> Left shift by 8 -> `0x00005600`
   
   - `((x & 0x000000FF) << 24)`:
     - Mask: `0x000000FF` -> Isolate `0x78`
     - Shift: `0x78` -> Left shift by 24 -> `0x78000000`

3. **Combine Results**:
```
  0x12       |   // ((x & 0xFF000000) >> 24)
  0x00000034 |   // ((x & 0x00FF0000) >> 8)
  0x00005600 |   // ((x & 0x0000FF00) << 8)
  0x78000000     // ((x & 0x000000FF) << 24)
```

4. **Final Value**: `0x78563412`

### Diagram

```markdown
Initial Value (Little-endian):  
```
| Address | Value   |
|---------|---------|
| 0       | 0x78    |
| 1       | 0x56    |
| 2       | 0x34    |
| 3       | 0x12    |

```markdown
After Masking and Shifting:
```
| Operation                                       | Result      |
|-------------------------------------------------|-------------|
| ((x & 0xFF000000) >> 24)                        | 0x00000012  |
| ((x & 0x00FF0000) >> 8)                         | 0x00000034  |
| ((x & 0x0000FF00) << 8)                         | 0x00005600  |
| ((x & 0x000000FF) << 24)                        | 0x78000000  |

```markdown
Combine Results:
```
| Address | Value   |
|---------|---------|
| 0       | 0x12    |
| 1       | 0x34    |
| 2       | 0x56    |
| 3       | 0x78    |

### Custom Struct Example

For a custom struct, this function would not apply directly, as it is designed for 32-bit integers. 

Handling endianness for structs would require converting each member individually if they are multi-byte types (like integers or floats).

```c
typedef struct {
    uint32_t a;  // Convert using little_to_big_endian
    uint16_t b;  // Convert using a similar function for 16-bit
    uint8_t c;   // No conversion needed for single-byte types
} CustomStruct;
```

To convert `CustomStruct` from little-endian to big-endian, you would need to apply the `little_to_big_endian` function to each multi-byte member:

```c
CustomStruct convert_custom_struct(CustomStruct cs) {
    CustomStruct converted;
    converted.a = little_to_big_endian(cs.a);
    converted.b = little_to_big_endian_16(cs.b); // Assume similar function for 16-bit
    converted.c = cs.c; // Single-byte, no conversion needed
    return converted;
}
```

### Summary

The `little_to_big_endian` function is essential for handling data across systems with different endianness, particularly in networking and cross-platform development. 

It works by masking and shifting bytes to reverse their order, ensuring proper interpretation of data.