# Coin counter: spec

The short spec for the practice peripheral. Real team specs (in each `periph-*` repo) follow the same shape, just with more registers.

## Purpose

Keeps a count of coins for the game: the CPU can add coins, clear them, and read the total. The count is also shown on 8 LEDs.

## Registers

| Offset | Name | R/W | Bits | Reset | Meaning |
|---|---|---|---|---|---|
| 0x00 | COINS | R | 7:0 | 0 | Number of coins, 0–255 |
| 0x04 | ADD | W | 7:0 | – | Writing *n* adds *n* to COINS. Wraps past 255 |
| 0x08 | CLEAR | W | – | – | Writing any value sets COINS to 0 |

Reading any other address gives 0. Writing any other address does nothing.

## Pins

| Pin | Direction | Use |
|---|---|---|
| `uo_out[7:0]` | out | Always equal to COINS (8 LEDs) |

## Checks

- **t1:** after reset, COINS reads 0
- **t2:** write 5 to ADD → COINS reads 5; write 3 more → reads 8
- **t3:** after adding 42, a write to CLEAR → COINS reads 0
- **t4:** after adding 0b10100101, `uo_out` shows 0b10100101
- **t5:** 250 + 10 → COINS reads 4 (wraps past 255)
