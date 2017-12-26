## Popis:  
Vyhodí předmět daný indexem slotu z inventáře (ve směru direkce hráče) na zem a následně slot vyčistí.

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
1: Úspěšně provedeno
0: Skript selhal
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