## [MENU_INFO]

### Header (8 bytes)
```
0-3: Screen Amount (27) [1B 00 00 00]
4-7: Menu Amount   (34) [22 00 00 00]
```

### Screen (76 bytes)
```
0-3:   unk        (-1 = LOAD_GRAPH, 0=GRAPH_MENU_TELA)
4-7:   cut_left ?
8-11:  cut_right ?
12-15: cut_top    (pixels cut from top = cut_top - 1)
16-19: animation_amount
20-23: anim1_section_id
24-27: anim2_section_id
28-31: anim1_frame_count
32-35: anim2_frame_count
36-39: anim1_fps
40-43: anim2_fps
44-47: anim1_x
48-51: anim2_x
52-55: anim1_y
56-59: anim2_y
60-63: anim1_width
64-67: anim2_width
68-71: anim1_height
72-75: anim2_height
```

### Menu (212 bytes)
```
0-95:    text_portuguese
96-191:  text_english
192-195: Screen id
196-199: SubSection_id (menu frame)
200-203: SubSection_id (menu glass)
204-207: text_x (real_text_x = 240 + text_x  * 2.25) (Center alignment)
208-211: text_y (real_text_y = text_y  * 2.25)
```