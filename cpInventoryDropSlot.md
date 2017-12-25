## Popis:  
Skript vyhodí předmět z inventáře na zem a vyčistí slot.

## Syntax:
```gml
cpInventoryDropSlot(slot);
```
## Argumenty:  

Argument | Typ |Popis
--- | --- | --- 
arg0 | var | Proměnná slotu

## Návrat: 
```text
1: Úspěšně vyhozen předmět z inventáře a vyčištěn slot
0: Vyhození předmětu z inventáře a čištění slotu selhalo
``` 

## Příklad: 
```gml
// cpInventoryDraw();

if (i == tmp_optionsCount + 1)
  {
     cpInventoryDropSlot(v_menuItem);
     v_menuItem = -1;
  }
```
Funkce, která za daných podmínek vyhazuje předmět ze slotu _v_menuItem_ a nasledně vyčistí slot

***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))