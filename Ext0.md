# Ext0

L'extension 0 a été introduite dans la version 0.1.1b du projet 101.
Cette modification concerne la partie du code qui est écrite en Lua.
Avec l'extension 0, l'architecture des fichiers scripts Lua est modifiée.

### Ancienne architecture:
- le fichier ``config.lua`` qui est exécuté au sein du code C++ et qui n'est qu'un raccourci vers ``main.lua``.
- le fichier ``main.lua`` qui concentre tout le script Lua (procédure d'initialisation des blocs et "placement" de ceux-ci).

### Nouvelle architecture:
- le fichier config.lua qui est exécuté au sein du code C++. Celui exécute en premier temps le fichier ``Ext0.lua``, puis ``main.lua``.
- le fichier ``Ext0.lua`` qui contient les déclarations de fonctions qui permettent une initialisation et un placement simple des blocs.
- le fichier ``main.lua`` qui redirige vers le fichier ``bloc.lua`` puis le fichier ``map.lua``.
- le fichier ``bloc.lua`` qui contient toutes les initialisations de blocs.
- le fichier ``map.lua`` qui contient tous les placements de blocs.