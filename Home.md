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
* 0.2 : support de l'interface (septembre)
 * 0.2.0 : support des slots et des lutins (branche expérimentale)
 * 0.2.1 : support du texte et des zones d'affichage
 * 0.2.2 : implémentation de la ligne de commande
 * 0.2.3 : support des coordonnés relatives, support sbl 1.2
 * 0.2.4 : système de ressources globales, simplification des "banques" des version précédentes
* 0.3 : interactions (fin septembre - début octobre)
 * 0.3.0 : gestion des hitboxes (rectangulaires/capsules/sphères)/C++
 * 0.3.1 : gestion physique (vitesse, gravité)/C++
 * 0.3.2 : systèmes d'arbre de noeuds pour les animations, vue FPS
* 0.4 : édition
 * 0.4.1 : support des fichiers .geo (forme géométrique 3d)
 * 0.4.2 : édition "squelette" + fichiers .anim
 * 0.4.3 : support des fichiers .map
 * 0.4.4 : ajout de l'édition de fichiers .map/.geo/.lua sur l'application
* 0.5 : réseau (octobre)
 * 0.5.0 : connections pairs à pairs
 * 0.5.1 : connections client/serveur
 * 0.5.2 : système multijoueur
* 0.6 : son (novembre)
 * 0.6.0 : support initial de sons
 * 0.6.1 : sons 3D
 * 0.6.2 : stéréo
* 0.7 : améliorations graphiques générales, éclairage & optimisations (ordre de priorité)
 * suppression des faces arrières (cubes)
 * gestion de l'éclairage de base (diffuse/spéculaire/ambiante)
 * support des ombres (soleil)
 * support MSAA, filtrage anisostrope

Patch (optionnels):
 * audio+ (post 0.6): support d'effet Dopler, d'atténuation du son
 * Alien (post 0.7): support du SSAO (l'occlusion ambiante), du bloom, des cubemaps & de l'ombrage dynamique)