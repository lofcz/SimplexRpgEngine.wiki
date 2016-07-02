![](https://s32.postimg.org/gdepd1mdx/Logo_Makr_5.png)

Vítej v jednoduchém tutoriálu, který tě provede základním použitím Simplexu. Budeme potřebovat GMS 1.4+ a [stažený engine](https://github.com/lofcz/SimplexRpgEngine/archive/master.zip). Po stažení Simplexu rozbalíme složku **DragonRise3\Engine source** a otevřeme soubor **DragonRise3.project.gmx**.

<img src="https://s32.postimg.org/v8edbxtbp/Bezejmenn.png"></img>

Rozbalíme složku **Rooms**, zduplikujeme soubor **mapDefault**, pojmenujeme ho mapMyFirstGame a umístíme ho na první pozici tak, aby se při kompilaci projektu spustila tato místnost.

<img src="https://s32.postimg.org/z1hl9dpat/Bezejmenn.png"></img>

V editoru místností otevřeme nově vytvořený level mapMyFirstGame, přepneme do záložky settigns, otevřeme creation code a změníme řádek 2 na:
```gml
scrMapIntro("Moje první hra", 0, 0, 0);
```
Při vstupu do této místnosti se zobrazí intro-splash s textem _Moje první hra_, který z černé přejde na bílou barvu rgb(0, 0, 0).

<img src="https://s32.postimg.org/6lb7lu6yt/Bezejmenn.png"></img>

Projekt zkompilujeme. Po intru se zobrazí uživatelské rozhraní (HUD).

<img src="https://s31.postimg.org/pj6ct2c6j/Bezejmenn.png"></img>

Ve hře můžeme ovládat postavu pomocí kláves WSAD + sprintovat (+shift), otevřít inventář a výstroj (i, o), bestiář (b), talenty (číslo úrovně na ukazateli zkušeností), probíhající úkoly (q), sesílat kouzla (jkl), po najetí myší na čtverce u horních ukazatelů zdraví, many, výdrže a štítu se zobrazí jejich max. hodnota. Kamera pluje za hráčem a vše je připraveno na úpravu herní scény. Tomu se budeme věnovat v další části. 




