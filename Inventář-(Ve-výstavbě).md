# Inventář
Komponenta utilizující rozhraní _iContainer_, drží a umožňuje interakce s předměty hráče. 

## Vývojářské
- [cpInventoryIni](urlOdkazu)

--> Upravit, dodržovat syntax z [templatu](https://github.com/lofcz/SimplexRpgEngine/wiki/%5Bdokumentace%5D-vzor---kapitola):
- `cpInventoryDraw`
- `cpInventoryAdd`
- `cpInventoryHelplsStringAtr`
- `cpInventoryHelpPick`
- `cpInventoryHelperBakedAtr`
- `cpInventoryHelperClearSlot`
- `cpInventoryHelperDrawInfoBox`
- `cpInventoryHelperHandleInput`
- `cpInventoryHelperGetTotalAtr`
- `cpInventoryHelperFindFreeSlot`
- `cpInventoryDropSlot`
- `cpInventoryHelperSwitch`
- `cpInventoryHelperDrawItem`

## Interní
--> Helper skripty přijdou sem


--> Každý skript má vlastní stránku. Dodržovat syntax z templatu! 
--> https://github.com/lofcz/SimplexRpgEngine/wiki/%5Bdokumentace%5D-vzor---skript

--> Odsud dál tady smazat, přesunout do jednotlivých stránek
--> Není potřeba okecávat, ale poskytovat důležité informace, např: 
cpInventoryIni: seznam enumů + maker, které definuje, stačí! Není potřeba vysvětlovat, že ini znamená inicializace.

--> K cpInventoryAdd - o něco lepší podání, není potřeba tak user-dementně, nepoužívat 3 tečky, neříkat, že je něco díky skriptu snadné, pouze popsat funkcionalitu. Irandom / choose se dá uvést v examplu, ale ne samostatně -> zbytečné, nepůsobí to dobře. 

## Popis jednotlivých skriptů
Každý skript má své využití, a nyní Vám bude vysvětleno, který co dělá.

### `cpInventoryIni`
Tento skript funguje jako inicializátor veškerých proměnných nezbytných k chodu celého systému inventáře. Je to něco jako hlína pro trávu, bez hlíny neporoste tráva, bez proměnných inventář nebude fungovat.

_Skript se používá v eventu Create. Při vytvoření objektu v roomu se proměnné načtou_

Příklad využití tohoto skriptu naleznete v eventu Create v objektu `oInventory`.

`/// @desc Inicializace inventáře`

`entityIni();`

`cpInventoryIni();`

`v_staticDepth = true;`
`depth = -10000;`

Skript je základním  důležitým spouštěčem celého systému inventáře.

### `cpInventoryDraw`
Skript zajišťující správné vykreslení inventáře na obrazovku a jeho viditelných funkcí, například pokud přetáhnete předmět do jiného políčka tak tento skript působí na to, že vidíte jak předmět umisťujete do jiného volného políčka v inventáři.

Využití skriptu v eventu Draw a v objektu `oInventory`.

`/// @desc Vykreslení inventáře`

`cpInventoryDraw();`

Díky tomuto jednoduchému zapsání do eventu, zařídíme správné vykreslení inventáře.

### `cpInventoryAdd`
Toto bude Váš asi jeden z nejčastěji používaných skriptů. Zabije-li hráč nepřítele tak určitě obdrží odměnu ne? Například zabije bosse a z něj obdrží do inventáře meč, elixíry atd... Díky tomuto skriptu to je snadné.

`cpInventoryAdd(item, number);` v překladu objekt, který je předmět v našem případě by to byl třeba `oHealthPotion` a dejme tomu že by hráč jich měl dostat do inventáře 20. Tuto funkci napíšeme tedy `cpInventoryAdd(oHealthPotion,20);`

Nyní v ptaktické části
Pro zkoušku si u oInventory nastavíme event Key Press 0 a do něj napíšeme funkci `cpInventoryAdd(oItem1,6);`
Díky tomuto, když stisknete klávesu 0 tak Vám to do inventáře automaticky přidá 6x meč.

`/// @desc Přidání mečů (zkouška)`
`cpInventoryAdd(oItem1,6); // název objektu předmětu a počet.`

Samozřejmě skript můžete propojit s různými funkcemi například `irandom` nebo `choose(x1,x2,x3);`




_Článek je ve výstavbě_









