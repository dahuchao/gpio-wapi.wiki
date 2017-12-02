L'application dispose dans ses sources d'un fichier Dockerfile.

Impossible de trouver une image docker portant une version récente de nodejs pour RASPBIAN JESSIE (ARM), j'ai du créé ma propre image : voir projet dahu.chao/rpi-node.

Pour que les programmes tournant dans docker puissent manipuler le port GPIO, j'ai du donner des privilèges au conteneur (option --privileged).

Installer les sources de l'application

```shell
git clone https://github.com/dahuchao/gpio-wapi.git
```

Fabrication de l'image applicative

`docker build -t dahu.chao/gpio-wapi .`  
`sudo docker images`

Démarrage d'un conteneur

`sudo docker run --privileged --restart always -d -p 80:3000 dahu.chao/gpio-wapi`

Voir la liste des conteneurs

`sudo docker ps`

Voir les logs d'un conteneur

`sudo docker logs <PID>`

## Divers ressources

* https://github.com/dahuchao/rpi-node-example-hello-world
* https://blog.alexellis.io/gpio-on-swarm/
