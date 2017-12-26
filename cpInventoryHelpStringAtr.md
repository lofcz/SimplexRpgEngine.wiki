## Popis:  
Skript zkontroluje cílový index pro _int_ nebo _string_ type a převádí výchozí _int_ na _string_.

## Syntax:
```gml
cpInventoryHelpIsStringAtr(index);
```

## Argumenty:  

Argument | Typ |Popis
--- | --- | --- 
index | int | Hodnota z e_inventoryAtributes

## Návrat: 
```
1: Index je int nebo string.
0: Index není int nebo string.
```

## Příklad: 
```gml
if v_slot <= 75 && cpInventoryHelpIsStringAtr(i)
 {
  v_slot += 20
 }
 else
 {
  end
 }
``` 
Pokud je počet slotů menší a nebo roven 75 a _i_ je _string_ tak bude přidáno 20 slotů, pokud ovšem tyto podmínky nesplňuje akce se ukončí.


***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))
