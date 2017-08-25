# Roadmap

_Note:  
Due to fact Simplex2 is being rewritten from the scratch we don't have to keep old standards of Simplex1 in mind while creating Simplex2. Therefore we changed everything including archetypal signs and ideas of old Simplex. Below is list of Simplex1 components and their current merge / rework state. Even many of them are gone we are keeping and extending their functionality in some other way. Also, pre-dev version is meant only to be a starting point for Simplex2 so huge changes may happen until 2.0 RC1. Do not use this version for starting serious projects.  
 -Matěj "lof" Štágl_

- ✔️ ******************Inventory******************    
Ported all existing functionality, added weight, lerp atribute.
- ❌ ******************Chests******************  
Replaced with component named Containers, utilizing IContainer interface.
- 🚧 ******************Items******************   
Currently porting API, don't expect heavy changes here, focusing on improving intelligibility. Also, item options DB moved here.
- ✔️ ******************Equipment******************  
Done porting, simplified to equip / unequip functions. Inventory is now true owner of equipment and renders it as a subform.
- ******************Speech******************   
In queue, I have major changes of this in mind. 
- ******************Action log******************   
In queue. Not much gonna change I guess. Will improve rendering with edges-blurred surface.
- ✔️ ******************Gore******************  
Ported, improved, simplified. Processing blood is now done via pseudoinstances, meaning only one real instance is needed to render whole effect. 
-  ******************Collisions******************  
In queue, I'm trying to automatize things here as much as possible.
- 🚧 ******************Combat******************  
Logic is working so far, API is still unimported.
- ❌ ******************Map intro******************  
Merged into Cutscenes component.
- ******************Bestiary******************  
In queue.
- ******************Status menu******************  
In queue.
- ******************Minimap******************  
In queue.
- ******************Day&Night cycle******************  
In queue.
- ❌ ******************Basic transformations******************  
Merged into Entity component.
- ******************Quests******************  
In queue.
- ******************Cutscenes******************  
In queue.
- ******************Pause menu******************  
In queue.
- ******************Weather******************  
In queue.
- ******************Talents******************  
In queue.
- ******************Affections******************  
In queue.
- ❌ ******************Breakable containers******************  
Merged into Entity component.
- ******************Lockpicking******************  
In queue.
- ******************Trails******************  
In queue.
- 🚧 ******************Crafting******************  
Mostly done, completly new system. Much easier and reliable to use.
- ******************Portals******************  
In queue.
- ❓ ******************Timers******************  
May or might not become obsolete. Required too much effort to work.
- ******************Achievements******************  
In queue.
- ❌  ******************Earthquake effect******************  
Merged into World Matrix component.
- ******************Real time building******************  
In queue.
- ******************Shop******************  
In queue.
- ❌ ******************Tooltips******************  
Merged into draw library.
- ❌ ******************Spells selection******************  
Obsolete since Simplex1 RC4
- ❌  ******************Persistent object model******************  
Merged into core Entity model.
- ******************Save&load******************
In queue.
- 🚧  ******************Pop up******************  
In queue, added video player.
- ❓ ******************Area of effect events******************  
Probably won't be ported and rather incorporated into World Logic component.
- ******************Throwable items******************  
In queue.
- ❌ ******************Screen flash******************  
Merged into World Matrix component.
- ❌  ******************Notifications******************  
Merged into WinApi component.





