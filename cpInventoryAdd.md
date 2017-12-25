## Popis:  
Skript přidá do inventáře objekt, který je definován jako _item_ 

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
1: Úspěšně přidán předmět
0: Přidání předmětu selhalo
``` 

## Příklad: 
```gml
// oBarell, Instance Destroy;

cpInventoryAdd(oHealthPotion,5);
``` 
Pokud bude objekt zničen, přidá do inventáře _item_ Health Potion 5x.


***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))
