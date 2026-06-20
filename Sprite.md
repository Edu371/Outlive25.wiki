## [GRAPH_SPR], [GRAPH_SPR_2X] and [GRAPH_CREDITS]

### Header
```
0-3: sprite_amount
4-7: size (without header)
Sections (24 bytes):
    0-3:   offset
    4-7:   palette_offset
    8-11:  width
    12-15: height
    16-19: palette_size
    20-23: color_variants
```

palette 32bit RGBA

### Command 16-bits (ushort little-endian):
```
 ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐
 │O│O│H│H│H│H│H│H│H│L│L│L│L│L│L│L│
 └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘
   ▲        ▲             ▲    
   │        │             └─ Bits 0 to 6: Value(Lowbits)
   │        └─ Bits 7 to 13: Value(Highbits)
   └─ Bits 14 and 15: Opcode

Opcode 0 (x jump):
    x = x + Value
Opcode 1 (y jump and x set):
    y = y + Highbits + 1
    x = Lowbits
Opcode 2/3 (Draw Pixels):
    Reads 'Value' amount of pixels (ushot)
```