# [CREDITS_INFO]  

### Header
```
0-3: Color_amount
4-7: Sections_amount
8-11: Text_size
Colors (4 * Color_amount Bytes)
    0-3: Color  (ABGR)
Sections (84 Bytes):
    0-3:   Offset        (Real Offset = Offset + Header size)
    4-7:   Font_size     (inverted)
    8-11:  Color
    64-67: Ammount of lines
    76-79: Image_id (Real_Image_id  = Image_id / 6)
```