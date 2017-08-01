# dockerisation 

La dockerisation n'a pas réussit. La création des scripts NPM et du dockerfile a été réalisé. La fabrication d'une image sur cette base et le démarrage du container se passe bien. L'application tourne et réponds aux requêtes http mais les traitements sur les ports du RASPBERRY ne fonctionnent pas.

## Lancement pas docker

Fabrication de l'image applicative

`docker build -t dahu.chao/gpio-wapi .`

Démarrage d'un conteneur

`docker run -d -p 3000:3000 dahu.chao/gpio-wapi`
