## Base de donnée de la sonde de température

La base de données est installée à la racine de l'application par le programme : 
> bd-util --init

### Lecture de l'état de la base

> bd-util --lecture

### Purge de la base

> bd-util --purge

### Nettoyage de la base

> bd-util --nettoyage

Qu'est que nettoyer la base ?
Pour le moment, il s'agit de supprimer les mesures de la sonde antérieures à 3 heures.
A terme, il s'agit de nettoyer la base plus intelligement.
Garder les mesures des dernières secondes de la minutes courante.
Garder les mesures des dernières minutes de l'heure courante.
Garder les mesures des dernières heures de la journée courante.
Garder les mesures des dernièrs jours de la semaine.
etc...
