SceneOpenGL est une classe C++, mais aussi un élément lua. Il ne peut pas être dupliqué (en tant qu'élémen) et n'a pas de patern. Cela signifie qu'il est unique. Il se charge de l'affichage des 'Element3D's enregistrés.

### Interface lua
SceneOpenGL dérive de sblCElement ainsi que de ses fonctions, mais en ajoute aussi deux:
 - 'pushdisp', ajoute dans le vecteur d'affichage un élément (doit dériver de 'Element3D')
 - 'popdisp', supprime un élément de la liste d'affichage