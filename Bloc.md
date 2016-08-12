La classe ``Bloc`` est la classe utilisée par ``BlocMap`` pour stocker les Shaders/Textures des blocs. Elle a un pointeur vers une ``Caisse`` qui elle gère l'affichage. Cette objet doit être rechargé (c'est à dire détruit puis reconstruit) pour prendre en compte les modifications de texture, shaders, etc... Pour cela, il faut utiliser la fonction 'charger' (depuis sbl_exec en lua).

### Champs
* ``texture`` chaîne de caractères servant d'adresse relative (depuis la racine .exe) pour la texture (.jpg, .png)
* ``fragmentShader`` idem, pour le Fragment Shader (fichiers .frag)
* ``vertexShader`` idem, pour le Vertex Shader (fichier .vert)

### SBL
La classe est supportée par le patern 'bloc':
* texture = "DATA/Textures/alpha.png"
* fragmentShader = "DATA/Shaders/texture.frag"
* vertexShader = "DATA/Shaders/texture.vert"

### Dérivation
* sblElement

### Historique
* 0.1.1 : sortie initiale