## [GRAPH_MENU], [GRAPH_MENU_TELA_*], [LOAD_GRAPH] and [GRAPH_INT_HUM]

### Header
```
0-3:  Section Amount
4-7:  Subsection Amount
8-11: Size (Without Header)
Section (32 bytes):
    0-3:   Offset
    4-7:   Width
    8-11:  Height
    12-15: BPP
    16-19: Sub_section Index
    20-23: Sub_sections (Columns * Rows )
    24-27: Columns 
    28-31: Rows 
Subsection (20 bytes):
    0-3:   Section ID
    4-7:   X
    8-11:  Y
    12-15: Width
    16-19: Height
```