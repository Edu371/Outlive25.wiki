## [MENU_INFO]

### Header (8 bytes)
```
0-3: Screen Amount (27) [1B 00 00 00]
4-7: Menu Amount   (34) [22 00 00 00]
```

### Screen (76 bytes)
> As 6 primeiras tem a imagem hardcoded no jogo para LOAD_GRAPH na seguinte ordem (3, 2, 7, 4, 5, 6) e anchor_x/y na seção [CONST_MENU] seguindo a mesma ordem
```
0-3:   image_id          (-1 = LOAD_GRAPH, 0=GRAPH_MENU_TELA)
4-7:   unk ?
8-11:  anchor_x
12-15: anchor_y
16-19: animation_amount
20-23: anim1_subsection_id  (GRAPH subsection)
24-27: anim2_subsection_id  (GRAPH subsection)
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
## Formula de Redimencionamento

A fórmula que a função usa para calcular a **escala (`Scale`)** e os **deslocamentos (`OffsetX`, `OffsetY`)** é um sistema de **adaptação dinâmica de Aspect Ratio** (Proporção de Tela).

O objetivo do código é garantir que o fundo preencha ou se ajuste à tela do jogador sem distorcer as imagens originais, seja em monitores $4:3$, $16:10$ ou $16:9 / \text{Ultrawide}$.

---

### 1. Variáveis de Entrada da Fórmula

| Variável | Descrição |
| --- | --- |
| $W_{screen}$ | Largura da resolução atual da tela |
| $H_{screen}$ | Altura da resolução atual da tela |
| $W_{img}$ | Largura nativa da imagem de fundo |
| $H_{img}$ | Altura nativa da imagem de fundo |
| $Anchor_X$ | Ponto de ancoragem horizontal da imagem no arquivo de metadados |
| $Anchor_Y$ | Ponto de ancoragem vertical da imagem no arquivo de metadados |

Calcula-se o **Aspect Ratio da Tela**:


$$AR = \frac{W_{screen}}{H_{screen}}$$

---

### 2. Caso 1: Imagem Nativa em $16:10$ ($W_{img} \times 10 = H_{img} \times 16$)

Esta é a ramificação principal para imagens widescreen. A fórmula varia de acordo com o $AR$ da tela do jogador:

#### A) Tela Widescreen Padrão ($AR = 1.6 \implies 16:10$)

A imagem casa perfeitamente com a proporção nativa.

* $$\text{Scale} = \frac{W_{screen}}{W_{img}}$$


* $$\text{OffsetX} = 0$$


* $$\text{OffsetY} = 0$$



#### B) Tela 16:9 ($1.6 < AR \le 1.777$)

A tela é mais "larga" do que a imagem $16:10$.

* $$\text{Scale} = \frac{W_{screen}}{W_{img}}$$


* $$\text{OffsetX} = 0$$


* $$\text{OffsetY} = \left\lfloor 0.5 - Anchor_Y \times \text{Scale} \times (AR - 1.6) \times 5.625 \right\rfloor$$



> Nota: $5.625 = 90.0 \times 0.0625$. É uma interpolação vertical para não cortar partes cruciais da imagem.

#### C) Tela Ultrawide ($AR > 1.777$)

A tela é extremamente larga.

* $$\text{Scale} = \frac{H_{screen}}{W_{img} \times 0.5625}$$



> Nota: $0.5625 = \frac{9}{16}$. O jogo calcula a escala baseando-se na equivalência $16:9$.

* $$\text{OffsetX} = \left\lfloor \frac{W_{screen} - W_{img} \times \text{Scale}}{2} + 0.5 \right\rfloor \quad \text{(Centralizado)}$$


* $$\text{OffsetY} = \left\lfloor 0.5 - Anchor_Y \times \text{Scale} \right\rfloor$$



#### D) Tela "Quadrada" / 4:3 antiga ($AR \le 1.333$)

* $$\text{Scale} = \frac{W_{screen}}{\frac{4}{3} \times H_{img}}$$


* $$\text{OffsetX} = \left\lfloor 0.5 - Anchor_X \times \text{Scale} \right\rfloor$$


* $$\text{OffsetY} = \left\lfloor \frac{H_{screen} - H_{img} \times \text{Scale}}{2} + 0.5 \right\rfloor \quad \text{(Centralizado)}$$



---

### 3. Caso 2: Imagem Nativa em $4:3$ ($W_{img} \times 3 = H_{img} \times 4$)

Esta ramificação é usada quando a imagem original do jogo foi desenhada para resoluções antigas ($640 \times 480$ ou $800 \times 600$).

#### A) Jogando em Monitor Widescreen ($AR \ge 1.6$)

* $$\text{Scale} = \frac{H_{screen}}{W_{img} \times 0.625}$$



> Nota: $$0.625 = \frac{10}{16}$$.

* $$\text{OffsetX} = \left\lfloor \frac{W_{screen} - W_{img} \times \text{Scale}}{2} + 0.5 \right\rfloor \quad \text{(Centraliza horizontalmente)}$$


* $$\text{OffsetY} = \left\lfloor 0.5 - Anchor_Y \times \text{Scale} \right\rfloor$$



#### B) Jogando em Monitor $4:3$ Padrão ($AR \le 1.333$)

* $$\text{Scale} = \frac{W_{screen}}{640.0}$$


* $$\text{OffsetX} = 0$$


* $$\text{OffsetY} = \left\lfloor \frac{H_{screen} - (\text{Scale} \times 480.0)}{2} + 0.5 \right\rfloor \quad \text{(Centraliza verticalmente)}$$



---

### Resumo do Funcionamento

> **A regra geral que a engine aplica:**
> 1. A adição de `+ 0.5` antes de converter para `int` nada mais é do que o operador de **arredondamento matemático** `round()`.
> 2. Se a imagem for mais estreita que a tela, ela calcula $\text{OffsetX} = \frac{W_{screen} - W_{scaled}}{2}$ para **centralizar nas laterais** (Pillarbox).
> 3. Se a imagem for mais alta que a tela, ela usa o ponto $Anchor_Y$ da imagem para decidir **quanto da parte superior/inferior cortar** (Pan & Scan).
> 
>
***
