### Diese Scripte sind für die Nutzung mit dem [CO_Template.VR](https://github.com/gruppe-adler/CO_Template.VR) gedacht.

## Entpacken
Die Dateien bitte in den `node_modules` Ordner entpacken.

## Verknüpfung
`cfgFunctions` in der  `description.ext` includeren, z.B. so:
```
class cfgFunctions {
	#include "node_modules\grad-introCam\cfgFunctions.hpp"	
};
```

## File
Für die Scenen bestimmung wird eine Datei in dem `USER` Ordner im Template benötigt.

`USER\userIntro.sqf`