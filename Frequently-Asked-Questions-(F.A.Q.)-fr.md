## Foire Aux Questions (F.A.Q)  


## Qu'est-ce que c'est ?

Ceci est la traduction Française du [unofficial (for now) wiki/guide](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Frequently-Asked-Questions-(F.A.Q.)) , rédigé par **TheArcadeStriker**;  
puis traduit par **ToshiRaw** pour aider les utilisateurs fr à prendre en main l'émulateur Flycast.



## Flycast c'est quoi ?

Flycast est un émulateur des machines **SEGA Dreamcast**, **NAOMI** et **AtomisWave**.  
C'est un fork de **Reicast**; il est développé par **Flyinghead**.  
Ce guide se concentre **exclusivement** sur **la version autonome de Flycast**;  
il n'a aucun rapport avec le "noyau Retroarch pour Flycast".  
(malgré cela, la plupart des informations peuvent s'y appliquer car basées sur le même émulateur).



## Version Autonome ? n'est-ce-pas un noyau exclusivement Libretro/Retroarch ?!

Comme on peut le voir sur [le dépôt de Flyinghead pour Flycast](https://github.com/flyinghead/flycast),  
il y existe un "buildbot" qui compile les builds pour Android, Mac OSX, Ubuntu et Windows X64;  
ces derniers peuvent être utilisés sans aucun lien avec Retroarch.  



## Que fait tourner Flycast ?

Flycast est **compatible avec** les formats de jeux suivants:
* SEGA Dreamcast 	**(.chd/.gdi/.cdi/.cue)** incluant ceux basés sur **Windows CE**
* SEGA NAOMI 		**(.zip/.7z/.dat/.lst)**
* SEGA NAOMI GD-ROM 	**(.zip/.7z/.dat/.lst et .chd)**
* Sammy Atomiswave 	**(.zip/.7z)**



## Ce que flycast ne fait PAS tourner ?

Il ne fonctionne **PAS** avec les jeux **SEGA NAOMI 2**, **Hikaru**, ou **SEGA System SP**.


 
## Supporte t'il les lignes de commandes ?

Flycast peut lancer les jeux de divers façons:  
* par glissé-déposé sur le fichier .exe, 
* à l'aide d'un fichier batch, 
* ou bien avec des lignes de commandes.  

Par exemple:  
 Vous possédez une ROM 'Marvel VS. Capcom 2' à la racine du dossier Flycast, ainsi qu'un fichier flycast.exe;  
 tapez la commande 'flycast.exe mvsc2.zip' et Flycast devrait démarrer puis lancer 'Marvel VS Capcom 2'.  
 (sous réserve que vous ayez le BIOS NAOMI installé).

Dans tous les cas il est recommandé de vérifier sur [cette page](https://github.com/TheArcadeStriker/flycast-wiki/wiki/Configuration-files-and-command-line-parameters#launching-game-from-command-linebatch) pour plus d'informations à ce propos;  
d'autres actions telles que "démarrer en plein-écran" et/ou activer certains paramètres sont possibles.



## Comment puis-je mettre l'émulateur en plein-écran ?

Il suffit de taper la combinaison de touches '**Alt+Entré**',  
(Si vous fermez l'émulateur en plein-écran, le prochain démarrage se fera aussi en plein-écran).



## Peut-il se connecter en-ligne ?

Malgré l'absence de compatibilité de la plupart des jeux,  
les [Serveurs Dreamcast en Live](https://www.dreamcastlive.net/games) **sont supportés** par Flycast;  
l'émulateur est automatiquement configuré pour utiliser ces serveurs lives (Dreamcast Live Servers).
