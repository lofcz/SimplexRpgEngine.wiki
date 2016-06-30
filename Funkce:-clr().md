Funkce clr - clear zjednodušuje použití draw_set_ fcí do jediného příkazu. První parametr _color(int)_ určí barvu vykreslování dalších metod, druhý param. _alpha(float)_ průhlednost, kde 0 je plná průhlednost a 1 plná neprůhlednost.
Výchozí hodnoty parametrů jsou c_black a 1.0f, což zresetuje vykreslování do výchozí hodnoty. Tato funkce nastaví vykreslování fontů, primitivních struktur (i 3D) a draw_ funkcí, pokud je libovolné z uvedeného vykresleno svojí vlastní barvou, clr tuto barvu **nepřepisuje**.  

### Definice: 
```gml
/// clr(color, alpha)

var color,alpha;

color = c_black;
alpha = 1;

if (argument_count > 0) {color = argument[0];}
if (argument_count > 1) {alpha = argument[1];}

draw_set_colour(color);
draw_set_alpha(alpha);
```

### Příklad použití:
Vykreslí na souřadnice objektu, ze kterého je kód volán text červenou barvou a poloviční průhledností, následně uvede vykreslování do základního stavu.
```gml
clr(c_red, 0.5);
draw_text(x, y, "Tento text bude vykreslen červeně");
clr();
```