Cette classe C++ introduit le support de fonctions callback. Elle dérive de sblElement. L'appel des fonctions callback se fait par les fonctions C++ ou par 'exec'. La différence majeure est que :
 - les fonctions C++ pourront choisir ou pas d'appeler leur alias lua
 - exec appellera uniquement l'alias lua

Pour les fonctions de type 'afficher', cela signifie que leur appel depuis exec ne les affichera pas à nouveau (à l'heure actuelle le lua ne peut pas avoir de possibilités d'affichage non-C++).

### Dérivation
* sblElement