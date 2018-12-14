# Détails pour le rendu

## Améliorations possibles

### Spam des réponses des anonymes sur les DLMAs

Actuellement, un utilisateur, s'il n'est pas logué, peut "spam" une réponse en rafraîchissant la page et en cliquant sur sa réponse et le compteur de vote du DLMA s'incrémentera. Nous voulions vraiment laisser les gens voter sans être authentifié pour avoir un jeu rapide sans devoir s'inscrire. Si l'utilisateur est authentifié, le compteur des réponses sera ajusté et sa réponse dans la table associative modifiée.

Nous aurions déjà pu empêcher en partie cela via les cookies mais un utilisateur motivé n'aurait aucun problème à faire un petit script pour contourner cela mais ça resterait une demie-mesure et nous ne pensons pas que ça aurait été très intéressant pour un projet scolaire.
Une solution serait de garder en mémoire sur le serveur l' adresse ip de l'utilisateur et bloquer ou ne pas prendre en compte une réponse avant un certain délai. Ce ne serait pas non plus parfait car il y a toujours moyen de contourner mais cela serait déjà plus difficile. 

### Edition de DLMA

Une fonctionnalité pratique que nous n'avons pas actuellement serait d'avoir une interface d'édition d'un DLMA. On ne peut par exemple pas éditer une simple faute de frappe dans un DLMA.

### Report de DLMA

Une fonctionnalité qui était listée dans nos "nice to have" serait d'avoir un bouton "Report" pour que si une question entrée par un utilisateur contient quelque chose d'inapproprié soit "flag", éventuellement masquée temporairement pour mise en examen par un administrateur. 

### Catégories de DLMA

Nous pourrions ajouter un système de tags ou diverses catégories de DLMA. Nous aurions par exemple une catégorie "Tops" avec les DLMA auxquels beaucoup d'utilisateurs ont répondu, une catégorie "Controversial" où le ratio est très serré, etc... les possibilités sont assez grandes. 

### Commentaires

Nous sommes restés relativement basiques sur les commentaires, l'utilisateur ne peut pas éditer ou supprimer un commentaire après l'avoir entré. 

Nous avions également comme fonctionnalité supplémentaire d'avoir une hiérarchie de commentaire. Un utilisateur pourrait répondre directement à un certain commentaire et avoir une discussion spécifique.

### Amélioration du partage instantané

Nous avons implémenté une interface de partage instantané avec nodeJS qui fonctionne plutôt bien et qui ressemble à ça actuellement. ![](https://i.imgur.com/kqWRbtQ.png) 

Un amélioration pratique serait d'avoir un indicateur si un utilisateur est en ligne actuellement ("diode" verte ou rouge).

Nous avons également pensé à un système plus avancé en laissant un utilisateur ajouter des gens dans une liste d'amis pour les retrouver plus facilement.

### Edition des données utilisateur

C'est standard aujourd'hui de pouvoir éditer ses données telles que l'email, le mot de passe, le nom d'utilisateur, etc... après s'être inscrit.

### Design **(si il y en a)**


