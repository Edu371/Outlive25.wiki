## [HOT_\*_\*]
Hotspot  
indicates areas with mouse interaction, like buttons

### Header (8 bytes)
```
0-3: Sections amount
4-7: Strings size
```

### Section (76 bytes)
```
0-27:  Unknown
28-31: string_offset
32-35: Unknown
36-39: text_length
40-55: Unknown
56-59: x_position
60-63: y_position
64-67: width
68-71: height
72-75: Unknown
```
### Strings
Charset UTF-8

### Unknown (65536 bytes)
256 sections of 256 bytes
```
0-255: Unknown
```