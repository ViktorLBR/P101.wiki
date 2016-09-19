Cette page traite des concepts sur la gestion de la vie des joueurs.

## Modèle 1
La vie (sur une base 100) est complétée par une valeur d'hémorragie. A chaque seconde l'hémorragie applique une quantité de dégâts égale à son niveau (H de 20 => -20vie/s). Cette hémorragie pourrait être "contenue" par une action que le joueur peut effectuer rapidement (par exemple, la touche [T] permettrait de diminuer les dégâts de l'hémorragie de 20, ce qui permettrait au joueur de ne pas prendre de dégâts si le niveau d'hémorragie est de 20 ou moins). La quantité d'hémorragie serait déterminée à partir des dégâts fois un coefficient pour ce type de dégâts (exemple : 20 dégâts pistolets à 20% d'hémorragie => 4 hémorragie). L'hémorragie n'étant pas voué à tuer le joueur, mais plutôt à le paralyser.

Le niveau d'hémorragie pourrait baisser légèrement à chaque seconde (0.1/s) ou alors être diminué avec des bandages. Il pourrait aussi augmenter si le joueur cours ou marche (l'obligeant donc à être accroupi pour ne pas augmenter son taux d'hémorragie).

La vie pourrait infliger des pénalités de : 
 * Vision, avec une vue en noir et blanc à 1HP avec un FOV élevé et un flou
 * De vitesse de déplacement, avec une vitesse réduite à 50% (par exemple) à 1HP
 * De contrôle, la sensibilité serait légèrement décalée avec un délai qui augmente avec un niveau de vie bas

Les méditkits pourraient régénérer la vie au cours du temps, par exemple 1HP/s pendant une minute permet de régénérer 60% de la vie.

## L'Armure
L'armure serait de deux (ou trois) types différents : 
 * Protection (en %): dégâts = dégâts - protection
 * Absorbtion (en %): dégâts = dégâts - absorbtion x dégâts
 * Ballistique (en %): dégâts = dégâts - ballistique x dégâts²

Les armures pourraient être dotées d'un niveau d'HP dont dépendrait l'efficacité (avec efficacité de 100% à 100% et de 0% à 0%). Elles pourraient aussi avoir un second niveau de réduction des dégâts de l'armure (avec le système à trois niveau précédent). De plus, certaines armures pourraient donner des bonus de vitesse, de capacité de munition, etc...

## Les effets
Les effets (de soins, de poison, etc...) pourrait fonctionner avec le modèle suivant : 
 * Une valeur de quantité
 * Une valeur d'absorbance indique quel pourcentage de la quantité est ajouté à la valeur d'effet par seconde
 * La valeur d'effet, modifie la puissance de l'effet
 * Une valeur de persistance, indique quel pourcentage de valeur d'effet est enlevé à chaque seconde
Cela permet d'avoir des effets non immédiats, qui varient en fonction du temps.