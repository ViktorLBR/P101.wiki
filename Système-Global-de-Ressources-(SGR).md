Le Système Global de Ressources (SGR) est un ensemble de classes dont l'objectif est de réduire l'occupation de la mémoire et de permettre le chargement des fichiers .rsc. Le but est ainsi de charger une seule ressource utilisable par tout le programme, d'y associer des tags, et de la supprimer lorsque tout ses tags ont été détruits. Une ressource a donc un nom ainsi qu'une liste de tags associés. Les tags sont liés à la fonction (lua) appelant un fichier .rsc. Chaque ressource a un type. Toutes les ressources d'un type donné sont concentrées dans un conteneur. C'est cette classe qui se charge de gérer leur chargement/suppression. Les conteneurs sont à leur tour centralisés dans la classe hub_ressources qui elle gère les tags. La fonction constructeur reçoit en tant qu'argument le maître ainsi que les arguments constructeurs. Le SGR exécute des commandes rsc, qui se présentent sous ce format : 

<[nom ressource] = [arguments constructeurs] <[commandes rsc de subordonnés]>>

Ici les [commandes rsc de subordonnées] constituent les commandes rsc qui auront comme argument le master créé dans la commande rsc principale. Il est ainsi possible de former une hiérarchie.

Pour ajouter un type de ressource à hub_ressources, il faut utiliser la fonction lua rsc_push([nadr rsc], [constructeur], [nom]). Il est ainsi possible d'utiliser le SGR : 
 * pour créer l'interface
 * pour créer un modèle 3D
 * pour initialiser des systèmes

Pour appeler un fichier src, il faut utiliser la fonction rsc_fichier([nomfichier], [tagID]). Si aucun [tagID] n'est précisé, le SGR choisira le tag "SYS". Ce tag est permanent, les ressources créées seront donc maintenues jusqu'à l'arrêt du programme. Pour créer un tagID, il faut utiliser rsc_createtag([nomtag]). Si le tagID est différent de 0, c'est que le tag a été créé. Si un tag du même nom a déjà été créé la fonction retournera 0. Pour récupérer un tag existant, il faut donc utiliser la fonction rsc_tag([nomtag]). Pour (dés)activer un tag, la fonction rsc_activation([tagID], [activation(bool)]) doit enfin être appelée. Un tag est désactivé par défaut. Charger un fichier avec un tag désactivé supprimera presque instantanément toutes les ressources. Pour résumer, voici l'exemple du chargement d'un fichier rsc (une map) : 

tag = rsc_createtag('map')

rsc_activation(tag, 1)

rsc_fichier('map.rsc', tag)

Pour exécuter des commandes rsc directement depuis le lua, il faut exécuter la commande rsc_exec([tag], [nomressource], [master], [arg...]). Cette commande retourne l'ID de la ressource (nadr) créée ce qui permet de recréer une hiérarchie de ressources.

shader = rsc_exec(tag, 'base shader', 0, "DATA/Shaders/texture2Dp.vert", "DATA/Shaders/texture2Dp.frag")

rsc_exec(tag, 'geometry shader', shader, "DATA/Shaders/texture2Dp.geom")

