## Popis:  
Skript vyhodí předmět z inventáře (ve směru direkce hráče) na zem a vyčistí slot.

## Syntax:
```gml
cpInventoryDropSlot(slot);
```
## Argumenty:  

Argument | Typ |Popis
--- | --- | --- 
slot| int | Index slotu

## Návrat: 
```text
1: Úspěšně vyhozen předmět z inventáře a vyčištěn slot
0: Vyhození předmětu z inventáře a čištění slotu selhalo
``` 

## Příklad: 
```gml

// Vyčistí veškeré sloty v inventáři
for (var i = 0; i < oInventory.v_slots; i++) 
{
  cpInventoryDropSlot(i);
}
```

***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))