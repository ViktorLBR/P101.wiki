SBL est le binder permettant d'utiliser le lua. Il permet au lua de créer des classes C++ (via les "paterns") pour les modifier (variables et callback) et exécuter des méthodes. Ces classes manipulables sont les éléments. Chaque élément est identifié par un nadr (Numéro d'ADResse). Lors de la création d'un élément à partir d'un patern, le script reçoit un nadr. Pour pouvoir interagir avec cette classe, l'élément doit être chargé. Un seul élément peut être chargé à la fois, ce qui oblige à le décharger (par sécurité) à la fin de la manipulation.

# Fonctions lua
* v1.0 :
 * ``sbl_create([nom_patern])`` permet de créer un élément à partir d'un patern, retourne le nadr de l'élément
 * ``sbl_set([nvar],[val])`` permet de modifier la valeur d'un champ de l'élément chargé
 * ``sbl_get([nvar])`` permet d'obtenir la valeur d'un champ de l'élément chargé
 * ``sbl_exec([meth], [arg1], [arg2], ...)`` exécute une méthode de l'élément chargé
 * ``sbl_getcible()`` retourne le nadr de l'élément chargé
 * ``sbl_charger([nadr])`` charge un élément à partir de son nadr
 * ``sbl_fermer()`` décharge la cible (l'élément chargé)
* v1.1 :
 * ``sbl_libelement([nadr], [nom])`` crée un patern à partir d'une COPIE de l'élément correspondant
 * ``sbl_callbackadd([func], [nomexec])`` ajoute <func> callback à la fonction <nomexec> de l'élément
 * ``sbl_varadd([nom])`` ajoute une variable (seulement pour le lua)
* v1.2 :
 * ``sbl_callbackdel([func], [nomexec])`` enlève la callback correspondante
 * ``sbl_vardel([nom])`` supprime la varibale (lua)
 * ``sbl_delete([nadr])`` permet de supprimer un élément à partir de son nadr