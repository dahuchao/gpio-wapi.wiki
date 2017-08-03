## Documentation complète

### Installation sous la forme d'un service

Installation de l'outil PM2

`sudo npm install -g pm2`

Configuration de PM2 pour

```
sudo pm2 startup systemd
pm2 save
```

Exploration du dossier de l'application

`cd gpio-wapi/`

Démarrage du service applicatif

`sudo pm2 start serveur.js`

Ressource : https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-debian-8

### Divers

[Capteur de température](CapteurTemp)

[Connexion ethernet directe](ConnexionEthernetDirecte)

[Base de donnée](BaseDonnees)

[Dockerisation](Dockerisation)