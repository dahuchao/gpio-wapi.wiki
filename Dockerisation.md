La dockerisation n'a pas réussit. La création des scripts NPM et du dockerfile a été réalisé. La fabrication d'une image sur cette base et le démarrage du container se passe bien. L'application tourne et réponds aux requêtes http mais les traitements sur les ports du gpio du RASPBERRY ne fonctionnent pas.

Impossible de trouver une image docker pour RASPBIAN JESSIE (ARM) de nodejs, j'ai créé ma propre image : voir projet dahu.chao/rpi-node.

## Lancement par docker

Fabrication de l'image applicative

`docker build -t dahu.chao/gpio-wapi .`

Démarrage d'un conteneur

`docker run --privileged --restart always -d -p 80:3000 dahu.chao/gpio-wapi`

Voir la liste des conteneurs

`docker ps`

Voir les logs d'un conteneur

`docker logs <PID>`

## Divers ressources

* https://github.com/dahuchao/rpi-node-example-hello-world
* https://blog.alexellis.io/gpio-on-swarm/
