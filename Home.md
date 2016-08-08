P101 est un projet de FPS cubique multijoueur.

### Comment modifier ?
#### Modifications C++
Les modifications C++ doivent se faire avec l'accord d'un coordinateur C++.

#### Modifications Lua
Les modifications Lua peuvent se faire sans l'accord d'un coordinateur C++ si elles ne touchent pas aux fichiers : 
* config.lua
* extY.lua

### Roadmap et historique
Ces mises à jours couvrent le noyau C++ uniquement, l'éditeur et le jeu en lui-même (gameplay) en sont exclus.
* 0.1 : ajout du lua + opengl
 * 0.1.0 : initial
 * 0.1.1a : implémentation du lua (avec sbl 1.0) + support des "maps" 
 * 0.1.1b : publication de ext0 (branche stable actuelle)
 * 0.1.2 : support sbl 1.1 (branche expérimentale actuelle)
 * 0.1.3 : ajout de la caméra et de SceneOpenGl à la SBL
* 0.2 : support de l'interface
 * 0.2.0 : support des "slots"
 * 0.2.1 : support des lutins
 * 0.2.2 : support des calques (pour lutins)
 * 0.2.3 : support sbl 1.2
 * 0.2.4 : publication ext2
* 0.3 : interactions
 * 0.3.0 : ajout des vecteurs en lua (3d et 2d)
 * 0.3.1 : gestion des hitboxes (rectangulaires)/C++
 * 0.3.2 : gestion physique (vitesse, gravité)/C++
* 0.4 : édition
 * 0.4.1 : support des fichiers .map
 * 0.4.2 : support des fichiers .geo (forme géométrique 3d)
 * 0.4.3 : ajout de l'édition de fichiers .map/.geo/.lua sur l'application
* 0.5 : réseau
* 0.6 : son