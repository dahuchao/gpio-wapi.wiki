# Comment se connecter directement sur RPI depuis mon PC ?

Ressource : http://www.makeuseof.com/tag/directly-connect-raspberry-pi-without-internet/

## Utiliser réseau ethernet box

En secours, si la connexion directe n'est pas possible, on pourra facilement se connecter au RASPBERRY en utilisant le réseau local de la box. Il suffit de le connecter à la box avec un cable RJ45. Le RASPBERRY obtiendra une IP du DHCP de la box. Pour retrouver son adresse, il suffit d'ouvrir la console d'administration de la box (http://livebox ou http://192.168.1.1/), d'explorer la rubrique équipements connectés/réseau local filaire.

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

## Utiliser réseau wifi box

Au quotidien le réseau wiki est le plus simple d'emploi mais le plus fragile !

Pour mettre en place ce réseau : 

`sudo nano /etc/network/interfaces`

```
#allow-hotplug wlan0
#iface wlan0 inet manual
#    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

allow-hotplug wlan0
iface wlan0 inet static
address 192.168.0.150
netmask 255.255.255.0
gateway 192.168.0.1
wpa-ssid "Livebox-3796"
wpa-psk "C494C29F99797EEED3DDD35442"
```

Ajout d'une route pour internet 

`sudo route add default gw 192.168.1.1 wlan0`

Pour la rendre persistante : 

`sudo nano /etc/network/interfaces`

`post-up route add default gw 192.168.1.1 wlan0` ?

## Alternative par wpa_supplicant

Configuration des deux wifi maisons : 
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="Livebox-e431"
    psk="9F1142ACA534533C645D5E4AE2"
    key_mgmt=WPA-PSK
}

network={
    ssid="Livebox-3796"
    psk="C494C29F99797EEED3DDD35442"
    key_mgmt=WPA-PSK
}
```

# Comment garder la session ssh ouverte ?

Par défaut, assez vite (trop vite :-( la session tombe en timeout. Pour empécher cela, revoir la configuration du putty/Settings/Connection/Seconds between keepalives : 24.

Ressource : https://patrickmn.com/aside/how-to-keep-alive-ssh-sessions/