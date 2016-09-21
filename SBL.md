SBL est le binder permettant d'utiliser le lua. Il permet au lua de créer des classes C++ (via les "paterns") pour les modifier (variables et callback) et exécuter des méthodes. Ces classes manipulables sont les éléments. Chaque élément est identifié par un nadr (Numéro d'ADResse). Lors de la création d'un élément à partir d'un patern, le script reçoit un nadr. Pour pouvoir interagir avec cette classe, l'élément doit être chargé. Un seul élément peut être chargé à la fois, ce qui oblige à le décharger (par sécurité) à la fin de la manipulation.


### Ext0/1/2

#### Ext 0

L'extension 0 a été introduite dans la version 0.1.1b du projet 101.
Cette modification concerne la partie du code qui est écrite en Lua.
Avec l'extension 0, l'architecture des fichiers scripts Lua est modifiée.

##### Ancienne architecture:
- le fichier ``config.lua`` qui est exécuté au sein du code C++ et qui n'est qu'un raccourci vers ``main.lua``.
- le fichier ``main.lua`` qui concentre tout le script Lua (procédure d'initialisation des blocs et "placement" de ceux-ci).

##### Nouvelle architecture:
- le fichier config.lua qui est exécuté au sein du code C++. Celui exécute en premier temps le fichier ``Ext0.lua``, puis ``main.lua``.
- le fichier ``Ext0.lua`` qui contient les déclarations de fonctions qui permettent une initialisation et un placement simple des blocs.
- le fichier ``main.lua`` qui redirige vers le fichier ``bloc.lua`` puis le fichier ``map.lua``.
- le fichier ``bloc.lua`` qui contient toutes les initialisations de blocs.
- le fichier ``map.lua`` qui contient tous les placements de blocs.

#### Ext 1/2
Deux librairies devraient sortir avec la SBL 1.1 et 1.2, ext1 et ext2. Elles contiendront des fonctions (écrites en lua) pour faciliter l'utilisation des fonctions/variables/classes C++. Leur emploi sera recommandé car la surcouche permettra de créer des patchs facilement, et de faciliter les évolutions de la SBL. Les deux librairies se présenteront sous la forme de fichiers .lua exécutés depuis config.lua, il sera donc possible de les désactiver. Par contre, la surcouche pourra entraîner des performances plus basses, les scripts haute vitesse auront donc intérêt à s'en passer. Les ext n'ont aucun impact sur l'implémentation C++.


### L'interface C++
Au niveau du C++, les éléments/paterns sont enregistrés dans des std::map (à ne pas confondre avec BlocMap) dans la classe sblHub. Il s'agit d'une classe unique, accessible par tout le programme par le pointeur hub_lua. La cible (ou élément de travail) y est également enregistré. Son fonctionnement se base sur la copie :
* Lorsque le C++ veut enregistrer un patern, il utilise une fonction Copie() qui duplique la classe pour enregistrer un patern.
* Lorsqu'un script lua veut créer un élément, Copie() est utilisée à nouveau

C'est donc la fonction/méthode Copie(), propre à chaque classe, qui détermine les données transmises. Or, la gestion de l'affichage se fait par un appel de la fonction afficher() par la classe SceneOpenGL. Donc, une classe gérant l'affichage opengl (comme BlocMap alias map) ne peut pas être copié (ou alors l'affichage n'aura pas lieu). Cela devrait se corriger avec la SBL 1.1 ou 1.2.

### Fonctions lua
* v1.0 :
 * ``sbl_create([nom_patern])`` permet de créer un élément à partir d'un patern, retourne le nadr de l'élément
 * ``sbl_set([nvar],[val])`` permet de modifier la valeur d'un champ de l'élément chargé
 * ``sbl_get([nvar])`` permet d'obtenir la valeur d'un champ de l'élément chargé
 * ``sbl_exec([meth], [arg1], [arg2], ...)`` exécute une méthode de l'élément chargé
 * ``sbl_getcible()`` retourne le nadr de l'élément chargé
 * ``sbl_charger([nadr])`` charge un élément à partir de son nadr
 * ``sbl_fermer()`` décharge la cible (l'élément chargé)
* v1.1 :
 * ``sbl_libelement([nadr], [nom])`` crée un patern à partir d'une COPIE de l'élément correspondant
 * ``sbl_callbackadd([func], [nomexec])`` ajoute <func> callback à la fonction <nomexec> de l'élément
 * ``sbl_print([msg])`` écrit le message sur la console
* v1.2 :
 * ``sbl_callbackdel([func], [nomexec])`` enlève la callback correspondante
 * ``sbl_vardel([nom])`` supprime la varibale (lua)
 * ``sbl_delete([nadr])`` permet de supprimer un élément à partir de son nadr
 * ``sbl_varadd([nom])`` ajoute une variable (seulement pour le lua)


### Liste des paterns
* bloc : classe C++ Bloc
* map : classe C++ SBL_Cubix::BlocMap (copie non fonctionnelle)


### Liste des éléments standards
* map : accessible via map_nadr, de patern map


### Historique
* 0.1.1b : ajout de ext0
* 0.1.1a : implémentation de la SBL 1.0b (variante de la 1.0a au niveau de l'interface C++)