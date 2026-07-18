# Outlive.dat

**English:**  
Game Main File that contains Sprites, SFX, Images, Strings, Campaign, etc.  

**Português:**  
Arquivo Principal do Jogo, contém Sprites, Efeitos Sonoros, Imagens, Strings, Campanha, etc.  

### Header  (5636 bytes)
```
0-3: Sections amount  (128)  [80 00 00 00]  
Sections (44 bytes):
  0-31:  Section Name
  32-35: Offset
  36-39: Compressed_size
  40-43: Uncompressed_size
```
**Sections are padded to be multiples of 1MB**

**Header.py** output in version 2.26.0608:  
<pre>
<a href="./Sprite">[GRAPH_SPR]</a>             65536       52879574   75595420
[GUARD_MSK]             53477376    30764      30764
<a href="./STRING">[STRING_01]</a>             54525952    21175      21175
[MOVE]                  55574528    6046       6046
<a href="./SOUND">[SOUND_BATTLE]</a>          56623104    152076362  162230172
<a href="./SOUND">[SOUND_01]</a>              209715200   26023850   27549468
[HELP_01]               235929600   40880      40880
[HELP_KEY_01]           236978176   1708       1708
[MARKET]                238026752   200        200
[INTELLIGENCE]          239075328   428        428
[SIMBOLO]               240123904   8772       8772
<a href="./STRING">[STRING_02]</a>             241172480   18309      18309
<a href="./SOUND">[SOUND_02]</a>              242221056   23765208   25781472
[HELP_02]               266338304   37959      37959
[HELP_KEY_02]           267386880   1471       1471
<a href="./Sprite">[GRAPH_SPR_2X]</a>          268435456   106245451  165404212
<a href="./GRAPH_MENU">[GRAPH_MENU]</a>            375390208   36071585   115243788
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_1]</a>     412090368   921664     921664
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_2]</a>     413138944   3009892    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_3]</a>     416284672   11957150   36085096
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_4]</a>     428867584   3099064    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_5]</a>     432013312   1883874    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_6]</a>     434110464   3979203    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_7]</a>     438304768   2681379    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_8]</a>     441450496   2001747    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_9]</a>     443547648   1264063    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_10]</a>    445644800   2181769    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_11]</a>    448790528   2162557    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_12]</a>    451936256   806356     6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_13]</a>    452984832   2864479    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_14]</a>    456130560   2751427    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_15]</a>    459276288   2094157    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_16]</a>    461373440   3155431    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_17]</a>    465567744   2780176    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_18]</a>    468713472   2311925    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_19]</a>    471859200   2104509    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_20]</a>    475004928   2314987    6912064
<a href="./GRAPH_MENU">[GRAPH_MENU_TELA_21]</a>    478150656   2793390    6912064
<a href="./SOUND">[SOUND_MENU]</a>            481296384   12429606   12429606
[CONST_MENU]            493879296   1096       1096
<a href="./HOT">[HOT_MENU_01]</a>           494927872   85163      85163
<a href="./STRING">[STRING_MENU_01]</a>        495976448   9846       9846
[FONT_NEW]              497025024   1992824    1992824
<a href="./MOUSE_ANIM">[MOUSE_ANIM_MENU]</a>       499122176   32940      32940
<a href="./MENU_INFO">[MENU_INFO]</a>             500170752   9268       9268
[CAMPAIGN]              501219328   49924      49924
<a href="./Map">[MAP_TUTORIAL]</a>          502267904   7800680    7800680
<a href="./Map">[MAP_DEMO01]</a>            510656512   22389389   24388831
<a href="./Map">[MAP_DEMO02]</a>            533725184   27203695   28984693
<a href="./Map">[MAP_DEMO03]</a>            560988160   21577430   22937271
<a href="./Map">[MAP_HUMAN01]</a>           583008256   33928111   36966300
<a href="./Map">[MAP_HUMAN02]</a>           617611264   29676561   31911411
<a href="./Map">[MAP_HUMAN03]</a>           648019968   31356548   34159270
<a href="./Map">[MAP_HUMAN03S]</a>          679477248   13370831   13370831
<a href="./Map">[MAP_HUMAN04]</a>           693108736   24953502   27030948
<a href="./Map">[MAP_HUMAN05]</a>           718274560   22995441   25344414
<a href="./Map">[MAP_HUMAN06]</a>           741343232   10453338   11569405
<a href="./Map">[MAP_HUMAN07]</a>           751828992   31084166   33621151
<a href="./Map">[MAP_HUMAN08]</a>           783286272   29022979   31234600
<a href="./Map">[MAP_HUMAN09]</a>           812646400   24181909   26608037
<a href="./Map">[MAP_HUMAN10]</a>           837812224   20110159   22000323
<a href="./Map">[MAP_ROBOT01]</a>           858783744   8329572    8329572
<a href="./Map">[MAP_ROBOT02]</a>           867172352   30057763   32446426
<a href="./Map">[MAP_ROBOT03]</a>           897581056   30098371   32379913
<a href="./Map">[MAP_ROBOT04]</a>           927989760   22714004   24539665
<a href="./Map">[MAP_ROBOT05]</a>           951058432   23389086   25280234
<a href="./Map">[MAP_ROBOT06]</a>           975175680   17500327   18946547
<a href="./Map">[MAP_ROBOT06S]</a>          993001472   3193706    3193706
<a href="./Map">[MAP_ROBOT07]</a>           997195776   19327688   20999113
<a href="./Map">[MAP_ROBOT08]</a>           1017118720  10835384   12128564
<a href="./Map">[MAP_ROBOT09]</a>           1028653056  11185429   12407004
<a href="./Map">[MAP_ROBOT10]</a>           1040187392  27916770   30461689
<a href="./Map">[MAP_COOP01]</a>            1068498944  9636127    9636127
<a href="./Map">[MAP_COOP02]</a>            1078984704  23928276   25808971
<a href="./Map">[MAP_COOP03A]</a>           1103101952  21101245   23175996
<a href="./Map">[MAP_COOP03B]</a>           1125122048  30425345   32869594
<a href="./Map">[MAP_COOP04A]</a>           1156579328  22763614   24463675
<a href="./Map">[MAP_COOP04B]</a>           1179648000  15529464   16699307
<a href="./Map">[MAP_COOP05]</a>            1195376640  23208004   25186138
<a href="./Map">[MAP_COOP06]</a>            1219493888  15589807   17036955
<a href="./Sprite">[GRAPH_CREDITS]</a>         1235222528  11738503   18328212
<a href="./Credits">[CREDITS_INFO_01]</a>       1247805440  79025      79025
<a href="./HOT">[HOT_MENU_02]</a>           1248854016  85130      85130
<a href="./STRING">[STRING_MENU_02]</a>        1249902592  8662       8662
<a href="./Credits">[CREDITS_INFO_02]</a>       1250951168  78752      78752
[INFOTIPO_01]           1251999744  591875     591875
[INFOTIPO_02]           1253048320  591875     591875
<a href="./GRAPH_MENU">[LOAD_GRAPH]</a>            1254096896  20504105   56064428
<a href="./STRING">[LOAD_STRINGS_01]</a>       1275068416  629        629
[LOAD_CONST]            1276116992  36         36
<a href="./STRING">[LOAD_STRINGS_02]</a>       1277165568  505        505
<a href="./GRAPH_MENU">[GRAPH_INT_ROB]</a>         1278214144  1332679    8878280
<a href="./MOUSE_ANIM">[MOUSE_ANIM_ROB]</a>        1280311296  350700     350700
[CONST_ROB_01]          1281359872  1340       1340
<a href="./HOT">[HOT_ROB_01]</a>            1282408448  160445     160445
[CONST_ROB_02]          1283457024  1340       1340
<a href="./HOT">[HOT_ROB_02]</a>            1284505600  159694     159694
[CONST_ROB_MINI_01]     1285554176  1340       1340
<a href="./HOT">[HOT_ROB_MINI_01]</a>       1286602752  160445     160445
[CONST_ROB_MINI_02]     1287651328  1340       1340
<a href="./HOT">[HOT_ROB_MINI_02]</a>       1288699904  159694     159694
<a href="./GRAPH_MENU">[GRAPH_INT_HUM]</a>         1289748480  2131535    8977484
<a href="./MOUSE_ANIM">[MOUSE_ANIM_HUM]</a>        1292894208  350700     350700
[CONST_HUM_01]          1293942784  1340       1340
<a href="./HOT">[HOT_HUM_01]</a>            1294991360  160445     160445
[CONST_HUM_02]          1296039936  1340       1340
<a href="./HOT">[HOT_HUM_02]</a>            1297088512  159694     159694
[CONST_HUM_MINI_01]     1298137088  1340       1340
<a href="./HOT">[HOT_HUM_MINI_01]</a>       1299185664  160445     160445
[CONST_HUM_MINI_02]     1300234240  1340       1340
<a href="./HOT">[HOT_HUM_MINI_02]</a>       1301282816  159694     159694
[MAPED_WINGRAPH]        1302331392  1754592    5958092
[MAPED_CONST]           1304428544  36         36
[MAPED_NEW_OPTIONS]     1305477120  13360      13360
[MAPED_TRIG_INFO_01]    1306525696  62808      62808
<a href="./STRING">[MAPED_STRING_01]</a>       1307574272  47705      47705
[MAPED_TRIG_INFO_02]    1308622848  62808      62808
<a href="./STRING">[MAPED_STRING_02]</a>       1309671424  45419      45419
[TERRAIN_FOREST]        1310720000  3682444    8286616
[MAPED_FOREST_DOODADS]  1314914304  15004      15004
[MAPED_FOREST_INFO]     1315962880  20272      20272
[TERRAIN_FOREST_2X]     1317011456  16305979   32889788
[TERRAIN_URBAN]         1333788672  1857984    5531472
[MAPED_URBAN_DOODADS]   1335885824  13204      13204
[MAPED_URBAN_INFO]      1336934400  20272      20272
[TERRAIN_URBAN_2X]      1337982976  7753644    21954248
[RESEARCH_BUTTON]       1346371584  8148       8148
[RESEARCH]              1347420160  89460      89460
</pre>