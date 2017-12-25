## Popis:  
Skript přidá do inventáře předmět (item). Parametr number má výchozí hodnotu 1 a může být využit k specifikaci počtu přidaných předmětů. 

## Syntax:
```gml
cpInventoryAdd(item, number);
```

## Argumenty:  

Argument | Typ |Popis
--- | --- | --- 
item | object | Objekt předmětu.
number| int| Počet předmětů, které mají být přidány do inventáře.

## Návrat: 
```text
1: Předmět vložen do inventáře
0: V inventáři není volné místo
``` 

## Příklad: 
```gml
// oEnemy, Instance Destroy:

cpInventoryAdd(oHealthPotion, 5);
``` 
Při zničení nepřítele se hráči přidá do inventáře 5x elixír zdraví.


***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))
