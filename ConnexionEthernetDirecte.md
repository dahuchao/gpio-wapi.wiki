# Comment se connecter directement sur RPI depuis mon PC ?

Ressource : http://www.makeuseof.com/tag/directly-connect-raspberry-pi-without-internet/

## Utiliser réseau box

En secours, si la connexion directe n'est pas possible, on pourra facilement se connecter au RASPBERRY en utilisant le réseau local de la box. Il suffit de le connecter à la box avec un cable RJ45. Le RASPBERRY obtiendra une IP du DHCP de la box. Pour retrouver son adresse, il suffit d'ouvrir la console d'administration de la box (http://livebox), d'explorer la rubrique équipements connectés/réseau local filaire.

## Connexion directe

Installation du logiciel boujour : https://support.apple.com/kb/DL999?locale=fr_FR

Branchement connexion RJ45.

Branchement alimentation du RASPBERRY.

Reconfiguration de l'interface ethernet pour reprendre une nouvelle adresse

`ipconfig /renew`

Pinguer le RASPBERRY

`ping raspberrypi.local`

`ping 169.254.206.126`

## Configuration PUTTY

Host name : 169.254.206.126
Login Username : pi
Extra Putty Arguments : -pw raspberry