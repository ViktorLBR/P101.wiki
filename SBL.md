SBL est le binder permettant d'utiliser le lua. Il permet au lua de créer des classes C++ (via les "paterns") pour les modifier (variables et callback) et exécuter des méthodes. Ces classes manipulables sont les éléments. Chaque élément est identifié par un nadr (Numéro d'ADResse). Lors de la création d'un élément à partir d'un patern, le script reçoit un nadr. Pour pouvoir interagir avec cette classe, l'élément doit être chargé. Un seul élément peut être chargé à la fois, ce qui oblige à le décharger (par sécurité) à la fin de la manipulation.

# Fonctions lua
* sbl_create([nom_patern]) (v1.0) permet de créer un élément à partir d'un patern, retourne le nadr de l'élément
* sbl_set([nvar],[val]) (v1.0) permet de modifier la valeur d'un champ de l'élément chargé
* sbl_get([nvar]) (v1.0) permet d'obtenir la valeur d'un champ de l'élément chargé
* sbl_exec([meth], [arg1], [arg2], ...) (v1.0) exécute une méthode de l'élément chargé
* sbl_getcible() (v1.0) retourne le nadr de l'élément chargé
* sbl_charger([nadr]) (v1.0) charge un élément à partir de son nadr
* sbl_fermer() (v1.0) décharge la cible (l'élément chargé)
* sbl_libelement([nadr], [nom]) (v1.1) crée un patern à partir d'une COPIE de l'élément correspondant
* sbl_callbackadd([func], [nomexec]) (v1.1) ajoute <func> callback à la fonction <nomexec> de l'élément
* sbl_callbackdel([func], [nomexec]) (v1.1) enlève la callback correspondante
* sbl_varadd([nom]) (v1.1) ajoute une variable (seulement pour le lua)
* sbl_vardel([nom]) (v1.1) supprime la varibale (lua)
* sbl_delete([nadr]) (v1.1) permet de supprimer un élément à partir de son nadr