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
 * 0.1.1b : publication de ext0
 * 0.1.2 : support sbl 1.1a
 * 0.1.3 : ajout SceneOpenGl pour SBL (version 1.1b) (branche stable actuelle)
* 0.2 : support de l'interface (août)
 * 0.2.0 : support des slots et des lutins (branche expérimentale)
 * 0.2.1 : support du Système Global de Ressources
  * 0.2.1a : indexation des shaders
  * 0.2.1b : indexation des textures
 * 0.2.2 : système de repère modulaire et dimension de fenêtre dynamique
 * 0.2.3 : boîtes de texte 2d
 * 0.2.4 : calques
 * 0.2.5 : ligne de commande
 * 0.2.6 : fichier .dat pour sauvegarder l'interface
  * 0.2.6a : support de chargement
  * 0.2.6b : support de sauvegarde
  * 0.2.6c : édition visuelle basique (non confirmé)
 * 0.2.7 : support SBL 1.2
  * 0.2.7a : SBL 1.2a avec protection par catégories
  * 0.2.7b : SBL 1.2b avec support des variables de classe lua (non confirmé)
* 0.3 : interactions (fin août - début septembre)
 * 0.3.0 : ajout des vecteurs en lua (3d et 2d) (SBL 1.3)
 * 0.3.1 : gestion des hitboxes (rectangulaires/capsules)/C++
 * 0.3.2 : gestion physique (vitesse, gravité)/C++
 * 0.3.3 : gestion "squelette"
* 0.4 : édition (septembre)
 * 0.4.1 : support des fichiers .geo (forme géométrique 3d)
 * 0.4.2 : édition "squelette" + fichiers .anim
 * 0.4.3 : support des fichiers .map
 * 0.4.4 : ajout de l'édition de fichiers .map/.geo/.lua sur l'application
* 0.5 : réseau (octobre)
* 0.6 : son (novembre)