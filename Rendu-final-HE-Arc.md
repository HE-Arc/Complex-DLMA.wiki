# Détails pour le rendu

## 1. État actuel

Commençons par dire que nous avons largement rempli les objectifs fixés au départ.  
Les fonctionnalités minimales et visées sont toutes terminées.  

Nous avons également réalisé des fonctionnalités supplémentaires comme l'implémentation d'un serveur et d'un client Node.js pour l'échange de questions instantané entre les utilisateurs.  

Le site est parfaitement utilisable et nous l'avons d'ailleurs partagé à toute la classe une semaine avant le rendu final.  
Le site a très bien résisté aux tests et les quelques faiblesses que nous avons décelées ont pu être corrigées. Les gens étaient très enthousiastes à l'idée de créer leurs DLMAs et de donner leur avis !  

## 2. Documents de rendu

- [Diagramme de base de données](UML-base-de-données)
- [Guide de déploiement](Guide-de-déploiement)
- [Home page avec les liens vers tous les documents](Home)

## 3. Améliorations possibles

Les points qui suivent sont uniquement des améliorations et n'étaient donc pas "essentiels".

### Problème lors du reset du mot de passe

Par défaut avec Laravel, l'utilisateur à la possibilité de reset son mot de passe à l'aide d'un lien sur la page de connexion.  
En local cela marchait bien, mais sur le serveur nous obtenons une erreur 500.  
Par manque de temps et parce que cette fonctionnalité n'est pas principale, nous n'avons pas jugé utile de résoudre le problème.  
Nous vous le mentionnons simplement ici, pour vous signaler que ce problème existe et que nous en sommes conscients.

### Spam des réponses des utilisateurs anonymes

Actuellement, un utilisateur, s'il n'est pas logué, peut "spam" une réponse en rafraîchissant la page et en cliquant sur sa réponse. Le compteur de vote du DLMA peut donc être faussé. Nous voulions vraiment laisser les gens voter sans être authentifié pour avoir un jeu simple sans la nécessiter de s'inscrire pour pouvoir participer. Si l'utilisateur est authentifié, le compteur des réponses sera ajusté et sa réponse dans la table associative modifiée.

Nous aurions pu empêcher cela en partie via les cookies mais un utilisateur motivé n'aurait aucun problème à faire un petit script pour contourner ce fix. Cela ne resterait qu'un demi-correctif et nous ne pensons pas que cela aurait été très intéressant pour un projet scolaire (surtout celui-ci ou le but principal était d'apprendre à utiliser Laravel).
Une autre solution serait de garder en mémoire sur le serveur l'adresse IP de l'utilisateur et bloquer ou ne pas prendre en compte une réponse avant un certain délai. Ce ne serait pas non plus parfait car il y a toujours moyen de contourner mais cela serait déjà plus difficile. 

### Petite latence après le vote

Lorsqu'un utilisateur connecté fait un choix une requête AJAX est envoyée à la base de données pour indiquer le choix de l'utilisateur.  
Le contrôleur va effectuer un test pour savoir si l'utilisateur à déjà répondu à cette question.  
1. Si l'utilisateur a déjà répondu, le compteur de la réponse précédente de l'utilisateur est décrémenté et celui de la nouvelle incrémenté.
2. Si l'utilisateur n'a pas encore répondu, le choix sélectionné est simplement incrémenté.
La réponse de la requête AJAX contient un flag qui permet d'effectuer les même changements en local.  
Le "problème" c'est que les informations de la question (nombre de votes et pourcentage) ne peuvent pas être affiché tant que la réponse n'est pas reçue par le client ceci afin d'éviter d'afficher des informations erronées.  
L'amélioration serait de faire ce contrôle à la réception de la question pour pouvoir effectuer les modifications en local sans attendre la réponse de la base donnée.

### Edition de DLMA

Une fonctionnalité pratique que nous n'avons pas encore implémentée serait d'avoir une interface d'édition d'un DLMA. On ne peut par exemple pas éditer une simple faute de frappe dans un DLMA qui a été "submit".

### Report de DLMA

Une fonctionnalité qui était listée dans nos "nice to have" serait d'avoir un bouton "Report" pour qu'une question entrée par un utilisateur qui contiendrait quelque chose d'inapproprié puisse être masquée temporairement et vérifiée par un administrateur. 

### Catégories de DLMA

Nous pourrions ajouter un système de tags ou diverses catégories de DLMA. L'utilisateur pourrait ainsi ne répondre qu'aux  DLMAs d'une catégorie sélectionnée. Nous aurions par exemple une catégorie "Tops" avec les DLMA auxquels beaucoup d'utilisateurs ont répondu, une catégorie "Controversial" où le ratio est très serré, etc... les possibilités sont assez grandes. 

### Commentaires

Nous sommes restés relativement basiques sur les commentaires, l'utilisateur ne peut pas éditer ou supprimer un commentaire après l'avoir entré. 
Nous avions également comme fonctionnalité supplémentaire d'avoir une hiérarchie de commentaire. Un utilisateur pourrait répondre directement à un certain commentaire et avoir une discussion spécifique.

Lorsque l'utilisateur écrit un nouveau commentaire, le nouveau commentaire est ajouté dans la base de données à l'aide d'une requête AJAX.  
La réponse de la requête AJAX contiendra toutes les vues partielles, nous pourrions envoyer uniquement les deux vues partielles contenant les commentaires.

### Amélioration du partage instantané

Nous avons implémenté une interface de partage de question instantané avec Node.js.

![](https://i.imgur.com/kqWRbtQ.png)  

Une amélioration pratique serait d'avoir un indicateur si un utilisateur recherché est actuellement en ligne (diode verte ou rouge).  
Nous avons également pensé à un système plus avancé permettant aux utilisateurs de s'ajouter mutuellement à une liste d'amis pour se retrouver plus facilement.

Pour l'instant nous récupérons tous les noms d'utilisateurs au chargement de la page et les affichons triés et filtrés en JavaScript. Dans un cas réel, charger le nom de chaque utilisateur dans un tableau JS n'est pas une solution envisageable et devrait être remplacé par une requête AJAX permettant d'obtenir les pseudonymes d'utilisateurs concernés par le filtre.
Cette solution n'est peut-être cependant pas la meilleure non plus dû au grand nombres de requêtes AJAX que cela engendrerait.

### Edition des données utilisateur

C'est standard aujourd'hui de pouvoir changer/mettre à jour ses données tel que l'email, le mot de passe, le nom d'utilisateur, etc... après s'être inscrit, mais ce serait également simplement une question d'heures de travail de créer cette fonctionnalité.

### Vue.js
Utiliser Vue.js pour améliorer l'utilisation des vues partiels.