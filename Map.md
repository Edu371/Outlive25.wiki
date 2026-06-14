> Work in Progress

### Header (5880 bytes)
```
0-3: Magic ("O25") [4F 32 35 00]
4-19: HASH (MD5 + SALT)
20-23: VERSION ("1.00")
24-27: EMPTY
28-43: UNK (HASH ?)
44-59: PASSWORD
60-63: FILE_SIZE
64-67: HEADER_SIZE (5880)
68-71: UNK (AUDIO ???)
72-75: WIDTH
76-79: HEIGHT
80-83: Teams Amount
84-87: Objects Amount
88-91: Especial Effects Amount (Especial Objects)
92-95: UNK
96-99: Has Password (0 = No, 1 = Yes)
100-103: initial Text Background Image (FFFFFFFF if disabled)
104-107: final Text Background Image (FFFFFFFF if disabled)
108-111: Tela de Créditos após a animação final
112-115: Protected (0 = No, 1 = Yes) (Campaign Maps are Protected)
116-120: UNK
120-123: STRINGS_SIZE
124-127: AUDIO_SIZE
128-131: Size (Without Audio and Strings)
132-135: AUDIO_OFFSET
136-139: UNK
140-143: UNK
144-271: PLAYER_NAME
272-399: PLAYER_NAME
400-419: CREATION_DATE (ASCII)
420-439: MODIFICATION_DATE (ASCII)
440-443: MAXIMO DE ABOMINAVEIS
444-447: Taxa de Criação de Abomináveis
448-451: Nível de Revolta de Abomináveis
452-455: Velocidade de Atualização do Mercado
456-459: Máximo de unidades a venda
460-463: Taxa de Surgimento no Mercado (Construtor)
464-467: Taxa de Surgimento no Mercado (Coletor)
468-471: Taxa de Surgimento no Mercado (Explorador)
472-475: Taxa de Surgimento no Mercado (Dominador)
476-479: Taxa de Surgimento no Mercado (Lança-Mísseis)
480-483: Taxa de Surgimento no Mercado (Lança-Chamas)
484-487: Taxa de Surgimento no Mercado (Tanque)
488-491: Taxa de Surgimento no Mercado (Tanque Pesado)
492-495: Taxa de Surgimento no Mercado (Transportador)
496-499: Taxa de Surgimento no Mercado (Helicóptero)
500-503: Taxa de Surgimento no Mercado (Caça)
504-1399: UNK
1400-1527: MAP_NAME
1528-2295: MAP_DESCRIPTION
2296-2423: MAP_NAME         (ENGLISH)
2424-3192: MAP_DESCRIPTION  (ENGLISH)
```

### UNKNOWN (50832 bytes)

### Terrain ((Width * Height * 2) bytes)

### Players (464 bytes * Teams_Amount)
```
0-3: Tipo (0=Player, 1=Bot)
4-7: Raça (0=Humano, 1=Robô)
8-11: Cor
12-15: Unknown
16-19: Créditos Iniciais
20-23: Posição inicial x
24-27: Posição inicial y
28-31: Unknown
32-35: Jogador Oculto (0=oculto, 1=normal)
36-67: Unknown
68-75: Diplomacia (1 byte por player, 0=Inimigo, 1=Neutro, 2=Aliado)
76-331: Pesquisas (1 byte por pesquisa, 0=Não Pesquisada, 1=Pesquisada, FF=Desativada)
332-335: Objectives_amount
Objective(4 bytes):
    0: flags (starting at least significant bit)
        bit0: enabled
        bit1: 
        bit2: optional
        bit3: show on briefing
        bit4-7: color
    1-2: icon
    3: 
```

### Heróis (320 bytes) (8 Heróis)
```
Herói (40 bytes)
    0-1:   Name_string_id
    2-3:   Dano1
    4-5:   Dano2
    6-7:   Max_HP
    8:     Color
    9:     Armor
    10:    Attack_range
    11:    Raio de visão
    12:    Ícone
    13-20: SoundSet1 (8 sons, 1 byte cada) (interação)
    21-28: SoundSet2 (8 sons, 1 byte cada) (movimentação)
    29-36: SoundSet3 (8 sons, 1 byte cada) (ataque)
    37:    SoundSet1_amount
    38:    SoundSet2_amount
    39:    SoundSet3_amount
```