L'interface 2D est gérée par OpenGL sous formes des classes "Lutins". Les Lutins obéissent à une hiérarchie : le lutin "main" gère l'ensemble de l'affichage. Il contient d'autres lutins, qui eux-mêmes contiennent d'autres lutins. Chaque lutin a des coordonnées, définies à partir des repères du lutins de niveau supérieur. Les calques répondent au même principe, ainsi que potentiellement les dimensions. Ces fonctionnalités sont en cours d'implémentation avec la mise à jour 0.2.

## Mises à jours
 * 0.2.0 : ajout des lutins (BLutin)