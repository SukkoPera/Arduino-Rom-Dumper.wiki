Welcome to the Arduino-Rom-Dumper wiki!

## Wiring

## Basic ideas
- Arduino pins 3-10 are connected to the ROM data bus (D0-D7)
- 2x 74595 serial-in, parallel-out shift registers ICs are used to drive the address bus, allowing up to 16-bit addresses (A0-A15)
  - Use 74HCT595 if possible, but 74HC595 seems to work fine, too
  - Unlatched shift registers (such as 74164) should work as well
- Arduino pins A0/A1/A2 are used to drive the shift registers

## Wiring Diagram

### Arduino:

| Pin No. | Destination                    |
|---------|--------------------------------|
| 3       | 2332 pin 13                    |
| 4       | 2332 pin 14                    |
| 5       | 2332 pin 15                    |
| 6       | 2332 pin 16                    |
| 7       | 2332 pin 17                    |
| 8       | 2332 pin 9                     |
| 9       | 2332 pin 10                    |
| 10      | 2332 pin 11                    |
| A0      | 74595-1 pin 12, 74595-2 pin 12 |
| A1      | 74595-1 pin 14                 |
| A2      | 74595-1 pin 11, 74595-2 pin 11 |

### 74595-1:

| Pin No. | Pin Name | Destination    |
|---------|----------|----------------|
| 1       | Q1       | 2332 pin 7     |
| 2       | Q2       | 2332 pin 6     |
| 3       | Q3       | 2332 pin 5     |
| 4       | Q4       | 2332 pin 4     |
| 5       | Q5       | 2332 pin 3     |
| 6       | Q6       | 2332 pin 2     |
| 7       | Q7       | 2332 pin 1     |
| 8       | GND      | GND            |
| 9       | Q'       | 74595-2 pin 14 |
| 10      | /SRCLR   | VCC            |
| 11      | SRCLK    | Arduino pin A2 |
| 12      | RCLK     | Arduino pin A0 |
| 13      | /OE      | GND            |
| 14      | SER      | Arduino pin A1 |
| 15      | Q0       | 2332 pin 8     |
| 16      | VCC      | VCC            |

### 74595-2:

| Pin No. | Pin Name | Destination    |
|---------|----------|----------------|
| 1       | Q1       | 2332 pin 22    |
| 2       | Q2       | 2332 pin 19    |
| 3       | Q3       | 2332 pin 18    |
| 4       | Q4       | (2364 pin 21)  |
| 5       | Q5       | (27128 pin 2)  |
| 6       | Q6       | (27128 pin 26) |
| 7       | Q7       | NC             |
| 8       | GND      | GND            |
| 9       | Q'       | NC             |
| 10      | /SRCLR   | VCC            |
| 11      | SRCLK    | Arduino pin A2 |
| 12      | RCLK     | Arduino pin A0 |
| 13      | /OE      | GND            |
| 14      | SER      | 74595-1 pin 9  |
| 15      | Q0       | 2332 pin 23    |
| 16      | VCC      | VCC            |

### 2332:

| Pin No. | Pin Name | Destination    |
|---------|----------|----------------|
| 1       | A7       | 74595-1 pin 7  |
| 2       | A6       | 74595-1 pin 6  |
| 3       | A5       | 74595-1 pin 5  |
| 4       | A4       | 74595-1 pin 4  |
| 5       | A3       | 74595-1 pin 3  |
| 6       | A2       | 74595-1 pin 2  |
| 7       | A1       | 74595-1 pin 1  |
| 8       | A0       | 74595-1 pin 15 |
| 9       | D0       | Arduino pin 8  |
| 10      | D1       | Arduino pin 9  |
| 11      | D2       | Arduino pin 10 |
| 12      | GND      | GND            |
| 13      | D3       | Arduino pin 3  |
| 14      | D4       | Arduino pin 4  |
| 15      | D5       | Arduino pin 5  |
| 16      | D6       | Arduino pin 6  |
| 17      | D7       | Arduino pin 7  |
| 18      | A11      | 74595-2 pin 3  |
| 19      | A10      | 74595-2 pin 2  |
| 20      | /CE1     | GND            |
| 21      | CE2      | VCC            |
| 22      | A9       | 74595-2 pin 1  |
| 23      | A8       | 74595-2 pin 15 |
| 24      | VCC      | VCC            |
