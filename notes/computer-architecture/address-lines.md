# Address lines and memory size

Date: 22 Dec 2026
Topic: Computer Architecture — memory organisation

## The idea

Each address line carries one bit, so `n` address lines can select
`2^n` distinct memory locations. The number of address lines is decided
by how many locations the memory has, not by how wide each location is.

```text
address lines = log2(number of locations)
```

## The pattern worth memorising

| Locations | Power of two | Address lines |
| --- | --- | --- |
| 512 | 2^9 | 9 |
| 1K (1,024) | 2^10 | 10 |
| 4K (4,096) | 2^12 | 12 |
| 64K (65,536) | 2^16 | 16 |
| 1M (1,048,576) | 2^20 | 20 |

So a 512-location memory needs 9 address lines, and 2^16 = 65,536
locations need 16.

## The common trap: locations x width

Memory chips are often written as `locations x bits per location`.
Only the first number decides the address lines. The second number is
the data width.

- `512 x 8` — 9 address lines, 8 data lines
- `4096 x 16` — 12 address lines, 16 data lines

## Virtual memory does not change this

Virtual memory changes which addresses a program sees. It does not
change the physical address lines, which depend only on the physical
memory size.

## Self-check

1. How many address lines does a 2K x 8 memory need? (11)
2. A chip has 14 address lines. How many locations can it select? (16,384)
3. Why does widening a memory from x8 to x16 not add address lines?
   (Width changes bits per location, not the number of locations.)
