# Data Representation

Learner notes from my TryHackMe journey covering how computers represent colors and numbers using bits, bytes, binary, hexadecimal, and octal systems.

---

## 1. Overview

In this room, I explored how computers represent visual colors and numeric values using two physical states interpreted as `0` and `1`.

Understanding number bases and byte representation is essential in cybersecurity when inspecting packet captures, memory dumps, or file signatures (such as PNG files starting with `89 50 4E 47` in hexadecimal) and prepares the groundwork for **Data Encoding**.

### Learning Objectives

By completing this room, I learned how to:

- Represent 8 colors using 3-bit RGB combinations.
- Represent over 16 million colors using 24-bit (3-byte) RGB and hexadecimal codes.
- Convert between binary (base-2) and decimal (base-10) numbers.
- Convert between hexadecimal (base-16) and decimal numbers.
- Understand octal (base-8) representation and conversion as a bonus/optional system.

---

## 2. Representing Colors

### 2.1 Our First Eight Colors (3-Bit RGB)

By combining **Red**, **Green**, and **Blue** light states (each either off `0` or on `1`), a 3-bit combination produces $2 \times 2 \times 2 = 8$ colors:

| Color Representation | Representation Meaning | Color Name |
|---|---|---|
| `000` | All colors are off | Black |
| `001` | Only blue is on | Blue |
| `010` | Only green is on | Green |
| `100` | Only red is on | Red |
| `011` | Green and blue are on | Cyan |
| `101` | Red and blue are on | Magenta |
| `110` | Red and green are on | Yellow |
| `111` | All colors are on | White |

### 2.2 From 8 to 16,777,216 Colors (24-Bit / 3 Bytes)

- **Bit:** A single binary digit (`0` or `1`), representing 2 states.
- **Byte (Octet):** A group of **8 bits**, representing $2^8 = 256$ levels per channel.
- **True Color Palette:** Assigning 1 byte each to Red, Green, and Blue gives $3 \times 8 = 24\text{ bits}$ (3 bytes) and $256 \times 256 \times 256 = 16,777,216$ possible colors.

### 2.3 Hexadecimal Color Representation

Grouping every **4 bits** into a single **hexadecimal digit** (`0`–`F`) makes long binary color strings much easier to read and write—for example, `10100011 11101010 00101010` becomes `A3EA2A` (two hex digits per RGB byte).

| Hex Digit | Binary | Hex Digit | Binary |
|---|---|---|---|
| `0` | `0000` | `8` | `1000` |
| `1` | `0001` | `9` | `1001` |
| `2` | `0010` | `A` | `1010` |
| `3` | `0011` | `B` | `1011` |
| `4` | `0100` | `C` | `1100` |
| `5` | `0101` | `D` | `1101` |
| `6` | `0110` | `E` | `1110` |
| `7` | `0111` | `F` | `1111` |

---

## 3. Numbers: From Decimal to Hexadecimal

Physical computing systems encode two states (`0` and `1`) using mechanisms such as low/high voltage ranges, magnetic polarity, or light on/off. In positional number systems, a digit's value depends on its position and base:

- **Decimal (Base-10):** Digits `0`–`9`; each position increases by a power of $10$ ($10^0, 10^1, 10^2, \dots$).
- **Binary (Base-2):** Digits `0`–`1`; each position increases by a power of $2$ ($2^0 = 1, 2^1 = 2, 2^2 = 4, 2^3 = 8, \dots$).
- **Hexadecimal (Base-16):** Digits `0`–`9` and letters `A`–`F` (`10`–`15`); each position increases by a power of $16$ ($16^0 = 1, 16^1 = 16, 16^2 = 256, 16^3 = 4096, \dots$).

### 3.1 Binary Examples & Quick Mental Method

- **Formal expansion (`1001`):**

$$1001_2 = 1 \times 2^3 + 0 \times 2^2 + 0 \times 2^1 + 1 \times 2^0 = 8 + 0 + 0 + 1 = 9_{10}$$

- **Quick place-value shortcut:** Write place values right-to-left (`1, 2, 4, 8, 16, 32, 64, 128`) and add only the values aligned with a `1`. For example, `1010` has `1`s at `8` and `2`, giving $8 + 2 = 10$.

### 3.2 Hexadecimal Conversion Examples

- **4-digit example (`9BDF`):**

$$9\text{BDF}_{16} = 9 \times 16^3 + 11 \times 16^2 + 13 \times 16^1 + 15 \times 16^0 = 36864 + 2816 + 208 + 15 = 39903_{10}$$

- **2-digit example (`3C`):**

$$3\text{C}_{16} = 3 \times 16^1 + 12 \times 16^0 = 48 + 12 = 60_{10}$$

### 3.3 Optional: Octal Numbers (Base-8)

Octal uses digits `0`–`7` and groups **3 bits** per digit:

$$357_8 = 3 \times 8^2 + 5 \times 8^1 + 7 \times 8^0 = 192 + 40 + 7 = 239_{10}$$

### 3.4 Practice Conversions

- **Binary `1011` to decimal:** `11`
- **Hexadecimal `5A` to binary:** `0101 1010`
- **Hexadecimal `7E` to decimal:** `126`

---

## 4. Conclusion

Data representation bridges human-readable concepts (colors, decimal numbers, file headers) and low-level binary storage (`0` and `1`). Mastering bits, bytes, binary, and hexadecimal makes reading raw data and investigating security artifacts far more intuitive ahead of **Data Encoding**.

**Learn. Practice. Document.**