# Détails pour le rendu

## 1. État actuel

Commençons déjà juste par dire que nous avons largement respecté les objectifs fixés au départ.  
Les fonctionnalités minimales et visées sont toutes terminées.  

Nous avons également réalisé des fonctionnalités supplémentaires comme la réalisation d'un serveur et d'un client Node.js pour l'échange de questions entre les utilisateurs.  

Le site est parfaitement utilisable, pour preuve nous avons décidé de le partager à toute la classe.  
Le site à très bien résister aux tests, nous avons également pu déceler quelques faiblesses que nous avons pu corriger immédiatement. Les gens étaient très enthousiastes à l'idée de créer leur DLMAs et de donner leur avis !  

## 2. Documents de rendu

- Diagramme de base de données
- Document de déploiement
- autres ?

## 3. Améliorations possibles

Les points qui vont suivre sont uniquement des améliorations et n'étaient donc pas "essentielles".

### Spam des réponses des utilisateurs anonymes

Actuellement, un utilisateur, s'il n'est pas logué, peut "spam" une réponse en rafraîchissant la page et en cliquant sur sa réponse et le compteur de vote du DLMA s'incrémentera. Nous voulions vraiment laisser les gens voter sans être authentifié pour avoir un jeu rapide sans devoir s'inscrire. Si l'utilisateur est authentifié, le compteur des réponses sera ajusté et sa réponse dans la table associative modifiée.

Nous aurions déjà pu empêcher en partie cela via les cookies mais un utilisateur motivé n'aurait aucun problème à faire un petit script pour contourner cela mais ça resterait une demie-mesure et nous ne pensons pas que ça aurait été très intéressant pour un projet scolaire (surtout celui-ci ou le but premier été d'apprendre à utiliser Laravel).
Une solution serait de garder en mémoire sur le serveur l'adresse ip de l'utilisateur et bloquer ou ne pas prendre en compte une réponse avant un certain délai. Ce ne serait pas non plus parfait car il y a toujours moyen de contourner mais cela serait déjà plus difficile. 

### Petite latence après le vote

Lorsqu'un utilisateur connecté fait un choix une requête AJAX est envoyé à la base de données pour indiqué le choix de l'utilisateur.  
Le contrôleur va effectuer un test pour savoir si l'utilisateur à déjà répondu à cette question.  
1. Si l'utilisateur à déjà répondu, la réponse précédente de l'utilisateur est dés-incrémenté et la nouvelle incrémenté.
2. Si l'utilisateur n'a pas encore répondu, le choix sélectionné est simplement incrémenté.
La réponse de la requête AJAX contient une réponse qui permet d'effectuer les même changements en local.  
Le "problème" c'est que les informations de la question (nombre de votes et pourcentage) ne peuvent pas être affiché tant que la réponse n'est pas reçu par le client, car nous pourrions affiché des informations erronés.  
L'amélioration serait de faire ce contrôle à la réception de la question pour pouvoir effectué les modifications en local sans attendre la réponse.

### Edition de DLMA

Une fonctionnalité pratique que nous n'avons pas actuellement serait d'avoir une interface d'édition d'un DLMA. On ne peut par exemple pas éditer une simple faute de frappe dans un DLMA.

### Report de DLMA

Une fonctionnalité qui était listée dans nos "nice to have" serait d'avoir un bouton "Report" pour que si une question entrée par un utilisateur contient quelque chose d'inapproprié soit éventuellement masquée temporairement pour mise en examen par un administrateur. 

### Catégories de DLMA

Nous pourrions ajouter un système de tags ou diverses catégories de DLMA. Nous aurions par exemple une catégorie "Tops" avec les DLMA auxquels beaucoup d'utilisateurs ont répondu, une catégorie "Controversial" où le ratio est très serré, etc... les possibilités sont assez grandes. 

### Commentaires

Nous sommes restés relativement basiques sur les commentaires, l'utilisateur ne peut pas éditer ou supprimer un commentaire après l'avoir entré. 
Nous avions également comme fonctionnalité supplémentaire d'avoir une hiérarchie de commentaire. Un utilisateur pourrait répondre directement à un certain commentaire et avoir une discussion spécifique.

Lorsque l'utilisateur écrit un nouveau commentaire.  
Le nouveau commentaire est ajouté dans la base de données à l'aide d'une requête AJAX.  
La réponse de la requête AJAX contiendra toutes les vues partielles.  
Ce qui pourrait être amélioré c'est d'envoyé uniquement les deux vues partielles contenant les commentaires.

### Amélioration du partage instantané

Nous avons implémenté une interface de partage instantané avec Node.js qui fonctionne bien et qui ressemble à ça actuellement.  

![](https://i.imgur.com/kqWRbtQ.png)  

Une amélioration pratique serait d'avoir un indicateur si un utilisateur est en ligne actuellement ("diode" verte ou rouge).  
Nous avons également pensé à un système plus avancé en laissant un utilisateur ajouter des gens dans une liste d'amis pour les retrouver plus facilement.

Pour l'instant nous récupérons tous les utilisateurs au chargement de la page.  
Puis lorsque l'utilisateur choisis à qui il désire envoyer la question, nous faisons simplement un trie à chaque entré de lettre.  
L'amélioration pourrait être de ne pas récupérer tous les utilisateur au chargement.  
Mais simplement une requête AJAX qui nous retourne les utilisateurs qui correspondent à l'entré de l'utilisateur.
A discuter, car les requêtes AJAX pourraient peut être "spammer" la base de données.  

### Edition des données utilisateur

C'est standard aujourd'hui de pouvoir éditer ses données telles que l'email, le mot de passe, le nom d'utilisateur, etc... après s'être inscrit.

### Vue.js
Utiliser Vue.js pour améliorer l'utilisation des vues partiels.

### 