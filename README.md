# Factorial Calculator in 8086 Assembly

A text-mode factorial calculator written in 8086 assembly for **emu8086**.
It shows every multiplication step as it happens and keeps a table of the
five largest results.

Made for the **Computer Organization and Assembly Language (COAL)**
semester project, Fall 2026.

## Features

- Enter a number from **0 to 8** and see its factorial
- **Step-by-step working** shown on screen with a small delay
- **Input validation** with clear errors for negative numbers and numbers above 8
- **Top 5 results table**, sorted from largest to smallest
- Coloured text drawn directly into video memory
- Backspace to correct typing, Q or Esc to quit

## Example

```
n = 4
WORKING
1 x 1 = 1
1 x 2 = 2
2 x 3 = 6
6 x 4 = 24
Factorial is: 24
```

## How to run

1. Install [emu8086](https://emu8086-microprocessor-emulator.en.softonic.com/).
2. Open `factorial.asm` in emu8086.
3. Click **Emulate**, then **Run**.

## Controls

| Key | Action |
|---|---|
| 0 to 9 | Type the number (up to 3 digits) |
| `-` | Negative sign (shows an error message) |
| Backspace | Delete the last character |
| Enter | Calculate |
| Any key | Continue after a result |
| Q or Esc | Quit |

## Why the limit is 8

9! = 362,880, which doesn't fit in 16 bits (maximum 65,535).
8! = 40,320 is the largest factorial the 8086 can store in one register.

## Concepts used

- Procedures with parameters passed on the **stack**
- Stack frames with **BP** and local variables
- **Signed** comparisons (`jl`, `jg`) for input, **unsigned** (`jbe`, `jae`) for results
- Direct writes to **video memory** (`B800h`)
- BIOS and DOS interrupts (`int 10h`, `int 16h`, `int 21h`)
- Register indirect and indexed addressing
- Arrays and **bubble sort**
- Loops with `loop`, and `mul` / `div` for digit conversion

## Project structure

```
factorial.asm    Full source code
README.md        This file
```

## Authors

[Your name(s)]
