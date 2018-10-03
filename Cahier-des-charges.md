## Ressources

* Laravel 5.7
* Apache 2.4.25
* PHP 7.1.3
* MySQL 5.7.17
* Easy PHP ou autre serveur web local de tests
* Serveur de déploiement (à définir)
* Repo Github

## Principe du jeu

Notre jeu s'inspire essentiellement d'un jeu déjà existant either.io (voir screenshot ci-dessous).
Le principe de notre application est de proposer un choix entre deux possibilités à l'utilisateur. Il n'y à pas de réponses juste ou fausse, il s'agit simplement d'un choix ou chaque personne pourra donner son avis personnel. Le but est de jouer et de se comparer à la majorité des utilisateurs.
Exemple : passer une soirée à lire un livre ou passer une soirée à regarder un film.
Pour utiliser notre application web il suffit d'aller sur notre site et le jeu commence directement.

Arrivé sur notre application web, l'utilisateur se retrouve tout de suite confronté à un choix auquel il peut participer ou ignorer et passer au prochain.
Si l'utilisateur fait un choix, il a un aperçu du taux de réponse (ce pourcentage est simplement calculé à l'aide des réponses de tous les autres utilisateurs passés jusque là).

![](https://i.imgur.com/1bOanuY.png)

L'utilisateur peut jouer anonymement mais a également la possibilité de s'inscrire ou se connecter. 

## Création de questions

Les utilisateurs connectés auront la possiblité de créer des choix qui seront ajoutés à la base de données puis proposés aux autres utilisateurs.

## Nice to have

### Tri des questions

Sur notre site il sera possible de trier les questions de plusieurs façon (Chaque questions peuvent se trouver dans plusieurs sections) :
* Hot (Questions les plus répondues en premier)
* New (Questions récentes en premier)
* Validated (Questions ayant passé le "temps de test" au minimum et ayant le ratio participation/signalement le plus faible en premier, évite les question inapropriées)

### Signalement

La possibilité de signaler une question / réponse inapropriée, après un certain temps (nous appelerons ce temps, le "temps de test") si cette question / réponse a un pourcentage trop élevé de signalements alors elle passera en invisible et un admin devra choisir si effectivement oui ou non elle est inaproprié.