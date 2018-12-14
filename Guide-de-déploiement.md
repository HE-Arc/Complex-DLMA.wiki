## Contexte et prérequis

Nous avons à disposition un container accessible en ssh sur lequel la version 10.11.0 de Node.js ainsi que la version 6.4.1 de npm sont installées. 

Note : <u>**en cas de crash du container**</u>, tous les package Node.js sont désinstallés. Il est donc nécessaire de les réinstaller et de relancer les services de pm2.

## Récupération du code source

*-- Connexion en ssh. --*

```cd ~/www/Complex-DLMA/```

```git fetch --all```

```git status```

*-- Gestion des conflits. --*

```git pull origin master```

## Déploiement de la partie Laravel

```composer install --optimize-autoloader --no-dev```

```composer update --prefer-dist -vvv --profile```

```php artisan config:cache```

```composer dump-auto```

**À ne faire qu'en cas de volonté de reset les données de la bdd :**

```php artisan migrate:refresh```

## Déploiement de la partie Node.js

### Installation des modules nécessaires

**Si websocket n'est pas déjà installé (pour tester : ```npm list websocket``` ) :**

```npm install websocket```

**Si uuid n'est pas déjà installé (pour tester : ```npm list uuid``` ) :**

```npm install uuid```

**Si pm2 n'est pas déjà installé (pour tester : ```npm list pm2``` ) :**

```npm install pm2 -g```

### Utilisation de pm2

**Dans le cas où le serveur a déjà été démarré (pour tester : ```pm2 list``` ) :**

```pm2 stop nodeServer```

```pm2 delete nodeServer```

**Démarrage du service et configuration de pm2 (en cas de redémarrage du serveur) :**

```pm2 start nodeServer.js```

```pm2 startup```

*-- Taper la commande affichée dans l'output de la commande précédente. --*









