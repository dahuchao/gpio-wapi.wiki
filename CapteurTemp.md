# Capteur de température

Composant électronique : ds18b20

Tutoriel : https://code4pi.fr/2015/11/suivi-de-temperature-raspberry-pi-sonde-1-wire-ds18b20/

Afin d’activer le module 1-wire il vous suffit d’ouvrir et modifier le fichier config.txt :

`sudo nano /boot/config.txt`

Et d’y rajouter à la fin la ligne suivante :

`dtoverlay=w1-gpio,gpiopin=4`

## Branchements

![test](https://github.com/dahuchao/gpio-wapi/blob/master/doc/images/IMG_20170802_223803.jpg)

![test](https://github.com/dahuchao/gpio-wapi/blob/master/doc/images/IMG_20170802_223826.jpg)
