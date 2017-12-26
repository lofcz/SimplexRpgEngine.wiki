## Popis:  
Simplex předpokládá výchozí datový typ pro všechny položky z výčtu _e_inventoyAtributes_ real. Pro některé položky je potřeba typ string. Proto existuje skript _cpInventoryHelpStringAtr_, který vrací datový typ daného indexu. Pro přidání nové položky do výčtu _e_inventoyAtributes_ (pokud má být typu string), je potřeba ji uvést ve formě disjunkce v tomto skriptu.

Výchozí string položky:
* valInfoTextBody
* valInfoTextHead
* valInfoTextFooter
* valOptions

## Syntax:
```gml
cpInventoryHelpIsStringAtr(index);
```

## Argumenty:  

Argument | Typ |Popis
--- | --- | --- 
index | e_inventoyAtributes | Index položky 

## Návrat: 
```
1: Index je string
0: Index je int
```

## Příklad: 
```gml
// Iteruje všechny atributy z výčtu e_inventoryAtributes pomocí makra mcInventoryAtributes
for (var i = 0; i < mcInvenotryAtributes; i++)
{
    // Vypíše datový typ aktuálního atributu
    if (cpInventoryHelpIsStringAtr(i))
    {
        show_debug_message("Atribute n" + string(i) + " is string!");
    }
    else
    {
        show_debug_message("Atribute n" + string(i) + " is int!");
    }
}
```
![Output](https://s14.postimg.org/6h0f8s7ld/Bezejmenn.png)

***
[Inventář](https://github.com/lofcz/SimplexRpgEngine/wiki/Invent%C3%A1%C5%99-(Ve-v%C3%BDstavb%C4%9B))
