#### Binary Numbers

1. **Binary Representation:**
   - Binary numbers use only two digits: 0 and 1.
   - Each digit is a bit, and they are arranged in a positional system like decimal numbers.

2. **2's Complement:**
   - Used to represent negative numbers in binary.
   - To find the 2's complement of a number:
     1. Invert all the bits (0 becomes 1, 1 becomes 0) to get the 1's complement.
     2. Add 1 to the least significant bit of the 1's complement.

   Example:
   ```plaintext
   5 in binary (8-bit):  00000101
   -5 in 2's complement: 11111011  (Invert all bits: 11111010, add 1: 11111011)
   ```

#### Binary Addition

- Binary addition follows the same rules as decimal addition, with carrying over when the sum exceeds 1.

  Example:
  ```plaintext
    0101  (5)
  + 0011  (3)
  ------
    1000  (8)
  ```

#### Binary Subtraction

- Binary subtraction can be performed by adding the 2's complement of the number to be subtracted.

  Example:
  ```plaintext
    0101  (5)
  - 0011  (3)
  ------
    0101  (5)
  + 1101  (-3, 2's complement)
  ------
    0010  (2)
  ```

#### Binary Operations

1. **AND (`&`):**
   - Each bit in the result is `1` if both corresponding bits of the operands are `1`.

2. **OR (`|`):**
   - Each bit in the result is `1` if at least one of the corresponding bits of the operands is `1`.

3. **XOR (`^`):**
   - Each bit in the result is `1` if only one of the corresponding bits of the operands is `1`.

4. **NOT (`~`):**
   - Inverts all the bits (0 becomes 1, 1 becomes 0).

5. **Left Shift (`<<`):**
   - Shifts the bits to the left, filling with zeros from the right.

6. **Right Shift (`>>`):**
   - Shifts the bits to the right, filling with zeros from the left (for unsigned) or with the sign bit (for signed).

#### Conversions

1. **Decimal to Binary:**
   - Divide the decimal number by 2.
   - Record the remainder.
   - Continue dividing the quotient by 2 and recording the remainders until the quotient is 0.
   - The binary representation is the sequence of remainders read from bottom to top.

   Example:
   ```plaintext
   Decimal: 13
   13 / 2 = 6, remainder = 1
   6 / 2 = 3, remainder = 0
   3 / 2 = 1, remainder = 1
   1 / 2 = 0, remainder = 1
   Binary: 1101
   ```

2. **Binary to Hexadecimal:**
   - Group the binary digits into sets of four, starting from the right.
   - Convert each group of four binary digits to its hexadecimal equivalent.

   Example:
   ```plaintext
   Binary: 11010110
   Groups: 1101 0110
   Hex:    D    6
   Hexadecimal: D6
   ```

#### Tools for Conversion

- **Calculator:**
  - Most operating systems come with a built-in calculator that supports binary, decimal, and hexadecimal conversions.
  - On Windows, you can use the Calculator in Programmer mode.
  - On macOS, the Calculator app also supports these conversions.

- **Command Line:**
  - On Linux and macOS, you can use the `bc` (basic calculator) command-line utility.
    ```sh
    echo "obase=2; 13" | bc   # Convert decimal 13 to binary
    echo "ibase=2; obase=16; 11010110" | bc  # Convert binary 11010110 to hexadecimal
    ```

#### Binary Literals Representation

- **Binary Literals:**
  - Binary literals in C are prefixed with `0b` or `0B`.
  - Example: `0b1010` (which is 10 in decimal).

#### Suffixes for Binary Literals

- **U or u**: Specifies an unsigned integer.
  - Example: `0b1010U`
  - **Use Case**: Ensures the binary literal is treated as an unsigned integer. Useful when working with bitwise operations that should not involve negative numbers.
- **L or l**: Specifies a long integer.
  - Example: `0b1010L`
  - **Use Case**: Indicates that the binary literal should be treated as a long integer. This is necessary when the value exceeds the range of a standard integer.
- **LL or ll**: Specifies a long long integer.
  - Example: `0b1010LL`
  - **Use Case**: Indicates that the binary literal should be treated as a long long integer. This is useful for values requiring more storage than a long integer.
- **Combining Suffixes:**
  - **UL or ul**: Unsigned long integer.
    - Example: `0b1010UL`
    - **Use Case**: Used for binary literals that should be treated as unsigned long integers.
  - **ULL or ull**: Unsigned long long integer.
    - Example: `0b1010ULL`
    - **Use Case**: Used for binary literals that should be treated as unsigned long long integers. Necessary for very large values that need to be stored without sign.

#### Why Suffixes are Required

- **Type Safety**: Ensures the binary literal is treated with the correct type, avoiding unexpected behaviour, especially in operations where signedness matters.
- **Memory Allocation**: Helps the compiler allocate the correct amount of memory for the literal.
- **Performance**: Using the correct type can optimize performance, particularly in systems programming and embedded systems where resources are limited.

#### Examples

1. **Unsigned Integer:**
   ```c
   uint8_t a = 0b1100U; // 8-bit unsigned binary literal
   ```

2. **Long Integer:**
   ```c
   long b = 0b1100L; // long binary literal
   ```

3. **Unsigned Long Long Integer:**
   ```c
   unsigned long long c = 0b1100ULL; // unsigned long long binary literal
   ```

4. **Without Suffix:**
   ```c
   int d = 0b1100; // binary literal treated as int by default
   ```

### References

- **Books:**
  - ["The Art of Computer Programming, Volume 2: Seminumerical Algorithms" by Donald E. Knuth](https://www.amazon.in/Art-Computer-Programming-Seminumerical-Algorithms-ebook/dp/B01AY4ZHKE)
  - ["Computer Systems: A Programmer's Perspective" by Randal E. Bryant and David R. O'Hallaron](https://www.amazon.in/Computer-Systems-Programmers-Perspective-3/dp/9332573905/ref=tmm_pap_swatch_0?_encoding=UTF8&qid=&sr=)
  - ["Digital Design and Computer Architecture" by David Money Harris and Sarah L. Harris](https://www.amazon.in/Digital-Design-Computer-Architecture-Harris/dp/0123944244)