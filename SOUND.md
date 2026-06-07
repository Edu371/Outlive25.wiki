## [SOUND_BATTLE], [SOUND_\*] and [SOUND_MENU]

### Header
```
0-3:   Sections Amount
4-7:   Bits per Sample (16)
8-11:  Unknown         (12)  [0C]
12-15: Size (Without Header)
Section (36 bytes):
    0-3:   Offset
    4-7:   Size
    8-11:  Sample Rate
    12-15: Is_Mono (0=stereo, 1=mono)
    16-19: Type (1=music/sfx, 2=unit voiceline, 3=print/non-attack_unit_sounds, 6=attack)
    20-23: unk
    24-27: soundset_id (when unit)
    28-31: unk
    32-35: empty
```