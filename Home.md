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
 * 0.1.3 : ajout SceneOpenGl pour SBL (version 1.1b)
* 0.2 : support de l'interface (septembre)
 * 0.2.0 : support des slots et des lutins (branche stable actuelle)
 * 0.2.1 : amélioration du systèmes de lutin, optimisations des shaders (W.I.P/Debug)
 * 0.2.2 : support des "lutins" récursifs (W.I.P/Dev)
 * 0.2.3 : support des coordonnés relatives (W.I.P/Dev)
 * 0.2.4 : support des boîtes de texte (W.I.P/Dev)
 * 0.2.5 : support des calques
 * 0.2.6 : support des calques récursifs
 * 0.2.7 : implémentation de la ligne de commande
 * 0.2.8 : sbl/1.2
* 0.3 : interactions (fin septembre - début octobre)
 * 0.3.0 : gestion des hitboxes (rectangulaires/capsules/sphères)/C++
 * 0.3.1 : gestion physique (vitesse, gravité)/C++
 * 0.3.2 : systèmes d'arbre de noeuds pour les animations, vue FPS
* 0.4 : édition (octobre)
 * 0.4.1 : support des fichiers .geo (forme géométrique 3d)
 * 0.4.2 : édition "squelette" + fichiers .anim
 * 0.4.3 : support des fichiers .map
 * 0.4.4 : ajout de l'édition de fichiers .map/.geo/.lua sur l'application
* 0.5 : réseau
 * 0.5.0 : connections pairs à pairs
 * 0.5.1 : connections client/serveur
 * 0.5.2 : système multijoueur

Patchs (optionnels):
 * audio (post 0.1): support du son 3D/global/stéréo
 * audio+ (post audio et 0.3): support d'effet Dopler, d'atténuation du son
 * sbl 1.2 (post sbl 1.1b): support de la sécurité des catégories et des variables lua permanentes
 * GRG (post 0.1): gestion des ressources globale, réécriture des banques existantes et accès lua direct (simplification et optimisation de la mémoire)
 * Opti (probablement post GRG): support de la suppression des faces arrières
 * FX (post 0.1 et probablement Opti): support MSAA/Anisotrope
 * Shadow (post 0.1 et probablement FX): support des ombres et de l'éclairage de base
 * Shade (post Shadow): support correction gamma/HDR (plus de détails d'éclairage)
 * Shadow+ (post Shadow et probablement Shade): support du SSAO (occlusion ambiante), du bloom & de l'ombrage dynamique